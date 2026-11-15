<div align="center">

# hermes-plugin-dynamic-workflows

**Biến “hãy làm việc nhiều bước với agent” thành workflow có thể tiếp tục và kiểm tra được**

**Turn “go do this multi-step agent thing” into a resumable, inspectable workflow**

[![CI](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Made in Vietnam](https://img.shields.io/badge/Made%20in-Vietnam-DA251D?style=flat-square)](https://hitechcloud.vn)

**Tiếng Việt** | **English**

[GitHub](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows) · [GitLab](https://gitlab.com/hitechcloudvn/hermes-plugin-dynamic-workflows)

</div>

---

## 🇻🇳 Tiếng Việt

### Giới thiệu

> **Biến “hãy làm việc nhiều bước với agent” thành workflow có thể tiếp tục và kiểm tra được.**
>
> Dynamic Workflows cung cấp cho Hermes Agent công cụ `workflow` để biên soạn cùng công cụ
> `workflow_control` cho vận hành viên: xác thực, chạy, tạm dừng, tiếp tục và giám sát
> các workflow của agent gồm các bước xác định, chờ bền vững, đánh thức bằng sự kiện,
> harness script có bảo vệ, grant phạm vi hẹp, và finalizer dọn dẹp.

![Dynamic Workflows infographic](docs/illustrations/public-release/01-infographic-agent-workflow-loop.png)

**Dòng phát hành hiện tại:** `0.1.0` — bản alpha công khai đầu tiên dùng semantic versioning.

Dự án dành cho những người xây dựng hệ thống agent nơi “gọi một agent khác là đủ” không còn đúng:
luồng phát hành, cổng QA/review, tự động hóa vòng đời issue, điều tra dài hạn,
hành động cần vận hành viên phê duyệt, và mọi luồng cần sống sót qua tạm dừng, khởi động lại,
chờ bị chặn, hay webhook sự kiện bên ngoài mà không biến thành đầm lầy poll bằng cron.

#### Vì sao dùng?

Phần lớn orchestration agent thất bại ở đoạn giữa nhàm chán: một tác vụ con bị chặn, review đến muộn,
webhook bắn ra khi tiến trình đang ngủ, hoặc vận hành viên cần tạm dừng/thử lại một nhánh mà không
mất cả lần chạy. Dynamic Workflows làm đoạn giữa đó trở nên tường minh.

| Khó khăn | Dynamic Workflows mang lại |
| --- | --- |
| Agent lập kế hoạch lại cùng một pha mỗi khi timer đánh thức. | Một lần chạy bền vững với các pha, trạng thái chờ và trạng thái có thể tiếp tục tường minh. |
| “Nhánh QA/review/fix xong chưa?” nằm trong lịch sử chat. | Snapshot chạy có cấu trúc, journal gọn, và `workflow_control status`. |
| Tự động hóa do model biên soạn muốn quá nhiều quyền hạn. | VM script chạy subprocess nơi mọi hiệu ứng đều qua chính sách capability do tiến trình cha sở hữu. |
| Webhook và sự kiện bên ngoài đến ngoài lượt của agent. | Event broker trung lập với backend, id sự kiện idempotent và wait có phiên bản. |
| Dọn dẹp bị quên sau thành công/thất bại/timeout. | Resource finalizer cho adapter do host sở hữu: listener, phiên, tiến trình, workspace tạm. |

#### Bạn có thể xây gì

- **Luồng kiểm thử phát hành** — bắt đầu từ sự kiện PR/opened hoặc PR/synchronized, tỏa ra QA và review,
  chờ kết quả cuối, rồi đưa ra một khuyến nghị phát hành đúng head chính xác.
- **Workflow vòng đời issue** — nạp issue một lần, lập kế hoạch một lát, điều phối các tác vụ
  implement/review/QA, lặp trên các lần sửa, và chỉ bàn giao khi bằng chứng còn mới.
- **Vòng actuator có người phê duyệt** — chạy sensor/verifier lặp đi lặp lại, xin grant phiên phạm vi hẹp
  cho các hành động gây tác dụng phụ, và dừng an toàn khi phê duyệt, ngân sách hoặc phanh thất bại.
- **Harness script workflow tái sử dụng** — lưu các harness Python có phiên bản gọi `agent`, `kanban_agent`,
  `capability`, `parallel`, `pipeline`, `phase`, và `workflow` qua VM có bảo vệ.
- **Chạy dài thấy được bởi vận hành viên** — liệt kê các lần chạy đang hoạt động/gần đây, wait bị chặn,
  ý định tạm dừng/tiếp tục/dừng, dòng dõi retry, và kết quả dọn dẹp mà không cần model tự tái tạo trạng thái.

#### Mô hình 30 giây

```text
trigger / operator / model
          │
          ▼
  workflow(validate/run/status/catalog/script)
          │
          ├─ declarative JSON steps: agent · kanban_agent · if · parallel · pipeline · phase
          ├─ script harness VM: safe globals + parent-owned RPC capabilities
          ├─ durable waits: task-board events, webhook events, approval requests
          ├─ workflow_control: pause · resume · stop · task_stop · retry
          └─ finalizers: cleanup host-owned resources on success/failure/timeout
```

Package cốt lõi cố ý giữ nhỏ: Python 3.11 stdlib, không phụ thuộc runtime, không quyền mạng trực tiếp,
và không lối thoát shell ngầm. Tác dụng phụ thật thuộc về adapter của host và capability được tiêm vào,
không thuộc định nghĩa workflow.

#### Trạng thái và tương thích

`0.1.0` là alpha công khai, không phải sandbox đa thuê bao đã gia cố. Bản phát hành hữu ích cho các
thí nghiệm plugin Hermes cục bộ, tích hợp thư viện, thiết kế hình dạng workflow, kiểm thử, và dựng prototype
adapter. **Đừng** coi đây là ranh giới đã gia cố cho người dùng không tin cậy tùy ý.

| Lĩnh vực | Trạng thái trong `0.1.0` |
| --- | --- |
| Gói Python | Runtime Python 3.11 stdlib thuần; `pytest` chỉ dành cho dev. |
| Plugin Hermes | `plugin.yaml` gốc + `__init__.py::register(ctx)` cho cài plugin theo profile cục bộ. |
| Định nghĩa workflow | JSON khai báo; không phụ thuộc YAML; không quyền filesystem/mạng trực tiếp. |
| Harness script | VM Python subprocess với builtins hạn chế và RPC capability broker do tiến trình cha sở hữu. |
| Đánh thức bằng sự kiện | Event store file/in-memory cục bộ cộng các seam notifier; store đa host cho sản phẩm là việc của adapter host. |
| Điều khiển vận hành | Bản ghi ý định pause/resume/stop/task_stop/retry chỉ cộng thêm và chiếu trạng thái gọn. |
| Tư thế bảo mật | Thiết kế mặc định từ chối và che thông tin xác thực, nhưng chưa phải ranh giới code không tin cậy đã gia cố. |

Các mốc phiên bản đã đồng ý trên `0.1.0`:

- `pyproject.toml` → `[project].version`
- `plugin.yaml` → `version`
- `hermes_workflows.__version__`

Xem [CHANGELOG.md](CHANGELOG.md) và [docs/release/v0.1.0.md](docs/release/v0.1.0.md) để biết ghi chú phát hành,
giới hạn đã biết, và các kiểm tra chính xác cần chạy trước khi tag `v0.1.0`.

#### Giới hạn hiện tại

- `parallel` được mô hình hóa bằng join xác định; chạy đồng thời thật thuộc về adapter của host.
- Event store và run store mặc định hướng local/in-memory/file; sản phẩm đa host cần adapter chung.
- `StubAgentRunner` mặc định chỉ mô phỏng các agent demo.
- VM script có thể phát lại các lời gọi RPC xác định đã hoàn thành, nhưng tiếp tục chạy một phần tổng quát vẫn đang phát triển.
- Các tích hợp gateway, CI, task-board và điều khiển phiên phải được xác minh trong host sở hữu các adapter đó.

### Tính năng

- **Bước khai báo** — các loại bước `agent`, `kanban_agent`, `if`, `parallel`, `pipeline`, `phase` trong JSON thuần.
- **Harness script có bảo vệ** — VM subprocess với safe globals và RPC capability do tiến trình cha sở hữu.
- **Chờ bền vững, đánh thức bằng sự kiện** — sự kiện task-board, webhook, yêu cầu phê duyệt; không poll để điều khiển pha.
- **Điều khiển vận hành** — `workflow_control`: overview/status/pause/resume/stop/task_stop/retry.
- **Dọn dẹp tự động** — resource finalizer chạy trên thành công/thất bại/timeout cho tài nguyên host sở hữu.
- **Kịch bản dùng lại** — catalog script harness theo phiên bản.

Các loại bước được hỗ trợ trong `0.1.0`:

- `agent` — gọi agent runner được tiêm vào và xác thực đầu ra có cấu trúc.
- `kanban_agent` — hợp đồng await được trên task-board bền vững, với adapter in-memory/file/Hermes.
- `if` — chọn nhánh xác định.
- `parallel` — tỏa ra có mô hình hóa với bề rộng bị chặn.
- `pipeline` — đầu ra bước này nuôi bước sau.
- `phase` — nhóm rào chắn tường minh.

**Điều khiển pha bằng sự kiện, không phải timer.** Quy tắc lớn: **cron có thể khởi động một workflow,
nhưng cron không nên sở hữu điều khiển pha của workflow.** Một watchdog timer cứ vài phút lại đánh thức,
poll thế giới, tái tạo “đang ở pha nào?”, rồi hỏi agent tìm lại bước tiếp theo sẽ tạo ra công việc trùng lặp
và ngữ cảnh cũ. Hãy dùng một lần chạy workflow cho mỗi mục tiêu: payload kích hoạt gieo hạt cho lần chạy,
các wait agent/task-board đỗ giữa các pha, và sự kiện webhook hoặc task tiếp tục lần chạy từ trạng thái bền vững.
Chỉ dùng cron cho khởi động theo lịch, heartbeat quan sát, hoặc ping đơn giản chỉ-script. Dùng sự kiện
và wait của workflow cho việc tiến tới theo mục tiêu.

#### Mô hình bảo mật

Package cố gắng làm ranh giới quyền hạn trở nên nhàm chán và tường minh:

- Định nghĩa workflow là JSON và không bao giờ bị `eval()`.
- Runtime JSON không có quyền mạng hay filesystem trực tiếp.
- Harness script chạy ngoài tiến trình sau builtins hạn chế và môi trường đã làm sạch.
- Lời gọi capability được host đăng ký theo tên và lớp tác dụng phụ.
- Các lớp capability gây thay đổi cần id phê duyệt tường minh khi chính sách host yêu cầu.
- Đầu vào, nhãn, tóm tắt, stdout/stderr, lỗi và đầu ra capability có dạng thông tin xác thực bị từ chối
  hoặc che tại ranh giới tiến trình cha.
- Trạng thái chạy do tiến trình cha sở hữu: snapshot và journal gọn, không phải bùn transcript từ tiến trình con.
- Điều khiển vận hành là bản ghi ý định chỉ cộng thêm; adapter vẫn sở hữu hành vi hủy/phát lại thật.

Tuy vậy, `0.1.0` **không** phải sandbox cuối cùng cho người dùng thù địch tùy ý. Hãy coi đây là nền alpha cho
các thí nghiệm/plugin cục bộ đáng tin cậy và phát triển adapter host.

### Cài đặt

#### Dùng như gói Python

```bash
git clone https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows.git
cd hermes-plugin-dynamic-workflows

# tùy chọn, nhưng giữ môi trường biệt lập
uv venv
source .venv/bin/activate

# cài gói editable + trình chạy pytest tiện lợi
uv pip install -e ".[dev]"

# chạy kiểm thử
pytest -q
```

#### Cài như plugin Hermes

Plugin người dùng của Hermes nằm dưới `$HERMES_HOME/plugins/<plugin-name>/`.
Với profile thường đây là `~/.hermes/plugins/`; với profile có tên là
`~/.hermes/profiles/<profile>/plugins/`.

```bash
# từ checkout repo này
export HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"
mkdir -p "$HERMES_HOME/plugins"
ln -s "$PWD" "$HERMES_HOME/plugins/hermes-dynamic-workflows"

# khởi động lại Hermes / gateway để nạp lại discovery plugin
hermes plugins list
```

Plugin đăng ký các công cụ trong toolset `dynamic_workflows`:

| Công cụ | Mục đích |
| --- | --- |
| `workflow` | Facade hướng model cho các thao tác validate/run/status/catalog/script. |
| `workflow_control` | Bề mặt vận hành viên cho overview/status/pause/resume/stop/task_stop/retry. |

Nếu Hermes không hiện `workflow` sau khi khởi động lại, hãy kiểm tra:

1. symlink trỏ vào gốc repo này, không phải `src/`
2. `plugin.yaml` có ở gốc plugin
3. `__init__.py` gốc import sạch
4. phiên Hermes liên quan đã bật plugin/toolset

### Cấu hình

Định nghĩa workflow là dữ liệu, không phải code. Runtime diễn giải AST đã xác thực và định tuyến mọi
hiệu ứng agent qua biên `AgentRunner` được tiêm vào. `$ref:inputs.<key>` và
`$ref:<step>.output.<field>` nối dữ liệu giữa các bước.

Khối `policy` của một định nghĩa workflow:

```json
"policy": {
  "network": false,
  "filesystem": false,
  "max_parallel": 2,
  "max_agent_calls": 8,
  "max_kanban_cards": 3,
  "max_active_awaits": 2,
  "allowed_profiles": ["qa", "reviewer"]
}
```

| Trường | Ý nghĩa |
| --- | --- |
| `network` / `filesystem` | Mặc định từ chối: tắt quyền mạng/filesystem cho runtime. |
| `max_parallel` | Bề rộng tối đa của bước `parallel`. |
| `max_agent_calls` | Ngân sách lời gọi agent cho một lần chạy. |
| `max_kanban_cards` / `max_active_awaits` | Giới hạn thẻ kanban và wait đang hoạt động. |
| `allowed_profiles` | Danh sách profile agent được phép điều phối. |

Định nghĩa workflow là JSON, không phụ thuộc YAML, không có quyền filesystem/mạng trực tiếp.
Package không có phụ thuộc runtime — xem `pyproject.toml`.

### Sử dụng

#### Định nghĩa workflow mẫu

`examples/hello.workflow.json` nối một agent greeter vào một agent in hoa:

```json
{
  "version": "1",
  "name": "hello",
  "inputs": { "name": "string" },
  "policy": {
    "network": false,
    "filesystem": false,
    "max_parallel": 2,
    "max_agent_calls": 8,
    "max_kanban_cards": 3,
    "max_active_awaits": 2,
    "allowed_profiles": ["qa", "reviewer"]
  },
  "steps": [
    {
      "kind": "agent",
      "id": "greet",
      "agent": "hermes.greeter",
      "input": { "subject": "$ref:inputs.name" },
      "output_schema": { "greeting": "string" }
    },
    {
      "kind": "agent",
      "id": "shout",
      "agent": "hermes.uppercaser",
      "input": { "text": "$ref:greet.output.greeting" },
      "output_schema": { "result": "string" },
      "depends_on": ["greet"]
    }
  ]
}
```

#### Chạy qua nguyên thủy thư viện

```bash
python3 - <<'PY'
import json
from hermes_workflows.primitives import workflow_validate, workflow_run, workflow_status

with open("examples/hello.workflow.json") as f:
    definition = json.load(f)

validation = workflow_validate(definition)
print("validate:", validation.ok, "errors:", len(validation.errors))

handle = workflow_run(definition, inputs={"name": "world"})
print("run:", handle.run_id, handle.status)

status = workflow_status(handle.run_id)
print("status:", status.status, status.progress.pct)
for step in status.steps:
    print(step.step_id, step.output)
PY
```

Kết quả mong đợi gồm:

```text
validate: True errors: 0
run: wf_<hash>_<id> succeeded
status: succeeded 100.0
greet {'greeting': 'hello, world'}
shout {'result': 'HELLO, WORLD'}
```

#### Harness script

JSON khai báo tốt nhất khi đồ thị biết trước. Với mã orchestration tái sử dụng,
`0.1.0` còn có VM workflow-script chạy subprocess và catalog script theo phiên bản.

Một script có thể gọi các safe global như `agent`, `kanban_agent`, `capability`, `parallel`, `pipeline`,
`phase`, `log`, và `workflow`. Nó không thể import module tùy ý, đọc bí mật môi trường, mở mạng,
hay chạm filesystem trực tiếp. Mọi tác dụng phụ thật phải qua RPC capability broker do tiến trình cha
sở hữu, nơi host quyết định tên, lớp tác dụng phụ, id phê duyệt, che thông tin, giới hạn đầu ra,
và chính sách phát lại/idempotency.

```python
from hermes_workflows.primitives import workflow

workflow(
    action="script_save",
    script_name="issue_lane",
    script_source='meta = {"name": "issue_lane", "description": "demo"}\nlog("start")\nreturn {"ok": True}\n',
)
workflow(action="script_catalog", include_versions=True)
workflow(action="run_script", script_name="issue_lane", script_args={"issue": 123})
```

Xem [examples/README.md](examples/README.md) để có các ví dụ chạy được về VM script, grant phạm vi hẹp,
và finalizer.

### Ví dụ

- [examples/README.md](examples/README.md) — hướng dẫn các ví dụ chạy được (VM script, grant, finalizer).
- `examples/hello.workflow.json` — workflow tối thiểu hai bước agent.
- `examples/hello_script.workflow.py` — harness script chạy qua VM.
- `examples/github_issue_lifecycle_hygiene.workflow.json` — mẫu vòng đời issue.
- `examples/event_driven_pr_validation_lane.workflow.json` — luồng kiểm thử PR theo sự kiện.
- `examples/relay_github_exact_head.workflow.json` — khuyến nghị phát hành đúng head.
- `examples/release_ops_resource_closeout.py` — dọn dẹp tài nguyên bằng finalizer.
- `examples/scoped_session_grant.json` — grant phiên phạm vi hẹp.
- `examples/issue_controller.loop.json` — vòng lặp feedback controller.

#### Sơ đồ dự án

| Đường dẫn | Chứa gì |
| --- | --- |
| `plugin.yaml` / `__init__.py` gốc | Điểm vào plugin Hermes. |
| `src/hermes_workflows/primitives.py` | Facade thư viện/công cụ công khai. |
| `src/hermes_workflows/runtime.py` | Trình diễn giải workflow JSON xác định. |
| `src/hermes_workflows/vm.py` / `vm_guest.py` | VM workflow-script chạy subprocess. |
| `src/hermes_workflows/capabilities.py` | Registry capability do host sở hữu và chính sách. |
| `src/hermes_workflows/events.py` | Event broker workflow bền vững. |
| `src/hermes_workflows/loops.py` | Runtime vòng lặp feedback-controller. |
| `src/hermes_workflows/controls.py` | Chiếu trạng thái và quyết định điều khiển vận hành. |
| `src/hermes_workflows/resources.py` | Khai báo tài nguyên và registry finalizer. |
| `examples/` | Ví dụ workflow và script chạy được. |
| `DESIGN.md` | Ghi chú kiến trúc chi tiết và cơ sở thiết kế. |

#### Liên kết

- [DESIGN.md](DESIGN.md) — kiến trúc, mô hình bảo mật và ghi chú thành phần.
- [examples/README.md](examples/README.md) — ví dụ chạy được.
- [docs/release/v0.1.0.md](docs/release/v0.1.0.md) — ghi chú phát hành và checklist đánh tag.
- [Hermes plugin docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins) — discovery và đăng ký plugin.
- [Build a Hermes Plugin](https://hermes-agent.nousresearch.com/docs/guides/build-a-hermes-plugin) — hướng dẫn plugin Hermes đầy đủ.

### Kiểm thử

```bash
# biên dịch
python3 -m compileall -q __init__.py src/hermes_workflows tests

# cầu unittest stdlib
PYTHONPATH=src python3 -m unittest discover -s tests -v

# trình chạy pytest tiện lợi
uv run --extra dev pytest -q

# đóng gói
uv build
```

Repo cố ý tránh phụ thuộc runtime. `pytest` chỉ là tiện ích dev.
CI chạy ma trận Python 3.10–3.13 trên mỗi push/PR; phát hành chạy khi đẩy tag `v*`.

### Giấy phép

MIT — xem [LICENSE](LICENSE).

---

## 🇬🇧 English

### Overview

> **Turn “go do this multi-step agent thing” into a resumable, inspectable workflow.**
>
> Dynamic Workflows gives Hermes Agent a `workflow` authoring tool plus a
> `workflow_control` operator tool for validating, running, pausing, resuming, and
> inspecting agent workflows made of deterministic steps, durable waits, event
> wakeups, guarded script harnesses, scoped grants, and cleanup finalizers.

![Dynamic Workflows infographic](docs/illustrations/public-release/01-infographic-agent-workflow-loop.png)

**Current release line:** `0.1.0` — the first semantic-versioned public alpha.

This is for people building agent systems where “just call another agent” stops being enough:
release lanes, QA/review gates, issue lifecycle automation, long-running investigations,
operator-approved actions, and any flow that needs to survive pauses, restarts, blocked waits,
or external webhook events without turning into a cron-polled swamp.

#### Why use it?

Most agent orchestration fails in the boring middle: a child task blocks, a review arrives later,
a webhook fires while the process is asleep, or an operator needs to pause/retry one branch without
losing the whole run. Dynamic Workflows makes that middle explicit.

| Pain | Dynamic Workflows gives you |
| --- | --- |
| Agents re-plan the same phase every time a timer wakes up. | One durable run with explicit phases, waits, and resumable status. |
| “Did the QA/review/fix branch finish?” lives in chat scrollback. | Structured run snapshots, compact journals, and `workflow_control status`. |
| Model-authored automation wants too much authority. | A subprocess script VM where every effect crosses a parent-owned capability policy. |
| Webhooks and external events arrive outside the agent turn. | A backend-neutral event broker with idempotent event ids and versioned waits. |
| Cleanup gets forgotten after success/failure/timeout. | Resource finalizers for host-owned adapters such as listeners, sessions, processes, and temp workspaces. |

#### What you can build

- **Release validation lanes** — start from a PR/opened or PR/synchronized event, fan out QA and review,
  wait for terminal results, then produce one exact-head release recommendation.
- **Issue lifecycle workflows** — load an issue once, plan a slice, dispatch implementation/review/QA tasks,
  loop on fix attempts, and hand off only when the evidence is current.
- **Human-approved actuator loops** — run sensors/verifiers repeatedly, request scoped session grants for
  side-effecting actions, and halt safely when approvals, budgets, or brakes fail.
- **Reusable workflow-script harnesses** — save versioned Python harnesses that call `agent`, `kanban_agent`,
  `capability`, `parallel`, `pipeline`, `phase`, and `workflow` through the guarded VM.
- **Operator-visible long runs** — list active/recent runs, blocked waits, pause/resume/stop intents, retry
  lineage, and cleanup outcomes without asking a model to reconstruct state from vibes.

#### The 30-second mental model

```text
trigger / operator / model
          │
          ▼
  workflow(validate/run/status/catalog/script)
          │
          ├─ declarative JSON steps: agent · kanban_agent · if · parallel · pipeline · phase
          ├─ script harness VM: safe globals + parent-owned RPC capabilities
          ├─ durable waits: task-board events, webhook events, approval requests
          ├─ workflow_control: pause · resume · stop · task_stop · retry
          └─ finalizers: cleanup host-owned resources on success/failure/timeout
```

The core package stays deliberately small: Python 3.11 stdlib, no runtime dependencies, no direct
network authority, and no hidden shell escape. Real side effects belong to host adapters and injected
capabilities, not to workflow definitions.

#### Status and compatibility

`0.1.0` is a public alpha, not a production multi-tenant sandbox. The release is useful for local
Hermes plugin experiments, library integration, workflow-shape design, tests, and adapter prototyping.
Do **not** treat it as a hardened boundary for arbitrary untrusted users yet.

| Area | Status in `0.1.0` |
| --- | --- |
| Python package | Pure Python 3.11 stdlib runtime; `pytest` is dev-only. |
| Hermes plugin | Root `plugin.yaml` + `__init__.py::register(ctx)` for profile-local plugin installs. |
| Workflow definitions | Declarative JSON; no YAML dependency; no direct filesystem/network authority. |
| Script harnesses | Python subprocess VM with restricted builtins and parent-owned RPC capability broker. |
| Event wakeups | Local file/in-memory event stores plus notifier seams; production multi-host stores are host adapter work. |
| Operator controls | Append-only pause/resume/stop/task_stop/retry records and compact status projections. |
| Security posture | Default-deny design and credential redaction, but not a hardened untrusted-code boundary yet. |

Version anchors already agree on `0.1.0`:

- `pyproject.toml` → `[project].version`
- `plugin.yaml` → `version`
- `hermes_workflows.__version__`

See [CHANGELOG.md](CHANGELOG.md) and [docs/release/v0.1.0.md](docs/release/v0.1.0.md) for release notes,
known limits, and the exact checks to run before tagging `v0.1.0`.

#### Current limitations

- `parallel` is modeled with deterministic joins; true concurrent execution belongs to host adapters.
- Event and run stores are local/in-memory/file oriented by default; multi-host production needs a shared adapter.
- The default `StubAgentRunner` only simulates demo agents.
- The script VM can replay completed deterministic RPC calls, but general partial-run resume is still evolving.
- Gateway, CI, task-board, and session-control integrations must be verified in the host that owns those adapters.

### Features

- **Declarative steps** — `agent`, `kanban_agent`, `if`, `parallel`, `pipeline`, `phase` step kinds in plain JSON.
- **Guarded script harnesses** — a subprocess VM with safe globals and parent-owned RPC capabilities.
- **Durable waits, event wakeups** — task-board events, webhooks, approval requests; no polling-owned phase control.
- **Operator controls** — `workflow_control`: overview/status/pause/resume/stop/task_stop/retry.
- **Automatic cleanup** — resource finalizers run on success/failure/timeout for host-owned resources.
- **Reusable scenarios** — versioned script harness catalog.

Supported step kinds in `0.1.0`:

- `agent` — call an injected agent runner and validate structured output.
- `kanban_agent` — durable task-board awaitable contract, with in-memory/file/Hermes-backed adapters.
- `if` — deterministic branch selection.
- `parallel` — modeled fan-out with bounded width.
- `pipeline` — step output feeds the next step.
- `phase` — explicit barrier group.

**Event-driven workflows, not timer-owned phase control.** The big rule: **cron may start a workflow,
but cron should not own workflow phase control.** A timer watchdog that wakes every few minutes,
polls the world, reconstructs “what phase are we in?”, and asks an agent to rediscover the next step
creates duplicate work and stale context. Prefer one workflow run per goal: the trigger payload seeds
the run, agent/task-board waits park between phases, and webhook or task events resume the run from
durable state. Use cron only for calendar starts, visibility heartbeats, or simple script-only pings.
Use workflow events and waits for goal-directed advancement.

#### Security model

The package tries to make authority boundaries boring and explicit:

- Workflow definitions are JSON and are never `eval()`ed.
- The JSON runtime has no direct network or filesystem authority.
- Script harnesses run out-of-process behind restricted builtins and a scrubbed environment.
- Capability calls are host-registered by name and side-effect class.
- Mutating capability classes require explicit approval ids when the host policy says so.
- Credential-shaped inputs, labels, summaries, stdout/stderr, errors, and capability outputs are rejected
  or redacted at the parent boundary.
- Run state is parent-owned: snapshots and compact journals, not child transcript sludge.
- Operator controls are append-only intent records; adapters still own actual cancellation/replay behavior.

Still, `0.1.0` is **not** a final sandbox for arbitrary hostile users. Treat it as an alpha substrate for
trusted local/plugin experiments and host-adapter development.

### Installation

#### As a Python package

```bash
git clone https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows.git
cd hermes-plugin-dynamic-workflows

# optional, but keeps the environment isolated
uv venv
source .venv/bin/activate

# install editable package + pytest convenience runner
uv pip install -e ".[dev]"

# run tests
pytest -q
```

#### As a Hermes plugin

Hermes user plugins live under `$HERMES_HOME/plugins/<plugin-name>/`.
For a normal profile this is usually `~/.hermes/plugins/`; for a named profile it is
`~/.hermes/profiles/<profile>/plugins/`.

```bash
# from this repo checkout
export HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"
mkdir -p "$HERMES_HOME/plugins"
ln -s "$PWD" "$HERMES_HOME/plugins/hermes-dynamic-workflows"

# restart Hermes / gateway so plugin discovery reloads
hermes plugins list
```

The plugin registers tools in the `dynamic_workflows` toolset:

| Tool | Purpose |
| --- | --- |
| `workflow` | Model-facing facade for validate/run/status/catalog/script operations. |
| `workflow_control` | Operator surface for overview/status/pause/resume/stop/task_stop/retry. |

If Hermes does not show `workflow` after restart, check:

1. the symlink points at this repo root, not `src/`
2. `plugin.yaml` is present at the plugin root
3. root `__init__.py` imports cleanly
4. the relevant Hermes session has the plugin/toolset enabled

### Configuration

Workflow definitions are data, not code. The runtime interprets the validated AST and routes all
agent effects through an injected `AgentRunner` boundary. `$ref:inputs.<key>` and
`$ref:<step>.output.<field>` wire data between steps.

The `policy` block of a workflow definition:

```json
"policy": {
  "network": false,
  "filesystem": false,
  "max_parallel": 2,
  "max_agent_calls": 8,
  "max_kanban_cards": 3,
  "max_active_awaits": 2,
  "allowed_profiles": ["qa", "reviewer"]
}
```

| Field | Meaning |
| --- | --- |
| `network` / `filesystem` | Default-deny: turn off network/filesystem authority for the runtime. |
| `max_parallel` | Maximum width of a `parallel` step. |
| `max_agent_calls` | Agent call budget for one run. |
| `max_kanban_cards` / `max_active_awaits` | Caps on kanban cards and active awaits. |
| `allowed_profiles` | Agent profiles allowed for dispatch. |

Workflow definitions are JSON: no YAML dependency, no direct filesystem/network authority.
The package has no runtime dependencies — see `pyproject.toml`.

### Usage

#### Example workflow definition

`examples/hello.workflow.json` wires a greeter agent into an uppercaser agent:

```json
{
  "version": "1",
  "name": "hello",
  "inputs": { "name": "string" },
  "policy": {
    "network": false,
    "filesystem": false,
    "max_parallel": 2,
    "max_agent_calls": 8,
    "max_kanban_cards": 3,
    "max_active_awaits": 2,
    "allowed_profiles": ["qa", "reviewer"]
  },
  "steps": [
    {
      "kind": "agent",
      "id": "greet",
      "agent": "hermes.greeter",
      "input": { "subject": "$ref:inputs.name" },
      "output_schema": { "greeting": "string" }
    },
    {
      "kind": "agent",
      "id": "shout",
      "agent": "hermes.uppercaser",
      "input": { "text": "$ref:greet.output.greeting" },
      "output_schema": { "result": "string" },
      "depends_on": ["greet"]
    }
  ]
}
```

#### Running through library primitives

```bash
python3 - <<'PY'
import json
from hermes_workflows.primitives import workflow_validate, workflow_run, workflow_status

with open("examples/hello.workflow.json") as f:
    definition = json.load(f)

validation = workflow_validate(definition)
print("validate:", validation.ok, "errors:", len(validation.errors))

handle = workflow_run(definition, inputs={"name": "world"})
print("run:", handle.run_id, handle.status)

status = workflow_status(handle.run_id)
print("status:", status.status, status.progress.pct)
for step in status.steps:
    print(step.step_id, step.output)
PY
```

Expected output includes:

```text
validate: True errors: 0
run: wf_<hash>_<id> succeeded
status: succeeded 100.0
greet {'greeting': 'hello, world'}
shout {'result': 'HELLO, WORLD'}
```

#### Script harnesses

Declarative JSON is best when the graph is known ahead of time. For reusable orchestration code,
`0.1.0` also ships a subprocess workflow-script VM and versioned script catalog.

A script can call safe globals such as `agent`, `kanban_agent`, `capability`, `parallel`, `pipeline`,
`phase`, `log`, and `workflow`. It cannot import arbitrary modules, read environment secrets, open the
network, or touch the filesystem directly. Any real effect must cross the parent-owned capability
broker, where the host decides names, side-effect classes, approval ids, redaction, output limits,
and replay/idempotency policy.

```python
from hermes_workflows.primitives import workflow

workflow(
    action="script_save",
    script_name="issue_lane",
    script_source='meta = {"name": "issue_lane", "description": "demo"}\nlog("start")\nreturn {"ok": True}\n',
)
workflow(action="script_catalog", include_versions=True)
workflow(action="run_script", script_name="issue_lane", script_args={"issue": 123})
```

See [examples/README.md](examples/README.md) for runnable script VM, scoped grant, and finalizer examples.

### Examples

- [examples/README.md](examples/README.md) — runnable examples guide (script VM, grants, finalizers).
- `examples/hello.workflow.json` — minimal two-step agent workflow.
- `examples/hello_script.workflow.py` — script harness run through the VM.
- `examples/github_issue_lifecycle_hygiene.workflow.json` — issue lifecycle template.
- `examples/event_driven_pr_validation_lane.workflow.json` — event-driven PR validation lane.
- `examples/relay_github_exact_head.workflow.json` — exact-head release recommendation.
- `examples/release_ops_resource_closeout.py` — resource cleanup with finalizers.
- `examples/scoped_session_grant.json` — scoped session grant.
- `examples/issue_controller.loop.json` — feedback controller loop.

#### Project map

| Path | What lives there |
| --- | --- |
| `plugin.yaml` / root `__init__.py` | Hermes plugin entrypoint. |
| `src/hermes_workflows/primitives.py` | Public library/tool facade. |
| `src/hermes_workflows/runtime.py` | Deterministic JSON workflow interpreter. |
| `src/hermes_workflows/vm.py` / `vm_guest.py` | Subprocess workflow-script VM. |
| `src/hermes_workflows/capabilities.py` | Host-owned capability registry and policy. |
| `src/hermes_workflows/events.py` | Durable workflow event broker. |
| `src/hermes_workflows/loops.py` | Feedback-controller loop runtime. |
| `src/hermes_workflows/controls.py` | Operator control projections and decisions. |
| `src/hermes_workflows/resources.py` | Resource declarations and finalizer registry. |
| `examples/` | Runnable workflow and script examples. |
| `DESIGN.md` | Detailed architecture notes and implementation rationale. |

#### Links

- [DESIGN.md](DESIGN.md) — architecture, safety model, and component notes.
- [examples/README.md](examples/README.md) — runnable examples.
- [docs/release/v0.1.0.md](docs/release/v0.1.0.md) — release notes and tagging checklist.
- [Hermes plugin docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins) — plugin discovery and registration.
- [Build a Hermes Plugin](https://hermes-agent.nousresearch.com/docs/guides/build-a-hermes-plugin) — full Hermes plugin guide.

### Tests

```bash
# compile
python3 -m compileall -q __init__.py src/hermes_workflows tests

# stdlib unittest bridge
PYTHONPATH=src python3 -m unittest discover -s tests -v

# pytest convenience runner
uv run --extra dev pytest -q

# package build
uv build
```

The repo intentionally avoids runtime dependencies. `pytest` is only a dev convenience.
CI runs the Python 3.10–3.13 matrix on every push/PR; release runs when a `v*` tag is pushed.

### License

MIT — see [LICENSE](LICENSE).
