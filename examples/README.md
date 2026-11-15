# Examples

**Tiếng Việt** | **English**

---

## 🇻🇳 Tiếng Việt

Ví dụ nhỏ, chạy đầu-cuối cho plugin `hermes_workflows`.

### `hello.workflow.json`

Một workflow "hello" 2 bước khớp với `workflow_def_format` của hợp đồng:

1. **`greet`** (bước `agent`) gọi agent `hermes.greeter` với
   `subject = $ref:inputs.name` và tạo ra `{ "greeting": "<string>" }`.
2. **`shout`** (bước `agent`) phụ thuộc `greet`, gọi `hermes.uppercaser`
   với `text = $ref:greet.output.greeting`, và tạo ra
   `{ "result": "<string>" }`.

Định nghĩa là JSON thuần (chỉ dùng `json` của stdlib — không YAML) và khai báo
một `policy` sandbox mặc định từ chối (`network: false`, `filesystem: false`). Nó
không bao giờ được thực thi như code; runtime diễn giải AST đã xác thực và định
tuyến mọi hiệu ứng agent qua `AgentRunner` được tiêm vào.

### Xác thực nó

```bash
python -c '
import json
from hermes_workflows.primitives import workflow_validate
defn = json.load(open("examples/hello.workflow.json"))
res = workflow_validate(defn, source_path="examples/hello.workflow.json")
print("ok:", res.ok, "def_hash:", res.def_hash)
for d in res.errors + res.warnings:
    print(f"  [{d.severity}] {d.code} {d.pointer}: {d.message}")
'
```

Kết quả kỳ vọng: `ok: True` và không có lỗi. Mọi bước agent đều khai báo
`output_schema`, nên không có cảnh báo `W_NO_OUTPUT_SCHEMA`.

### Chạy nó (StubAgentRunner mặc định)

Không cần Hermes thật: `workflow_run` mặc định dùng một
`StubAgentRunner` xác định và run store in-memory toàn cục theo tiến trình.

```bash
python -c '
import json
from hermes_workflows.primitives import workflow_run, workflow_status
defn = json.load(open("examples/hello.workflow.json"))
handle = workflow_run(defn, inputs={"name": "world"})
print("run_id:", handle.run_id, "status:", handle.status)

status = workflow_status(handle.run_id)
print("final status:", status.status)
print("progress:", status.progress.completed, "/", status.progress.total)
for s in status.steps:
    print(f"  {s.step_id} [{s.kind}] -> {s.status}")
'
```

Kết quả kỳ vọng: trạng thái kết thúc `succeeded` với cả hai bước `greet` và
`shout` được ghi nhận, và tiến độ `2 / 2`.

`run_id` theo mẫu `wf_<def_hash8>_<uuid12>`, nên sắp xếp theo
định nghĩa nguồn và tương quan ngược về workflow qua `def_hash` của nó.

### `hello_script.workflow.py` — subprocess script VM

Bản đối tác *script* Python của `hello.workflow.json`. Thay vì một AST khai
báo, đây là code điều phối xác định chạy trong subprocess có sandbox phía sau
một broker capability RPC do tiến trình cha sở hữu (xem [DESIGN.md §5](../DESIGN.md)).
Nó **không** được nạp bởi catalog template JSON (chỉ glob
`*.workflow.json`) và **không** phải là một công cụ hướng model.

```bash
python -c '
from hermes_workflows import workflow_validate_script, run_workflow_script
src = open("examples/hello_script.workflow.py").read()
print("validate ok:", workflow_validate_script(src).ok)
res = run_workflow_script(src, args={"name": "world"})
print("run ok:", res.ok, "value:", res.value)
print("calls:", [(c["method"], c["call_id"]) for c in res.calls])
'
```

Kết quả kỳ vọng: `validate ok: True`, `run ok: True value: {"greeting": "hello, world",
"shout": "HELLO, WORLD"}`, và một danh sách call được journal với call id ổn định,
tăng dần. Truyền `agent_runner=` cho `run_workflow_script` để thay bằng fan-out
Hermes thật, hoặc `limits=VMLimits(...)` để siết ngân sách và giới hạn.

### `scoped_session_grant.json` — scoped actuator grants

Một tệp shape chỉ dùng để tài liệu hóa cho các grant khởi chạy session trung lập
backend. Nó **không** phải định nghĩa workflow và **không** được catalog nạp. Nó
cho thấy ba shape không chứa thông tin đăng nhập: một chính sách broker, phong bì
`grant_request` của actuator, và handle có thể lưu bên trong grant đã cấp.

