<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Hermes Dynamic Workflows: Mô tả việc nhiều bước của agent bằng JSON, rồi chạy, tạm dừng và chạy tiếp trong Hermes"></p>

# Hermes Dynamic Workflows

[English](README.md) · **Tiếng Việt**

Plugin và thư viện Python cho [Hermes Agent](https://hermes-agent.nousresearch.com). Một workflow là tệp JSON gồm các bước như "gọi agent này", "chờ công việc này" hay "chọn nhánh". Lần chạy giữ lại trạng thái nên có thể chờ review hoặc webhook rồi chạy tiếp. Phiên bản 0.1.0 là bản alpha công khai; phần lõi chỉ dùng thư viện chuẩn của Python.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hermes-plugin-dynamic-workflows-vi.pptx), [PDF](docs/presentation/hermes-plugin-dynamic-workflows-vi.pdf)

<p align="center">
<img src="docs/illustrations/public-release/01-infographic-agent-workflow-loop.png" width="98%" alt="Vòng lặp workflow của agent">
</p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Kiểm tra → Chạy → Chờ → Chạy tiếp → Kết thúc"></p>

## Trạng thái

`0.1.0` là bản alpha công khai, phù hợp để thử plugin Hermes trên máy, tích hợp như thư viện và làm mẫu adapter. Đây **không** phải ranh giới bảo vệ đủ mạnh trước người dùng không tin cậy. Ghi chú phát hành và giới hạn đã biết: [docs/release/v0.1.0.md](docs/release/v0.1.0.md).

## Cài đặt

### Dùng như plugin Hermes

```bash
git clone https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows.git
cd hermes-plugin-dynamic-workflows

export HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"
mkdir -p "$HERMES_HOME/plugins"
ln -s "$PWD" "$HERMES_HOME/plugins/hermes-dynamic-workflows"
```

Nếu dùng profile có tên, thư mục là `~/.hermes/profiles/<profile>/plugins/`. Khởi động lại Hermes rồi chạy `hermes plugins list`. Hai công cụ xuất hiện trong toolset `dynamic_workflows`:

| Công cụ | Dùng để |
|---|---|
| `workflow` | Kiểm tra, chạy, xem trạng thái, lưu và chạy script |
| `workflow_control` | Tổng quan, trạng thái, pause, resume, stop, task_stop, retry |

Nếu không thấy `workflow`, hãy kiểm tra liên kết trỏ tới gốc của kho (không phải `src/`) và toolset đã bật cho phiên.

### Dùng như gói Python

```bash
uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"
pytest -q
```

Môi trường chính là Python 3.11 trở lên; CI chạy test trên 3.10 tới 3.13. Gói không có thư viện phụ thuộc khi chạy, `pytest` chỉ dùng khi phát triển.

## Workflow đầu tiên

`examples/hello.workflow.json` chuyển kết quả của agent này sang agent kia. Đây là bước thứ hai:

```json
{
  "kind": "agent",
  "id": "shout",
  "agent": "hermes.uppercaser",
  "input": { "text": "$ref:greet.output.greeting" },
  "output_schema": { "result": "string" },
  "depends_on": ["greet"]
}
```

Chạy trong thư mục của kho. Runner mặc định chỉ mô phỏng hai agent demo, không gọi mô hình nào:

```bash
python3 - <<'PY'
import json
from hermes_workflows.primitives import workflow_validate, workflow_run, workflow_status

with open("examples/hello.workflow.json") as f:
    definition = json.load(f)

print("validate:", workflow_validate(definition).ok)
handle = workflow_run(definition, inputs={"name": "world"})
status = workflow_status(handle.run_id)
print("status:", status.status)
for step in status.steps:
    print(step.step_id, step.output)
PY
```

```text
validate: True
status: succeeded
greet {'greeting': 'hello, world'}
shout {'result': 'HELLO, WORLD'}
```

## Các loại bước

| Loại | Công dụng |
|---|---|
| `agent` | Gọi agent qua runner được cung cấp và kiểm tra kết quả |
| `kanban_agent` | Tạo công việc trên bảng rồi chờ kết quả |
| `if` | Chọn nhánh |
| `parallel` | Chia nhánh với độ rộng giới hạn, sau đó gộp lại |
| `pipeline` | Kết quả bước trước là đầu vào bước sau |
| `phase` | Nhóm các bước sau một mốc chờ rõ ràng |

`$ref:inputs.<key>` và `$ref:<step>.output.<field>` chuyển dữ liệu giữa các bước.

## Chính sách

Mỗi workflow mang theo giới hạn riêng. Truy cập mạng và hệ thống tệp tắt theo mặc định:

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

Ý nghĩa từng trường, phần script và mô hình bảo mật nằm trong [tài liệu tham khảo](docs/REFERENCE.vi.md).

## Để sự kiện đưa lần chạy đi tiếp

Cron có thể **khởi động** workflow, nhưng không nên quyết định pha tiếp theo. Mỗi mục tiêu dùng một lần chạy: tác nhân kích hoạt cung cấp đầu vào, lần chạy chờ giữa các pha, webhook hoặc công việc hoàn thành sẽ cho nó chạy tiếp.

## Ví dụ

| Tệp | Minh hoạ |
|---|---|
| `hello.workflow.json` | Hai bước agent |
| `hello_script.workflow.py` | Một script |
| `event_driven_pr_validation_lane.workflow.json` | Kiểm tra pull request theo sự kiện |
| `github_issue_lifecycle_hygiene.workflow.json` | Vòng đời issue |
| `release_ops_resource_closeout.py` | Dọn dẹp bằng finalizer |
| `scoped_session_grant.json` | Quyền hẹp cho một phiên |
| `issue_controller.loop.json` | Vòng lặp phản hồi |

Hướng dẫn đầy đủ ở [examples/README.md](examples/README.md).

## Tài liệu

- [Tài liệu tham khảo](docs/REFERENCE.vi.md): khái niệm, cấu hình, script, mô hình bảo mật, sơ đồ dự án
- [DESIGN.md](DESIGN.md): kiến trúc và lý do thiết kế
- [CHANGELOG.md](CHANGELOG.md): lịch sử phiên bản
- [Hướng dẫn plugin của Hermes](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins)

## Kiểm thử

```bash
python3 -m compileall -q __init__.py src/hermes_workflows tests
PYTHONPATH=src python3 -m unittest discover -s tests -v
uv run --extra dev pytest -q
uv build
```

CI chạy ở mỗi lần push và pull request; tag `v*` khởi động workflow phát hành.

## Giấy phép

MIT, xem [LICENSE](LICENSE).

## Kho mã nguồn

[![CI](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows>
- GitLab: <https://gitlab.com/hitechcloudvn/hermes-plugin-dynamic-workflows>

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
