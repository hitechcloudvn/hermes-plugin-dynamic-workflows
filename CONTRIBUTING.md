# Contributing

**Tiếng Việt** | **English**

---

## 🇻🇳 Tiếng Việt

Cảm ơn bạn quan tâm đến `hermes-plugin-dynamic-workflows`! Các đóng góp được chào đón qua issue và pull request trên GitHub hoặc GitLab.

- [GitHub](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows) · [GitLab](https://gitlab.com/hitechcloudvn/hermes-plugin-dynamic-workflows)

### Cách đóng góp

1. Fork repository và tạo một nhánh từ nhánh mặc định.
2. Giữ các thay đổi tập trung: một vấn đề / một lát triển khai mỗi pull request.
3. Thêm test cho mọi hành vi mới và sửa lỗi — bộ test phải xanh trước khi gửi.
4. Cập nhật README / docs song ngữ khi thay đổi hành vi hướng người dùng.
5. Mở pull request với mô tả rõ ràng về vấn đề và cách sửa.

### Phát triển cục bộ

Yêu cầu Python 3.11+ (CI kiểm thử trên 3.10–3.13; code phải parse được trên 3.10).

```bash
git clone https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows.git
cd hermes-plugin-dynamic-workflows
PYTHONPATH=src python -m pytest -q
```

Các kiểm tra khác:

```bash
python -m py_compile __init__.py src/hermes_workflows/__init__.py
python -m pytest -q
```

Không thêm phụ thuộc runtime: package lõi là pure Python stdlib. Các công cụ phát triển (pytest, build, twine) chỉ là dev dependencies.

### Nguyên tắc

- **Đừng đổi hành vi runtime** trừ khi issue yêu cầu; các chuỗi mà test khẳng định phải được cập nhật cùng lúc.
- **Song ngữ VN/EN**: mọi tài liệu hướng người dùng cần mục `## 🇻🇳 Tiếng Việt` và `## 🇬🇧 English` đầy đủ.
- **Bảo mật mặc định từ chối**: không nới lỏng sandbox, không thêm quyền mạng/filesystem ngầm.
- **Commit**: viết message rõ ràng; CI phải xanh.

### Báo lỗi và yêu cầu tính năng

Mở issue trên GitHub/GitLab với mô tả tái hiện được (steps, kỳ vọng, thực tế, phiên bản). Với lỗ hổng bảo mật, xem [SECURITY.md](SECURITY.md) — đừng mở issue công khai.

---

## 🇬🇧 English

Thanks for your interest in `hermes-plugin-dynamic-workflows`! Contributions are welcome via issues and pull requests on GitHub or GitLab.

- [GitHub](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows) · [GitLab](https://gitlab.com/hitechcloudvn/hermes-plugin-dynamic-workflows)

### How to contribute

1. Fork the repository and create a branch from the default branch.
2. Keep changes focused: one problem / one implementation slice per pull request.
3. Add tests for every new behavior and bug fix — the test suite must be green before you send the PR.
4. Update the bilingual README / docs when user-facing behavior changes.
5. Open a pull request with a clear description of the problem and the fix.

### Local development

Python 3.11+ required (CI tests on 3.10–3.13; code must parse on 3.10).

```bash
git clone https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows.git
cd hermes-plugin-dynamic-workflows
PYTHONPATH=src python -m pytest -q
```

Other checks:

```bash
python -m py_compile __init__.py src/hermes_workflows/__init__.py
python -m pytest -q
```

Do not add runtime dependencies: the core package is pure Python stdlib. Development tools (pytest, build, twine) are dev-only.

### Principles

- **Do not change runtime behavior** unless an issue asks for it; strings asserted by tests must be updated in the same change.
- **Bilingual VN/EN**: every user-facing document needs full `## 🇻🇳 Tiếng Việt` and `## 🇬🇧 English` sections.
- **Default-deny security**: do not loosen the sandbox, do not add implicit network/filesystem authority.
- **Commits**: write clear messages; CI must be green.

### Reporting bugs and requesting features

Open an issue on GitHub/GitLab with a reproducible description (steps, expected, actual, version). For security vulnerabilities, see [SECURITY.md](SECURITY.md) — do not open a public issue.
