# Claude Code Dynamic Workflows — observations

**Tiếng Việt** | **English**

---

## 🇻🇳 Tiếng Việt

Những ghi chú này được rút ra từ quá trình dogfooding Claude Code `ultracode` trên repo này trong khi thiết kế một giải pháp tương đương cho Hermes. Đây là các quan sát thực nghiệm, không phải đặc tả chính thức. Hãy dùng tài liệu Claude chính thức để có các bảo đảm về API công khai:

- <https://code.claude.com/docs/en/workflows>
- <https://code.claude.com/docs/en/agent-sdk/typescript>

### Mô hình sản phẩm cấp cao

Claude Dynamic Workflows đưa việc điều phối ra khỏi lượt chat chính và chuyển vào một script workflow JavaScript được lưu lại. Script này điều phối các subagent, còn cuộc hội thoại chính vẫn tiếp tục phản hồi và nhận kết quả tổng hợp cuối cùng.

```mermaid
sequenceDiagram
  participant User
  participant Main as Main Claude Code TUI
  participant WF as Workflow tool/runtime
  participant JS as Generated JS script
  participant J as Journal/cache
  participant A as Workflow subagents

  User->>Main: ultracode: scaffold this repo
  Main->>WF: Workflow(script, name, phases)
  WF->>JS: persist + execute script
  JS->>A: agent("architect:contract", schema)
  A-->>J: result event keyed by v2 hash
  JS->>A: parallel([design, core, meta, tests])
  A-->>J: result events
  JS->>A: agent("verify:critic", schema)
  A-->>J: patch/result event
  J-->>WF: completed state
  WF-->>Main: consolidated JSON result
  Main->>User: summary + file writes/tests
```

### Hình dạng script

Script workflow được sinh ra bắt đầu với metadata dạng literal:

```js
export const meta = {
  name: 'hermes-plugin-scaffold',
  description: 'Design and scaffold the hermes-plugin-dynamic-workflows repo: contract -> generate -> verify',
  phases: [
    { title: 'Contract', detail: 'define API contract, file manifest, design decisions' },
    { title: 'Generate', detail: 'parallel: DESIGN.md, core package, meta files, tests+example' },
    { title: 'Verify', detail: 'consistency critic patches generated files against contract' },
  ],
}
```

Sau đó nó sử dụng các nguyên thủy điều phối:

```js
phase('Contract')
const contract = await agent(prompt, { label: 'architect:contract', schema: CONTRACT_SCHEMA })

phase('Generate')
const gens = await parallel([
  () => agent(designPrompt, { label: 'gen:design', schema: FILES_SCHEMA }),
  () => agent(corePrompt, { label: 'gen:core', schema: FILES_SCHEMA }),
  () => agent(metaPrompt, { label: 'gen:meta', schema: FILES_SCHEMA }),
  () => agent(testsPrompt, { label: 'gen:tests', schema: FILES_SCHEMA }),
])

phase('Verify')
const critic = await agent(criticPrompt, { label: 'verify:critic', schema: FILES_SCHEMA })
```

Mẫu thiết kế then chốt: **script xác định, agent không xác định** (deterministic script, nondeterministic agents). Script mô tả DAG và luồng dữ liệu; agent cung cấp phán đoán và công việc. Đó chính là ranh giới mà Hermes nên sao chép.

### Các artifact runtime quan sát được

Các script `ultracode` tùy biến không nhất thiết được lưu vào repo. Trong lần chạy này, script nằm dưới trạng thái phiên theo từng project của Claude:

```text
~/.claude/projects/<project-slug>/<session-id>/workflows/scripts/<workflow-name>-<run-id>.js
```

Trạng thái runtime của workflow nằm dưới:

```text
~/.claude/projects/<project-slug>/<session-id>/subagents/workflows/<run-id>/
├── journal.jsonl
├── agent-<id>.jsonl
├── agent-<id>.meta.json
├── ...
```

Journal chứa các sự kiện gọn dạng như:

```json
{"type":"started","agentId":"a112...","key":"v2:<hash>"}
{"type":"result","agentId":"a112...","key":"v2:<hash>","result":{...}}
```

Các tệp `.meta.json` quan sát được trong lần chạy này rất nhỏ và chỉ xác định loại subagent:

```json
{"agentType":"workflow-subagent"}
```

Bản ghi chi tiết nằm trong `agent-<id>.jsonl`; kết quả tổng hợp cũng được Claude Code ghi ra một tệp JSON đầu ra task.

### Topologi chạy quan sát được

```mermaid
flowchart TD
  C[Contract phase] --> A[architect:contract]
  A --> G[Generate phase]
  G --> D[gen:design]
  G --> Core[gen:core]
  G --> M[gen:meta]
  G --> T[gen:tests]
  D --> Bundle[allFiles bundle]
  Core --> Bundle
  M --> Bundle
  T --> Bundle
  Bundle --> V[Verify phase]
  V --> Critic[verify:critic]
  Critic --> Final[patched file map + summary]
```