```bash
python -c '
from hermes_workflows import (
    StaticPolicyGrantBroker, request_grant, resolve_grant, validate_grant,
)
broker = StaticPolicyGrantBroker(
    allowed_scope={"session.launch", "session.status"}, max_ttl_seconds=3600,
)
req = request_grant(
    scope=("session.launch", "session.status"), side_effect_class="session_launch",
    subject="work-context-abc", reason="launch a managed session",
    requested_by="issue_controller", ttl_seconds=1800,
)
decision = resolve_grant(broker, req)
print("granted:", decision.granted, "scope:", decision.grant.scope)
print("handle:", decision.grant.handle.to_dict())
print("reusable now:", validate_grant(decision.grant, action="session.status").ok)
'
```

Kết quả kỳ vọng: `granted: True`, một `handle` chỉ mang `session_id` /
`work_context_id` / `handle_ref` (không có bí mật), và `reusable now: True`. Một
grant bị từ chối, hết hạn, hoặc chứa thông tin đăng nhập sẽ fail-closed — xem
`DESIGN.md §1.5.1` và mục "Scoped actuator grants" trong README.

### `release_ops_resource_closeout.py` — resource finalizers

Ví dụ closeout release-ops chạy được cho loop controller và
`ResourceFinalizerRegistry`. Nó khai báo hai tài nguyên không chứa thông tin đăng
nhập và phân phối tên hành động finalizer do host sở hữu qua các handler thay thế
cục bộ, nên package này vẫn trung lập backend và không phụ thuộc.

Các host production đăng ký adapter riêng cho các chuỗi hành động mà họ sở hữu:

```python
from hermes_workflows import ResourceFinalizerRegistry

finalizers = ResourceFinalizerRegistry()
finalizers.register("ath.listener.retire", retire_listener)
finalizers.register("relay.automation_run.retire", retire_automation_run)
```

Chạy smoke không phụ thuộc:

```bash
PYTHONPATH=src python examples/release_ops_resource_closeout.py
```

Kết quả kỳ vọng: trạng thái kết thúc `converged` và hai kết quả finalizer thành
công. Ví dụ chỉ retire các bản ghi automation/listener đã khai báo; việc chấm dứt
session con hay tiến trình vẫn thuộc trách nhiệm của adapter host.

### Ghi chú

- Thay bằng fan-out Hermes thật bằng cách truyền `agent_runner=` cho `workflow_run`.
- Thay backend trạng thái run bằng cách truyền `registry=` (ví dụ: một store
  in-memory cho mỗi lần gọi, hoặc backend Kanban cắm được tùy chọn mô tả trong `DESIGN.md`).

---

## 🇬🇧 English

A tiny, end-to-end example for the `hermes_workflows` plugin.

### `hello.workflow.json`

A 2-step "hello" workflow that matches the contract's `workflow_def_format`:

1. **`greet`** (`agent` step) calls the `hermes.greeter` agent with
   `subject = $ref:inputs.name` and produces `{ "greeting": "<string>" }`.
2. **`shout`** (`agent` step) depends on `greet`, calls `hermes.uppercaser`
   with `text = $ref:greet.output.greeting`, and produces
   `{ "result": "<string>" }`.

The definition is pure JSON (stdlib `json` only — no YAML) and declares a
default-deny sandbox `policy` (`network: false`, `filesystem: false`). It is
never executed as code; the runtime interprets the validated AST and routes
all agent effects through the injected `AgentRunner`.

### Validate it

```bash
python -c '
import json
from hermes_workflows.primitives import workflow_validate
defn = json.load(open("examples/hello.workflow.json"))
res = workflow_validate(defn, source_path="examples/hello.workflow.json")
print("ok:", res.ok, "def_hash:", res.def_hash)
for d in res.errors + res.warnings:
    print(f"  [{d.severity}] {d.code} {d.pointer}: {d.message}")
'
```

Expected: `ok: True` with no errors. Every agent step declares an
`output_schema`, so there is no `W_NO_OUTPUT_SCHEMA` warning.

### Run it (default StubAgentRunner)

No live Hermes is required: `workflow_run` defaults to a deterministic
`StubAgentRunner` and the process-global in-memory run store.

