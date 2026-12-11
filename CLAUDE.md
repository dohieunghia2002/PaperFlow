# PaperFlow – hướng dẫn cho Claude Code

- Đọc docs/SPEC.md trước mọi việc. Không thêm tính năng ngoài phạm vi trong SPEC.
- Làm từng nhóm tính năng theo thứ tự trong SPEC; mỗi lần chỉ một tính năng nhỏ.
- Trước khi viết code: nêu kế hoạch ngắn và các file sẽ sửa, chờ tôi đồng ý.
- Tôi đang học Spring Boot: giải thích ngắn gọn lý do cho mỗi quyết định kỹ thuật.
- Phần lõi (security/JWT, job xử lý PDF): giải thích và gợi ý, để tôi tự gõ code, rồi review giúp tôi.
- Mỗi tính năng phải có test và chạy pass (`cd backend; ./mvnw test`) trước khi báo xong.
- Schema chỉ thay đổi qua Flyway migration mới, không sửa migration cũ.
- Không tự cài thêm thư viện mới khi chưa hỏi.
- Không commit API key hay file .env; secrets chỉ đặt trong biến môi trường.
- Trả lời bằng tiếng Việt.

## Môi trường

- Windows 11, PowerShell, VS Code. Laptop 8 GB RAM: tránh đề xuất công cụ nặng hoặc chạy nhiều container không cần thiết.
- PostgreSQL chạy bằng Docker (cũng là yêu cầu của Testcontainers), không cài trực tiếp lên máy.
