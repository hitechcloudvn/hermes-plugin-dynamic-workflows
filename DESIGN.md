# DESIGN.md — `hermes_workflows`

**Tiếng Việt** | **English**

---

## 🇻🇳 Tiếng Việt

Một plugin Hermes agent cung cấp một tool facade hướng model duy nhất kèm các
nguyên thủy debug cho việc điều phối có sandbox, do script dẫn dắt trên các
agent Hermes:

- `workflow` — công cụ Hermes hướng model duy nhất: validate khô (dry-run), chạy
  một định nghĩa, hoặc xem trạng thái một run id hiện có.
- `workflow_validate` — nguyên thủy thư viện/vận hành viên: kiểm tra tĩnh một
  định nghĩa workflow (parse, schema, lint sandbox-policy) mà không chạy gì cả.
- `workflow_run` — nguyên thủy thư viện/vận hành viên: thực thi một định nghĩa đã
  xác thực trong runtime tất định, có sandbox, tỏa ra các agent Hermes hoặc các
  awaitable Kanban bền vững.
- `workflow_status` — nguyên thủy thư viện/vận hành viên: truy vấn trạng thái/tiến
  độ của một run theo id.

Tài liệu này mô tả kiến trúc, các quyết định thiết kế đằng sau nó, những gì chúng
tôi mượn từ Claude Dynamic Workflows và những điểm khác biệt, mô hình bảo mật
sandbox, backend trạng thái run Kanban tùy chọn, và roadmap.

Package là **Python 3.11 stdlib thuần** (`json`, `dataclasses`, `hashlib`,
`uuid`, `datetime`, `typing`, `threading`, `pathlib`). Package **không có phụ
thuộc runtime nào**, và bản thân các định nghĩa workflow vẫn **không có quyền
mạng hay filesystem trực tiếp**. `FileRunStore` do plugin sở hữu là ranh giới
dữ liệu bền vững của tiến trình cha: nó ghi `snapshot.json` và các sự kiện
`journal.jsonl` gọn dưới thư mục trạng thái Hermes đã cấu hình. YAML bị cố ý
không hỗ trợ (chỉ `json` của stdlib) để không phải kéo `PyYAML` vào.

### 1. Tổng quan kiến trúc & thành phần

#### 1.1 Bề mặt công cụ công khai

Bề mặt công khai của plugin là `hermes_workflows.primitives`, xuất ra công cụ
Hermes hướng model duy nhất `workflow` cùng các nguyên thủy thư viện/vận hành
viên hẹp hơn. Mỗi entry point là một lối vào mỏng, trung thực về side-effect
trên các thành phần nội bộ.

```python
def workflow(
    *,
    definition: dict | str | None = None,
    inputs: dict | None = None,
    run_id: str | None = None,
    template_name: str | None = None,
    action: str | None = None,
    dry_run: bool = False,
    registry: RunStore | None = None,
    catalog: FileWorkflowCatalog | None = None,
    agent_runner: AgentRunner | None = None,
    validate: bool = True,
    max_parallel: int = 8,
    include_steps: bool = True,
) -> dict

def workflow_validate(
    definition: dict | str,
    *,
    source_path: str | None = None,
    strict: bool = True,
) -> ValidationResult

def workflow_run(
    definition: dict | str,
    *,
    inputs: dict | None = None,
    registry: RunStore | None = None,
    agent_runner: AgentRunner | None = None,
    validate: bool = True,
    max_parallel: int = 8,
    run_id: str | None = None,
) -> RunHandle

def workflow_status(
    run_id: str,
    *,
    registry: RunStore | None = None,
    include_steps: bool = True,
) -> RunStatus
```

- **`workflow`** chọn thao tác từ các trường được cung cấp: `dry_run` hoặc
  `action='validate'` chỉ xác thực, một `definition` thì chạy, `template_name`
  chạy một template catalog đã lưu, `action='catalog'` liệt kê các template JSON
  đã lưu, `action='script_catalog'` / `script_save` / `script_inspect` /
  `run_script` vận hành catalog script-harness Python đã lưu, và `run_id` không
  kèm định nghĩa thì đọc trạng thái. Đây là hình dạng công cụ dành cho model.

- **`workflow_validate`** parse (`definition` có thể là `dict` đã parse hoặc một
  chuỗi JSON), xác thực schema, và chạy lint sandbox-policy. Nó **không có side
  effect**: không tạo run, không gọi agent. Nó trả về một `ValidationResult`
  (`ok`, `errors`, `warnings`, `normalized`, `def_hash`). Với `strict=True`, các
  *warning* lint sandbox-policy được nâng thành *error*. `source_path` chỉ mang
  tính thông tin (ví dụ hiển thị trong chẩn đoán).

- **`workflow_run`** tùy chọn xác thực (ném `WorkflowValidationError`, exception
  mang `ValidationResult` lỗi, *trước* khi tồn tại bản ghi run nào), tạo và lưu
  một bản ghi run trong `registry` (mặc định: `InMemoryRunStore` toàn cục tiến
  trình), điều khiển runtime, và trả về một `RunHandle`. Việc thực thi trong
  skeleton **đồng bộ và tất định**; `max_parallel` chặn bề rộng tỏa ra logic.
  Các hiệu ứng bên ngoài được định tuyến hoàn toàn qua `agent_runner` được tiêm
  vào (mặc định: `StubAgentRunner` tất định, nên skeleton chạy được mà không cần
  Hermes thật).

- **`workflow_status`** đọc lại một `RunStatus` từ registry. Một `run_id` không
  rõ trả về `status='unknown'` với `steps` rỗng thay vì ném exception, để các
  poller không cần xử lý exception. `include_steps=False` bỏ qua danh sách từng
  bước để polling giá rẻ.

