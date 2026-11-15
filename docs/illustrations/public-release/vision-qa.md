# Vision QA — 01-infographic-agent-workflow-loop.png

**Tiếng Việt** | **English**

---

## 🇻🇳 Tiếng Việt

Được tạo bằng Hermes `image_generate` dùng OpenAI Codex `gpt-image-2-high`.

Kết quả QA:

- Khả năng đọc: tốt ở kích thước hero README; các nhãn chính và chip đọc được.
- Nhãn dự kiến: có mặt và viết đúng — Trigger, workflow, validate, run, status, Script VM, capability policy, safe RPC, Durable waits, task event, webhook, approval, Operator control, pause, retry, stop, Finalizers, cleanup, audit.
- Chữ ảo/lỗi chính tả: không quan sát thấy.
- Logo/bí mật/tên riêng tư: không quan sát thấy; icon là loại chung.
- Phù hợp ý tưởng: truyền đạt Trigger → workflow → Durable waits / Operator control → Finalizers, với Script VM như một sidecar có bảo vệ bên dưới workflow.

Lưu ý: ảnh sinh ra là dạng ngang nhưng 1536×1024 thay vì đúng tỷ lệ 16:9. Ảnh vẫn phù hợp với use case README.

---

## 🇬🇧 English

Generated with Hermes `image_generate` using OpenAI Codex `gpt-image-2-high`.

QA result:

- Legibility: good at README hero scale; major labels and chips are readable.
- Intended labels: present and spelled correctly — Trigger, workflow, validate, run, status, Script VM, capability policy, safe RPC, Durable waits, task event, webhook, approval, Operator control, pause, retry, stop, Finalizers, cleanup, audit.
- Text hallucinations/typos: none observed.
- Logos/secrets/private names: none observed; icons are generic.
- Concept fit: communicates Trigger → workflow → Durable waits / Operator control → Finalizers, with Script VM as a guarded sidecar below workflow.

Caveat: generated output is landscape but 1536×1024 rather than strict 16:9. It still fits the README use case.