Lần chạy thực tế gồm:

- 6 workflow subagent
- 3 phase: Contract → Generate → Verify
- 4 generator chạy song song trong phase Generate
- một consistency critic cuối cùng
- đối tượng trả về cuối cùng gồm tên package, danh sách nguyên thủy, các quyết định thiết kế, định dạng workflow và nội dung tệp

### Ngữ nghĩa thực thi cần sao chép vào Hermes

```mermaid
flowchart LR
  Script[workflow script / definition] --> Validate[validate metadata + policy]
  Validate --> Store[create run + journal]
  Store --> Agent[agent primitive]
  Store --> Parallel[parallel primitive]
  Store --> Pipeline[pipeline primitive]
  Store --> Phase[phase primitive]
  Agent --> Result[structured result]
  Parallel --> Result
  Pipeline --> Result
  Phase --> Result
  Result --> Journal[append result event]
  Journal --> Resume[future resume/replay]
```

Cách diễn giải khuyến nghị cho Hermes:

1. Script workflow chỉ nên điều phối. Chúng không được có shell, filesystem, network, import, env của tiến trình, đồng hồ hay nguồn ngẫu nhiên trực tiếp.
2. Các agent con thực hiện công việc thật dưới quyền công cụ Hermes thông thường.
3. Đầu ra có cấu trúc của agent cần được xác thực theo schema trước khi các bước phía sau có thể sử dụng.
4. Ghi journal mọi chuyển tiếp bước để status, replay và resume trở nên khả thi.
5. Giữ một backend cục bộ nhẹ, nhưng cho phép backend Kanban cho các workflow kỹ thuật cần bền vững.

### Những điều không nên sao chép mù quáng

- Đừng biến code do model viết tùy tiện thành runtime đáng tin. Script là kế hoạch/harness, không phải ranh giới phân quyền.
- Đừng biến toàn bộ tính năng thành các template Kanban. Kanban là lựa chọn backend bền vững; giá trị cốt lõi là điều phối do script dẫn dắt bên ngoài ngữ cảnh chat.
- Đừng làm ngập cuộc hội thoại chính bằng mọi bản ghi của từng subagent. Hãy lưu artifact trung gian và trả về tóm tắt/kết quả gọn.
- Đừng mặc định `parallel` nghĩa là fanout vô hạn an toàn. Claude có tài liệu giới hạn; Hermes cần `max_parallel` tường minh, hạn ngạch run và khả năng hủy do operator nhìn thấy.

### Ánh xạ sang nguyên mẫu này

| Claude Dynamic Workflows | Repo này |
| --- | --- |
| JS script với `meta` | hiện tại là định nghĩa workflow JSON khai báo |
| `agent(...)` | `kind: "agent"` |
| `parallel([...])` | `kind: "parallel"` |
| `pipeline(...)` / luồng không barrier | các bước có thứ tự cấp cao nhất + nối `$ref` |
| `phase(...)` | `kind: "phase"` barrier tường minh |
| journal/cache | khung xương `RunStore` + `RunStatus` |
| workflow subagent | ranh giới `AgentRunner` được tiêm vào |
| trạng thái script/run đã lưu | durable store / backend Kanban trong tương lai |

---

## 🇬🇧 English

These notes are from dogfooding Claude Code `ultracode` against this repo while designing a
Hermes analogue. They are empirical observations, not an official spec. Use the official Claude docs
for public API guarantees:

- <https://code.claude.com/docs/en/workflows>
- <https://code.claude.com/docs/en/agent-sdk/typescript>

### High-level product model

Claude Dynamic Workflows move orchestration out of the main chat turn and into a saved JavaScript
workflow script. The script coordinates subagents, while the main conversation stays responsive and
receives the final consolidated result.

```mermaid
sequenceDiagram
  participant User
  participant Main as Main Claude Code TUI
  participant WF as Workflow tool/runtime
  participant JS as Generated JS script
  participant J as Journal/cache
  participant A as Workflow subagents

  User->>Main: ultracode: scaffold this repo
  Main->>WF: Workflow(script, name, phases)
  WF->>JS: persist + execute script
  JS->>A: agent("architect:contract", schema)
  A-->>J: result event keyed by v2 hash
  JS->>A: parallel([design, core, meta, tests])
  A-->>J: result events
  JS->>A: agent("verify:critic", schema)
  A-->>J: patch/result event
  J-->>WF: completed state
  WF-->>Main: consolidated JSON result
  Main->>User: summary + file writes/tests
```

### Script shape

The generated workflow script starts with literal metadata:

```js
export const meta = {
  name: 'hermes-plugin-scaffold',
  description: 'Design and scaffold the hermes-plugin-dynamic-workflows repo: contract -> generate -> verify',
  phases: [
    { title: 'Contract', detail: 'define API contract, file manifest, design decisions' },
    { title: 'Generate', detail: 'parallel: DESIGN.md, core package, meta files, tests+example' },
    { title: 'Verify', detail: 'consistency critic patches generated files against contract' },
  ],
}
```

