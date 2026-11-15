# Changelog

**Tiếng Việt** | **English**

---

## 🇻🇳 Tiếng Việt

Dự án này dùng [Semantic Versioning](https://semver.org/) bắt đầu từ `0.1.0`.

### [0.1.0] - chưa phát hành

Dòng alpha công khai đầu tiên của `hermes-plugin-dynamic-workflows`.

#### Đã thêm

- Facade công cụ `workflow` duy nhất hướng model cho các thao tác validate/run/status/catalog/script.
- Runtime workflow JSON khai báo với các bước `agent`, `kanban_agent`, `if`, `parallel`, `pipeline`, và `phase`.
- Độ bền run do tiến trình cha sở hữu qua snapshot và journal gọn.
- VM workflow script chạy subprocess với builtins bị hạn chế, môi trường đã làm sạch, output bị chặn, và RPC capability broker do tiến trình cha sở hữu.
- Registry/chính sách capability do host sở hữu với các lớp side-effect, approval id, từ chối/che thông tin xác thực, và metadata replay/idempotency.
- Event broker workflow trung lập với backend cho các lần chờ sự kiện webhook/task bền vững mà không có điều khiển pha do polling sở hữu.
- Catalog script harness đã lưu có phiên bản.
- Bộ điều khiển vòng lặp feedback với sensor, actuator, brake, wait, approval, scoped session grant, và resource finalizer.
- Bề mặt điều khiển/status cho pause/resume/stop/task_stop/retry intent và kiểm tra wait bị chặn.
- Viết lại README landing-page công khai, ví dụ, và asset infographic kiểu Baoyu cho dòng phát hành `0.1.0`.

#### Giới hạn đã biết

- Alpha công khai: hữu ích cho các thử nghiệm Hermes/plugin cục bộ và prototype adapter, không phải sandbox sản phẩm đã harden cho người dùng không tin tưởng tùy ý.
- Runtime lõi không phụ thuộc và trung lập với backend; các tích hợp gateway, task-board, CI, hoặc session-control thật phải do adapter host cung cấp.
- Workflow JSON khai báo không thực thi code sinh ra. Script harness chỉ chạy qua VM subprocess và ranh giới capability do tiến trình cha sở hữu.
- Độ bền sự kiện định hướng store cục bộ; các triển khai sản phẩm đa-host nên cung cấp một adapter store/notifier dùng chung.

---

## 🇬🇧 English

This project uses [Semantic Versioning](https://semver.org/) starting at `0.1.0`.

### [0.1.0] - unreleased

First public alpha release line for `hermes-plugin-dynamic-workflows`.

#### Added

- Single model-facing `workflow` tool facade for validate/run/status/catalog/script operations.
- Declarative JSON workflow runtime with `agent`, `kanban_agent`, `if`, `parallel`, `pipeline`, and `phase` steps.
- Parent-owned run persistence via snapshots and compact journals.
- Subprocess workflow-script VM with restricted builtins, scrubbed environment, bounded output, and parent-owned RPC capability broker.
- Host-owned capability registry/policy with side-effect classes, approval ids, credential rejection/redaction, and replay/idempotency metadata.
- Backend-neutral workflow event broker for durable webhook/task event waits without polling-owned phase control.
- Versioned saved script harness catalog.
- Feedback loop controller with sensors, actuators, brakes, waits, approvals, scoped session grants, and resource finalizers.
- Operator control/status surface for pause/resume/stop/task_stop/retry intent and blocked-wait inspection.
- Public README landing-page rewrite, examples, and Baoyu-style infographic asset for the `0.1.0` release line.

#### Known limits

- Public alpha: useful for local Hermes/plugin experiments and adapter prototyping, not a hardened production sandbox for arbitrary untrusted users.
- The core runtime is dependency-free and backend-neutral; real gateway, task-board, CI, or session-control integrations must be supplied by host adapters.
- Declarative JSON workflows do not execute generated code. Script harnesses run only through the subprocess VM and parent-owned capability boundary.
- Event durability is local-store oriented; multi-host production deployments should provide a shared store/notifier adapter.
