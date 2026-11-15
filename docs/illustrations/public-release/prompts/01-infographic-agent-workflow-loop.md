---
article: README.md
release: 0.1.0
illustration_type: infographic
style: minimal-flat technical editorial
palette: warm graphite, off-white, cyan, amber
aspect: 16:9
output: ../01-infographic-agent-workflow-loop.png
---

**Tiếng Việt** | **English**

---

## 🇻🇳 Tiếng Việt

Đây là prompt tạo ảnh cho hero của README. Khối lệnh tiếng Anh trong phần English là payload nguyên văn để đưa vào công cụ sinh ảnh; phần dưới đây là bản dịch để người đọc dễ theo dõi.

Tạo một infographic sản phẩm kỹ thuật sạch cho ảnh hero của README.

SUBJECT
Hermes Dynamic Workflows: biến các tác vụ agent chạy dài thành các workflow run có thể tiếp tục và kiểm tra được.

COMPOSITION
Khung ngang 16:9. Phong cách vector phẳng tối giản kiểu editorial. Nền trắng ngà với chữ graphite ấm, điểm nhấn cyan và amber dịu. Sơ đồ luồng từ trái sang phải với các thẻ bo góc và mũi tên mảnh. Không logo thương hiệu. Không linh vật. Không ảnh chụp màn hình. Không khối code.

ZONES
1. thẻ bên trái: "Trigger" với icon nhỏ cho webhook, operator, model
2. thẻ lớn ở giữa: "workflow" với ba chip xếp chồng: "validate", "run", "status"
3. thẻ dưới ở giữa: "Script VM" với các chip: "capability policy", "safe RPC"
4. thẻ trên bên phải: "Durable waits" với các chip: "task event", "webhook", "approval"
5. thẻ giữa bên phải: "Operator control" với các chip: "pause", "retry", "stop"
6. thẻ ngoài cùng bên phải: "Finalizers" với các chip: "cleanup", "audit"

MESSAGE
Một workflow run duy nhất sở hữu trạng thái. Sự kiện đánh thức nó. Operator có thể kiểm tra/điều khiển nó. Dọn dẹp xảy ra khi thoát.

LABEL RULES
Chỉ dùng các nhãn liệt kê ở trên. Giữ chữ lớn và dễ đọc. Không bịa thêm tên sản phẩm, số phiên bản, số issue, tên công ty, hoặc đoạn code.

MOOD
Infographic phát hành công khai bóng bẩy, đọc được ở chiều rộng README, bình tĩnh nhưng hấp dẫn, kỹ thuật mà không sến kiểu doanh nghiệp.

---

## 🇬🇧 English

Create a clean technical product infographic for a README hero image.

SUBJECT
Hermes Dynamic Workflows: turning long-running agent tasks into resumable, inspectable workflow runs.

COMPOSITION
Landscape 16:9. Minimal flat vector editorial style. Off-white background with warm graphite text, soft cyan and amber accents. A left-to-right flow diagram with rounded cards and thin arrows. No brand logos. No mascots. No screenshots. No code blocks.

ZONES
1. left card: "Trigger" with tiny icons for webhook, operator, model
2. center large card: "workflow" with three stacked chips: "validate", "run", "status"
3. lower center card: "Script VM" with chips: "capability policy", "safe RPC"
4. right upper card: "Durable waits" with chips: "task event", "webhook", "approval"
5. right middle card: "Operator control" with chips: "pause", "retry", "stop"
6. far right card: "Finalizers" with chips: "cleanup", "audit"

MESSAGE
A single workflow run owns state. Events wake it. Operators can inspect/control it. Cleanup happens on exit.

LABEL RULES
Use only the labels listed above. Keep text large and legible. Do not invent extra product names, version numbers, issue numbers, company names, or code snippets.

MOOD
Polished public-release infographic, readable at README width, calm but exciting, technical without being corporate sludge.