Then it uses orchestration primitives:

```js
phase('Contract')
const contract = await agent(prompt, { label: 'architect:contract', schema: CONTRACT_SCHEMA })

phase('Generate')
const gens = await parallel([
  () => agent(designPrompt, { label: 'gen:design', schema: FILES_SCHEMA }),
  () => agent(corePrompt, { label: 'gen:core', schema: FILES_SCHEMA }),
  () => agent(metaPrompt, { label: 'gen:meta', schema: FILES_SCHEMA }),
  () => agent(testsPrompt, { label: 'gen:tests', schema: FILES_SCHEMA }),
])

phase('Verify')
const critic = await agent(criticPrompt, { label: 'verify:critic', schema: FILES_SCHEMA })
```

The key design pattern: **deterministic script, nondeterministic agents**. The script describes the
DAG and data flow; agents provide judgment/work. That is exactly the split Hermes should copy.

### Runtime artifacts observed

Ad-hoc `ultracode` scripts are not necessarily saved into the repo. In this run the script lived under
Claude's per-project session state:

```text
~/.claude/projects/<project-slug>/<session-id>/workflows/scripts/<workflow-name>-<run-id>.js
```

Workflow runtime state lived under:

```text
~/.claude/projects/<project-slug>/<session-id>/subagents/workflows/<run-id>/
├── journal.jsonl
├── agent-<id>.jsonl
├── agent-<id>.meta.json
├── ...
```

The journal contained compact events like:

```json
{"type":"started","agentId":"a112...","key":"v2:<hash>"}
{"type":"result","agentId":"a112...","key":"v2:<hash>","result":{...}}
```

The `.meta.json` files observed in this run were tiny and only identified the subagent type:

```json
{"agentType":"workflow-subagent"}
```

The detailed transcript lived in `agent-<id>.jsonl`; the aggregate result was also written to a task
output JSON file by Claude Code.

### Run topology observed

```mermaid
flowchart TD
  C[Contract phase] --> A[architect:contract]
  A --> G[Generate phase]
  G --> D[gen:design]
  G --> Core[gen:core]
  G --> M[gen:meta]
  G --> T[gen:tests]
  D --> Bundle[allFiles bundle]
  Core --> Bundle
  M --> Bundle
  T --> Bundle
  Bundle --> V[Verify phase]
  V --> Critic[verify:critic]
  Critic --> Final[patched file map + summary]
```

The actual run was:

- 6 workflow subagents
- 3 phases: Contract → Generate → Verify
- 4 parallel generators in the Generate phase
- one final consistency critic
- final returned object included package name, primitive list, design decisions, workflow format, and file contents

### Execution semantics to copy into Hermes

```mermaid
flowchart LR
  Script[workflow script / definition] --> Validate[validate metadata + policy]
  Validate --> Store[create run + journal]
  Store --> Agent[agent primitive]
  Store --> Parallel[parallel primitive]
  Store --> Pipeline[pipeline primitive]
  Store --> Phase[phase primitive]
  Agent --> Result[structured result]
  Parallel --> Result
  Pipeline --> Result
  Phase --> Result
  Result --> Journal[append result event]
  Journal --> Resume[future resume/replay]
```

Recommended Hermes interpretation:

1. Workflow scripts should coordinate only. They should not get direct shell, filesystem, network,
   imports, process env, clock, or randomness.
2. Child agents perform real work under normal Hermes tool permissions.
3. Structured agent output should be schema-validated before downstream steps can consume it.
4. Journal every step transition so status, replay, and resume become possible.
5. Preserve a lightweight local backend, but allow a Kanban backend for durable engineering workflows.

### What not to copy blindly

- Do not make arbitrary model-written code a trusted runtime. The script is a plan/harness, not a
  permission boundary.
- Do not turn the whole feature into Kanban templates. Kanban is the durable backend option; the core
  value is script-led orchestration outside chat context.
- Do not flood the main conversation with every subagent transcript. Store intermediate artifacts and
  return compact summaries/results.
- Do not assume `parallel` means safe unbounded fanout. Claude documents limits; Hermes needs explicit
  `max_parallel`, run quotas, and operator-visible cancellation.

### Mapping to this prototype

| Claude Dynamic Workflows | This repo |
| --- | --- |
| JS script with `meta` | declarative JSON workflow definition for now |
| `agent(...)` | `kind: "agent"` |
| `parallel([...])` | `kind: "parallel"` |
| `pipeline(...)` / no-barrier flow | top-level ordered steps + `$ref` wiring |
| `phase(...)` | `kind: "phase"` explicit barrier |
| journal/cache | `RunStore` + `RunStatus` skeleton |
| workflow subagents | injected `AgentRunner` boundary |
| saved script/run state | future durable store / Kanban backend |
