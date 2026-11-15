---
article: README.md
release: 0.1.0
illustration_type: infographic
style: minimal-flat technical editorial
palette: warm graphite with soft cyan and amber accents
---

# Baoyu analysis — public release infographic

**Tiếng Việt** | **English**

---

## 🇻🇳 Tiếng Việt

### Loại nội dung

Trang landing kỹ thuật/sản phẩm cho một plugin Hermes Agent alpha công khai.

### Mục đích

Trực quan hóa thông tin: giải thích vì sao Dynamic Workflows tồn tại và nó nằm ở đâu trong bức tranh, mà không biến README thành một bức tường bullet triển khai.

### Luận điểm cốt lõi

1. Dynamic Workflows biến công việc agent chạy dài thành các run tường minh thay vì để timer phải khám phá lại trạng thái.
2. Bề mặt công khai là một công cụ soạn thảo `workflow` cộng với một công cụ vận hành `workflow_control`.
3. Runtime hỗ trợ các bước JSON khai báo và harness script Python có bảo vệ.
4. Các hiệu ứng đi qua ranh giới do tiến trình cha sở hữu: agent runner, wait trên task board, chính sách capability, event broker, điều khiển và finalizer.
5. `0.1.0` là alpha công khai: hữu ích cho thử nghiệm và làm nguyên mẫu adapter, chưa phải sandbox đã được gia cố cho code không tin cậy.

### Vị trí minh họa

Đầu README sau khối elevator pitch.

### Chiến lược thị giác

Một infographic ngang thể hiện một run đi từ trigger đến lõi workflow rồi đến các wait/sự kiện bền vững, điều khiển operator, finalizer. Giữ nhãn ngắn và cụ thể để chữ sinh ra dễ đọc; tránh ảnh chụp màn hình, logo, tên workflow riêng tư, hoặc số issue.

---

## 🇬🇧 English

### Content type

Technical/product landing page for a public alpha Hermes Agent plugin.

### Purpose

Information visualization: explain why Dynamic Workflows exists and where it fits without turning the README into a wall of implementation bullets.

### Core arguments

1. Dynamic Workflows turns long-running agent work into explicit runs instead of timer rediscovery.
2. The public surface is a `workflow` authoring tool plus a `workflow_control` operator tool.
3. The runtime supports declarative JSON steps and guarded Python script harnesses.
4. Effects cross parent-owned boundaries: agent runners, task-board waits, capability policies, event broker, controls, and finalizers.
5. `0.1.0` is a public alpha: useful for experiments and adapter prototyping, not a hardened untrusted-code sandbox.

### Illustration position

Top of README after the elevator pitch block.

### Visual strategy

One landscape infographic showing a single run moving from trigger to workflow core to durable waits/events/operator controls/finalizers. Keep labels short and concrete so generated text is legible; avoid screenshots, logos, private workflow names, or issue numbers.
