<p align="center"><img src="images/banner-vi.png" alt="Hermes Dynamic Workflows"></p>

# Showcase: Hermes Dynamic Workflows

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Mô tả việc nhiều bước của agent bằng JSON, rồi chạy, tạm dừng và chạy tiếp trong Hermes.

Tải về: [PowerPoint](hermes-plugin-dynamic-workflows-vi.pptx) · [PDF](hermes-plugin-dynamic-workflows-vi.pdf)

## Việc của agent thường hỏng ở đâu

| Trước đây | Với dự án này |
| --- | --- |
| Timer đánh thức agent và nó lập kế hoạch lại từ đầu | Một lần chạy có các pha và điểm chờ được ghi rõ |
| "QA xong chưa?" chìm trong lịch sử chat | workflow_control status hiện từng bước |
| Tự động hoá do mô hình viết có quá nhiều quyền | Tác động thật phải qua capability được host duyệt |
| Phiên và listener tạm bị bỏ quên | Finalizer dọn dẹp sau khi thành công, lỗi hay hết giờ |

## Dùng được những gì

<img src="images/features-vi.png" alt="Workflow bằng JSON; Chờ được lâu; Điều khiển khi vận hành; Script dùng lại; Chính sách từng workflow; Finalizer">

## Hình ảnh thực tế

**Vòng lặp workflow của agent**

<img src="../../docs/illustrations/public-release/01-infographic-agent-workflow-loop.png" alt="Vòng lặp workflow của agent">

## Vòng đời một lần chạy

<img src="images/flow-vi.png" alt="Kiểm tra → Chạy → Chờ → Chạy tiếp → Kết thúc">

## Các module chính

| Thành phần | Nhiệm vụ |
| --- | --- |
| primitives.py | Hàm công khai và lớp bọc công cụ |
| runtime.py | Trình diễn giải workflow JSON |
| vm.py, vm_guest.py | Tiến trình con chạy script |
| events.py | Event broker cho các điểm chờ |
| capabilities.py | Tác động được duyệt và chính sách |
| controls.py, resources.py | Điều khiển vận hành và finalizer |
| examples/ | Workflow và script chạy được |

## Chạy thử

1. Clone kho và tạo liên kết vào thư mục plugins của Hermes
2. Khởi động lại Hermes rồi kiểm tra bằng hermes plugins list
3. Chạy examples/hello.workflow.json bằng đoạn mã trong README

```bash
git clone \
  https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows
cd hermes-plugin-dynamic-workflows

export HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"
mkdir -p "$HERMES_HOME/plugins"
ln -s "$PWD" "$HERMES_HOME/plugins/hermes-dynamic-workflows"

# restart Hermes, then
hermes plugins list
```

## Giới hạn của bản alpha

- **Không phải sandbox cho người lạ.** Chỉ dùng với workflow đáng tin; ranh giới chưa được gia cố
- **Runner mặc định chỉ mô phỏng.** StubAgentRunner để chạy demo; runner thật do host cung cấp
- **parallel mới là mô hình.** Việc gộp nhánh là tất định, chạy song song thật do adapter của host
- **Kho trạng thái cục bộ.** Nhiều máy dùng chung lần chạy thì cần adapter lưu trữ riêng

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hermes-plugin-dynamic-workflows-vi.pdf)