- **`workflow_control`** (issue #9) là bề mặt vận hành viên: một công cụ Hermes
  thứ hai được đăng ký, có `action` chọn `overview` (liệt kê các run đang
  hoạt động/gần đây và các wait bị chặn), `status` (trạng thái điều khiển gọn
  của một run, pha hiện tại, các wait, tham chiếu task con, các liên kết, và các
  quyết định thực thi cấp run), hoặc một trong các động từ điều khiển chỉ cộng
  thêm `pause` / `resume` / `stop` / `task_stop` / `retry`. Nó được hậu thuẫn bởi
  module `controls` tổng quát (§1.5.3–§1.5.4) và `FileControlStore` bền vững,
  để một vận hành viên có thể tạm dừng, dừng, hoặc thử lại một run mà không chạm
  vào công cụ soạn thảo `workflow` và không xóa bất kỳ lịch sử kiểm toán nào.

#### 1.2 Sơ đồ thành phần

```
          ┌─────────────────────────────────────────────────────────┐
          │                 hermes_workflows.primitives               │
          │ workflow facade + validate/run/status debug primitives      │
          └───────┬───────────────────┬───────────────────┬──────────┘
                  │                   │                   │
          ┌───────▼───────┐   ┌───────▼────────┐   ┌──────▼─────────┐
          │   schema.py   │   │   runtime.py   │   │  registry.py   │
          │  parse +      │   │  deterministic │   │  RunStore      │
          │  schema check │   │  AST interp.   │   │  Protocol      │
          └───────┬───────┘   └───────┬────────┘   │  InMemory...   │
                  │                   │            │  (Kanban stub) │
          ┌───────▼───────┐   ┌───────▼────────┐   └──────┬─────────┘
          │  sandbox.py   │   │   agents.py    │          │
          │  capability   │   │  AgentRunner   │          │
          │  policy lint  │   │  Protocol +    │          │
          │  (default-    │   │  StubAgent...  │          │
          │   deny)       │   └────────────────┘          │
          └───────────────┘                               │
                  │                                        │
          ┌───────▼────────────────────────────────────────▼─────────┐
          │      models.py (dataclasses)   +   errors.py (exceptions) │
          └──────────────────────────────────────────────────────────┘
```

| File | Trách nhiệm |
|------|----------------|
| `primitives.py` | Các entry point công khai; facade `workflow` kèm các nguyên thủy validate/run/status tường minh. |
| `catalog.py` | Catalog template đã lưu dạng file cho việc liệt kê/tải `<name>.workflow.json` an toàn. |
| `script_catalog.py` | Catalog script harness Python đã lưu, có phiên bản, dạng file cho các luồng validate/save/list/inspect/run-by-name (#29). |
| `capabilities.py` | Registry/chính sách capability do host sở hữu, tổng quát cho workflow script: handler đặt tên, allowlist lớp side-effect, approval id, guard thông tin xác thực, và bắt đầu ra có giới hạn (#29). |
| `events.py` | Event broker workflow trung lập với backend cho các sự kiện không phải Kanban: event id/version bền vững, wait theo predicate, chuẩn hóa webhook GitHub, và đánh thức không-poll (#7). |
| `schema.py` | Parse JSON, xác thực hình dạng top-level, các loại step, tham chiếu; phát `Diagnostic` với `code` ổn định và `pointer` kiểu JSON-Pointer. |
| `sandbox.py` | Tài liệu hóa và **thực thi** chính sách capability (mặc định từ chối). Chỉ lint tĩnh; không phải engine JS. |
| `runtime.py` | Trình diễn giải tất định trên AST đã xác thực (`agent`/`kanban_agent`/`if`/`parallel`/`pipeline`/`phase`). Không bao giờ `eval()`; không bao giờ import module do người dùng đặt tên. |
| `registry.py` | `RunStore` Protocol + `InMemoryRunStore` thread-safe; `FileRunStore` snapshot/journal; `KanbanRunStore` được tài liệu hóa/stub. |
| `agents.py` | `AgentRunner` Protocol (`(agent_id, input_dict) -> output_dict`) + `StubAgentRunner` tất định, gồm các đầu ra `kanban.<profile>` dành riêng. |
| `loops.py` | Xác thực spec vòng lặp feedback-controller và trình chạy vòng lặp đồng bộ trên các adapter sensor/actuator được tiêm vào, với các phanh step/thời gian/ngân sách/stall. |
| `grants.py` | Grant actuator có phạm vi, trung lập với backend: các model `GrantRequest` / `SessionGrant` / `GrantHandle`, `GrantStore` in-memory/file, `StaticPolicyGrantBroker`, `request_grant` / `resolve_grant` / `validate_grant`, và guard chống rò thông tin xác thực. Được nối vào `loop_run` để ủy quyền khởi chạy phiên theo fail-closed. |
| `resources.py` | Model tài nguyên/finalizer workflow trung lập với backend: khai báo tài nguyên không kèm thông tin xác thực, từ vựng trigger/chính sách dọn dẹp, Protocol runner finalizer, registry adapter theo chuỗi action, helper kết quả closeout idempotent, và từ chối rò thông tin xác thực. Được nối vào `loop_run` để dọn dẹp tài nguyên ở trạng thái cuối. |
| `models.py` | Tất cả dataclass: `ValidationResult`, `Diagnostic`, `RunHandle`, `RunStatus`, `Progress`, `StepStatus`. |
| `errors.py` | Lớp gốc `WorkflowError`, `WorkflowValidationError`, `RunNotFound`, `SandboxPolicyError`. |

#### 1.3 Định nghĩa workflow (AST)

Một định nghĩa là một object JSON thuần. Hình dạng top-level:

```json
{
  "version": "1",
  "name": "hello",
  "inputs": { "name": "string" },
  "policy": { "network": false, "filesystem": false, "max_parallel": 8 },
  "steps": [ /* ...Step */ ]
}
```

Các loại step được phân biệt bằng `"kind"`:

- **`agent`** — `{ "kind":"agent", "id", "agent", "input", "output_schema"?, "depends_on"? }`
- **`kanban_agent`** — `{ "kind":"kanban_agent", "id", "profile", "task", "input"?, "wait"?, "output_schema"?, "depends_on"? }` (hợp đồng awaitable bền vững dựa trên Kanban; skeleton định tuyến qua runner id `kanban.<profile>`)
- **`if`** — `{ "kind":"if", "id", "condition": {"ref", "op", "value"?}, "then": [Step, ...], "else"?: [Step, ...] }` (điều kiện tất định; id step cục bộ theo nhánh không rò ra ngoài container)
- **`parallel`** — `{ "kind":"parallel", "id", "branches": [Step, ...] }` (tỏa ra, join tất cả nhánh)
- **`pipeline`** — `{ "kind":"pipeline", "id", "steps": [Step, ...] }` (đầu ra mỗi bước nuôi bước kế; mặc định không barrier)
- **`phase`** — `{ "kind":"phase", "id", "label", "steps": [Step, ...] }` (barrier tường minh: mọi step bên trong hoàn thành trước pha kế)

**Tham chiếu** nối dữ liệu giữa các bước. Một giá trị `"input"` có thể là dict
literal hoặc chuỗi tham chiếu:

- `"$ref:inputs.<key>"` — đọc một input workflow đã khai báo.
- `"$ref:<step_id>.output"` hoặc `"$ref:<step_id>.output.<field>"` — đọc đầu ra
  có cấu trúc của một step trước đó.

Đầu ra là **dict được xác thực theo schema** (đầu ra agent có cấu trúc).
`output_schema` tùy chọn là một map phẳng `field -> chuỗi-type-hint`; runtime xác
thực mỗi kết quả `AgentRunner` theo nó và ghi kết quả có kiểu vào
`StepStatus.output`.

#### 1.4 Định danh run

```
run_id = "wf_" + <def_hash8> + "_" + <uuid4hex12>
```

trong đó `def_hash` là SHA-256 của định nghĩa **đã chuẩn hóa**
(`json.dumps(..., sort_keys=True, separators=(",", ":"))`), cắt còn 8 ký tự hex
cho id và lưu đầy đủ dưới dạng `def_hash` trên mọi bản ghi. Điều này khiến id
sắp xếp được theo nguồn, chống va chạm, và cho phép `workflow_status` tương
quan một run về định nghĩa của nó. Người gọi có thể truyền `run_id` tường minh
để idempotency hoặc test tất định.

#### 1.5 Vòng lặp feedback-controller

Issue #31 thêm một lớp controller bên cạnh trình diễn giải workflow thay vì biến
các step `workflow` thành một ticket bot gắn với repo cụ thể. `loops.py` xác
thực một spec vòng lặp tổng quát (`setpoint`, sensor chính, adapter actuator,
các phanh) và chạy một cặp sensor/actuator được tiêm vào qua các trạng thái
controller tường minh:

```text
planned -> sensing -> acting -> sensing ... -> converged | halted_*
```

Hợp đồng sensor là nguồn sự thật:

```json
{
  "converged": false,
  "signal_key": "stable hash/key for stall detection",
  "summary": "short human-readable result",
  "evidence": [{"kind": "test", "name": "...", "status": "failed"}],
  "retryable_noise": false,
  "next_hint": "bounded context for the next actuator step"
}
```

Actuator là adapter backend: code inline, `delegate_task`, tiến trình được quản
lý, Kanban, Relay, hoặc thực thi do ATH kích hoạt đều khớp được sau cùng một hình
dạng callable. Controller không tin tuyên bố thành công của actuator; chỉ một kết
quả sensor sau đó mới đưa run về hội tụ. `brakes.max_steps` chặn số action; sau
action được phép cuối cùng, controller thực hiện một lượt sensor cuối để hội tụ
hoặc dừng từ bằng chứng mới. Các phanh do runtime thực thi bao gồm số action,
kiểm tra wall-time quanh các lời gọi đồng bộ, phát hiện stall `signal_key` lặp
lại, chi phí do actuator báo cáo (tùy chọn, nghiêm ngặt), và xử lý retry-once
cho sensor nhiễu. Context bàn giao gồm các action còn lại, wall time/deadline
còn lại, và ngân sách còn lại để adapter có thể thực thi internal timeout hợp
tác. Kết quả actuator cũng có thể treo controller bằng một envelope trung lập với
backend: `wait` chuyển sang `waiting_for_event`, và `approval_request` chuyển
sang `waiting_for_approval`. Object yêu cầu phải tự nhận diện bằng `id`, `token`,
hoặc `kind`, được ghi vào status/sự kiện, và cố ý không được controller thực
thi. Kết quả actuator cũng có thể đăng ký `resources` không kèm thông tin xác
thực với các `finalizer` dọn dẹp đã khai báo; các đường dẫn thành
công/thất bại/timeout ở trạng thái cuối chạy các finalizer khớp qua một adapter
được tiêm vào và lưu kết quả dọn dẹp kiểm toán được. Điều này giữ nguyên thủy sản
phẩm của Dynamic Workflows ở dạng tổng quát đồng thời vẫn cho phép bàn giao
Relay/ATH qua cấu hình adapter và run inputs.

Dữ liệu bền vững và khả năng hiển thị là các ranh giới tổng quát, không phải code
path riêng của ATH. `LoopRunStore.save_status(status)` được gọi tại mỗi sự kiện
vòng đời và tại lần cập nhật báo cáo cuối; `InMemoryLoopRunStore` và
`FileLoopRunStore` là các store nhúng được kèm theo. File store ghi một
`snapshot.json` đầy đủ và một journal `events.jsonl` dưới `<root>/<run_id>/` để
công cụ bên ngoài xem được trạng thái mới nhất mà không cần import object Python.
`loop_run(..., on_event=...)` là seam quan sát sự kiện trực tiếp cho ATH, gateway,
CLI, notebook, hoặc dashboard. Payload sự kiện gồm run id, tên loop, hash định
nghĩa, chỉ số sự kiện, trạng thái controller, iteration, summary, và
evidence/handle riêng theo sự kiện. Controller vẫn sở hữu chuyển đổi trạng thái;
adapter sở hữu phân phối, che thông tin, retry, và auth.

##### 1.5.1 Grant actuator có phạm vi (issue #33)

Một actuator controller cần *khởi chạy hoặc điều khiển một phiên agent được quản
lý* thì cần quyền hạn thật. Cách sai để trao quyền đó là cách hiển nhiên: đưa cho
adapter một shell token thô hoặc một browser cookie tái sử dụng. Đó là các bearer
secret — ambient, không phạm vi, không hết hạn, không kiểm toán được, và ai đọc
được run state đều dùng lại được hoàn toàn. `grants.py` thay chúng bằng một
**scoped grant**: một ủy quyền tường minh, có hạn, dùng cho một mục đích duy
nhất, được phân giải qua broker được tiêm vào, không bao giờ là một credential do
actuator nắm giữ.

Luồng này đi theo envelope actuator hiện có. Một actuator trả về một
`grant_request` không kèm thông tin xác thực:

```json
{
  "grant_request": {
    "scope": ["session.launch", "session.status"],
    "side_effect_class": "session_launch",
    "subject": "work-context-abc",
    "reason": "launch a managed session to drive the issue",
    "ttl_seconds": 1800
  }
}
```

`loop_run(..., grant_broker=..., grant_store=...)` phân giải nó qua một
`GrantBroker`. Core kèm theo `StaticPolicyGrantBroker`, một broker mặc định trung
lập với backend và **không có xác thực thật** — nó tồn tại để controller, tài
liệu, và test có một broker hoạt động được. Nó kẹp TTL yêu cầu theo tối đa của
chính sách, từ chối scope và lớp side-effect ngoài chính sách, và đúc một
`GrantHandle` mờ, thu hồi được (`session_id` / `work_context_id` /
`handle_ref`) đặt tên phiên mà không mang secret. Một backend thật (Relay là một
adapter tương lai) implement cùng `GrantBroker` Protocol để xác thực và phát một
tham chiếu có phạm vi theo backend. Nguyên thủy vẫn tổng quát: không có loại
grant `relay_*`, không có ngữ nghĩa phiên hard-code.

Mọi `SessionGrant` được phát mang bốn tính chất mà acceptance đòi hỏi —
`scope` tường minh, `side_effect_class` tường minh (`read_only` /
`session_launch` / `session_control` / `external_write`), hạn dùng tường minh
(`issued_at` / `expires_at` kèm các trường epoch để grant đã lưu xác thực lại mà
không phải tính lại đồng hồ), và metadata `audit` (`requested_by`, `reason`,
`run_id`, `def_hash`, iteration). Controller ghi grant vào `status.grants` và
tái hiển thị nó cho các step sau qua `context["grants"]`, để handle phiên đã khởi
chạy sẵn sàng cho sensor/actuator kế tiếp. Dữ liệu bền vững là cùng ranh giới tổng
quát như loops: `GrantStore.save_grant` / `get_grant`, với `InMemoryGrantStore`
và `FileGrantStore` (`<root>/<grant_id>.json`) kèm theo. Một workflow lưu handle,
khởi động lại, đọc lại nó, và gọi `validate_grant` để tiếp tục kiểm tra trạng thái
trên cùng phiên/work-context.

Thất bại luôn đóng kín. `resolve_grant` và `validate_grant` trả về các quyết định
âm có cấu trúc (`GrantDecision` / `GrantValidation` với code ổn định như
`denied_scope`, `denied_class`, `expired`, `no_broker`, `malformed`) thay vì ném
exception, và loop dừng ở `halted_grant_denied` với một sự kiện `grant_denied`.
Broker thiếu, yêu cầu hỏng, handle tái sử dụng đã hết hạn, broker nới rộng scope
vượt yêu cầu, và payload grant lén mang credential thô đều hội tụ về cùng một
tín hiệu fail-closed. Guard thông tin xác thực (`find_raw_credential` /
`redact_credentials`) là ranh giới ngăn điều này mục ruỗng thành tái sử dụng
cookie: mọi payload grant có key mang hình dạng credential (`cookie`,
`authorization`, `token`, `password`, `secret`, …) đều bị từ chối, và các giá trị
như vậy bị che trước khi ghi vào journal — sự kiện bị từ chối nêu *key* vi phạm,
không bao giờ nêu giá trị của nó. Các token nhận diện `wait` /
`approval_request` hợp lệ không bị đụng tới vì việc che thông tin chỉ giới hạn ở
các sub-object `grant_request` / `grant`.

Điều này cố ý hẹp hơn quản trị launch-approval/session-policy đầy đủ (#11): nó là
*seam* ủy quyền — model, store, Protocol broker, wiring fail-closed — không phải
một backend auth thật. Broker kèm theo không xác thực gì; nó làm hình dạng trở
nên thật, kiểm thử được, và không kèm thông tin xác thực để một adapter backend
có thể chèn vào sau `GrantBroker` về sau.

##### 1.5.2 Finalizer vòng đời tài nguyên (issue #52)

Một actuator loop khởi chạy hoặc tái sử dụng tài nguyên runtime cần một hợp đồng
closeout cũng nhiều như nó cần một hợp đồng khởi chạy. `resources.py` là model
tổng quát đó: `WorkflowResource` đặt tên một handle tài nguyên không kèm thông
tin xác thực, `ResourceFinalizer` khai báo một action dọn dẹp và chính sách
trigger, và `FinalizerResult` ghi kết quả kiểm toán được. Controller lưu các khai
báo tài nguyên trên `LoopRunStatus.resources` và kết quả finalizer trên
`LoopRunStatus.finalizer_results`.

Envelope actuator cố ý trung lập với backend:

```json
{
  "resources": [
    {
      "id": "ath-listener-pr51",
      "kind": "ath.listener",
      "handle": {"thread_key": "ath_safe_ref"},
      "owner": {"issue": 52, "pr": 51},
      "finalizers": [
        {
          "id": "retire-listener",
          "action": "ath.listener.retire",
          "when": ["success", "failure", "timeout"],
          "policy": "required",
          "verification": {"event": "listener_disabled"}
        }
      ]
    }
  ]
}
```

Core không biết cách retire một listener ATH, dừng một phiên Relay, kill một
process group, hay xóa một worktree. Nó chỉ quyết định *khi nào* finalizer đến
hạn và gọi `ResourceFinalizerCallable` được tiêm vào với `{run_id, loop_name,
trigger, resource, finalizer}`. Adapter backend sở hữu việc dọn dẹp thật và trả
về kết quả `{ok, summary, evidence}` có giới hạn.

`ResourceFinalizerRegistry` là helper điều phối phía host tùy chọn cho seam
callable đó. Nó map các chuỗi action chấm-hiệu (`ath.listener.retire`,
`relay.automation_run.retire`, `process.group.terminate`, v.v.) tới các handler
đã đăng ký và bản thân nó là một `ResourceFinalizerCallable` hợp lệ. Action không
rõ thất bại đóng kín qua xử lý kết quả finalizer bình thường, và đăng ký action
trùng lặp yêu cầu `replace=True`. Điều này giữ tích hợp ATH/Relay/process ở dạng
adapter hạng nhất mà không biến chúng thành import hay nhánh bên trong core Dynamic
Workflows.

`examples/release_ops_resource_closeout.py` là smoke wiring release-ops cụ thể
cho ranh giới này. Nó khai báo một listener ATH và một tài nguyên automation-run
Relay, chạy cả hai finalizer qua `ResourceFinalizerRegistry`, và dùng các handler
stand-in cục bộ để core package vẫn không phụ thuộc ATH/Relay. Các adapter thật
nằm trong repo sở hữu chúng: ATH sở hữu `ath.listener.retire`, Relay sở hữu
`relay.automation_run.retire`, và việc chấm dứt phiên con/tiến trình vẫn là một
nguyên thủy của Relay thay vì hành vi core của Dynamic Workflows.

Closeout chạy trên các đường dẫn thành công, thất bại, và timeout ở trạng thái
cuối. Các trạng thái chờ không đóng tài nguyên vì những tài nguyên đó có thể cần
cho run được tiếp tục. Từ vựng trigger cũng gồm các đường dẫn `cancelled` và
`superseded` do host sở hữu trong tương lai để adapter gateway/ATH/Relay dùng lại
cùng model bên ngoài happy path `loop_run` đồng bộ. Finalizer idempotent tại bề
mặt controller: `(resource_id, finalizer_id, trigger)` được thực thi một lần ngay
cả khi một tài nguyên được đăng ký lặp đi lặp lại hoặc một ảnh chụp status được xử
lý lại.

Chính sách tường minh. Thất bại `best_effort` hiển thị nhưng không đổi trạng thái
cuối; `preserve_only` ghi nhận rằng một tài nguyên được giữ lại một cách chủ ý;
`manual_approval_required` ghi nhận một kết quả closeout cần phê duyệt; dọn dẹp
`required` thất bại đổi run thành `halted_finalizer_error`, vì một run tuyên bố
thành công trong khi làm rò một tài nguyên required là nói dối. Envelope tài
nguyên và finalizer từ chối các key/giá trị mang hình dạng credential trước khi
ghi journal, nên handle phải là id mờ hoặc backend ref có phạm vi, không phải
cookie, bearer token, mật khẩu, hay API key.

##### 1.5.3 Điều khiển vận hành viên, status & kiểm tra wait (issue #9)

Một run được *soạn thảo* qua `workflow` rồi cũng cần một bề mặt *vận hành viên*:
tạm dừng nó, tiếp tục nó, dừng nó, retry một lời gọi/task thất bại, và trả lời
"nó đang bị chặn ở đâu?" — mà không phải giải mã lại JSON journal/snapshot thô.
`controls.py` là bề mặt đó, và nó cố ý tổng quát: không có hành vi Relay, ATH,
hay Kanban, chỉ có run id và ba phần nhàm chán nhưng chịu tải.

**Bản ghi điều khiển chỉ cộng thêm.** Mỗi pause/resume/stop/`task_stop`/retry là
một `WorkflowControl` — một bản ghi kiểm toán bất biến được lưu bởi một
`ControlStore` (`InMemoryControlStore`, hoặc `FileControlStore` ghi
`<root>/<run_id>/controls.jsonl`). Ghi một ý định không bao giờ mutate hay xóa
lịch sử của run: một stop *thêm* một bản ghi stop. Idempotency và độ bền qua khởi
động lại đến từ cùng một chỗ — `FileControlStore.append` đọc lại các control id
hiện có của run từ đĩa trước khi ghi, nên một id phát hành lại (ví dụ retry tất
định) được khử trùng ngay cả bởi một tiến trình mới. Một dòng rách/hỏng bị bỏ qua
thay vì làm hỏng toàn bộ lần đọc; một dòng đúng dạng nhưng `run_id` nhúng không
khớp với thư mục bị bỏ qua; và các hàng `control_id` trùng lặp thì lần ghi đầu
thắng, để một bản sao giả mạo sau này không thể đổi phép chiếu khi khởi động lại.

**Một phép chiếu trạng thái điều khiển.** `project_control_state(run_id, controls)`
gấp các bản ghi thành một `RunControlState` gọn: `desired_state` (`running` /
`paused` / `stopped`), `stopped_tasks` theo task, và dòng dõi retry. Quan trọng:
đây là trạng thái *mong muốn*, không phải thực thi — thực sự ngăn công việc con
mới hay gắn lại vào công việc đang chờ là việc của adapter backend; core chỉ ghi
và chiếu ý định. **Stop là cuối cùng**: một `resume` được ghi sau một `stop` vẫn
nằm trong audit trail nhưng không bao giờ un-stop run. Một `task_stop` dừng một
task con được đặt tên mà không dừng toàn bộ run.

**Dòng dõi retry idempotent.** `retry(store, run_id, target_ref)` idempotent theo
`(run_id, target_ref)` — nó trả về bản ghi retry hiện có thay vì nhân bản một bản
sao; `force=True` đúc `attempt` kế tiếp. Mỗi retry mang `attempt` (bắt đầu từ 1)
và một `replacement_ref` (id lời gọi/task mới — được truyền tường minh khi backend
đã đúc nó, ngược lại là placeholder tất định `<target_ref>#retry<N>`). Control id
được suy từ `(run_id, target_ref, attempt)`, nên ngay cả một re-retry bị ép cũng
được khử trùng qua khởi động lại. *Việc thực thi thay thế* vẫn do adapter sở hữu;
core làm hình dạng dòng dõi trở nên tường minh và bền vững.

**Kiểm tra wait từ dữ liệu mà các slice khác đã lưu.**
`waits_from_loop_status` biến trạng thái `waiting_for_event` /
`waiting_for_approval` của một loop và sự kiện treo của nó thành một
`WaitSummary` đồng nhất (§1.5); `waits_from_kanban_states` làm tương tự cho các
trạng thái thẻ Kanban không-cuối của một `ScriptRunStore` (§5.8). Các marker chờ
Kanban bền vững được tạo qua VM mang logical run id từ khóa idempotency
`<logical_run_id>:<call_id>`, và store giữ liên kết đó qua các lần ghi trạng thái
sau; với các wait thủ công/cũ không có `run_id` đã lưu, đường dẫn `status` của
plugin gắn chúng vào run đang kiểm tra thay vì âm thầm bỏ rơi. Không có backend
hay store mới nào được giới thiệu — các inspector đọc dict thuần, nên chúng ghép
được với bất kỳ thứ gì người gọi đang có.

**Phép chiếu gọn, không mò JSON.** `inspect_run(...)` ghép trạng thái vòng đời
của một run, trạng thái điều khiển, pha hiện tại, các wait, tham chiếu task con,
dòng dõi retry, các sự kiện gần nhất, kết quả/lỗi, và các `links` dashboard
(`run_links` gom các đường dẫn script/journal/snapshot/transcript/result/tasks mà
người gọi biết) thành một hình dạng ổn định duy nhất. `list_runs(records,
control_store, waits=...)` là overview `/workflows`: các bản ghi run theo hình
dạng registry được tóm tắt mới-nhất-trước và có giới hạn, gộp với trạng thái điều
khiển, với các wait bị chặn được gấp lại cả theo từng run lẫn dưới dạng danh sách
phẳng, kèm các đếm tổng. Cả hai nhận dữ liệu thuần nên chúng trung lập với backend
và kiểm thử được một cách tầm thường.

Đây là *seam* của vận hành viên, hẹp hơn một scheduler đang chạy: core ghi và
chiếu ý định điều khiển một cách bền vững và hiển thị status kiểm tra được; thực
thi pause, kill công việc con đang chạy, và chạy retry là trách nhiệm của adapter
backend cưỡi trên các bản ghi này. Plugin đăng ký `workflow_control` qua registry
công cụ Hermes thông thường; repo này không khẳng định một chế độ đăng ký
dành-riêng-cho-vận-hành-viên. Một triển khai khiến công cụ gọi được bởi model
phải giới hạn nó vào các phiên/toolset vận hành viên đáng tin cậy hoặc thêm một
chính sách phê duyệt cấp host quanh các động từ phá hủy.

##### 1.5.4 Seam quyết định thực thi (issue #9)

Ghi và chiếu ý định (§1.5.3) chỉ là một nửa của bề mặt điều khiển — một adapter
vẫn phải *quyết định*, tại mỗi điểm rẽ, rằng nó có được phép hành động theo ý định
đó không. `evaluate_control_state(control_state, operation, target_ref=None)` là
quyết định đó: nó gấp một `RunControlState` cộng một thao tác thành một
`ControlDecision` — `allowed: bool` kèm một `code` ổn định, rẽ nhánh được bằng
máy (`allowed` / `run_stopped` / `run_paused` / `task_stopped` /
`retry_exists`), `reason` dễ đọc của nó, `desired_state`, và — khi có —
`control_id` của bản ghi chịu trách nhiệm cho một chặn. Nó **thuần**: nó đọc phép
chiếu, không bao giờ đọc store, nên cùng một trạng thái luôn cho cùng một phán
quyết và nó kiểm thử được một cách tầm thường.

Từ vựng thao tác bao phủ bốn điểm rẽ mà adapter thực sự gặp:

| Thao tác | Câu hỏi | Bị chặn bởi |
|-----------|----------|------------|
| `start_child` | tôi có được khởi chạy công việc con *mới* không? | stop (cuối cùng), pause (công việc mới bị giữ) |
| `continue_task` | một `target_ref` hiện có có được tiếp tục chạy không? | stop, `task_stop` khớp — **không** phải pause |
| `retry` | tôi có được thay thế một `target_ref` thất bại không? | stop, `task_stop` khớp, một retry đã ghi, rồi pause |
| `check_run` | run có được tiến tới chút nào không? | chỉ stop (một run bị pause vẫn sống) |

Ngữ nghĩa rơi thẳng ra từ model ý định của §1.5.2: **stop là cuối cùng và chặn
mọi thứ**; **pause chỉ giữ công việc mới** (`start_child` / `retry`) và cố ý
không bao giờ chặn `continue_task` hay `check_run`, vì pause không tuyên bố kill
các wait đang chạy; **`task_stop` chỉ chặn đúng `target_ref` của nó**, để nguyên
các task anh em và công việc cấp run. Phán quyết `retry` là guard khử trùng: khi
một retry của `target_ref` đã có trên bản ghi, quyết định trả về `retry_exists`
mang `replacement_ref` / `attempt` / `control_id` của retry đó, để adapter dùng
lại bản thay thế hiện có thay vì âm thầm khởi chạy một bản sao (nó ép một attempt
mới qua `retry(..., force=True)` khi thực sự muốn một lần nữa). Các wrapper mỏng
`may_start_work`, `may_continue_task`, `may_retry`, và `may_check_run` đặt tên
các lời gọi thông thường.

Đây là một *quyết định*, không phải thực thi. Core trả lời "cái này có nên tiến
tới không?"; adapter vẫn sở hữu hành động từ chối dispatch, hủy một tiến trình,
hay phát lại một task. `inspect_run(...)` hiển thị hai phán quyết cấp run
(`start_child`, `check_run`) dưới khóa `decisions` để một vận hành viên đọc
status thấy chúng một cách trung thực như các quyết định — không bao giờ như một
tuyên bố rằng core đã hủy bất cứ thứ gì. Không có hành vi Relay/ATH/Kanban nào
nằm ở đây; một adapter được tự do tra cứu thêm các thao tác (theo task, theo
retry) một cách trực tiếp.

#### 1.6 Runtime có sandbox (skeleton)

Runtime trong `runtime.py` là một **trình diễn giải AST tất định**, không phải một
ngôn ngữ VM. Nó đi qua cây step đã xác thực và:

1. Phân giải các input `$ref` từ túi input và đầu ra các step trước.
2. Gọi `AgentRunner` được tiêm vào cho mỗi step `agent`.
3. Xác thực dict trả về theo `output_schema` (khi có).
4. Áp dụng ngữ nghĩa tổ hợp cho `parallel` / `pipeline` / `phase`.
5. Ghi `StepStatus` từng bước và `Progress` tổng vào `RunStore`.

Nó không bao giờ đánh giá chuỗi do người dùng cung cấp như code, không bao giờ
import module được đặt tên trong định nghĩa, và định tuyến **mọi** hiệu ứng bên
ngoài qua ranh giới `AgentRunner` duy nhất. Đồng thời logic (`parallel`,
`max_parallel`) được mô hình hóa tất định; skeleton thực thi đồng bộ nên các run
tái lập được và dễ test.

Slice quản trị #11 đầu tiên thêm chính sách fanout/backpressure do runtime thực
thi cho runtime khai báo. `policy.max_agent_calls` chặn tổng số lời gọi qua ranh
giới hiệu ứng, `policy.max_kanban_cards` chặn các await dựa trên Kanban,
`policy.max_active_awaits` chặn các wait đồng thời logic trong một step
`parallel`, và `policy.allowed_profiles` allowlist `kanban_agent.profile` trước
bất kỳ lời gọi card/runner nào. Các guard này chạy trong xác thực tĩnh khi có thể
và chạy lại lúc runtime để `validate=false` không thể lách qua. Các thất bại status
chỉ là metadata (kiểu `SandboxPolicyError` và một lý do chính sách ngắn); chúng
không tuần tự hóa prompt thô, nội dung thẻ, hay transcript. Phê duyệt khởi chạy
gateway/CLI và UX phê duyệt con vẫn là tích hợp host tương lai, không phải thứ
skeleton này giả vờ sở hữu.

#### 1.7 Định dạng định nghĩa workflow

Một định nghĩa workflow là một object JSON với `version`, `name`, `inputs` tùy
chọn, một object `policy`, và một danh sách `steps` đệ quy. Các khóa quản trị ở
trên là một phần của object `policy` bên cạnh cờ mặc-định-từ-chối `network` /
`filesystem` và bề rộng tỏa ra logic `max_parallel`.

### 2. Quan sát từ Claude Dynamic Workflows

Thiết kế được lấy cảm hứng trực tiếp từ mô hình điều phối tất định **Claude
Dynamic Workflows**. Các điểm dưới đây nêu những gì chúng tôi mượn và, cũng quan
trọng không kém, những chỗ Hermes cố ý khác đi.

#### 2.1 Những gì chúng tôi mượn

- **Điều phối tất định.** Claude Dynamic Workflows biểu diễn *kế hoạch* bằng JS
  tất định trong khi *phán đoán* nằm trong các agent mà nó gọi. Chúng tôi giữ
  cùng sự phân chia: lớp điều phối hoàn toàn tất định và phát lại được; chỉ
  ranh giới `AgentRunner` là không tất định. Tính tất định là thứ khiến xác
  thực, hashing, và status-theo-id trở nên có ý nghĩa.

- **Bốn nguyên thủy `agent()` / `parallel()` / `pipeline()` / `phase()`.** Bốn
  loại step của chúng tôi map một-một tới các combinator này:
  - `agent` — một lời gọi agent có cấu trúc duy nhất.
  - `parallel` — tỏa ra qua các nhánh độc lập, join tất cả.
  - `pipeline` — chuỗi các step nơi đầu ra mỗi bước nuôi input bước kế.
  - `phase` — một barrier tường minh buộc mọi step bên trong hoàn thành trước khi
    workflow tiến tới.

- **Đầu ra có cấu trúc được xác thực theo schema.** Kết quả agent là dict có kiểu
  được xác thực theo một `output_schema` đã khai báo, đúng kỷ luật đầu ra có cấu
  trúc khiến wiring phía dưới trở nên đáng tin. Schema thiếu là một *warning* lint
  (`W_NO_OUTPUT_SCHEMA`), không phải lỗi cứng.

- **Pipeline-by-default, ngữ nghĩa không-barrier.** Các step có thứ tự cấp
  top-level truyền đầu ra → đầu vào cho step kế **mà không** có barrier toàn cục
  ngầm. Một `phase` là construct duy nhất giới thiệu barrier. Điều này phản chiếu
  hành vi không-barrier-ngầm của mô hình pipeline Dynamic Workflows và giữ độ
  trễ tỏa ra thấp theo mặc định.

- **Ý tưởng resume / journal.** Dynamic Workflows coi run là một chuỗi các step
  đã hoàn thành, được journal và tiếp tục được. Chúng tôi mượn *khái niệm*: mỗi
  chuyển tiếp step được ghi trong `RunStore` như một cập nhật kiểu append
  (`create` → `update_step` → `set_status`), và `def_hash` tương quan một run về
  định nghĩa nguồn của nó. Đây là nền tảng mà một engine resume/replay tương lai
  cần (xem Roadmap), dù skeleton chưa resume.

#### 2.2 Hermes khác thế nào

- **JSON khai báo, không phải JS được thực thi.** Bề mặt soạn thảo của Dynamic
  Workflows là một chương trình JS. Các định nghĩa Hermes là **tài liệu JSON
  thuần** (`version`, `name`, `inputs`, `policy`, `steps`). Không có bề mặt
  scripting trong skeleton: runtime diễn giải một AST đã xác thực. Đánh đổi sức
  biểu đạt lấy một bề mặt nhỏ hơn rất nhiều, phân tích tĩnh được, và sandbox được
  một cách an toàn. (Một engine JS nhúng thật nằm ngoài phạm vi — xem §3.)

- **`workflow_validate` tĩnh như một nguyên thủy hạng nhất.** Vì định nghĩa là dữ
  liệu khai báo, chúng tôi có thể type-check đầy đủ *trước* khi thực thi: schema,
  tham chiếu, chính sách capability, và tính không chu kỳ của đồ thị. Xác thực là
  một nguyên thủy độc lập, không side effect thay vì một mối lo runtime.

- **Chính sách capability mặc định từ chối trong tài liệu.** Mỗi định nghĩa mang
  một block `policy` tường minh. `network` và `filesystem` phải là `false` trong
  skeleton (một `true` là lỗi lint). Capability là một phần của hợp đồng, không
  phải quyền hạn runtime ambient.

- **Các ranh giới được tiêm vào, cắm được.** Cả tỏa ra agent (`AgentRunner`) lẫn
  store trạng thái run (`RunStore`) đều là Protocol được tiêm vào với các triển
  khai mặc định tất định (`StubAgentRunner`, `InMemoryRunStore`). Skeleton chạy
  end-to-end không cần Hermes thật và không cần store bên ngoài.

- **Thực thi đồng bộ, tất định trong skeleton.** `parallel` và `max_parallel` mô
  tả đồng thời *logic*; skeleton lập lịch chúng một cách tất định thay vì thực sự
  đồng thời, nên các run và test tái lập được.

### 3. Mô hình bảo mật sandbox

Tư thế bảo mật là **mặc định từ chối** và được thực thi ở hai lớp: một lint tĩnh
tại thời điểm xác thực và một trình diễn giải bị hạn chế tại thời điểm chạy.

#### 3.1 Runtime không phải engine JS

Đây là quyết định bảo mật trung tâm. Bất chấp cách đóng khung "orchestration
giống JS", **các định nghĩa workflow là JSON khai báo và không bao giờ được thực
thi như code.** `sandbox.py` tài liệu hóa và thực thi một chính sách capability;
nó không host một trình thông dịch cho một ngôn ngữ lập trình. Runtime đi qua một
cấu trúc dữ liệu đã xác thực. Cụ thể, runtime:

- không bao giờ gọi `eval()` / `exec()` / `compile()` trên bất kỳ nội dung định
  nghĩa nào;
- không bao giờ import module được đặt tên ở bất kỳ đâu trong định nghĩa;
- không bao giờ mở socket hay file;
- định tuyến **mọi** hiệu ứng bên ngoài qua `AgentRunner` được tiêm vào duy nhất.

Vì sao một engine JS thật nằm ngoài phạm vi của skeleton: một sandbox JS nhúng
cấp sản phẩm (vòng đời isolate, hạn mức bộ nhớ/CPU, thời gian tất định, trung
gian syscall, gia cố chống escape) là một subsystem lớn, trọng yếu về bảo mật, có
mô hình mối đe dọa và footprint phụ thuộc riêng. Nó không tương thích với ràng
buộc zero-dependency, no-network, pure-stdlib của skeleton, và ship một sandbox
dở dang còn tệ hơn không ship gì. Do đó chúng tôi ship một trình diễn giải khai
báo với một hợp đồng capability được tài liệu hóa ngay bây giờ, và coi việc thực
thi code thật là một cột mốc tương lai được thiết kế riêng (xem Roadmap).

#### 3.2 `workflow_validate` thực thi những gì (lint sandbox-policy)

Lint tạo ra các `Diagnostic` với `code` chuỗi ổn định và `pointer` kiểu
JSON-Pointer để các generator và test phía dưới assert trên code, không phải trên
văn bản. Các kiểm tra và code tiêu biểu:

| Code | Mức độ | Ý nghĩa |
|------|----------|---------|
| `E_SCHEMA_TOPLEVEL` | error | Trường top-level thiếu/không hợp lệ (`version`, `name`, `steps`, `policy` hỏng). |
| `E_POLICY_NETWORK` | error | `policy.network` là `true` — không được phép trong skeleton. |
| `E_POLICY_FILESYSTEM` | error | `policy.filesystem` là `true` — không được phép trong skeleton. |
| `E_UNKNOWN_AGENT` | error | Một step `agent` tham chiếu một agent id mà runner không phân giải được. |
| `E_BAD_REF` | error | Một `$ref` hỏng hoặc trỏ tới step/input/field không tồn tại. |
| `E_CYCLE` | error | Có chu trình trong đồ thị cạnh `depends_on` / pipeline. |
| `E_DISALLOWED_BUILTIN` | error | Một builtin dành riêng/bị cấm hoặc dạng giống import xuất hiện trong định nghĩa. |
| `W_NO_OUTPUT_SCHEMA` | warning | Một step `agent` không khai báo `output_schema`. |

Với `strict=True`, warning được nâng thành error, nên một caller nghiêm ngặt từ
chối mọi định nghĩa không được type đầy đủ và sạch về chính sách.

#### 3.3 Được phép vs bị chặn

**Được phép (skeleton):**

- Khai báo input và một `output_schema` phẳng cho mỗi step agent.
- Tổ hợp qua `agent` / `parallel` / `pipeline` / `phase`.
- Wiring dữ liệu `$ref:inputs.<key>` và `$ref:<step_id>.output[.<field>]`.
- Một block `policy` với `network: false`, `filesystem: false`, và `max_parallel`
  có giới hạn.
- Hiệu ứng trung gian qua `AgentRunner` được tiêm vào.

**Bị chặn (skeleton):**

- Bất kỳ `policy.network: true` hay `policy.filesystem: true` nào (yêu cầu
  capability).
- Code tùy ý, dạng giống `eval`/`import`, hoặc builtin bị cấm.
- Agent id không phân giải được và `$ref` hỏng/treo.
- Đồ thị phụ thuộc hoặc pipeline có chu trình.
- Truy cập mạng hoặc filesystem trực tiếp từ runtime.

#### 3.4 Ranh giới hiệu ứng duy nhất

Con đường duy nhất ra thế giới bên ngoài là `AgentRunner`, một Protocol:

```python
class AgentRunner(Protocol):
    def __call__(self, agent_id: str, input: dict) -> dict: ...
```

Trong sản phẩm đây là wiring tỏa ra của Hermes. Trong skeleton nó mặc định là
`StubAgentRunner`, một stub tất định. Vì mọi hiệu ứng đều đi qua một callable
được tiêm vào duy nhất này, ranh giới tin cậy nhỏ, kiểm toán được, và dễ mock.

### 4. Tùy chọn backend Kanban (store trạng thái run cắm được)

#### 4.1 Seam `RunStore`

`registry.py` định nghĩa một `RunStore` Protocol và tiêm nó vào cả `workflow_run`
lẫn `workflow_status` qua tham số `registry=`:

```python
class RunStore(Protocol):
    def create(self, handle: RunHandle, definition: dict) -> None: ...
    def update_step(self, run_id: str, step: StepStatus) -> None: ...
    def set_status(self, run_id: str, status: str, *,
                   result: dict | None = None,
                   error: dict | None = None) -> None: ...
    def get(self, run_id: str) -> RunStatus | None: ...
    def list(self) -> list[RunHandle]: ...
```

Mặc định là `InMemoryRunStore`, một triển khai thread-safe (`threading.Lock`) toàn
cục tiến trình. Vì các nguyên thủy nhận tiêm `registry=`, phía dưới có thể thay
store **mà không chạm vào các nguyên thủy**.

#### 4.2 Map board / columns / cards

Một board Kanban là một model thị giác tự nhiên cho vòng đời run, nên
`KanbanRunStore` được **tài liệu hóa và stub** ở đây như một store thay thế. Phép
map:

| Khái niệm Kanban | Khái niệm workflow |
|----------------|------------------|
| **Board** | Một workflow (gom theo `name` / `def_hash`). |
| **Columns** | Các trạng thái vòng đời run: `queued` → `running` → `succeeded` / `failed` / `cancelled`. |
| **Cards** | Các run (mỗi `run_id` một thẻ), tùy chọn có sub-card/checklist item theo từng `StepStatus`. |
| **Card moves** | Chuyển tiếp `set_status` di chuyển thẻ giữa các cột. |
| **Card fields** | `created_at`, `updated_at`, `def_hash`, `Progress`, và `output`/`error` từng bước. |

Các thao tác `RunStore` map sạch vào các thao tác board: `create` mở một thẻ trong
cột `queued`, `update_step` cập nhật checklist của thẻ, `set_status` di chuyển thẻ
sang cột kế, và `get` tái tạo một `RunStatus` từ thẻ.

#### 4.3 Cắm được vs in-memory — đánh đổi

| | `InMemoryRunStore` (mặc định) | `KanbanRunStore` (tùy chọn, đã stub) |
|---|---|---|
| **Phụ thuộc** | Không (chỉ stdlib). | Dịch vụ/API Kanban bên ngoài. Ngoài phạm vi của skeleton. |
| **Độ bền** | Chỉ trong đời tiến trình; mất khi khởi động lại. | Bền vững, được backend bên ngoài chống lưng. |
| **Hiển thị** | Chương trình (`workflow_status`). | Board UI hướng con người miễn phí. |
| **Độ trễ** | Trong tiến trình, microsecond. | Các vòng mạng theo từng chuyển tiếp. |
| **Đồng thời** | Có `threading.Lock` bảo vệ, một tiến trình. | Observer đa tiến trình / đa host. |
| **Chế độ hỏng** | Không gì ngoài tiến trình. | Phải xử lý lỗi mạng, retry, eventual consistency. |

**`KanbanRunStore` cố ý KHÔNG được implement** trong skeleton (nó sẽ cần một phụ
thuộc bên ngoài và quyền mạng, cả hai đều bị cấm). Nó được mô tả và stub để seam
được chứng minh và hợp đồng được tài liệu hóa; một integrator phía dưới implement
Protocol đó trên board họ chọn và tiêm vào qua `registry=`.
### 5. VM workflow chạy subprocess và RPC capability broker (issue #2)

Runtime JSON khai báo (§1.5) diễn giải một AST tĩnh. Một chế độ thực thi thứ hai,
bổ sung, cho phép model soạn một **workflow script Python** — một bộ não điều phối
tất định theo hình dạng Claude Dynamic Workflows (`agent()` / `kanban_agent()` /
`capability()` / `parallel()` / `pipeline()` / `phase()` / `log()` / `workflow()`,
kèm `args` / `budget`). Vì script là code thật, nó **không bao giờ được thực thi
bên trong tiến trình Hermes cha**. Nó chạy trong một subprocess có sandbox; tiến
trình cha sở hữu mọi capability.

Chế độ này được hiển thị dưới dạng các nguyên thủy thư viện/vận hành viên
`workflow_validate_script` và `run_workflow_script`, và dưới dạng các facade
action harness đã lưu (`script_catalog`, `script_save`, `script_inspect`,
`run_script`) tải các phiên bản script đã xác thực qua cùng VM subprocess. Runtime
JSON không đổi.

#### 5.1 Ba lớp thực thi

```
   model-authored script
            │
            ▼
   ┌──────────────────────┐   layer 1: static launch gate (parent process)
   │  script_validator.py │   literal meta-first, bounded AST, no imports,
   │  validate_script()   │   no fs/process/net/env/clock/randomness names,
   └──────────┬───────────┘   no dunder traversal, no eval/exec/class/global
              │ ok
              ▼
   ┌──────────────────────┐   layer 2: scrubbed subprocess (vm.py / vm_guest.py)
   │  WorkflowVM._drive    │   python -B -s -m hermes_workflows.vm_guest with a
   │  scrubbed env + stdio │   from-scratch env (no Hermes/GitHub creds), narrow
   └──────────┬───────────┘   newline-framed JSON RPC over the child's stdio;
              │ boot           guest re-validates, then exec under restricted
              ▼                __builtins__ (allow-list only) and RPC-backed globals
   ┌──────────────────────┐   layer 3: capability broker (parent process)
   │  CapabilityBroker     │   method allow-list, known-agent/kanban gates,
   │  .handle(call)        │   capability registry policy, output schema,
   └──────────────────────┘   budget + max_rpc/agent/kanban/capability limits;
                              every request journaled with a stable call id
```

Các lớp là phòng thủ chiều sâu và không tin lẫn nhau. Ngay cả khi cổng tĩnh bỏ
sót một construct, guest hạn chế `__builtins__` theo allow-list an toàn (không
có `open`/`eval`/`exec`/`__import__`), không cung cấp module nào cho script trừ
`json`/`math` tất định, và broker ở tiến trình cha coi subprocess là đối thủ:
nó xác thực **mọi** RPC frame bất kể con gửi gì.

#### 5.2 Bề mặt RPC hẹp

Mỗi frame là một dòng JSON UTF-8. Cha → con: `boot` (script, args, limits,
budget) và `ret` (phản hồi, kèm một view budget chở theo). Con → cha: `ready`
(meta đã parse), `call` (yêu cầu capability với id ổn định theo từng run), và
`done` (giá trị trả về của script hoặc lỗi có cấu trúc của nó). Giao thức
request/response chặt chẽ, nên một cặp stdio pipe duy nhất mang nó mà không mơ
hồ. Guest thu hồi fd stdout thật cho kênh và chuyển hướng `sys.stdout` sang
stderr, nên một `print`/traceback lạc chỗ không bao giờ làm hỏng stream mà tiến
trình cha đọc.

Những capability duy nhất băng qua phía cha là `agent`, `kanban_agent`, `log`,
`phase`, và `workflow`; `parallel`/`pipeline` là các combinator tất định phía
guest (tuần tự trong slice này). Mọi hiệu ứng `agent`/`kanban_agent` đi qua cùng
ranh giới `AgentRunner` được tiêm vào như runtime JSON (mặc định
`StubAgentRunner`), nên các lần chạy script tái lập được và kiểm thử được mà không
cần Hermes thật.

#### 5.3 Registry capability và chính sách tổng quát (#29)

Global script `capability()` là điểm mở rộng tổng quát cho công cụ/CLI/session
manager bên ngoài. Core **không** ship một shell executor tổng quát. Thay vào đó
một host đăng ký các handler được đặt tên trong `CapabilityRegistry`, ví dụ
`github.issue.view`, `relay.automation.status`, hoặc `local.build.read_log`. Mỗi
lần đăng ký khai báo một `side_effect_class` tối đa từ cùng từ vựng đóng dùng bởi
scoped grants: `read_only`, `session_launch`, `session_control`, hoặc
`external_write`.

Mỗi run có thể truyền một `CapabilityPolicy` cho `run_workflow_script` /
`workflow_run_script`:

- `allowed_names` tùy chọn thu hẹp tên đã đăng ký nào được gọi;
- `allowed_side_effect_classes` mặc định là `("read_only",)`, nên các handler
  thay đổi sẽ fail closed trừ khi được phép tường minh;
- `approval_required_classes` mặc định là `session_launch`, `session_control`,
  và `external_write`; một script phải cung cấp một `approval_id` xuất hiện
  trong `approved_approval_ids` trước khi các handler đó chạy;
- `max_stream_bytes` cắt các chuỗi `stdout`, `stderr`, `summary`, và `error`
  trả về và đánh dấu chúng bằng cờ `*_truncated`;
- `max_result_bytes` fail closed nếu tổng kết quả vẫn quá lớn sau khi cắt stream.

Metadata yêu cầu capability (`input`, `label`, `approval_id`, `schema`) bị từ
chối trước khi dispatch nếu nó chứa key/giá trị mang hình dạng thông tin xác thực.
Kết quả handler được che thông tin xác thực trước khi trả về cho script hoặc đi vào
trạng thái run, và exception của handler bị nén thành lỗi capability tổng quát có
giới hạn thay vì chuyển tiếp văn bản exception thô. Các mục journal mặc định chỉ
là metadata (`method`, `call_id`, `capability` đã che, `label` đã che, `ok`,
`error`) trừ khi người gọi cố ý tắt che thông tin để gỡ lỗi.

Replay/resume là fail-closed cho các side effect tổng quát. Broker truyền cho mỗi
handler `run.call_id` và `run.idempotency_key` (`<logical_run_id>:<stable_call_id>`).
Các capability đã đăng ký chỉ được ghi vào replay cache khi
`WorkflowCapability.replayable=True`; capability không-`read_only` mà không
replayable bị từ chối trong lúc replay thay vì dispatch lại và nhân bản. Một
handler thay đổi replayable phải tôn trọng khóa idempotency nếu nó từng chạy sau
một cache miss.

Điều này cho workflow script một seam công cụ/CLI/session-manager dùng lại được
mà không thêm nguyên thủy gắn với repo cụ thể hay tuồn thông tin xác thực ambient
vào subprocess.

#### 5.4 Chứa lỗi và seam quản trị

Một subprocess crash, một CPU-spin timeout (`VMLimits.max_runtime_s`), một vi
phạm giao thức, hoặc exit-không-kết-quả được map thành một `ScriptRunResult`
thất bại — không bao giờ là exception không bắt được — nên trạng thái của tiến
trình cha không bao giờ bị hỏng. `VMLimits` (`max_rpc_calls` backstop hard-abort,
các cap mềm theo từng `agent`/`kanban`, `token_budget`,
`allow_nested_workflows`) là slice đầu tiên của bề mặt quản trị issue #11; phê
duyệt khởi chạy/định tuyến phiên vẫn là việc tương lai do tiến trình cha sở hữu.
Các sự kiện journal mặc định chỉ là metadata (method, call id, agent id/profile,
ok) — input/output và prompt thô bị che.

#### 5.5 Những gì cố ý hoãn lại

Slice #2 đã chứng minh VM subprocess, broker RPC do tiến trình cha sở hữu, cổng
khởi chạy tĩnh, và thực thi capability bằng test. Durable run store và
deterministic replay cache (#3) hiện đã được implement một cách bổ sung (xem
§5.7). Vẫn ngoài phạm vi ở đây (được theo dõi bởi #4/#11): bề mặt script-API đầy
đủ với vòng lặp guard và helper phong phú hơn (#4), fan-out đồng thời thật, resume
tổng quát từ một run *một phần* (slice này phát lại một run *đã hoàn thành*; một
run bị treo trên một Kanban await giờ resume qua §5.10, nhưng resume một run bị
gián đoạn tùy ý từ step hoàn thành cuối cùng vẫn là tương lai), side-effect dedup
Kanban không-trùng-lặp, và quản trị launch-approval/session-policy (#11).

#### 5.6 Catalog script harness đã lưu (issue #29)

`script_catalog.py` biến VM thành một thư viện harness dùng lại được thay vì một
trình chạy script dùng-một-lần. Một harness đã lưu là một workflow script Python
có tên an toàn một-segment và một số nguyên phiên bản tường minh:

```text
<root>/<script-name>/v000001.workflow.py
<root>/<script-name>/v000001.meta.json
```

`FileWorkflowScriptCatalog.save_script()` xác thực nguồn với cùng cổng khởi chạy
tĩnh trước khi ghi, ghi nguyên tử, và giữ các phiên bản bất biến trừ khi
`replace=True` tường minh. Các lần lưu ngầm mới được nối sau phiên bản cao nhất
hiển thị trên mọi root, để một catalog cục bộ theo profile không thể âm thầm che
một phiên bản ví dụ đóng gói. `load_script()` / `inspect_script()` chỉ phân giải
các đường dẫn nằm dưới root đã cấu hình, nên escape symlink/path-traversal không
trở thành một primitive ghi-filesystem. Các root mặc định là
`$HERMES_HOME/dynamic-workflows/scripts` cục bộ theo profile cộng với các ví dụ
đóng gói kèm package dưới `hermes_workflows/examples/scripts` (với mirror
`examples/scripts` của repo cũng được khám phá trong source checkout).

Facade `workflow` hiển thị catalog như các thao tác hướng model:

- `script_catalog` — liệt kê phiên bản mới nhất hoặc tất cả các phiên bản đã lưu;
- `script_save` — xác thực và lưu nguồn harness được tạo;
- `script_inspect` — trả về metadata và nguồn tùy chọn cho một phiên bản đã lưu;
- `run_script` — tải một phiên bản đã lưu và thực thi nó qua
  `run_workflow_script`.

Điều này cho các agent kỹ thuật vòng lặp một nền tảng "lưu capability harness này
và dùng lại theo tên" tổng quát mà không cấp cho script quyền truy cập
filesystem/network trực tiếp hay hardcode nguyên thủy gắn với repo cụ thể.

Script `generic_issue_lifecycle` đóng gói là harness flagship #8 thay vì một demo
profile giả. Nó nhận repo/issue/base/workspace/board/tenant và một map
`profile_bindings` lúc runtime, rồi thực hiện vòng đời chỉ bằng các lời gọi qua
broker: kho issue, thẻ Kanban planner, thẻ Kanban implementer, snapshot head
chính xác `hermes.github.pr_head`, các cổng reviewer + QA Kanban, một vòng fixer
có giới hạn điều khiển bởi `max_fix_attempts`,
`hermes.github.release_exact_head`, và một thẻ closeout ops. Cổng Review/QA nghiêm
ngặt: worker phải trả về `approved: true` và `head_sha` hiện tại; thiếu giá trị
phê duyệt/head sẽ chặn release thay vì âm thầm cho qua. Stub runner mặc định có
thể thực thi đồ thị end-to-end cho các dry run; một host thật hoán đổi các binding
Kanban/profile và các agent head/release GitHub thật mà không đổi nguồn script.

#### 5.7 Durable script run store và deterministic replay cache (issue #3)

Broker ghi journal mỗi yêu cầu capability với một **call id ổn định, tăng dần**
(1, 2, 3, ...) do RPC client của guest đúc. Vì một workflow script là tất định —
cho cùng `args` và cùng chuỗi giá trị trả về RPC thì nó tạo cùng các lời gọi theo
cùng thứ tự — các id đó là một không gian địa chỉ ổn định qua các lần chạy của
cùng script. `script_store.py` biến điều đó thành độ bền mà không chạy lại việc tất
định.

**Bố cục store.** `ScriptRunStore` lưu mỗi run dưới `<root>/<run_id>/` (tiến
trình cha sở hữu đường dẫn; subprocess của script vẫn không có quyền filesystem):

| File | Nội dung |
|------|----------|
| `run.json` | Ảnh chụp metadata có giới hạn, thay thế nguyên tử: `schema_version`, `run_id`, `script_sha256`, `args_hash`, `status` (`running`/`succeeded`/`failed`), literal `meta` công khai, một view `limits` nhỏ, `value`/`error` cuối cùng, `deterministic_runner`, `replay_of`, timestamps. **Không có nguồn script, input, hay prompt thô.** |
| `journal.jsonl` | Các sự kiện chỉ-metadata. Từ vựng: **`boot`** (hash script/args, limits, tính tất định, provenance replay), **`call`** (call id, method, agent id/profile, label, `ok`, `error`, `replayed`), **`done`** (trạng thái cuối). Trong broker đồng bộ này kết quả trả về được gấp vào sự kiện `call`, nên một dòng `return` riêng không mang thêm thông tin. `params` thô không bao giờ được ghi. |
| `cache.jsonl` | **Deterministic replay cache**: mỗi dòng một lời gọi replayable, `{call_id, method, args_hash, value}`. |

**Run id.** `wfs_<digest8>_<uuid12>` trong đó `digest8` là sha256 của script+args
đã chuẩn hóa (content-addressed, sắp xếp được theo nguồn) và hậu tố `uuid4` giữ
nó chống va chạm. Người gọi có thể truyền một `run_id` tường minh cho
idempotency/test; nó phải là một segment đường dẫn an toàn duy nhất.

**Cái gì replayable (bảo thủ, opt-in vào tính tất định).** `log` / `phase` luôn
luôn (kết quả của chúng là một hằng `None`). `agent` / `kanban_agent` **chỉ**
khi người gọi khai báo runner được tiêm vào là tất định — tự động phát hiện cho
`StubAgentRunner` mặc định (một hàm thuần của input của nó) hoặc được đặt tường
minh qua `deterministic_runner=`. Một Hermes runner thật, không tất định **không**
lưu cache bất kỳ đầu ra agent nào, nên khi replay các lời gọi đó chạy lại thay vì
trả về một giá trị cũ. Chúng tôi không giả vờ an toàn: lưu cache kết quả agent là
opt-in vào một cam kết tính tất định mà người vận hành đưa ra.

**Replay.** `run_script(..., store=store, replay_from=<prior_run_id>)` tải cache
của run trước **ngay từ đầu** (một cache hỏng/thiếu fail closed và có kiểu *trước*
khi bất kỳ subprocess nào spawn) và chạy lại script. Với mỗi lời gọi broker tra
cứu cache theo call id:

- **hit** (mục cache có `method` + `args_hash` chuẩn khớp lời gọi thật) → trả về
  giá trị đã ghi **mà không gọi runner**; áp dụng lại `_tokens` đã ghi để view
  budget của script nhất quán.
- **miss** (không có mục cache cho id này — lời gọi không replayable trong run
  nguồn) → chuyển sang **dispatch thật** (chạy lại).
- **mismatch** (có mục cache nhưng `method`/`args_hash` lệch) → **fail closed**:
  một từ chối `replay_mismatch` hủy subprocess và đánh dấu run thất bại, thay vì
  phục vụ một giá trị meant cho một lời gọi logic khác.

`args_hash` (JSON chuẩn của các tham số ngữ nghĩa của lời gọi, loại trừ `label`
mang tính thẩm mỹ) là một **integrity tag** theo từng lời gọi: nó phát hiện một
script/args drift mà nếu không sẽ âm thầm làm lệch dòng lời gọi. Kết hợp với
`PYTHONHASHSEED=0` cố định trong env đã làm sạch và lệnh cấm
clock/randomness/imports của validator, điều này khiến dòng lời gọi cache tái lập
được.

**Mô hình lỗi.** Mỗi lỗi tải là một subclass `ScriptRunStoreError` có kiểu —
`ScriptRunNotFound`, hoặc `CorruptScriptRunError` với `reason` ổn định
(`corrupt_run` / `corrupt_cache` / `schema_version`) — nên tiến trình cha từ chối
replay mà không làm hỏng trạng thái và có thể lùi về một run mới. Một subprocess
crash/timeout vẫn cho một `ScriptRunResult` thất bại và một sự kiện `done` với
`status="failed"`.

**Ranh giới tin cậy / giới hạn được chấp nhận.** Cache nằm dưới thư mục trạng thái
do tiến trình cha sở hữu; như `snapshot.json`, nó tin nội dung trên đĩa của chính
nó. Integrity tag bảo vệ chống một *script drift*, không chống một kẻ tấn công có
quyền ghi vào thư mục trạng thái sửa một `value` trong cache (ngoài phạm vi của
slice này — cùng mô hình mối đe dọa như `FileRunStore` của runtime JSON).
`cache.jsonl` có thể giữ các *kết quả* lời gọi tất định (ví dụ đầu ra agent stub):
các mục `log` / `phase` (hằng `None`) luôn được cache, nhưng *đầu ra* `agent` /
`kanban_agent` chỉ được cache **khi** runner được khai báo là tất định — nên một
run không tất định không bao giờ lưu dữ liệu kết quả agent/kanban. `journal.jsonl`
metadata vẫn bị che theo mặc định (tham số thô và thông báo lỗi do script viết
không bao giờ được ghi). Thực thi budget là best-effort khi replay (chi tiêu token
đã ghi được áp dụng lại để tất định nhưng trần cứng không được kiểm lại trên một
replay trung thành).

#### 5.8 `kanban_agent` như một awaitable bền vững (issue #5)

`kanban.py` nâng `kanban_agent` từ một lời gọi stub đồng bộ thành một
**awaitable bền vững, idempotent**, do broker tiến trình cha sở hữu hoàn toàn —
subprocess có sandbox vẫn phát một RPC và block; nó không bao giờ chạm vào board.

**Seam backend.** Một `KanbanBackend` (tiêm qua
`run_workflow_script(..., kanban_backend=)`) lộ hai thao tác mà broker điều khiển:
`create_or_reattach(idempotency_key, spec)` và
`await_resolution(card_id, *, accept_blocked, timeout)`. Khi không có backend nào
được tiêm, `kanban_agent` giữ nguyên hành vi AgentRunner trước đó, nên các run và
test hiện có không đổi.

**Idempotency / không trùng lặp khi replay.** Broker đặt khóa mỗi thẻ bằng
`<logical_run_id>:<stable_call_id>`. Call id tái lập được qua một replay (§5.7),
và một replay kế thừa id của run nguồn làm root (qua `replay_from`), nên
create/reattach hội tụ về **một** thẻ cho mỗi step logic. Quan trọng, một lời gọi
Kanban thật là một hiệu ứng bên ngoài bền vững, **không** phải một hàm thuần, nên
nó *bị loại khỏi replay cache #3* — khi replay nó chạy lại và khóa idempotency
gắn lại cùng thẻ thay vì phục vụ một giá trị cũ hay mở một bản sao.

**Giải quyết theo sự kiện.** Await được đánh thức bởi một *sự kiện* thẻ
(completed/blocked/failed), không bao giờ bằng polling, và bị chặn bởi
`max_runtime_s` của run nên một thẻ không bao giờ giải quyết sẽ hiện ra một từ
chối `kanban_timeout` có kiểu thay vì treo tiến trình cha. `on_block` điều khiển
một thẻ *bị chặn*: `return` (mặc định; hiện một kết quả `status="blocked"` có cấu
trúc), `raise` (một từ chối bắt được trong script), hoặc `pause` (tiếp tục chờ
đến một sự kiện completed/failed cuối). Profile người được giao không rõ bị từ
chối với một chẩn đoán `unknown_profile` có cấu trúc trước khi bất kỳ thẻ nào mở.

**Trạng thái thẻ bền vững và resume qua khởi động lại.** Một Kanban await là
không-tất-định, nên nó bị loại khỏi replay cache #3. Thay vào đó trạng thái mới
nhất của mỗi thẻ được lưu dưới run store tại `<root>/_kanban/<card_id>.json`
(khóa theo card id content-addressed, nên nó ổn định qua các lần replay) qua
`ScriptRunStore.record_kanban_card_state` / `load_kanban_card_state`. Các lần ghi
là nguyên tử (temp file duy nhất + `os.replace`) và theo tiền lệ trạng thái, không
theo số: một marker `waiting` không bao giờ ghi đè một thẻ đã đạt kết quả, nhưng
giữa các kết quả lần ghi thật mới nhất thắng — vì các sự kiện của một thẻ có thể
bắt nguồn từ các không gian phiên bản *không so sánh được* (backend của một tiến
trình trước vs. một tiến trình mới khi resume), nên so sánh số sẽ sai lầm mà bỏ
một kết quả thay thế đang sống. `DurableKanbanBackend` bọc **bất kỳ** backend nội
nào bằng persistence này và dập lại mỗi kết quả vào không gian phiên bản tuần tự
của chính nó (phiên bản của backend nội và của kết quả đã ghi không so sánh được),
nuôi backend nội từ bộ đếm của chính backend nội khi retry: `create_or_reattach`
ghi một marker `waiting` (và báo `reattached=True` khi một bản ghi đã tồn tại), và
`await_resolution` phục vụ một kết quả đã ghi ở lần await đầu **mà không chạm vào
backend nội** — nên một tiến trình cha được khởi động lại hoặc đang replay resume
từ kết quả worker đã ghi ngay cả khi backend nội không nhớ gì về thẻ.
`kanban_waits()` hiển thị các thẻ đang chạy như một view hướng vận hành viên bền
vững.

**Event log bền vững (seam của producer).** File trạng thái-mới-nhất ở trên được
ghi bởi await *của chính tiến trình cha*. Nửa hướng-producer là một
`<root>/_kanban/<card_id>.events.jsonl` chỉ cộng thêm qua
`ScriptRunStore.append_kanban_event` / `read_kanban_events` /
`latest_kanban_resolution`: một worker/gateway — có thể là một *tiến trình khác* —
ghi bền vững một sự kiện thẻ ở đó. `DurableKanbanBackend` tra cứu event log
**trước** file trạng thái mới nhất ở lần await đầu, nên một tiến trình cha bị tắt
khi một sự kiện được sản xuất **phát lại nó từ log** ở lần await kế, ngay cả khi
không có backend in-memory nào từng thấy nó. Điều này lấp khoảng trống "sự kiện
đến khi không có tiến trình cha nào lắng nghe" cho các sự kiện *đã ghi* và cho một
audit trail bền vững (nguồn sự kiện in-memory không sống sót qua khởi động lại).

**Đánh thức xuyên tiến trình (notifier đang sống).** Phát lại một sự kiện đã ghi
là chưa đủ khi một tiến trình cha *block* trên một sự kiện chưa được sản xuất từ
một tiến trình khác. `kanban_notify.py` thêm việc đánh thức đang sống như một seam
có thể hoán đổi: `KanbanEventNotifier` là `notify(card_id)` /
`subscribe(card_id).wait(timeout)`; `ThreadEventNotifier` là mặc định trong tiến
trình, và `FifoEventNotifier` là một transport **xuyên tiến trình** qua FIFO POSIX
theo từng thẻ (`os.mkfifo` + `select`, chỉ Unix — người đăng ký cũng giữ một đầu
ghi nên đầu đọc không bao giờ EOF-spin). `EventLogKanbanBackend` là backend hình
dạng sản phẩm: nó phân giải một thẻ hoàn toàn từ durable event log (không có nguồn
sự kiện in-memory — producer có thể là một tiến trình khác qua
`publish_kanban_event`), block trên notifier giữa các lần đọc log và bị chặn bởi
deadline của run. Notifier là một *gợi ý* đánh thức; log bền vững là nguồn sự thật,
nên một tín hiệu bị bỏ lỡ/đua không bao giờ là một sự kiện mất (tệ nhất là quan sát
muộn hơn một chút) — và đăng ký trước lần đọc đầu nghĩa là một tín hiệu đua vào
được đệm, nên await là event-driven, không phải một vòng poll. Phần dư còn lại là
một transport xuyên-*host* (`LISTEN/NOTIFY` / một chủ đề broker): các notifier
đã ship bao phủ một host (trong tiến trình và FIFO một máy). Một thẻ chỉ từng
`waiting` (không có sự kiện đã ghi) vẫn được await lại trực tiếp.

**Giả trung thực vs sản phẩm.** `InMemoryKanbanBackend` là một fake thật,
event-driven (`threading.Condition`) cho test/dev cục bộ — nó **không** phải sản
phẩm. Một backend sản phẩm implement cùng interface phải: create/reattach qua
DB/API Kanban thật dùng khóa idempotency làm khóa duy nhất (để các tiến trình cha
đồng thời và các replay hội tụ), đăng ký các sự kiện thẻ **bền vững** sống sót qua
khởi động lại tiến trình cha (ghép với `DurableKanbanBackend` cho nửa
kết-quả-đã-ghi), và hoãn dispatch cho gateway (workflow chỉ tạo/chờ — không có
dispatcher trùng lặp). Hạng mục còn lại — một `pause` thật của một thẻ *chưa giải
quyết* lưu run bị treo và resume nó trong một tiến trình mới từ một sự kiện được
phát lại thay vì giữ một thread — giờ đã ship như một seam (§5.10); điều mà một
backend thật vẫn sở hữu là *sản xuất* bền vững sự kiện đánh thức từ phía worker.

#### 5.11 Adapter backend Kanban Hermes thật (issue #5)

`hermes_kanban.py` là backend hình dạng sản phẩm lấp phần dư "được tài liệu
hóa/stub, chưa implement". `HermesKanbanBackend` implement cùng interface
`KanbanBackend` và ghép độ bền đã ship thay vì tự reimplement:

* **create/reattach qua một seam CLI.** `create_or_reattach` từ chối một profile
  người được giao không rõ **trước** khi bất kỳ thẻ nào mở, suy
  `kanban_card_id(idempotency_key)` content-addressed (ổn định qua các lần
  replay), và — chỉ khi durable store *chưa* có bản ghi về thẻ đó — mở một thẻ
  thật qua seam `HermesKanbanClient`. `SubprocessHermesKanbanClient` mặc định
  shell ra **đúng một** lần gọi `hermes kanban create` theo hợp đồng hiện tại:
  `--board` toàn cục (khi được cung cấp), title vị trí kèm `--body`, `--assignee`,
  `--parent` lặp lại, `--workspace`, `--tenant`, và `--idempotency-key`. Các
  trường CLI không hỗ trợ dưới dạng flag (label và card id logic) không được truyền
  như option giả; chúng vẫn hiển thị trong body được render cùng prompt worker,
  context, payload task/input, và chỉ dẫn hợp đồng kết quả issue #6. Việc này chạy
  trong tiến trình **cha/vận hành viên** (nó hợp pháp nắm giữ thông tin xác thực
  Hermes) — không bao giờ trong subprocess workflow có sandbox, giữ nguyên ranh
giới tin cậy mà mọi capability khác dùng. Một khởi động lại/replay đã có bản ghi
  bền vững **gắn lại** mà không tạo lần thứ hai, giữ idempotency và cam kết
  không-trùng-lặp.

* **phân giải từ các sự kiện cuối thật.** `await_resolution` ủy quyền cho một
  `EventLogKanbanBackend` được ghép (§5.8), nên await là event-driven từ log bền
  vững, bị chặn bởi deadline của run, và tôn trọng `after_version` cùng chính sách
  `on_block`. **Kanban task-event bridge** hẹp (seam #7 duy nhất mà slice này
  chạm) là `map_hermes_terminal_status` / `publish_hermes_kanban_event`: một
  worker/gateway chuẩn hóa một trạng thái task cuối Hermes thật —
  `completed`/`blocked`/`failed`/`timed_out`/`crashed`/`gave_up`/hủy — lên ba
  trạng thái kết quả (họ thất bại gộp thành một `failed` có cấu trúc duy nhất, với
  tên cụ thể được giữ trong `reason`), rồi xuất bản bền vững. Trạng thái
  không-cuối/không rõ bị từ chối, nên một cập nhật running/queued nhất thời không
  bao giờ bị nhầm thành một kết quả.

* **không bao giờ là dispatcher.** Adapter chỉ tạo và chờ. `assert_no_dispatch`
  từ chối mọi `hermes kanban` argv mà subcommand không phải `create`/`comment`,
  nên nó không bao giờ shell ra `dispatch`/`daemon`/`worker`/`spawn`/`serve` ngay
  cả khi một builder bị đổi bất cẩn — dispatch của gateway sở hữu việc nhận và
  thực thi công việc.

Đây là một backend **thư viện/vận hành viên** được tiêm qua
`run_workflow_script(kanban_backend=)`; nó không được đăng ký như một công cụ
hướng model. Các phần dư sản phẩm (được theo dõi cho tích hợp gateway, không phải
slice này): *sản xuất* bền vững các sự kiện cuối từ phía worker, một đường dẫn
`hermes kanban comment` cho chẩn đoán xác thực kết quả phía board, và một notifier
transport xuyên-host (§5.8).

#### 5.9 Hợp đồng kết quả có cấu trúc cho task Kanban (issue #6)

Một workflow không thể an toàn rẽ nhánh trên một summary văn xuôi. Khi
`kanban_agent` được cho một `schema=`, schema đó được coi là một **payload schema
được template hướng dẫn trên một envelope ổn định** — *không* phải một workflow
schema toàn cục:

* Worker hoàn thành một thẻ bằng cách đặt `metadata.workflow_result` (khóa
  `workflow_result`) thành một payload có cấu trúc. Thẻ mang một chỉ dẫn được
  render bảo worker làm đúng điều đó, và **chặn** thay vì hoàn thành bằng văn xuôi
  nếu nó không thể.
* Runtime tiến trình cha xác thực payload đó theo schema bằng
  `validate_workflow_result` (`kanban.py`) **trước khi phân giải awaitable**. Mỗi
  `field -> type` đã khai báo phải có mặt với kiểu đã khai báo; **các trường thừa
  được giữ lại** (một template repo/agent có thể định nghĩa một hình dạng chặt hơn),
  và với **không có schema** mọi payload đi qua nguyên vẹn.
* Một thẻ đã hoàn thành mà `workflow_result` thiếu hoặc không khớp schema là một
  vi phạm hợp đồng, không bao giờ là thành công. Nó được biến thành một **chặn
  tất định** với chẩn đoán cấp trường: dưới `on_block="pause"` broker chờ worker
  **retry** với một kết quả hợp lệ (các kết quả có phiên bản nên await chặn cho
  một sự kiện mới hơn hẳn); dưới `return`/`raise` nó hiện ra như một envelope
  `blocked` / một từ chối `kanban_blocked`.
* Chẩn đoán được ghi ở hai chỗ: một marker `result_invalid` chỉ-metadata trong
  journal của run (chi tiết theo trường nằm ngoài journal đã che) và một
  comment/sự kiện thẻ Kanban qua hook `record_event` tùy chọn của backend.

Awaitable do đó phân giải về một **object có kiểu** (`workflow_result`) mà script
có thể rẽ nhánh, hoặc về một chặn tất định — không bao giờ về văn xuôi chưa xác
thực đóng giả thành công. Việc thực thi phía worker (một công cụ Kanban từ chối
một completion thiếu `metadata.workflow_result` hợp lệ) là đối tác sản phẩm của
xác thực phía tiến trình cha này và vẫn là việc tương lai cùng backend Kanban thật
(§5.8).

#### 5.10 Tạm ngưng/tiếp tục bền vững của một paused await chưa giải quyết (issue #5)

§5.8 làm `on_block="pause"` tiếp tục chờ một thẻ đến một sự kiện cuối, bị chặn bởi
giới hạn wall-clock của run — một sự giữ *trong tiến trình* mà, trên một thẻ không
bao giờ giải quyết kịp, đơn giản làm run thất bại với `kanban_timeout`. Slice này
lấp phần dư cuối cùng của câu chuyện pause bền vững: một thẻ paused **chưa giải
quyết** giờ *tạm ngưng* run thay vì giữ một thread đến deadline, và một tiến
trình mới *tiếp tục* nó từ một sự kiện được phát lại. Nó tái sử dụng các mảnh hiện
có (file trạng thái thẻ bền vững, event log chỉ cộng thêm, và backend
notifier/event-log của §5.8) — không có bố cục store mới, không có transport
xuyên-host.

**Cửa sổ tạm ngưng opt-in.** `VMLimits.kanban_suspend_after_s` (mặc định `None`,
giữ nguyên hành vi block-đến-deadline trước đó) chặn một paused await chờ trong
tiến trình bao lâu trước khi tạm ngưng. Broker chặn mỗi `await_resolution` bởi
*gần hơn* của deadline run và cửa sổ tạm ngưng; một `KanbanTimeout` do cửa sổ tạm
ngưng ném — phân biệt với deadline run bằng cách kiểm tra lại rằng wall-clock vẫn
còn — kích hoạt một lần tạm ngưng thay vì một thất bại. Cửa sổ bị chặn bởi
`max_runtime_s`, nên một giá trị `>= max_runtime_s` không bao giờ giành trước
`kanban_timeout` thật (deadline run thắng). Các unblock nhanh của con người trong
cửa sổ vẫn phân giải trong tiến trình đúng như trước.

**Tạm ngưng là một teardown, không phải một giá trị.** Một paused await không thể
trao một non-kết-quả về cho script, nên sự tạm ngưng phản chiếu đường dẫn
`should_abort` hiện có: broker đặt `should_suspend` + `suspend_info`
(`card_id` / `profile` / `call_id` / `on_block` an toàn về metadata) và VM kill
subprocess — local state trong-subprocess của script bị loại bỏ, điều này an toàn
vì một resume chạy lại script từ đầu trên replay cache §5.7. Run được báo như một
`ScriptRunResult(suspended=True` riêng biệt (nó không `succeeded` cũng không
`failed`) và được ghi với trạng thái `run.json` `suspended`;
`ScriptRunStore.suspended_runs()` là view khám phá cho vận hành viên/người tiếp
tục.

**Resume chỉ là replay.** Tiếp tục một run bị tạm ngưng là đường dẫn
`run_workflow_script(..., replay_from=<suspended_run_id>)` thông thường (§5.7).
Replay chạy lại script: các lời gọi tất định trước pause được phục vụ từ cache, và
`kanban_agent` bị pause gắn lại **cùng** thẻ content-addressed (khóa idempotency
của nó dựa trên logical run gốc, ổn định qua replay) và đọc durable event log.
Nếu một worker/gateway — có thể là một tiến trình khác — kể từ đó đã nối bền vững
một sự kiện cuối (`publish_kanban_event` của §5.8), await phân giải và run hoàn
thành; nếu thẻ vẫn chưa giải quyết, run tạm ngưng lại. Vì Kanban await bị loại
khỏi replay cache, resume không bao giờ phục vụ một giá trị cũ: nó luôn đọc lại
kết quả bền vững. `kanban_suspend_after_s` của run đã ghi được ghim khi replay
(như các cap khác) nên một thẻ vẫn-chưa-giải-quyết tạm ngưng lại thay vì chặn,
trừ khi người tiếp tục ghi đè `limits=`.

**Ranh giới.** Đây là single-host và theo-driven-resume, không phải một scheduler
đang sống: một run bị tạm ngưng được tiếp tục khi cái gì đó gọi lại
`run_workflow_script` với `replay_from` (một vận hành viên, một cron, một callback
gateway). Tiến trình cha tự nó không giữ sự tạm ngưng mở. *Sản xuất* bền vững sự
kiện đánh thức từ phía worker, và một transport thông báo xuyên-host, vẫn là các
phần dư sản phẩm (§5.8).

#### 5.12 Event broker workflow tổng quát cho GitHub/webhook wakeups (issue #7)

Các Kanban await dùng event log task ở trên. Các tín hiệu không-phải-thẻ (GitHub
PR/check/review/deployment webhook, sự kiện từ gateway, predicate bên ngoài tương
lai) dùng `events.py`:

- `WorkflowEvent` là một envelope sự kiện bền vững, đã che thông tin xác thực, với
  `event_id` ổn định, `source`, `event_type`, `subject`, `version` đơn điệu do
  store gán, và `payload` gọn.
- `WorkflowEventPredicate` khớp các trường `source` / `event_type` / `subject` /
  `payload_match` chấm-hiệu và bỏ qua các sự kiện cũ với `after_version`; store lộ
  `current_version()` để người gọi đăng ký wait "từ bây giờ" mà không đua với các
  sự kiện cũ.
- `InMemoryWorkflowEventStore` và `FileWorkflowEventStore` append idempotent theo
  `event_id`; việc giao webhook trùng lặp trả về phiên bản đã lưu gốc. File store
  dùng một file khóa POSIX cho các writer cục bộ đa tiến trình và suy giảm về khóa
  trong tiến trình trên các host không-POSIX.
- `WorkflowEventBroker.wait_for(...)` kiểm tra store bền vững trước, rồi block
  trên một notifier được tiêm vào giữa các lần đọc.
  `ThreadWorkflowEventNotifier` cùng tiến trình; `FifoWorkflowEventNotifier` là
  một kênh đánh thức xuyên tiến trình single-host. Notifier chỉ là một gợi ý đánh
  thức; file/event store là nguồn sự thật, nên khởi động lại tiến trình sau khi
  sự kiện đến vẫn hoạt động và các wakeup bị bỏ lỡ suy giảm thành idle re-read có
  giới hạn.
- `workflow_event_from_github_webhook` / `publish_github_webhook_event` chuẩn hóa
  payload webhook GitHub thành các subject PR/issue/check/deployment gọn mà không
  thực hiện bất kỳ GitHub API polling nào. Các thành phần event/action GitHub được
  xác thực trước khi trở thành `event_type`; header không được lưu.

Điều này cố ý dừng ở nền tảng sự kiện. Một webhook receiver của host sở hữu kiểm
tra tính xác thực và gọi helper producer. Một workflow/controller sở hữu chính
sách pha sau một sự kiện khớp. Core Dynamic Workflows không chạy daemon, timer
poller, hay dispatcher.

#### 5.13 Đánh giá đối kháng và các giới hạn còn lại

Ranh giới validator/guest/broker đã được red-team bằng một đánh giá đa agent độc
lập mà các phát hiện của nó đều được tái hiện trên VM thật. Các escape
đã-xác-nhận-và-đã-sửa (giờ có regression test):

- **Live-module pivot** — module `json` thật lộ `codecs` (`json.codecs.open`,
  `codecs.builtins.eval`), một escape FS đầy đủ + code tùy ý tiếp cận được qua
  các attribute không-dunder. Đóng lại bằng cách tiêm các proxy `json`/`math`
  được tuyển chọn thay vì object module thật (§5.1).
- **Frame/coroutine internals** — `coroutine.cr_frame.f_globals` → `sys.modules`
  → `os`. Đóng lại bằng cách từ chối các tiền tố attribute `gi_`/`cr_`/`ag_`/`f_`/
  `tb_`/`co_` trong validator.
- **`str.format` template traversal** — `"{0.__class__.__base__}".format(x)` với
  tới dunder lúc runtime, vô hình với AST gate. `.format`/`.format_map` bị từ
  chối; f-string (AST thật) vẫn là đường dẫn định dạng an toàn.
- **`token_budget` không được thực thi** — giờ là một trần cứng hủy run.
- **Runner `BaseException`** — một `AgentRunner` hành xử sai ném `SystemExit` có
  thể thoát broker và làm crash tiến trình cha; giờ nó được chứa như một
  `runner_error` có cấu trúc.

Các giới hạn đã biết, được chấp nhận (không phải escape bảo mật):

- **Cap mềm theo từng agent/kanban.** `max_agent_calls` / `max_kanban_calls` là
  các từ chối *bắt được* để script có thể thích ứng; tổng công việc vẫn bị chặn
  bởi hard cap `max_rpc_calls` và `max_runtime_s`.
- **Object-repr determinism.** Một script cố ý tuần tự hóa một *object sống*
  (ví dụ `repr(some_function)`, hoặc một thông báo exception do CPython dựng nhúng
  một) sẽ nhận một địa chỉ heap, thay đổi theo từng tiến trình. Các trả về
  pure-data là tất định; fallback tuần tự hóa của chính tiến trình cha không bao
  giờ phát một địa chỉ. Làm sạch hoàn toàn mọi chuỗi do script chọn nằm ngoài phạm
  vi.
- **Chưa có quota memory/FD.** Một script có thể làm cạn bộ nhớ;
  OS/`max_runtime_s` là backstop hiện tại. Một guard `resource.setrlimit` trong
  guest là phần cứng trong tương lai.

### 6. Template vệ sinh vòng đời GitHub issue

`examples/github_issue_lifecycle_hygiene.workflow.json` là template đã lưu đầu
tiên cho vòng lặp end-to-end "ship issue này" (#8). Nó cố ý bắt đầu với một bước
kho GitHub trước khi lập kế hoạch công việc, vì dogfood qua đêm chỉ ra rằng context
cục bộ/phiên cũ có thể khiến agent mở lại hoặc lập kế hoạch lại công việc đã merge.
Hình dạng bền vững của template là:

1. `inventory` — thu thập trạng thái issue hiện tại, các PR liên kết/đã merge,
   docs đã chạm, và các blocker đã biết trước khi chọn công việc.
2. `plan_slice` — chọn đúng một lát triển khai không-trùng-lặp từ kho đó.
3. `implementation` — tạo ra PR và kèm bằng chứng test/docs.
4. `verification_gates` — chạy review head chính xác và các cổng docs song song.
5. `closeout_hygiene` — comment/update/close issue GitHub chỉ khi acceptance được
   đáp ứng, cập nhật trạng thái roadmap cha, và nộp follow-up cho các khoảng trống
   docs hoặc sản phẩm còn lại.

Template là một catalog fixture và một ví dụ hợp đồng, không phải tự nó là một
adapter GitHub sản phẩm: `StubAgentRunner` đóng gói trả về đầu ra echo tất định
cho test, trong khi một triển khai thật nối các profile đó vào các worker
Kanban/Hermes thật và công cụ GitHub. Cho đến khi `kanban_agent.profile` khai báo
hỗ trợ dynamic ref, template truyền một object cấu hình `profile_bindings` qua
mỗi payload task để adapter thật map các lane mặc định (`planner`,
`implementer`, `reviewer`, `docs`, `ops`) sang tên profile cục bộ.

Giai đoạn closeout dù sao vẫn là một phần của hợp đồng: shipping chưa hoàn tất
cho đến khi vệ sinh issue và vệ sinh docs có bằng chứng tường minh.

### 7. Chuyển đổi trigger theo sự kiện (#10)

Dynamic Workflows thay thế orchestration watchdog timer bằng cách khiến workflow
run, không phải cron, sở hữu trạng thái pha. Một cron job vẫn có thể *khởi chạy*
một workflow theo lịch, và một job chỉ-script không-agent vẫn có thể gửi một
heartbeat hiển thị đơn giản, nhưng một workflow theo mục tiêu không được phụ thuộc
vào "thức mỗi N phút, poll GitHub/Kanban, tái tạo pha, và hỏi agent làm gì tiếp".
Mẫu đó đắt đỏ và không an toàn: nó nhân bản công việc, mất context head chính xác,
và biến các poll cũ thành các quyết định orchestration.

Hình dạng chuyển đổi là:

1. **Bắt đầu từ một cạnh sự kiện hoặc lịch.** Một webhook, thông điệp hàng đợi,
   hành động vận hành viên thủ công, hoặc một tick lịch tạo một workflow run với
   payload kích hoạt trong `inputs`.
2. **Tiến tới qua các await bền vững.** Các step `kanban_agent`, loop wait, và
   đăng ký sự kiện riêng theo adapter đỗ giữa các pha. Task cuối hoặc bản ghi sự
   kiện tiếp tục workflow; một timer không tái khám phá pha.
3. **Hiển thị trạng thái qua status vận hành viên.** `workflow_control
   overview/status` cho thấy các wait bị chặn và ý định pause/stop/retry được
   chiếu, để con người và dashboard kiểm tra trạng thái mà không sở hữu nó.
4. **Thông báo và dừng.** Các digest status/WIP là output của một workflow hoặc
   các notifier đơn giản. Chúng không mutate trạng thái pha
   implement/review/release.

Các chuyển đổi watchdog hiện có:

| Watchdog cũ | Hình dạng workflow mới |
| --- | --- |
| Issue lifecycle poller | Khởi chạy `github_issue_lifecycle_hygiene` một lần; các sự kiện task Kanban tiến inventory → plan → implementation → verification → closeout. |
| PR validation poller | Khởi chạy `event_driven_pr_validation_lane` từ `pull_request.opened` / `synchronize`; QA và review là các wait bền vững, và summary phát một cập nhật. |
| Board unblocker/fixer loop | Chạy một cặp sensor/actuator của loop-controller; actuator phát một thẻ/phiên fix và chờ sự kiện của nó thay vì poll board. |
| WIP synthesis/status notification | Dùng một workflow theo lịch hoặc notifier chỉ-script cho một digest; giữ các quyết định orchestration trong state machine của workflow. |

`examples/event_driven_pr_validation_lane.workflow.json` là fixture #10 cụ thể
đầu tiên. Nó nhận `trigger_event`, chuẩn hóa PR head một lần, tỏa ra QA và review
qua các await `kanban_agent`, rồi tạo một validation summary. Trong các test đóng
gói nó chạy dưới `StubAgentRunner`; trong sản phẩm cùng hình dạng được chống lưng
bởi các profile Kanban/Hermes thật và giao webhook.

### 8. Roadmap

Công việc gần hạn và tương lai, đại khái theo thứ tự ưu tiên:

1. **Hermes `AgentRunner` thật.** Thay `StubAgentRunner` bằng adapter tỏa ra
   Hermes thật; hiển thị chính sách đồng thời, timeout, và retry qua Protocol
   trong khi vẫn giữ stubbing tất định cho test.

2. **Thực thi không đồng bộ thật.** Chuyển từ scheduler đồng bộ tất định sang
   fan-out đồng thời thật tôn trọng `max_parallel` và
   `policy.max_parallel` theo từng định nghĩa, với backpressure và hủy
   (`status='cancelled'`). Seam điều khiển vận hành viên giờ đã ship nửa ý định
   bền vững của việc này: các bản ghi pause/resume/stop/`task_stop`/retry, một
   phép chiếu trạng thái điều khiển, và kiểm tra wait (§1.5.2, issue #9). Còn lại:
   một executor *thực thi* các ý định đó — tạm dừng fan-out, kill công việc con
   đang chạy, và chạy retry — thay vì chỉ ghi và chiếu chúng.

3. **Engine resume / journal.** Xây trên các bản ghi run kiểu append hiện có và
   tương quan `def_hash` để hỗ trợ resume một run bị gián đoạn từ step hoàn thành
   cuối cùng — ý tưởng journal-tiếp-được mượn từ Dynamic Workflows, hiện thực
   như một tính năng hạng nhất. Phía script-VM giờ đã ship mảnh đầu tiên của việc
   này: một `ScriptRunStore` bền vững cộng một deterministic replay cache chạy
   lại một script *đã hoàn thành* mà không nhân bản công việc RPC tất định (§5.7,
   issue #3), và một run *bị tạm ngưng* trên một paused Kanban await chưa giải
   quyết giờ resume trong một tiến trình mới từ một sự kiện được phát lại (§5.10,
   issue #5). Còn lại: resume tổng quát từ một run *một phần* (gián đoạn giữa
   step tùy ý) và dedup các side effect bền vững (ví dụ tạo task Kanban
   không-trùng-lặp) khi chạy lại.

4. **Các store bền vững & Kanban.** Cung cấp ít nhất một triển khai `RunStore`
   bền vững và một `KanbanRunStore` cụ thể trên một board thật, xác thực phép map
   board/columns/cards trong §4.

5. **Schema & tham chiếu phong phú hơn.** `output_schema` lồng/có kiểu, các step
   có điều kiện, fan-out map-trên-tập-hợp, và các dạng `$ref` bổ sung — mỗi cái
   được chặn sau các kiểm tra `workflow_validate` mới và các code chẩn đoán ổn
   định.

6. **Thực thi code có sandbox thật.** VM workflow chạy subprocess (§5) đã ship
   lát cắt đầu tiên của việc này: các script Python do model soạn chạy
   out-of-process dưới một môi trường đã làm sạch, một cổng khởi chạy tĩnh,
   builtins bị hạn chế, và một RPC capability broker do tiến trình cha sở hữu —
   mà không cần engine JS hay bất kỳ phụ thuộc runtime nào. Durable journal +
   deterministic replay cho script (#3) giờ đã ship bổ sung (§5.7). Công việc còn
   lại: script API đầy đủ với các vòng lặp guard (#4), resume từ một run một phần,
   và resource quota vượt ra ngoài timeout wall-clock và các cap đếm lời gọi.

7. **Capability grant vượt ra ngoài mặc định từ chối.** Cho phép `policy` *yêu
   cầu* quyền mạng hoặc filesystem, trung gian bởi một cơ chế grant out-of-band,
   để tư thế mặc định từ chối có thể được nới lỏng một cách chủ ý thay vì ngầm.

8. **Khả năng quan sát.** Phát sự kiện có cấu trúc theo từng chuyển tiếp step,
   metrics (thời lượng, bề rộng fan-out, tỷ lệ thất bại), và tương quan trace
   theo `run_id` / `def_hash`.

---

## 🇬🇧 English

A Hermes agent plugin that exposes one model-facing tool facade plus debug
primitives for sandboxed, script-led orchestration over Hermes agents:

- `workflow` — the only model-facing Hermes tool: dry-run validate, run a definition, or inspect an existing run id.
- `workflow_validate` — library/operator primitive that statically checks a workflow definition (parse, schema, sandbox-policy lint) without running anything.
- `workflow_run` — library/operator primitive that executes a validated definition in a deterministic, sandboxed runtime, fanning out to Hermes agents or durable Kanban awaitables.
- `workflow_status` — library/operator primitive that queries the state/progress of a run by id.

This document describes the architecture, the design decisions behind it, what we
borrow from Claude Dynamic Workflows and how we differ, the sandbox security
model, the optional Kanban run-status backend, and the roadmap.

The package is **pure Python 3.11 stdlib** (`json`, `dataclasses`, `hashlib`,
`uuid`, `datetime`, `typing`, `threading`, `pathlib`). It has **zero runtime dependencies**
and workflow definitions themselves still get **no direct network or filesystem authority**.
The plugin-owned `FileRunStore` is the parent process persistence boundary: it writes
`snapshot.json` and compact `journal.jsonl` events under the configured Hermes state dir.
YAML is intentionally unsupported (stdlib `json` only) so that `PyYAML` is not pulled in.

---

### 1. Architecture & component overview

#### 1.1 Public tool surface

The plugin's public surface is `hermes_workflows.primitives`, which exports the
single model-facing `workflow` Hermes tool plus narrower library/operator primitives.
Each is a thin, side-effect-honest entry point over the internal components.

```python
def workflow(
    *,
    definition: dict | str | None = None,
    inputs: dict | None = None,
    run_id: str | None = None,
    template_name: str | None = None,
    action: str | None = None,
    dry_run: bool = False,
    registry: RunStore | None = None,
    catalog: FileWorkflowCatalog | None = None,
    agent_runner: AgentRunner | None = None,
    validate: bool = True,
    max_parallel: int = 8,
    include_steps: bool = True,
) -> dict

def workflow_validate(
    definition: dict | str,
    *,
    source_path: str | None = None,
    strict: bool = True,
) -> ValidationResult

def workflow_run(
    definition: dict | str,
    *,
    inputs: dict | None = None,
    registry: RunStore | None = None,
    agent_runner: AgentRunner | None = None,
    validate: bool = True,
    max_parallel: int = 8,
    run_id: str | None = None,
) -> RunHandle

def workflow_status(
    run_id: str,
    *,
    registry: RunStore | None = None,
    include_steps: bool = True,
) -> RunStatus
```

- **`workflow`** chooses the operation from supplied fields: `dry_run` or
  `action='validate'` validates only, a `definition` runs, `template_name` runs a
  saved catalog template, `action='catalog'` lists saved JSON templates,
  `action='script_catalog'` / `script_save` / `script_inspect` / `run_script`
  operate the saved Python script-harness catalog, and `run_id` without a
  definition reads status. It is the tool shape meant for model use.

- **`workflow_validate`** parses (`definition` may be a parsed `dict` or a JSON
  string), validates the schema, and runs the sandbox-policy lint. It has **no
  side effects**: no run is created, no agent is called. It returns a
  `ValidationResult` (`ok`, `errors`, `warnings`, `normalized`, `def_hash`). With
  `strict=True`, sandbox-policy lint *warnings* are promoted to *errors*.
  `source_path` is informational only (e.g. surfaced in diagnostics).

- **`workflow_run`** optionally validates (raising `WorkflowValidationError`,
  which carries the failing `ValidationResult`, *before* any run record exists),
  creates and persists a run record in `registry` (default: the process-global
  `InMemoryRunStore`), drives the runtime, and returns a `RunHandle`. Execution
  in the skeleton is **synchronous and deterministic**; `max_parallel` bounds
  logical fan-out width. External effects are routed exclusively through the
  injected `agent_runner` (default: a deterministic `StubAgentRunner`, so the
  skeleton runs without a live Hermes).

- **`workflow_status`** reads back a `RunStatus` from the registry. An unknown
  `run_id` yields `status='unknown'` with empty `steps` rather than raising, so
  pollers do not need exception handling. `include_steps=False` omits the
  per-step list for cheap polling.

- **`workflow_control`** (issue #9) is the operator surface: a second registered
  Hermes tool whose `action` selects `overview` (list active/recent runs and
  blocked waits), `status` (one run's compact control state, current phase,
  waits, child task refs, links, and the run-level enforcement decisions), or one
  of the append-only control verbs `pause` / `resume` / `stop` / `task_stop` /
  `retry`. It is backed by the generic `controls` module (§1.5.3–§1.5.4) and a
  durable `FileControlStore`, so an operator can pause, stop, or retry a run
  without touching the authoring `workflow` tool and without deleting any audit
  history.

#### 1.2 Component map

```
          ┌─────────────────────────────────────────────────────────┐
          │                 hermes_workflows.primitives               │
          │ workflow facade + validate/run/status debug primitives      │
          └───────┬───────────────────┬───────────────────┬──────────┘
                  │                   │                   │
          ┌───────▼───────┐   ┌───────▼────────┐   ┌──────▼─────────┐
          │   schema.py   │   │   runtime.py   │   │  registry.py   │
          │  parse +      │   │  deterministic │   │  RunStore      │
          │  schema check │   │  AST interp.   │   │  Protocol      │
          └───────┬───────┘   └───────┬────────┘   │  InMemory...   │
                  │                   │            │  (Kanban stub) │
          ┌───────▼───────┐   ┌───────▼────────┐   └──────┬─────────┘
          │  sandbox.py   │   │   agents.py    │          │
          │  capability   │   │  AgentRunner   │          │
          │  policy lint  │   │  Protocol +    │          │
          │  (default-    │   │  StubAgent...  │          │
          │   deny)       │   └────────────────┘          │
          └───────────────┘                               │
                  │                                        │
          ┌───────▼────────────────────────────────────────▼─────────┐
          │      models.py (dataclasses)   +   errors.py (exceptions) │
          └──────────────────────────────────────────────────────────┘
```

| File | Responsibility |
|------|----------------|
| `primitives.py` | Public entry points; `workflow` facade plus explicit validate/run/status primitives. |
| `catalog.py` | File-backed saved template catalog for safe `<name>.workflow.json` listing/loading. |
| `script_catalog.py` | Versioned file-backed saved Python script harness catalog for validate/save/list/inspect/run-by-name flows (#29). |
| `capabilities.py` | Generic host-owned capability registry/policy for workflow scripts: named handlers, side-effect class allowlists, approval ids, credential guards, and bounded output capture (#29). |
| `events.py` | Backend-neutral workflow event broker for non-Kanban events: durable event ids/versions, predicate waits, GitHub webhook normalization, and no-poll wakeups (#7). |
| `schema.py` | Parse JSON, validate top-level shape, step kinds, references; emit `Diagnostic`s with stable codes and JSON-Pointer `pointer`s. |
| `sandbox.py` | Documents and **enforces** the capability policy (default-deny). Static lint only; not a JS engine. |
| `runtime.py` | Deterministic interpreter over the validated AST (`agent`/`kanban_agent`/`if`/`parallel`/`pipeline`/`phase`). Never `eval()`s; never imports user-named modules. |
| `registry.py` | `RunStore` Protocol + thread-safe `InMemoryRunStore`; `FileRunStore` snapshots/journals; `KanbanRunStore` documented/stubbed. |
| `agents.py` | `AgentRunner` Protocol (`(agent_id, input_dict) -> output_dict`) + deterministic `StubAgentRunner`, including reserved `kanban.<profile>` outputs. |
| `loops.py` | Feedback-controller loop spec validation and synchronous loop runner over injected sensor/actuator adapters, with step/time/budget/stall brakes. |
| `grants.py` | Backend-neutral scoped actuator grants: `GrantRequest` / `SessionGrant` / `GrantHandle` models, in-memory/file `GrantStore`, `StaticPolicyGrantBroker`, `request_grant` / `resolve_grant` / `validate_grant`, and a credential-leak guard. Wired into `loop_run` for fail-closed session-launch authorization. |
| `resources.py` | Backend-neutral workflow resource/finalizer models: credential-free resource declarations, cleanup trigger/policy vocabulary, finalizer runner Protocol, action-string adapter registry, idempotent closeout result helpers, and credential-leak rejection. Wired into `loop_run` for terminal resource cleanup. |
| `models.py` | All dataclasses: `ValidationResult`, `Diagnostic`, `RunHandle`, `RunStatus`, `Progress`, `StepStatus`. |
| `errors.py` | `WorkflowError` base, `WorkflowValidationError`, `RunNotFound`, `SandboxPolicyError`. |

#### 1.3 The workflow definition (AST)

A definition is a plain JSON object. Top-level shape:

```json
{
  "version": "1",
  "name": "hello",
  "inputs": { "name": "string" },
  "policy": { "network": false, "filesystem": false, "max_parallel": 8 },
  "steps": [ /* ...Step */ ]
}
```

Step kinds are discriminated by `"kind"`:

- **`agent`** — `{ "kind":"agent", "id", "agent", "input", "output_schema"?, "depends_on"? }`
- **`kanban_agent`** — `{ "kind":"kanban_agent", "id", "profile", "task", "input"?, "wait"?, "output_schema"?, "depends_on"? }` (durable Kanban-backed awaitable contract; skeleton routes through `kanban.<profile>` runner id)
- **`if`** — `{ "kind":"if", "id", "condition": {"ref", "op", "value"?}, "then": [Step, ...], "else"?: [Step, ...] }` (deterministic conditional; branch-local step ids do not leak outside the container)
- **`parallel`** — `{ "kind":"parallel", "id", "branches": [Step, ...] }` (fan-out, joins all branches)
- **`pipeline`** — `{ "kind":"pipeline", "id", "steps": [Step, ...] }` (each step's output feeds the next; no-barrier by default)
- **`phase`** — `{ "kind":"phase", "id", "label", "steps": [Step, ...] }` (explicit barrier: all inner steps complete before the next phase)

**References** wire data between steps. An `"input"` value may be a literal dict or
a reference string:

- `"$ref:inputs.<key>"` — read a declared workflow input.
- `"$ref:<step_id>.output"` or `"$ref:<step_id>.output.<field>"` — read a prior step's structured output.

Outputs are **schema-validated dicts** (structured agent output). The optional
`output_schema` is a flat `field -> type-hint-string` map; the runtime validates
each `AgentRunner` result against it and records the typed result in
`StepStatus.output`.

#### 1.4 Run identifiers

```
run_id = "wf_" + <def_hash8> + "_" + <uuid4hex12>
```

where `def_hash` is the SHA-256 of the **canonicalized** definition
(`json.dumps(..., sort_keys=True, separators=(",", ":"))`), truncated to 8 hex
chars for the id and stored in full as `def_hash` on every record. This makes ids
sortable-by-source, collision-resistant, and lets `workflow_status` correlate a
run back to its definition. Callers may pass an explicit `run_id` for
idempotency or deterministic tests.

#### 1.5 Feedback-controller loops

Issue #31 adds a controller layer beside the workflow interpreter rather than
turning `workflow` steps into a repo-specific ticket bot. `loops.py` validates a
generic loop spec (`setpoint`, primary sensor, actuator adapters, brakes) and runs
an injected sensor/actuator pair through explicit controller states:

```text
planned -> sensing -> acting -> sensing ... -> converged | halted_*
```

The sensor contract is the source of truth:

```json
{
  "converged": false,
  "signal_key": "stable hash/key for stall detection",
  "summary": "short human-readable result",
  "evidence": [{"kind": "test", "name": "...", "status": "failed"}],
  "retryable_noise": false,
  "next_hint": "bounded context for the next actuator step"
}
```

Actuators are backend adapters: inline code, `delegate_task`, managed processes,
Kanban, Relay, or ATH-triggered execution can all fit behind the same callable
shape. The controller does not trust an actuator's success claim; only a later
sensor result can converge the run. `brakes.max_steps` caps actions; after the
last allowed action, the controller performs a final sensor pass so it converges
or halts from fresh evidence. Runtime-enforced brakes cover action count,
wall-time checks around synchronous calls, repeated `signal_key` stall detection,
strict optional actuator-reported cost, and retry-once handling for noisy sensors.
The handoff context includes remaining actions, remaining wall time/deadline, and
remaining budget so adapters can enforce cooperative internal timeouts. Actuator
results may also suspend the controller with a backend-neutral envelope: `wait`
transitions to `waiting_for_event`, and `approval_request` transitions to
`waiting_for_approval`. The request object must identify itself with `id`, `token`,
or `kind`, is recorded in status/events, and is intentionally not executed by the
controller. Actuator results may also register credential-free `resources` with
declared cleanup `finalizers`; terminal success/failure/timeout paths run matching
finalizers through an injected adapter and persist auditable cleanup results. This
keeps Dynamic Workflows' product primitive generic while still making Relay/ATH
handoffs possible through adapter configuration and run inputs.

Persistence and visibility are generic boundaries, not ATH-specific code paths.
`LoopRunStore.save_status(status)` is called at each lifecycle event and at final
report update; `InMemoryLoopRunStore` and `FileLoopRunStore` are the bundled
embeddable stores. The file store writes a full `snapshot.json` and an `events.jsonl`
journal under `<root>/<run_id>/` so external tooling can inspect the latest state
without importing Python objects. `loop_run(..., on_event=...)` is the live event
observer seam for ATH, gateways, CLIs, notebooks, or dashboards. Event payloads
include run id, loop name, definition hash, event index, controller state,
iteration, summary, and event-specific evidence/handles. The controller still owns
state transitions; adapters own delivery, redaction, retries, and auth.

##### 1.5.1 Scoped actuator grants (issue #33)

A controller actuator that must *launch or control a managed agent session*
needs real authority. The wrong way to give it that authority is the obvious
one: hand the adapter a raw shell token or a reused browser cookie. Those are
bearer secrets — ambient, unscoped, non-expiring, unauditable, and fully
reusable by anyone who can read the run state. `grants.py` replaces them with a
**scoped grant**: an explicit, expiring, single-purpose authorization resolved
through an injected broker, never a credential held by the actuator.

The flow rides the existing actuator envelope. An actuator returns a
credential-free `grant_request`:

```json
{
  "grant_request": {
    "scope": ["session.launch", "session.status"],
    "side_effect_class": "session_launch",
    "subject": "work-context-abc",
    "reason": "launch a managed session to drive the issue",
    "ttl_seconds": 1800
  }
}
```

`loop_run(..., grant_broker=..., grant_store=...)` resolves it through a
`GrantBroker`. Core ships `StaticPolicyGrantBroker`, a backend-neutral default
with **no real authentication** — it exists so the controller, docs, and tests
have a working broker. It clamps the requested TTL to a policy maximum, rejects
out-of-policy scope and side-effect classes, and mints an opaque, revocable
`GrantHandle` (`session_id` / `work_context_id` / `handle_ref`) that names the
session without carrying a secret. A real backend (Relay being one future
adapter) implements the same `GrantBroker` Protocol to authenticate and issue a
backend-scoped reference. The primitive stays generic: no `relay_*` grant kinds,
no hard-coded session semantics.

Every issued `SessionGrant` carries the four properties the acceptance demands —
explicit `scope`, explicit `side_effect_class` (`read_only` / `session_launch` /
`session_control` / `external_write`), explicit expiry (`issued_at` /
`expires_at` plus epoch fields so a persisted grant re-validates without
re-deriving the clock), and `audit` metadata (`requested_by`, `reason`,
`run_id`, `def_hash`, iteration). The controller records the grant in
`status.grants` and re-exposes it to later steps via `context["grants"]`, so a
launched session handle is available to the next sensor/actuator. Persistence is
the same generic boundary as loops: `GrantStore.save_grant` / `get_grant`, with
`InMemoryGrantStore` and `FileGrantStore` (`<root>/<grant_id>.json`) bundled. A
workflow persists the handle, restarts, re-reads it, and calls `validate_grant`
to resume status checks against the same session/work-context.

Failure is always closed. `resolve_grant` and `validate_grant` return structured
negative decisions (`GrantDecision` / `GrantValidation` with stable codes like
`denied_scope`, `denied_class`, `expired`, `no_broker`, `malformed`) rather than
raising, and the loop halts in `halted_grant_denied` with a `grant_denied`
event. A missing broker, a malformed request, an expired reused handle, a
broker that widens scope beyond the request, and a grant payload that smuggles a
raw credential all converge on the same fail-closed signal. The credential guard
(`find_raw_credential` / `redact_credentials`) is the line that keeps this from
decaying into cookie reuse: any grant payload whose keys look credential-shaped
(`cookie`, `authorization`, `token`, `password`, `secret`, …) is rejected, and
such values are masked before they are journaled — the denied event names the
offending *key*, never its value. Legitimate `wait` / `approval_request`
identity tokens are untouched because redaction is scoped to the
`grant_request` / `grant` sub-objects only.

This is intentionally narrower than full launch-approval/session-policy
governance (#11): it is the authorization *seam* — models, store, broker
Protocol, fail-closed wiring — not a real auth backend. The bundled broker
authenticates nothing; it makes the shape real, testable, and credential-free so
a backend adapter can drop in behind `GrantBroker` later.

##### 1.5.2 Resource lifecycle finalizers (issue #52)

A loop actuator that starts or reuses runtime resources needs a closeout contract
just as much as it needs a launch contract. `resources.py` is that generic model:
`WorkflowResource` names a credential-free resource handle, `ResourceFinalizer`
declares a cleanup action and trigger policy, and `FinalizerResult` records the
auditable outcome. The controller stores resource declarations on
`LoopRunStatus.resources` and finalizer outcomes on `LoopRunStatus.finalizer_results`.

The actuator envelope is deliberately backend-neutral:

```json
{
  "resources": [
    {
      "id": "ath-listener-pr51",
      "kind": "ath.listener",
      "handle": {"thread_key": "ath_safe_ref"},
      "owner": {"issue": 52, "pr": 51},
      "finalizers": [
        {
          "id": "retire-listener",
          "action": "ath.listener.retire",
          "when": ["success", "failure", "timeout"],
          "policy": "required",
          "verification": {"event": "listener_disabled"}
        }
      ]
    }
  ]
}
```

Core does not know how to retire an ATH listener, stop a Relay session, kill a
process group, or delete a worktree. It only decides *when* finalizers are due and
calls the injected `ResourceFinalizerCallable` with `{run_id, loop_name, trigger,
resource, finalizer}`. Backend adapters own the actual cleanup and return bounded
`{ok, summary, evidence}` results.

`ResourceFinalizerRegistry` is the optional host-side dispatch helper for that
callable seam. It maps dotted action strings (`ath.listener.retire`,
`relay.automation_run.retire`, `process.group.terminate`, etc.) to registered
handlers and is itself a valid `ResourceFinalizerCallable`. Unknown actions fail
closed through normal finalizer-result handling, and duplicate action registration
requires `replace=True`. This keeps ATH/Relay/process integrations first-class as
adapters without making them imports or branches inside Dynamic Workflows core.

`examples/release_ops_resource_closeout.py` is the concrete release-ops wiring
smoke for this boundary. It declares an ATH listener and a Relay automation-run
resource, runs both finalizers through `ResourceFinalizerRegistry`, and uses local
stand-in handlers so the core package still has zero ATH/Relay dependencies. The
real adapters stay in their owning repos: ATH owns `ath.listener.retire`, Relay
owns `relay.automation_run.retire`, and child session/process termination remains
a Relay primitive rather than Dynamic Workflows core behavior.

Closeout runs on terminal success, failure, and timeout paths. Waiting states do
not close resources because those resources may be needed by the resumed run.
The trigger vocabulary also includes future host-owned `cancelled` and
`superseded` paths so gateway/ATH/Relay adapters can reuse the same model outside
the synchronous `loop_run` happy path. Finalizers are idempotent at the controller
surface: `(resource_id, finalizer_id, trigger)` is executed once even if a resource
is registered repeatedly or a status snapshot is re-processed.

Policies are explicit. `best_effort` failures are visible but do not change the
terminal state; `preserve_only` records that a resource is intentionally kept;
`manual_approval_required` records an approval-needed closeout result; failed
`required` cleanup changes the run to `halted_finalizer_error`, because a run that
claims success while leaking a required resource is lying. Resource and finalizer
envelopes reject credential-shaped keys/values before journaling, so handles must
be opaque ids or scoped backend refs, not cookies, bearer tokens, passwords, or
API keys.

##### 1.5.3 Operator controls, status & wait inspection (issue #9)

A run that is *authored* through `workflow` eventually needs an *operator*
surface: pause it, resume it, stop it, retry a failed call/task, and answer "what
is it blocked on?" — without re-decoding raw journal/snapshot JSON. `controls.py`
is that surface, and it is deliberately generic: no Relay, ATH, or Kanban
behaviour, only run ids and three boring-but-load-bearing pieces.

**Append-only control records.** Every pause/resume/stop/`task_stop`/retry is a
`WorkflowControl` — an immutable audit record persisted by a `ControlStore`
(`InMemoryControlStore`, or `FileControlStore` writing
`<root>/<run_id>/controls.jsonl`). Recording an intent never mutates or deletes a
run's history: a stop *adds* a stop record. Idempotency and cross-restart
durability come from the same place — `FileControlStore.append` re-reads the
run's existing control ids from disk before writing, so a re-issued (e.g.
deterministic retry) id is deduped even by a fresh process. A torn/malformed line
is skipped rather than failing the whole read; a well-formed line whose embedded
`run_id` does not match the directory is ignored; and duplicate `control_id` rows
are first-write-wins so a later forged duplicate cannot change the projection on
restart.

**A control-state projection.** `project_control_state(run_id, controls)` folds
the records into a compact `RunControlState`: `desired_state` (`running` /
`paused` / `stopped`), the per-task `stopped_tasks`, and the retry lineage.
Crucially this is *desired* state, not enforcement — actually preventing new
child work or reattaching to pending work is the backend adapter's job; core only
records and projects intent. **Stop is terminal**: a `resume` recorded after a
`stop` stays in the audit trail but never un-stops the run. A `task_stop` halts
one named child without stopping the whole run.

**Idempotent retry lineage.** `retry(store, run_id, target_ref)` is idempotent
per `(run_id, target_ref)` — it returns the existing retry record instead of
forking a duplicate; `force=True` mints the next `attempt`. Each retry carries
`attempt` (1-based) and a `replacement_ref` (the new call/task id — passed
explicitly when the backend has minted it, else a deterministic
`<target_ref>#retry<N>` placeholder). The control id is derived from
`(run_id, target_ref, attempt)`, so even a forced re-retry is deduped across a
restart. The *replacement execution* stays adapter-owned; core makes the lineage
shape explicit and durable.

**Wait inspection from data the other slices already persist.**
`waits_from_loop_status` turns a loop's `waiting_for_event` / `waiting_for_approval`
state and its suspension event into a uniform `WaitSummary` (§1.5);
`waits_from_kanban_states` does the same for a `ScriptRunStore`'s non-terminal
Kanban card states (§5.8). Durable Kanban waiting markers created through the VM
carry the logical run id from the `<logical_run_id>:<call_id>` idempotency key,
and the store preserves that association across later state writes; for
legacy/manual waits with no stored `run_id`, the plugin `status` path attaches
them to the inspected run rather than silently dropping them. No new backend or
store is introduced — the inspectors read plain dicts, so they compose with
whatever a caller already has.

**Compact projections, no JSON spelunking.** `inspect_run(...)` composes a single
run's lifecycle status, control state, current phase, waits, child task refs,
retry lineage, last events, result/error, and dashboard `links` (`run_links`
bundles script/journal/snapshot/transcript/result/tasks paths the caller knows)
into one stable shape. `list_runs(records, control_store, waits=...)` is the
`/workflows` overview: registry-shaped run records summarised newest-first and
capped, merged with control state, with blocked waits folded in both per-run and
as a flat list, plus aggregate counts. Both take plain data so they stay
backend-neutral and trivially testable.

This is the operator *seam*, narrower than a live scheduler: core records and
projects control intent durably and exposes inspectable status; enforcing pause,
killing in-flight child work, and executing retries are backend-adapter
responsibilities that ride these records. The plugin registers `workflow_control`
through the normal Hermes tool registry; this repo does not assert an
operator-only registration mode. A deployment that makes the tool model-callable
must scope it to trusted operator sessions/toolsets or add a host-level approval
policy around destructive verbs.

##### 1.5.4 The enforcement-decision seam (issue #9)

Recording and projecting intent (§1.5.3) is only half a control surface — an
adapter still has to *decide*, at each branch point, whether it may act on that
intent. `evaluate_control_state(control_state, operation, target_ref=None)` is
that decision: it folds a `RunControlState` plus one operation into a
`ControlDecision` — `allowed: bool` plus a stable, machine-branchable `code`
(`allowed` / `run_stopped` / `run_paused` / `task_stopped` / `retry_exists`),
its human `reason`, the `desired_state`, and — where one exists — the
`control_id` of the record responsible for a block. It is **pure**: it reads the
projection, never a store, so the same state always yields the same verdict and
it is trivially testable.

The operation vocabulary covers the four branch points an adapter actually hits:

| Operation | Question | Blocked by |
|-----------|----------|------------|
| `start_child` | may I launch *new* child work? | stop (terminal), pause (new work held) |
| `continue_task` | may an existing `target_ref` keep running? | stop, matching `task_stop` — **not** pause |
| `retry` | may I replace a failed `target_ref`? | stop, matching `task_stop`, an already-recorded retry, then pause |
| `check_run` | may the run make progress at all? | stop only (a paused run is still alive) |

The semantics fall straight out of §1.5.2's intent model: **stop is terminal and
blocks everything**; **pause holds only new work** (`start_child` / `retry`) and
deliberately never blocks `continue_task` or `check_run`, because pausing does
not claim to kill in-flight waits; **`task_stop` blocks only its exact
`target_ref`**, leaving sibling tasks and run-level work untouched. The `retry`
verdict is the dedup guard: when a retry of `target_ref` is already on record the
decision returns `retry_exists` carrying that retry's `replacement_ref` /
`attempt` / `control_id`, so an adapter reuses the existing replacement instead
of silently launching a duplicate (it forces a fresh attempt via `retry(...,
force=True)` when it genuinely wants another). Thin wrappers `may_start_work`,
`may_continue_task`, `may_retry`, and `may_check_run` name the common calls.

This is a *decision*, not enforcement. Core answers "should this proceed?"; the
adapter still owns the act of declining to dispatch, cancelling a process, or
replaying a task. `inspect_run(...)` surfaces the two run-level verdicts
(`start_child`, `check_run`) under a `decisions` key so an operator reading
status sees them honestly as decisions — never as a claim that core has cancelled
anything. No Relay/ATH/Kanban behaviour lives here; an adapter is free to consult
more operations (per-task, per-retry) directly.

#### 1.6 The sandboxed runtime (skeleton)

The runtime in `runtime.py` is a **deterministic AST interpreter**, not a
language VM. It walks the validated step tree and:

1. Resolves `$ref` inputs from the input bag and prior step outputs.
2. Calls the injected `AgentRunner` for each `agent` step.
3. Validates the returned dict against `output_schema` (when present).
4. Applies the composition semantics for `parallel` / `pipeline` / `phase`.
5. Records per-step `StepStatus` and aggregate `Progress` into the `RunStore`.

It never evaluates user-supplied strings as code, never imports modules named in
the definition, and routes **all** external effects through the single
`AgentRunner` boundary. Logical concurrency (`parallel`, `max_parallel`) is
modeled deterministically; the skeleton executes synchronously so runs are
reproducible and easy to test.

The first #11 governance slice adds runtime-enforced fanout/backpressure policy
for the declarative runtime. `policy.max_agent_calls` caps total effect-boundary
calls, `policy.max_kanban_cards` caps Kanban-backed awaits, `policy.max_active_awaits`
caps logical simultaneous waits in a `parallel` step, and `policy.allowed_profiles`
allowlists `kanban_agent.profile` before any card/runner call. These guards run in
static validation where possible and again at runtime so `validate=false` cannot
bypass them. Status failures are metadata-only (`SandboxPolicyError` type and a
short policy reason); they do not serialize raw prompts, card bodies, or transcripts.
Gateway/CLI launch approval and child-approval UX remain future host integration,
not something this skeleton pretends to own.

#### 1.7 Workflow definition format

A workflow definition is a JSON object with `version`, `name`, optional `inputs`,
a `policy` object, and a recursive `steps` list. The governance keys above are
part of the `policy` object alongside the default-deny `network` / `filesystem`
flags and `max_parallel` logical fanout width.

### 2. Claude Dynamic Workflows observations

The design is directly inspired by the **Claude Dynamic Workflows** model of
deterministic orchestration. The points below state what we borrow and, just as
importantly, where Hermes deliberately differs.

#### 2.1 What we borrow

- **Deterministic orchestration.** Claude Dynamic Workflows express the *plan* as
  deterministic JS while the *judgment* lives inside the agents it calls. We keep
  the same split: the orchestration layer is fully deterministic and replayable;
  only the `AgentRunner` boundary is nondeterministic. Determinism is what makes
  validation, hashing, and status-by-id meaningful.

- **The four primitives `agent()` / `parallel()` / `pipeline()` / `phase()`.** Our
  four step kinds map one-to-one onto these combinators:
  - `agent` — a single structured agent call.
  - `parallel` — fan-out across independent branches, join on all.
  - `pipeline` — chain steps where each output feeds the next input.
  - `phase` — an explicit barrier that forces all inner steps to complete before
    the workflow proceeds.

- **Schema-validated structured output.** Agent results are typed dicts validated
  against a declared `output_schema`, exactly the structured-output discipline
  that makes downstream wiring reliable. A missing schema is a lint *warning*
  (`W_NO_OUTPUT_SCHEMA`), not a hard error.

- **Pipeline-by-default, no-barrier semantics.** Top-level ordered steps stream
  output → input to the next step **without** an implicit global barrier. A
  `phase` is the only construct that introduces a barrier. This mirrors the
  no-implicit-barrier behavior of the Dynamic Workflows pipeline model and keeps
  fan-out latency low by default.

- **The resume / journal idea.** Dynamic Workflows treat the run as a journaled,
  resumable sequence of completed steps. We borrow the *concept*: every step
  transition is recorded in the `RunStore` as an append-style update
  (`create` → `update_step` → `set_status`), and the `def_hash` correlates a run
  to its source definition. This is the substrate a future resume/replay engine
  needs (see Roadmap), even though the skeleton does not yet resume.

#### 2.2 How Hermes differs

- **Declarative JSON, not executed JS.** The Dynamic Workflows authoring surface
  is a JS program. Hermes definitions are **plain JSON documents** (`version`,
  `name`, `inputs`, `policy`, `steps`). There is no scripting surface in the
  skeleton: the runtime interprets a validated AST. This trades expressiveness
  for a vastly smaller, statically-analyzable, and safely-sandboxable surface.
  (A real embedded JS engine is explicitly out of scope — see §3.)

- **Static `workflow_validate` as a first-class primitive.** Because the
  definition is declarative data, we can fully type-check it *before* execution:
  schema, references, capability policy, and graph acyclicity. Validation is a
  standalone, side-effect-free primitive rather than a runtime concern.

- **Default-deny capability policy in the document.** Every definition carries an
  explicit `policy` block. `network` and `filesystem` must be `false` in the
  skeleton (a `true` is a lint error). Capabilities are part of the contract, not
  ambient runtime authority.

- **Injected, pluggable boundaries.** Both the agent fan-out (`AgentRunner`) and
  the run-status store (`RunStore`) are injected Protocols with deterministic
  default implementations (`StubAgentRunner`, `InMemoryRunStore`). The skeleton
  runs end-to-end with no live Hermes and no external store.

- **Synchronous, deterministic execution in the skeleton.** `parallel` and
  `max_parallel` describe *logical* concurrency; the skeleton schedules them
  deterministically rather than truly concurrently, so runs and tests are
  reproducible.

---

### 3. Sandbox security model

The security posture is **default-deny** and is enforced at two layers: a static
lint at validation time and a constrained interpreter at run time.

#### 3.1 The runtime is not a JS engine

This is the central security decision. Despite the "JS-like orchestration"
framing, **workflow definitions are declarative JSON and are never executed as
code.** `sandbox.py` documents and enforces a capability policy; it does not host
an interpreter for a programming language. The runtime walks a validated data
structure. Concretely, the runtime:

- never calls `eval()` / `exec()` / `compile()` on any definition content;
- never imports modules named anywhere in the definition;
- never opens sockets or files;
- routes **all** external effects through the single injected `AgentRunner`.

Why a real JS engine is out of scope for the skeleton: a production-grade embedded
JS sandbox (isolate lifecycle, memory/CPU quotas, deterministic time, syscall
mediation, escape-hardening) is a large, security-critical subsystem with its own
threat model and dependency footprint. It is incompatible with the
zero-dependency, no-network, pure-stdlib constraint of the skeleton, and shipping
a half-built sandbox would be worse than shipping none. We therefore ship a
declarative interpreter with a documented capability contract now, and treat real
code execution as a future, separately-designed milestone (see Roadmap).

#### 3.2 What `workflow_validate` enforces (sandbox-policy lint)

The lint produces `Diagnostic`s with stable string `code`s and JSON-Pointer
`pointer`s so downstream generators and tests assert on codes, not prose.
Representative checks and codes:

| Code | Severity | Meaning |
|------|----------|---------|
| `E_SCHEMA_TOPLEVEL` | error | Missing/invalid top-level field (`version`, `name`, `steps`, malformed `policy`). |
| `E_POLICY_NETWORK` | error | `policy.network` is `true` — disallowed in the skeleton. |
| `E_POLICY_FILESYSTEM` | error | `policy.filesystem` is `true` — disallowed in the skeleton. |
| `E_UNKNOWN_AGENT` | error | An `agent` step references an agent id the runner cannot resolve. |
| `E_BAD_REF` | error | A `$ref` is malformed or points at a nonexistent step/input/field. |
| `E_CYCLE` | error | A cycle exists in the `depends_on` / pipeline edge graph. |
| `E_DISALLOWED_BUILTIN` | error | A reserved/disallowed builtin or import-like form appears in the definition. |
| `W_NO_OUTPUT_SCHEMA` | warning | An `agent` step declares no `output_schema`. |

With `strict=True`, warnings are promoted to errors, so a strict caller rejects
any definition that is not fully typed and policy-clean.

#### 3.3 Allowed vs blocked

**Allowed (skeleton):**

- Declaring inputs and a flat `output_schema` per agent step.
- Composition via `agent` / `parallel` / `pipeline` / `phase`.
- `$ref:inputs.<key>` and `$ref:<step_id>.output[.<field>]` data wiring.
- A `policy` block with `network: false`, `filesystem: false`, and a bounded `max_parallel`.
- Effects mediated by the injected `AgentRunner`.

**Blocked (skeleton):**

- Any `policy.network: true` or `policy.filesystem: true` (capability requests).
- Arbitrary code, `eval`/`import`-like forms, or disallowed builtins.
- Unresolved agent ids and malformed/dangling `$ref`s.
- Cyclic dependency or pipeline graphs.
- Direct network or filesystem access from the runtime.

#### 3.4 The single effect boundary

The only path to the outside world is `AgentRunner`, a Protocol:

```python
class AgentRunner(Protocol):
    def __call__(self, agent_id: str, input: dict) -> dict: ...
```

In production this is the Hermes fan-out wiring. In the skeleton it defaults to
`StubAgentRunner`, a deterministic stub. Because every effect funnels through this
one injected callable, the trust boundary is small, auditable, and easy to mock.

---

### 4. Kanban backend option (pluggable run-status store)

#### 4.1 The `RunStore` seam

`registry.py` defines a `RunStore` Protocol and injects it into both
`workflow_run` and `workflow_status` via the `registry=` parameter:

```python
class RunStore(Protocol):
    def create(self, handle: RunHandle, definition: dict) -> None: ...
    def update_step(self, run_id: str, step: StepStatus) -> None: ...
    def set_status(self, run_id: str, status: str, *,
                   result: dict | None = None,
                   error: dict | None = None) -> None: ...
    def get(self, run_id: str) -> RunStatus | None: ...
    def list(self) -> list[RunHandle]: ...
```

The default is `InMemoryRunStore`, a thread-safe (`threading.Lock`) process-global
implementation. Because the primitives accept `registry=` injection, downstream
can swap the store **without touching the primitives**.

#### 4.2 Board / columns / cards mapping

A Kanban board is a natural visual model for run lifecycle, so `KanbanRunStore` is
**documented and stubbed** here as an alternative store. The mapping:

| Kanban concept | Workflow concept |
|----------------|------------------|
| **Board** | A workflow (grouped by `name` / `def_hash`). |
| **Columns** | The run lifecycle states: `queued` → `running` → `succeeded` / `failed` / `cancelled`. |
| **Cards** | Runs (one card per `run_id`), optionally with sub-cards/checklist items per `StepStatus`. |
| **Card moves** | `set_status` transitions move a card between columns. |
| **Card fields** | `created_at`, `updated_at`, `def_hash`, `Progress`, and per-step `output`/`error`. |

The `RunStore` operations map cleanly onto board operations: `create` opens a card
in the `queued` column, `update_step` updates a card's checklist, `set_status`
moves the card to the next column, and `get` reconstructs a `RunStatus` from the
card.

#### 4.3 Pluggable vs in-memory — trade-offs

| | `InMemoryRunStore` (default) | `KanbanRunStore` (optional, stubbed) |
|---|---|---|
| **Dependencies** | None (stdlib only). | External Kanban service/API. Out of scope for the skeleton. |
| **Durability** | Process-lifetime only; lost on restart. | Durable, externally backed. |
| **Visibility** | Programmatic (`workflow_status`). | Human-facing board UI for free. |
| **Latency** | In-process, microseconds. | Network round-trips per transition. |
| **Concurrency** | `threading.Lock`-guarded, single process. | Multi-process / multi-host observers. |
| **Failure modes** | None beyond the process. | Must handle network errors, retries, eventual consistency. |

**`KanbanRunStore` is intentionally NOT implemented** in the skeleton (it would
require an external dependency and network access, both prohibited). It is
described and stubbed so the seam is proven and the contract is documented; a
downstream integrator implements the Protocol against their board of choice and
injects it via `registry=`.

---

### 5. Subprocess workflow VM and RPC capability broker (issue #2)

The declarative JSON runtime (§1.5) interprets a static AST. A second,
additive execution mode lets the model author a **Python workflow script** — a
deterministic orchestration brain in the Claude Dynamic Workflows shape
(`agent()` / `kanban_agent()` / `capability()` / `parallel()` / `pipeline()` /
`phase()` / `log()` / `workflow()`, plus `args` / `budget`). Because a script is real code,
it is **never executed inside the parent Hermes process**. It runs in a
sandboxed subprocess; the parent owns every capability.

This mode is exposed as the library/operator primitives
`workflow_validate_script` and `run_workflow_script`, and as saved-harness
facade actions (`script_catalog`, `script_save`, `script_inspect`, `run_script`)
that load validated script versions through the same subprocess VM. The JSON
runtime is unchanged.

#### 5.1 Three enforcement layers

```
   model-authored script
            │
            ▼
   ┌──────────────────────┐   layer 1: static launch gate (parent process)
   │  script_validator.py │   literal meta-first, bounded AST, no imports,
   │  validate_script()   │   no fs/process/net/env/clock/randomness names,
   └──────────┬───────────┘   no dunder traversal, no eval/exec/class/global
              │ ok
              ▼
   ┌──────────────────────┐   layer 2: scrubbed subprocess (vm.py / vm_guest.py)
   │  WorkflowVM._drive    │   python -B -s -m hermes_workflows.vm_guest with a
   │  scrubbed env + stdio │   from-scratch env (no Hermes/GitHub creds), narrow
   └──────────┬───────────┘   newline-framed JSON RPC over the child's stdio;
              │ boot           guest re-validates, then exec under restricted
              ▼                __builtins__ (allow-list only) and RPC-backed globals
   ┌──────────────────────┐   layer 3: capability broker (parent process)
   │  CapabilityBroker     │   method allow-list, known-agent/kanban gates,
   │  .handle(call)        │   capability registry policy, output schema,
   └──────────────────────┘   budget + max_rpc/agent/kanban/capability limits;
                              every request journaled with a stable call id
```

The layers are defence-in-depth and mutually distrustful. Even if the static
gate missed a construct, the guest restricts `__builtins__` to a safe allow-list
(no `open`/`eval`/`exec`/`__import__`), provides no module to the script except
deterministic `json`/`math`, and the parent broker treats the subprocess as
adversarial: it validates **every** RPC frame regardless of what the child sent.

#### 5.2 The narrow RPC surface

Each frame is one line of UTF-8 JSON. Parent → child: `boot` (script, args,
limits, budget) and `ret` (response, with a piggybacked budget view). Child →
parent: `ready` (parsed meta), `call` (capability request with a stable
per-run id), and `done` (the script's return value or its structured error).
The protocol is strictly request/response, so a single stdio pipe pair carries
it without ambiguity. The guest reclaims the real stdout fd for the channel and
redirects `sys.stdout` to stderr, so a stray `print`/traceback can never corrupt
the stream the parent reads.

The only capabilities that cross to the parent are `agent`, `kanban_agent`,
`log`, `phase`, and `workflow`; `parallel`/`pipeline` are deterministic
guest-side combinators (sequential in this slice). All `agent`/`kanban_agent`
effects funnel through the same injected `AgentRunner` boundary as the JSON
runtime (default `StubAgentRunner`), so script runs are reproducible and
testable without a live Hermes.

#### 5.3 Generic capability registry and policy (#29)

The `capability()` script global is the generic extension point for external tools/CLIs/session managers. Core does **not** ship a generic shell executor. Instead a host registers named handlers in `CapabilityRegistry`, for example `github.issue.view`, `relay.automation.status`, or `local.build.read_log`. Each registration declares a maximum `side_effect_class` from the same closed vocabulary used by scoped grants: `read_only`, `session_launch`, `session_control`, or `external_write`.

Each run may pass a `CapabilityPolicy` to `run_workflow_script` / `workflow_run_script`:

- `allowed_names` optionally narrows which registered names may be called;
- `allowed_side_effect_classes` defaults to `("read_only",)`, so mutating handlers fail closed unless explicitly allowed;
- `approval_required_classes` defaults to `session_launch`, `session_control`, and `external_write`; a script must supply an `approval_id` that appears in `approved_approval_ids` before those handlers run;
- `max_stream_bytes` clips returned `stdout`, `stderr`, `summary`, and `error` strings and annotates them with `*_truncated` flags;
- `max_result_bytes` fails closed if the total result is still too large after stream clipping.

Capability request metadata (`input`, `label`, `approval_id`, `schema`) is rejected before dispatch if it contains credential-shaped keys/values. Handler results are credential-redacted before returning to the script or entering run state, and handler exceptions are collapsed to bounded generic capability errors rather than forwarding raw exception text. Journal entries remain metadata-only by default (`method`, `call_id`, redacted `capability`, redacted `label`, `ok`, `error`) unless the caller deliberately disables redaction for debugging.

Replay/resume is fail-closed for generic side effects. The broker passes each handler `run.call_id` and `run.idempotency_key` (`<logical_run_id>:<stable_call_id>`). Registered capabilities are only written to the replay cache when `WorkflowCapability.replayable=True`; non-`read_only` capabilities that are not replayable are denied during replay rather than re-dispatched and duplicated. A replayable mutating handler must honor the idempotency key if it ever runs after a cache miss.

This gives workflow scripts a reusable tool/CLI/session-manager seam without adding repo-specific primitives or smuggling ambient credentials into the subprocess.

#### 5.4 Failure containment and governance seam

A subprocess crash, a CPU-spin timeout (`VMLimits.max_runtime_s`), a protocol
breach, or an exit-without-result is mapped to a failed `ScriptRunResult` —
never an uncaught exception — so parent state is never corrupted. `VMLimits`
(`max_rpc_calls` hard-abort backstop, soft per-`agent`/`kanban` caps,
`token_budget`, `allow_nested_workflows`) is the first slice of the issue #11
governance surface; launch-approval/session routing remain parent-owned future
work. Journal events are metadata-only by default (method, call id, agent
id/profile, ok) — raw inputs/outputs and prompts are redacted.

#### 5.5 What is intentionally deferred

The #2 slice proved the subprocess VM, the parent-owned RPC broker, the static
launch gate, and capability enforcement with tests. The durable run store and
deterministic replay cache (#3) are now implemented additively (see §5.7).
Still out of scope here (tracked by #4/#11): the full script-API surface with
loop guards and richer helpers (#4), true concurrent fan-out, general resume from
a *partial* run (this slice replays a *completed* run; a run suspended on a Kanban
await now resumes via §5.10, but resuming an arbitrarily-interrupted run from its
last completed step is still future), no-duplicate-Kanban side-effect dedup, and
launch-approval/session-policy governance (#11).

#### 5.6 Saved script harness catalog (issue #29)

`script_catalog.py` turns the VM into a reusable harness library instead of a
one-off script launcher. A saved harness is a Python workflow script with a safe
single-segment name and an explicit integer version:

```text
<root>/<script-name>/v000001.workflow.py
<root>/<script-name>/v000001.meta.json
```

`FileWorkflowScriptCatalog.save_script()` validates source with the same static
launch gate before writing it, writes atomically, and keeps versions immutable
unless `replace=True` is explicit. New implicit saves append after the highest
visible version across all roots, so a profile-local catalog cannot silently
shadow a bundled example version. `load_script()` / `inspect_script()` resolve
only paths that stay under configured roots, so symlink/path-traversal escapes do
not become a filesystem-write primitive. The default roots are profile-local
`$HERMES_HOME/dynamic-workflows/scripts` plus package-bundled examples under
`hermes_workflows/examples/scripts` (with the repository `examples/scripts`
mirror also discovered in source checkouts).

The `workflow` facade exposes the catalog as model-facing operations:

- `script_catalog` — list latest or all saved versions;
- `script_save` — validate and persist generated harness source;
- `script_inspect` — return metadata and optional source for a saved version;
- `run_script` — load a saved version and execute it through `run_workflow_script`.

This gives loop-engineering agents a generic "save this capability harness and
reuse it by name" substrate without granting scripts direct filesystem/network
access or hardcoding repo-specific primitives.

The bundled `generic_issue_lifecycle` script is the #8 flagship harness rather
than a fake profile demo. It accepts repo/issue/base/workspace/board/tenant and a
`profile_bindings` map at runtime, then performs the lifecycle with brokered
calls only: issue inventory, planner Kanban card, implementer Kanban card,
`hermes.github.pr_head` exact-head snapshot, reviewer + QA Kanban gates, a
bounded fixer loop controlled by `max_fix_attempts`, `hermes.github.release_exact_head`, and an ops closeout
card. Review/QA gates are strict: workers must return `approved: true` and the
current `head_sha`; missing approval/head values block release rather than
silently passing. The default stub runner can execute the graph end-to-end for dry runs; a
live host swaps in real Kanban/profile bindings and GitHub head/release agents
without changing the script source.

#### 5.7 Durable script run store and deterministic replay cache (issue #3)

The broker journals each capability request with a **stable, ascending call id**
(1, 2, 3, ...) minted by the guest's RPC client. Because a workflow script is
deterministic — given the same `args` and the same sequence of RPC return
values it makes the same calls in the same order — those ids are a stable
address space across runs of the same script. `script_store.py` turns that into
durability without re-running deterministic work.

**Store layout.** `ScriptRunStore` persists each run under
`<root>/<run_id>/` (the parent owns the path; the script's subprocess still has
no filesystem authority):

| File | Contents |
|------|----------|
| `run.json` | Bounded metadata snapshot, atomically replaced: `schema_version`, `run_id`, `script_sha256`, `args_hash`, `status` (`running`/`succeeded`/`failed`), the public `meta` literal, a small `limits` view, the final `value`/`error`, `deterministic_runner`, `replay_of`, timestamps. **No raw script source, inputs, or prompts.** |
| `journal.jsonl` | Metadata-only events. Vocabulary: **`boot`** (script/args hashes, limits, determinism, replay provenance), **`call`** (call id, method, agent id/profile, label, `ok`, `error`, `replayed`), **`done`** (terminal status). In this synchronous broker the return outcome is folded into the `call` event, so a separate `return` line carries no extra information. Raw `params` are never written. |
| `cache.jsonl` | The **deterministic replay cache**: one line per replayable call, `{call_id, method, args_hash, value}`. |

**Run ids.** `wfs_<digest8>_<uuid12>` where `digest8` is the sha256 of the
canonicalized script+args (content-addressed, sortable-by-source) and the
`uuid4` suffix keeps it collision-resistant. Callers may pass an explicit
`run_id` for idempotency/tests; it must be a single safe path segment.

**What is replayable (conservative, opt-in to determinism).** `log` / `phase`
always (their result is a constant `None`). `agent` / `kanban_agent` **only**
when the caller declares the injected runner deterministic — auto-detected for
the default `StubAgentRunner` (a pure function of its inputs) or set explicitly
via `deterministic_runner=`. A live, non-deterministic Hermes runner caches **no**
agent output, so on replay those calls re-run rather than returning a stale
value. We do not fake safety: caching agent results is opt-in to a determinism
guarantee the operator makes.

**Replay.** `run_script(..., store=store, replay_from=<prior_run_id>)` loads the
prior run's cache **up front** (a corrupt/missing cache fails closed and typed
*before* any subprocess spawns) and re-runs the script. For each call the broker
consults the cache by call id:

- **hit** (cached entry whose `method` + canonical `args_hash` match the live
  call) → return the recorded value **without invoking the runner**; re-apply the
  recorded `_tokens` so the script's budget view stays consistent.
- **miss** (no cached entry for this id — the call was non-replayable in the
  source run) → fall through to a **live dispatch** (rerun).
- **mismatch** (a cached entry exists but `method`/`args_hash` drifted) →
  **fail closed**: a `replay_mismatch` denial aborts the subprocess and marks the
  run failed, rather than serving a value intended for a different logical call.

The `args_hash` (canonical JSON of the call's semantic params, excluding the
cosmetic `label`) is a per-call **integrity tag**: it detects a script/args drift
that would otherwise silently misalign the call stream. Combined with the fixed
`PYTHONHASHSEED=0` in the scrubbed env and the validator's ban on
clock/randomness/imports, this makes the cached call stream reproducible.

**Failure model.** Every load failure is a typed
`ScriptRunStoreError` subclass — `ScriptRunNotFound`, or `CorruptScriptRunError`
with a stable `reason` (`corrupt_run` / `corrupt_cache` / `schema_version`) — so
the parent declines to replay without corrupting state and may fall back to a
fresh run. A subprocess crash/timeout still yields a failed `ScriptRunResult` and
a `done` event with `status="failed"`.

**Trust boundary / accepted limitations.** The cache lives under the
parent-owned state dir; like `snapshot.json`, it trusts its own on-disk contents.
The integrity tag protects against a *drifting script*, not against an attacker
with write access to the state dir tampering with a cached `value` (out of scope
for this slice — same threat model as the JSON-runtime `FileRunStore`).
`cache.jsonl` can hold deterministic call *results* (e.g. stub agent outputs):
`log` / `phase` entries (constant `None`) are always cached, but `agent` /
`kanban_agent` *outputs* are cached **only** when the runner is declared
deterministic — so a non-deterministic run never persists agent/kanban result
data. The metadata `journal.jsonl` stays redacted by default (raw params and
script-authored error messages are never written). Budget enforcement is
best-effort on replay (recorded token spend is re-applied for determinism but the
hard cap is not re-checked on a faithful replay).

#### 5.8 `kanban_agent` as a durable awaitable (issue #5)

`kanban.py` upgrades `kanban_agent` from a synchronous stub call into a
**durable, idempotent awaitable**, owned entirely by the parent broker — the
sandboxed subprocess still issues one RPC and blocks; it never touches a board.

**Backend seam.** A `KanbanBackend` (injected via
`run_workflow_script(..., kanban_backend=)`) exposes two operations the broker
drives: `create_or_reattach(idempotency_key, spec)` and
`await_resolution(card_id, *, accept_blocked, timeout)`. When no backend is
injected, `kanban_agent` keeps its prior AgentRunner behaviour, so existing runs
and tests are unchanged.

**Idempotency / no duplicate on replay.** The broker keys each card by
`<logical_run_id>:<stable_call_id>`. The call id is reproducible across a replay
(§5.7), and a replay inherits the source run's id as the root (via
`replay_from`), so create/reattach converges on **one** card per logical step.
Critically, a live Kanban call is a durable external effect, **not** a pure
function, so it is *excluded from the #3 replay cache* — on replay it re-runs and
the idempotency key reattaches the same card rather than serving a stale value or
opening a duplicate.

**Event-driven resolution.** The await is woken by a card *event*
(completed/blocked/failed), never by polling, and is bounded by the run's
`max_runtime_s` so a never-resolving card surfaces a typed `kanban_timeout`
denial instead of hanging the parent. `on_block` governs a *blocked* card:
`return` (default; surface a structured `status="blocked"` result), `raise` (a
catchable denial into the script), or `pause` (keep awaiting until a terminal
completed/failed event). Unknown assignee profiles are rejected with a structured
`unknown_profile` diagnostic before any card opens.

**Durable card state and resume across restart.** A Kanban await is
non-deterministic, so it is excluded from the #3 replay cache. Instead the latest
state of each card is persisted under the run store at
`<root>/_kanban/<card_id>.json` (keyed by the content-addressed card id, so it is
stable across replays) via `ScriptRunStore.record_kanban_card_state` /
`load_kanban_card_state`. Writes are atomic (unique temp file + `os.replace`) and
status-precedence, not numeric: a `waiting` marker never overwrites a card that
already reached an outcome, but among outcomes the latest real write wins —
because a card's events can originate in *incomparable* version spaces (a prior
process's backend vs. a fresh one on resume), so a numeric compare would wrongly
drop a live superseding outcome. `DurableKanbanBackend` wraps **any** inner
backend with this persistence and re-stamps every resolution into its own
monotonic version space (the inner's and the recorded outcome's versions are not
comparable), feeding the inner from the inner's own counter on a retry: `create_or_reattach` records a `waiting` marker (and reports
`reattached=True` when a record already exists), and `await_resolution` serves a
recorded outcome on the first await **without touching the inner backend** — so a
restarted or replaying parent resumes from the recorded worker result even if the
inner backend has no memory of the card. `kanban_waits()` exposes the in-flight
cards as a durable, operator-facing view.

**Durable event log (the producer seam).** The latest-state file above is written
by the parent's *own* await. The producer-facing half is an append-only
`<root>/_kanban/<card_id>.events.jsonl` via `ScriptRunStore.append_kanban_event` /
`read_kanban_events` / `latest_kanban_resolution`: a worker/gateway — possibly a
*different process* — durably records a card event there. `DurableKanbanBackend`
consults the event log **before** the latest-state file on its first await, so a
parent that was down when an event was produced **replays it from the log** on its
next await, even though no live in-memory backend ever saw it. This closes the
"event arrived while no parent was listening" gap for *recorded* events and gives a
durable audit trail (the in-memory event source could not survive a restart).

**Cross-process wakeup (the live notifier).** Replaying an already-recorded event
is not enough when a parent *blocks* on a not-yet-produced event from another
process. `kanban_notify.py` adds the live wakeup as a swappable seam:
`KanbanEventNotifier` is `notify(card_id)` / `subscribe(card_id).wait(timeout)`;
`ThreadEventNotifier` is the in-process default, and `FifoEventNotifier` is a
**cross-process** transport over per-card POSIX FIFOs (`os.mkfifo` + `select`,
Unix-only — the subscriber holds a write end too so the read end never EOF-spins).
`EventLogKanbanBackend` is the production-shaped backend: it resolves a card purely
from the durable event log (no in-memory event source — the producer may be a
different process via `publish_kanban_event`), blocking on the notifier between log
reads and bounded by the run deadline. The notifier is a wakeup *hint*; the durable
log is the source of truth, so a missed/raced signal is never a lost event (at
worst observed a little later) — and subscribing before the first read means a
signal that races in is buffered, so the await is event-driven, not a poll loop.
The remaining residual is a cross-*host* transport (`LISTEN/NOTIFY` / a broker
topic): the shipped notifiers cover one host (in-process and single-machine FIFO).
A card that was only ever `waiting` (no recorded event) is still re-awaited live.

**Honest fake vs production.** `InMemoryKanbanBackend` is a real, event-driven
(`threading.Condition`) fake for tests/local dev — it is **not** production. A
production backend implementing the same interface must: create/reattach through
the real Kanban DB/API using the idempotency key as the unique key (so concurrent
parents and replays converge), subscribe to **durable** card events that survive a
parent restart (composing with `DurableKanbanBackend` for the recorded-outcome
half), and defer dispatch to the gateway (the workflow only creates/waits — no
duplicate dispatcher). The remaining item — a true `pause` of an *unresolved* card
that persists the suspended run and resumes it in a fresh process from a replayed
event rather than holding a thread — now ships as a seam (§5.10); what a real
backend still owns is durably *producing* the wakeup event from the worker side.

#### 5.11 Real Hermes Kanban backend adapter (issue #5)

`hermes_kanban.py` is the production-shaped backend that closes the
"documented/stubbed, not implemented" residual. `HermesKanbanBackend` implements
the same `KanbanBackend` interface and composes the shipped durability rather than
re-implementing it:

* **create/reattach via a CLI seam.** `create_or_reattach` rejects an unknown
  assignee profile **before** any card is opened, derives the content-addressed
  `kanban_card_id(idempotency_key)` (stable across replays), and — only when the
  durable store has *no* record of that card — opens a real card through the
  `HermesKanbanClient` seam. The default `SubprocessHermesKanbanClient` shells out
  to **exactly one** current-contract `hermes kanban create` invocation: global
  `--board` (when supplied), positional title plus `--body`, `--assignee`,
  repeated `--parent`, `--workspace`, `--tenant`, and `--idempotency-key`. Fields
  the CLI does not support as flags (labels and the logical card id) are not
  passed as fake options; they remain visible in the rendered body together with
  the worker prompt, context, task/input payloads, and the issue-#6
  result-contract instruction. This runs in
  the **parent/operator** process (it legitimately holds Hermes credentials) —
  never the sandboxed workflow subprocess, preserving the same trust boundary every
  other capability uses. A restart/replay that already has a durable record
  **reattaches** with no second create, preserving idempotency and the no-duplicate
  guarantee.

* **resolve from real terminal events.** `await_resolution` delegates to a
  composed `EventLogKanbanBackend` (§5.8), so the await is event-driven from the
  durable log, bounded by the run deadline, and honours `after_version` and the
  `on_block` policy. The narrow **Kanban task-event bridge** (the only #7 seam
  this slice touches) is `map_hermes_terminal_status` /
  `publish_hermes_kanban_event`: a worker/gateway normalises a real Hermes
  terminal task status — `completed`/`blocked`/`failed`/`timed_out`/`crashed`/
  `gave_up`/cancellation — onto the three resolution statuses (the failure family
  folds onto a single structured `failed`, with the specific name preserved in
  `reason`), then durably publishes it. A non-terminal/unknown status is rejected,
  so a transient running/queued update is never mistaken for an outcome.

* **never a dispatcher.** The adapter only creates and awaits. `assert_no_dispatch`
  refuses any `hermes kanban` argv whose subcommand is not `create`/`comment`, so
  it can never shell out to `dispatch`/`daemon`/`worker`/`spawn`/`serve` even if a
  builder is changed carelessly — gateway dispatch owns claiming and executing the
  work.

This is a **library/operator** backend injected via
`run_workflow_script(kanban_backend=)`; it is not registered as a model-facing
tool. Production residuals (tracked for the gateway integration, not this slice):
durably *producing* terminal events from the worker side, a `hermes kanban
comment` path for board-side result-validation diagnostics, and a cross-host
notifier transport (§5.8).

#### 5.9 Structured result contracts for Kanban tasks (issue #6)

A workflow cannot safely branch on a prose summary. When `kanban_agent` is given
a `schema=`, that schema is treated as a **template-guided payload schema over a
stable envelope** — *not* one global workflow schema:

* The worker completes a card by setting `metadata.workflow_result` (the
  `workflow_result` key) to a structured payload. The card body carries a
  rendered instruction telling the worker to do exactly that, and to **block**
  rather than complete with prose if it cannot.
* The parent runtime validates that payload against the schema with
  `validate_workflow_result` (`kanban.py`) **before resolving the awaitable**.
  Every declared `field -> type` must be present with the declared type; **extra
  fields are preserved** (a repo/agent template may define a stricter shape), and
  with **no schema** any payload passes through untouched.
* A completed card whose `workflow_result` is missing or fails the schema is a
  contract violation, never a success. It is turned into a **deterministic
  block** with field-level diagnostics: under `on_block="pause"` the broker waits
  for the worker to **retry** with a valid result (resolutions are versioned so
  the await blocks for a strictly newer event); under `return`/`raise` it surfaces
  as a `blocked` envelope / `kanban_blocked` denial.
* Diagnostics are recorded in two places: a metadata-only `result_invalid` marker
  in the run journal (the per-field detail stays out of the redacted journal) and
  a Kanban card comment/event via the backend's optional `record_event` hook.

The awaitable therefore resolves to a **typed object** (`workflow_result`) the
script can branch on, or to a deterministic block — never to unvalidated prose
dressed as success. The worker-side enforcement (a Kanban tool that rejects a
completion lacking a valid `metadata.workflow_result`) is the production
counterpart to this parent-side validation and remains future work alongside the
real Kanban backend (§5.8).

#### 5.10 Durable suspend/resume of an unresolved paused await (issue #5)

§5.8 made `on_block="pause"` keep awaiting a card until a terminal event, bounded
by the run's wall-clock limit — an *in-process* hold that, on a card that never
resolves in time, simply failed the run with `kanban_timeout`. This slice closes
the last residual of the durable-pause story: a paused, **unresolved** card now
*suspends* the run rather than holding a thread to the deadline, and a fresh
process *resumes* it from a replayed event. It reuses the existing pieces (the
durable card-state file, the append-only event log, and the notifier/event-log
backend of §5.8) — no new store layout, no cross-host transport.

**Opt-in suspend window.** `VMLimits.kanban_suspend_after_s` (default `None`,
preserving the prior block-to-deadline behaviour) bounds how long a paused await
waits in-process before suspending. The broker bounds each `await_resolution` by
the *nearer* of the run deadline and the suspend window; a `KanbanTimeout` raised
by the suspend window — distinguished from the run deadline by re-checking that
wall-clock remains — triggers a suspend instead of a failure. The window is capped
at `max_runtime_s`, so a value `>= max_runtime_s` never preempts the genuine
`kanban_timeout` (the run deadline wins). Fast human unblocks within the window
still resolve in-process exactly as before.

**Suspend is a teardown, not a value.** A paused await cannot hand a non-result
back to the script, so suspension mirrors the existing `should_abort` path: the
broker sets `should_suspend` + `suspend_info` (the metadata-safe `card_id` /
`profile` / `call_id` / `on_block`) and the VM kills the subprocess — the script's
in-subprocess local state is discarded, which is safe because a resume re-runs the
script from scratch over the §5.7 replay cache. The run is reported as a distinct
`ScriptRunResult(suspended=True)` (it is neither `succeeded` nor `failed`) and
recorded with `run.json` status `suspended`; `ScriptRunStore.suspended_runs()` is
the operator/resumer-facing discovery view.

**Resume is just replay.** Resuming a suspended run is the ordinary
`run_workflow_script(..., replay_from=<suspended_run_id>)` path (§5.7). The replay
re-runs the script: deterministic calls before the pause are served from the
cache, and the paused `kanban_agent` reattaches the **same** content-addressed
card (its idempotency key keys on the original logical run, stable across the
replay) and reads the durable event log. If a worker/gateway — possibly a
different process — has since durably appended a terminal event (§5.8's
`publish_kanban_event`), the await resolves and the run completes; if the card is
still unresolved, the run suspends again. Because the Kanban await is excluded
from the replay cache, the resume never serves a stale value: it always re-reads
the durable outcome. The recorded run's `kanban_suspend_after_s` is pinned on the
replay (like the other caps) so a still-unresolved card suspends again rather than
blocking, unless the resumer overrides `limits=`.

**Boundary.** This is single-host and resume-driven, not a live scheduler: a
suspended run is resumed when something re-invokes `run_workflow_script` with
`replay_from` (an operator, a cron, a gateway callback). The parent does not itself
hold the suspension open. Durably *producing* the wakeup event from the worker
side, and a cross-host notification transport, remain the production residuals
(§5.8).

#### 5.12 Generic workflow event broker for GitHub/webhook wakeups (issue #7)

Kanban awaits use the task event log above. Non-card signals (GitHub PR/check/review/deployment webhooks, gateway-origin events, future external predicates) use `events.py`:

- `WorkflowEvent` is a durable, credential-redacted event envelope with stable `event_id`, `source`, `event_type`, `subject`, monotonic store-assigned `version`, and compact `payload`.
- `WorkflowEventPredicate` matches `source` / `event_type` / `subject` / dotted `payload_match` fields and ignores stale events with `after_version`; stores expose `current_version()` so callers can register "from now" waits without racing old events.
- `InMemoryWorkflowEventStore` and `FileWorkflowEventStore` append idempotently by `event_id`; duplicate webhook delivery returns the original stored version. The file store uses a POSIX lock file for multi-process local writers and degrades to in-process locking on non-POSIX hosts.
- `WorkflowEventBroker.wait_for(...)` checks the durable store first, then blocks on an injected notifier between reads. `ThreadWorkflowEventNotifier` is same-process; `FifoWorkflowEventNotifier` is a single-host cross-process wakeup channel. The notifier is only a wakeup hint; the file/event store is the source of truth, so process restart after event arrival still works and missed wakeups degrade to bounded idle re-read.
- `workflow_event_from_github_webhook` / `publish_github_webhook_event` normalize GitHub webhook payloads into compact PR/issue/check/deployment subjects without performing any GitHub API polling. GitHub event/action components are validated before becoming `event_type`; headers are not persisted.

This intentionally stops at the event substrate. A host webhook receiver owns authenticity checks and calls the producer helper. A workflow/controller owns phase policy after a matched event. Dynamic Workflows core does not run a daemon, timer poller, or dispatcher.

#### 5.13 Adversarial review and residual limitations

The validator/guest/broker boundary was red-teamed with an independent
multi-agent review whose findings were each reproduced against the real VM.
Confirmed-and-fixed escapes (now regression-tested):

- **Live-module pivot** — the real `json` module exposes `codecs` (`json.codecs.open`,
  `codecs.builtins.eval`), a full FS + arbitrary-code escape reachable via
  non-dunder attributes. Closed by injecting curated `json`/`math` proxies
  instead of live module objects (§5.1).
- **Frame/coroutine internals** — `coroutine.cr_frame.f_globals` → `sys.modules`
  → `os`. Closed by rejecting `gi_`/`cr_`/`ag_`/`f_`/`tb_`/`co_` attribute
  prefixes in the validator.
- **`str.format` template traversal** — `"{0.__class__.__base__}".format(x)`
  reaches dunders at runtime, invisible to the AST gate. `.format`/`.format_map`
  are rejected; f-strings (real AST) remain the safe formatting path.
- **Unenforced `token_budget`** — now a hard ceiling that aborts the run.
- **Runner `BaseException`** — a misbehaving `AgentRunner` raising `SystemExit`
  could escape the broker and crash the parent; it is now contained as a
  structured `runner_error`.

Known, accepted limitations (not security escapes):

- **Soft per-agent/kanban caps.** `max_agent_calls` / `max_kanban_calls` are
  *catchable* denials so a script can adapt; total work is still bounded by the
  `max_rpc_calls` hard cap and `max_runtime_s`.
- **Object-repr determinism.** A script that deliberately serializes a *live
  object* (e.g. `repr(some_function)`, or an exception message built by CPython
  that embeds one) gets a heap address, which varies per process. Pure-data
  returns are deterministic; the parent's own serialization fallback never emits
  an address. Fully sanitizing every script-chosen string is out of scope.
- **No memory/FD quota yet.** A script can exhaust memory; the OS/`max_runtime_s`
  is the current backstop. A `resource.setrlimit` guard in the guest is future
  hardening.

### 6. GitHub issue lifecycle hygiene template

`examples/github_issue_lifecycle_hygiene.workflow.json` is the first saved template
for the end-to-end "ship this issue" loop (#8). It intentionally starts with a
GitHub inventory step before planning work, because the overnight dogfood showed
that stale local/session context can otherwise make agents re-open or re-plan
work already merged. The template's durable shape is:

1. `inventory` — collect current issue state, linked/merged PRs, docs touched, and
   known blockers before choosing work.
2. `plan_slice` — pick exactly one non-duplicate implementation slice from that
   inventory.
3. `implementation` — produce the PR and include tests/docs evidence.
4. `verification_gates` — run exact-head review and docs gates in parallel.
5. `closeout_hygiene` — comment/update/close GitHub issues only when acceptance is
   satisfied, update parent roadmap state, and file follow-ups for residual docs or
   product gaps.

The template is a catalog fixture and a contract example, not a production GitHub
adapter by itself: the bundled `StubAgentRunner` returns deterministic echo output
for tests, while a live deployment wires those profiles to real Kanban/Hermes
workers and GitHub tools. Until declarative `kanban_agent.profile` supports dynamic
refs, the template passes a `profile_bindings` config object through each task
payload so the live adapter can map the default lanes (`planner`, `implementer`,
`reviewer`, `docs`, `ops`) to local profile names.

The closeout stage is nevertheless part of the contract: shipping is incomplete
until issue hygiene and docs hygiene have explicit evidence.

### 7. Event-driven trigger migration (#10)

Dynamic Workflows replace timer watchdog orchestration by making the workflow run,
not cron, own phase state. A cron job may still *start* a workflow on a calendar,
and a script-only no-agent job may still send a simple visibility heartbeat, but a
goal-directed workflow must not rely on "wake every N minutes, poll GitHub/Kanban,
reconstruct the phase, and ask an agent what to do next." That pattern is
expensive and unsafe: it duplicates work, loses exact-head context, and turns
stale polls into orchestration decisions.

The migration shape is:

1. **Start from an event or calendar edge.** A webhook, queue message, manual
   operator action, or calendar tick creates one workflow run with the trigger
   payload in `inputs`.
2. **Advance through durable awaits.** `kanban_agent` steps, loop waits, and
   adapter-specific event subscriptions park between phases. The terminal task or
   event record resumes the workflow; a timer does not rediscover the phase.
3. **Expose state through operator status.** `workflow_control overview/status`
   shows blocked waits and projected pause/stop/retry intent, so humans and
   dashboards inspect state without owning it.
4. **Notify and stop.** Status/WIP digests are outputs of a workflow or simple
   notifiers. They do not mutate implementation/review/release phase state.

Existing watchdog migrations:

| Old watchdog | New workflow shape |
| --- | --- |
| Issue lifecycle poller | Start `github_issue_lifecycle_hygiene` once; Kanban task events advance inventory → plan → implementation → verification → closeout. |
| PR validation poller | Start `event_driven_pr_validation_lane` from `pull_request.opened` / `synchronize`; QA and review are durable waits, and the summary emits one update. |
| Board unblocker/fixer loop | Run a loop-controller sensor/actuator pair; the actuator emits one fix card/session and waits for its event instead of polling the board. |
| WIP synthesis/status notification | Use a calendar-started workflow or script-only notifier for one digest; keep orchestration decisions in the workflow state machine. |

`examples/event_driven_pr_validation_lane.workflow.json` is the first concrete #10
fixture. It accepts `trigger_event`, normalizes the PR head once, fans out QA and
review through `kanban_agent` awaits, then produces a validation summary. In the
bundled tests this runs under `StubAgentRunner`; in production the same shape is
backed by real Kanban/Hermes profiles and webhook delivery.

### 8. Roadmap

Near-term and future work, roughly in priority order:

1. **Live Hermes `AgentRunner`.** Replace `StubAgentRunner` with the real Hermes
   fan-out adapter; surface concurrency, timeouts, and retry policy through the
   Protocol while preserving deterministic stubbing for tests.

2. **True asynchronous execution.** Move from the deterministic synchronous
   scheduler to real concurrent fan-out honoring `max_parallel` and the per-
   definition `policy.max_parallel`, with backpressure and cancellation
   (`status='cancelled'`). The operator-control seam now ships the durable intent
   half of this: pause/resume/stop/`task_stop`/retry records, a control-state
   projection, and wait inspection (§1.5.2, issue #9). Remaining: an executor that
   *enforces* those intents — pausing fan-out, killing in-flight child work, and
   running retries — rather than only recording and projecting them.

3. **Resume / journal engine.** Build on the existing append-style run records and
   `def_hash` correlation to support resuming an interrupted run from the last
   completed step — the resumable-journal idea borrowed from Dynamic Workflows,
   realized as a first-class feature. The script-VM side now ships the first
   piece of this: a durable `ScriptRunStore` plus a deterministic replay cache
   that re-runs a *completed* script without duplicating deterministic RPC work
   (§5.7, issue #3), and a run *suspended* on an unresolved paused Kanban await now
   resumes in a fresh process from a replayed event (§5.10, issue #5). Remaining:
   general resume from a *partial* run (arbitrary mid-step interruption) and dedup
   of durable side effects (e.g. no-duplicate Kanban task creation) on rerun.

4. **Durable & Kanban stores.** Provide at least one durable `RunStore`
   implementation and a concrete `KanbanRunStore` against a real board, validating
   the board/columns/cards mapping in §4.

5. **Richer schema & references.** Nested/typed `output_schema`, conditional
   steps, map-over-collection fan-out, and additional `$ref` forms — each gated
   behind new `workflow_validate` checks and stable diagnostic codes.

6. **Real sandboxed code execution.** The subprocess workflow VM (§5) ships the
   first slice of this: model-authored Python scripts run out-of-process under a
   scrubbed environment, a static launch gate, restricted builtins, and a
   parent-owned RPC capability broker — without a JS engine or any runtime
   dependency. Durable journal + deterministic replay for scripts (#3) now ships
   additively (§5.7). Remaining work: the full script API with loop guards (#4),
   resume from a partial run, and resource quotas beyond the wall-clock timeout
   and call-count caps.

7. **Capability grants beyond default-deny.** Allow `policy` to *request* network
   or filesystem capabilities, mediated by an out-of-band grant mechanism, so the
   default-deny posture can be relaxed deliberately rather than implicitly.

8. **Observability.** Structured event emission per step transition, metrics
   (durations, fan-out width, failure rates), and trace correlation by `run_id` /
   `def_hash`.
