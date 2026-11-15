# Security Policy

**Tiếng Việt** | **English**

---

## 🇻🇳 Tiếng Việt

### Các phiên bản được hỗ trợ

| Phiên bản | Hỗ trợ |
| --- | --- |
| `0.1.x` | ✅ Được hỗ trợ |

Dòng phát hành `0.1.x` là alpha công khai: hữu ích cho thử nghiệm cục bộ và prototype adapter, **không** phải sandbox sản phẩm đã harden cho người dùng không tin tưởng tùy ý.

### Báo cáo lỗ hổng

**Đừng mở issue công khai cho lỗ hổng bảo mật.** Gửi báo cáo riêng tới:

- Email: [thanhan92f1@gmail.com](mailto:thanhan92f1@gmail.com)
- Hoặc liên hệ maintainers qua GitHub/GitLab private vulnerability reporting:
  - [GitHub](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/security)
  - [GitLab](https://gitlab.com/hitechcloudvn/hermes-plugin-dynamic-workflows)

Kèm theo: mô tả lỗ hổng, các bước tái hiện hoặc proof-of-concept, ảnh hưởng tiềm tàng, và bản sửa đề xuất (nếu có). Chúng tôi sẽ phản hồi trong vòng 7 ngày làm việc và phối hợp disclosure có trách nhiệm.

### Mô hình bảo mật (tóm tắt)

- Workflow định nghĩa JSON **không** có quyền mạng/filesystem trực tiếp (mặc định từ chối).
- Workflow script chạy trong subprocess có sandbox: môi trường đã làm sạch, builtins bị hạn chế, RPC capability broker do tiến trình cha sở hữu.
- Mọi capability đều đi qua allow-list; các side-effect thay đổi yêu cầu phê duyệt tường minh.
- Thông tin xác thực bị từ chối/che trong journal và kết quả.

Xem [DESIGN.md](DESIGN.md) để biết chi tiết đầy đủ.

---

## 🇬🇧 English

### Supported Versions

| Version | Supported |
| --- | --- |
| `0.1.x` | ✅ Supported |

The `0.1.x` line is a public alpha: useful for local experiments and adapter prototyping, **not** a hardened production sandbox for arbitrary untrusted users.

### Reporting a Vulnerability

**Do not open a public issue for security vulnerabilities.** Send a private report to:

- Email: [thanhan92f1@gmail.com](mailto:thanhan92f1@gmail.com)
- Or contact the maintainers via GitHub/GitLab private vulnerability reporting:
  - [GitHub](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/security)
  - [GitLab](https://gitlab.com/hitechcloudvn/hermes-plugin-dynamic-workflows)

Include: a description of the vulnerability, reproduction steps or a proof-of-concept, potential impact, and a proposed fix (if any). We will respond within 7 business days and coordinate responsible disclosure.

### Security Model (summary)

- JSON workflow definitions get **no** direct network/filesystem authority (default-deny).
- Workflow scripts run in a sandboxed subprocess: scrubbed environment, restricted builtins, parent-owned RPC capability broker.
- Everything goes through a capability allow-list; mutating side effects require explicit approval.
- Credentials are rejected/redacted in journals and results.

See [DESIGN.md](DESIGN.md) for full details.