```bash
python -c '
import json
from hermes_workflows.primitives import workflow_run, workflow_status
defn = json.load(open("examples/hello.workflow.json"))
handle = workflow_run(defn, inputs={"name": "world"})
print("run_id:", handle.run_id, "status:", handle.status)

status = workflow_status(handle.run_id)
print("final status:", status.status)
print("progress:", status.progress.completed, "/", status.progress.total)
for s in status.steps:
    print(f"  {s.step_id} [{s.kind}] -> {s.status}")
'
```

Expected: a terminal `succeeded` status with both `greet` and `shout` steps
recorded, and progress `2 / 2`.

The `run_id` follows the scheme `wf_<def_hash8>_<uuid12>`, so it sorts by
source definition and correlates back to the workflow via its `def_hash`.

### `hello_script.workflow.py` — subprocess script VM

A Python *script* counterpart to `hello.workflow.json`. Instead of a declarative
AST, it is deterministic orchestration code that runs in a sandboxed subprocess
behind a parent-owned RPC capability broker (see [DESIGN.md §5](../DESIGN.md)).
It is **not** loaded by the JSON template catalog (which only globs
`*.workflow.json`) and is **not** a model-facing tool.

```bash
python -c '
from hermes_workflows import workflow_validate_script, run_workflow_script
src = open("examples/hello_script.workflow.py").read()
print("validate ok:", workflow_validate_script(src).ok)
res = run_workflow_script(src, args={"name": "world"})
print("run ok:", res.ok, "value:", res.value)
print("calls:", [(c["method"], c["call_id"]) for c in res.calls])
'
```

Expected: `validate ok: True`, `run ok: True value: {"greeting": "hello, world",
"shout": "HELLO, WORLD"}`, and a journaled call list with stable, ascending call
ids. Pass `agent_runner=` to `run_workflow_script` to swap in a real Hermes
fan-out, or `limits=VMLimits(...)` to tighten budgets and caps.

### `scoped_session_grant.json` — scoped actuator grants

A documentation-only shape file for backend-neutral session-launch grants. It is
**not** a workflow definition and is **not** loaded by the catalog. It shows the
three credential-free shapes: a broker policy, the actuator's `grant_request`
envelope, and the persistable handle inside the issued grant.

```bash
python -c '
from hermes_workflows import (
    StaticPolicyGrantBroker, request_grant, resolve_grant, validate_grant,
)
broker = StaticPolicyGrantBroker(
    allowed_scope={"session.launch", "session.status"}, max_ttl_seconds=3600,
)
req = request_grant(
    scope=("session.launch", "session.status"), side_effect_class="session_launch",
    subject="work-context-abc", reason="launch a managed session",
    requested_by="issue_controller", ttl_seconds=1800,
)
decision = resolve_grant(broker, req)
print("granted:", decision.granted, "scope:", decision.grant.scope)
print("handle:", decision.grant.handle.to_dict())
print("reusable now:", validate_grant(decision.grant, action="session.status").ok)
'
```

Expected: `granted: True`, a `handle` carrying only `session_id` /
`work_context_id` / `handle_ref` (no secret), and `reusable now: True`. A denied,
expired, or credential-bearing grant fails closed instead — see
`DESIGN.md §1.5.1` and the README "Scoped actuator grants" section.

### `release_ops_resource_closeout.py` — resource finalizers

A runnable release-ops closeout example for the loop controller and
`ResourceFinalizerRegistry`. It declares two credential-free resources and dispatches
host-owned finalizer action names through local stand-in handlers, so this package
stays backend-neutral and dependency-free.

Production hosts register their own adapters for the action strings they own:

```python
from hermes_workflows import ResourceFinalizerRegistry

finalizers = ResourceFinalizerRegistry()
finalizers.register("ath.listener.retire", retire_listener)
finalizers.register("relay.automation_run.retire", retire_automation_run)
```

Run the zero-dependency smoke:

```bash
PYTHONPATH=src python examples/release_ops_resource_closeout.py
```

Expected: terminal `converged` state and two succeeded finalizer results. The
example only retires the declared automation/listener records; child-session or
process termination remains the responsibility of the host adapter.

### Notes

- Swap in a real Hermes fan-out by passing `agent_runner=` to `workflow_run`.
- Swap the run-status backend by passing `registry=` (e.g. an in-memory store
  per call, or the optional pluggable Kanban backend described in `DESIGN.md`).
