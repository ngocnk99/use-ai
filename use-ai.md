---
# 🤖 Quy trình xây dựng project bằng AI
---

# 🧩 BƯỚC 1: Xác định yêu cầu

Cần xác định rõ:

- Công nghệ sử dụng (NestJS, React, Socket, PostgreSQL, Redis...)
- Chức năng cụ thể
- Yêu cầu bảo mật
- Số lượng người dùng
- Tốc độ xử lý
- Kiến trúc mong muốn

Càng chi tiết càng tốt.

---

# 🔍 BƯỚC 2: Tìm instruction file phù hợp và các plugin đi kèm (nếu cần)

Xem chi tiết:
👉 [instructions-skills.md](./instructions-skills.md)

Ví dụ:

- `CLAUDE.md` (./CLAUDE.md)

---

Mẹo tối ưu

Luôn chọn instruction phù hợp với stack

Không dùng instruction chung chung

Kết hợp nhiều instruction file nếu cần

# 📄 BƯỚC 3: Xây dựng system_requirements.md

Sử dụng AI (Claude là lựa chọn tốt nhất cho bước này).

Yêu cầu AI tạo file `system_requirements.md`.

Bạn cung cấp:

- Công nghệ sử dụng
- Mô tả chức năng
- Ảnh minh họa (nếu có)

Xem ví dụ ảnh:

- ![request1](./request_ai1.png)
- ![request2](./request_ai2.png)

AI sẽ sinh ra:

- 👉 `system_requirements.md` (./system_requirements.md)

Ảnh minh họa output:

- ![system_output](./system_requirement_output.png)

---

# 🚀 BƯỚC 4: Xây dựng project bằng AI

Khuyến nghị sử dụng:

- Claude extension trong VS Code
- Cursor IDE
- Claude CLI
- Antigravity

Sử dụng:

- `CLAUDE.md`
- `AGENTS.md` / `SYSTEM.md`
- `system_requirements.md`

Kết hợp với mô tả ngắn gọn dự án.

AI sẽ:

- Generate folder structure
- Viết code
- Cấu hình project
- Viết API
- Tạo database schema
- Viết tài liệu
  Ví dụ ảnh minh họa:

- ![use1](./use_ai1.png)
- ![use2](./use_ai2.png)
- ![use3](./use_ai3.png)

---

# 🧪 BƯỚC 5: Kiểm thử bằng AI

Yêu cầu AI:

- Viết unit test
- Mock API
- Test performance
- Kiểm tra security
- Validate edge cases

- ![use4](./use_ai4.png)

---

# 🔁 BƯỚC 6: Lặp lại & cải tiến

Sau khi AI test:

- Bạn test lại thủ công
- Nếu có lỗi → request AI fix
- Nếu thiếu chức năng → bổ sung yêu cầu
- Nếu cần tối ưu → yêu cầu refactor

Lặp lại cho đến khi hoàn thiện.

---

# 🎯 Kết luận

Muốn AI build project tốt cần:

1. Instruction file chuẩn
2. System requirements rõ ràng
3. Yêu cầu cụ thể, chi tiết
4. Quy trình lặp & kiểm thử

AI không thay thế developer.
AI là một Senior Engineer cực nhanh nếu bạn biết cách hướng dẫn đúng.
