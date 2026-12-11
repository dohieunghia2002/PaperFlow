# PaperFlow — Tài liệu đặc tả dự án

> Bản Markdown của `dac-ta-du-an.pdf` (7/12/2026). Khi đặc tả thay đổi, sửa file này.

## Tổng quan

PaperFlow là thư viện bài báo cá nhân cho học viên cao học và nhà nghiên cứu: lưu bài báo, gắn tag, đọc PDF, ghi chú ý chính, tìm lại nhanh, và để AI tóm tắt nội dung.

- **Vấn đề:** khi đọc tài liệu, bài báo, PDF và ghi chú nằm rải rác ở thư mục, Excel và nhiều file riêng lẻ, nên rất khó tìm lại.
- **Người dùng chính:** học viên cao học và nghiên cứu viên đang làm literature review. Tác giả dự án là người dùng đầu tiên.
- **Mục tiêu nghề nghiệp:** project chính trong CV khi ứng tuyển vị trí Java Backend Developer / Full-stack Developer. Thông điệp: "Java Backend Developer có khả năng tích hợp AI".
- **Điểm nhấn kỹ thuật:** xử lý PDF bằng job bất đồng bộ có trạng thái và retry, kèm bước người dùng kiểm tra kết quả AI.
- **Ràng buộc:** làm một mình, khoảng 3 giờ laptop mỗi ngày, mục tiêu hoàn thành bản đầu trong khoảng 3–4 tháng (13–16 tuần).

## Tech stack và kiến trúc

PaperFlow là một ứng dụng Spring Boot duy nhất (monolith), không tách microservice; phần xử lý PDF chạy nền trong cùng ứng dụng.

```mermaid
flowchart TB
    FE["React + TypeScript"] -->|"HTTP / JSON + JWT"| API
    subgraph SB["Spring Boot"]
        API["REST API"] -->|tạo job| W["Job worker"]
    end
    API --> CR["Crossref API<br/>metadata theo DOI"]
    W --> LLM["LLM API<br/>tóm tắt, trích xuất"]
    subgraph VOL["Docker volume"]
        DB[("PostgreSQL")]
        PDF["Thư mục PDF"]
    end
    API --> VOL
    W --> VOL
```

REST API nhận yêu cầu từ React và gọi Crossref khi nhập DOI; khi có PDF mới, nó tạo job để Job worker tách text và gọi LLM. Cả hai cùng đọc ghi PostgreSQL và thư mục PDF.

| Lớp | Công nghệ |
|---|---|
| Backend | Java 21, Spring Boot bản ổn định mới nhất trên start.spring.io (Web, Security, Data JPA, Validation), Flyway |
| Cơ sở dữ liệu | PostgreSQL (full-text search bằng tsvector) |
| Xử lý PDF | Apache PDFBox để tách text |
| Job nền | Bảng `processing_jobs` + worker dùng `@Scheduled`, không cần message broker |
| AI | Gọi LLM API qua HTTP client của Spring; API key đặt trong biến môi trường |
| Frontend | React + TypeScript (Vite), React Router, TanStack Query, react-pdf |
| Kiểm thử | JUnit 5, Mockito, Testcontainers |
| Triển khai | Docker Compose; GitHub Actions chạy build + test |

## Tính năng

Bản MVP gồm 6 nhóm tính năng, làm theo đúng thứ tự dưới đây; mỗi nhóm phải chạy được trọn vẹn trước khi sang nhóm tiếp theo.

| # | Nhóm | Chi tiết | Giai đoạn |
|---|---|---|---|
| 1 | Tài khoản | Đăng ký, đăng nhập, JWT access token + refresh token, mỗi user chỉ thấy dữ liệu của mình | 1 |
| 2 | Bài báo | Thêm/sửa/xoá; nhập DOI → tự lấy tiêu đề, tác giả, năm, venue, abstract qua API Crossref; upload PDF | 1 |
| 3 | Phân loại | Tag (nhiều-nhiều) và collection (một bài thuộc nhiều collection); trạng thái đọc: Chưa đọc / Đang đọc / Đã đọc | 1 |
| 4 | Ghi chú | Nhiều ghi chú cho mỗi bài, viết bằng Markdown, có thể ghi số trang | 1 |
| 5 | Tìm kiếm | PostgreSQL full-text search trên tiêu đề, abstract, ghi chú; lọc theo tag, collection, năm, trạng thái đọc; phân trang | 1 |
| 6 | Xử lý PDF bằng AI | Job bất đồng bộ: tách text → LLM tóm tắt và trích xuất (bài toán, phương pháp, dataset, metric, hạn chế) → người dùng duyệt/sửa → lưu | 3 |

**Ngoài phạm vi bản đầu** (không làm cho đến khi MVP xong và đã deploy):

- So sánh nhiều bài báo cạnh nhau, sơ đồ đồ thị trích dẫn (graph view).
- Highlight trực tiếp trên PDF, chia sẻ thư viện giữa nhiều người, phân quyền nhóm.
- Microservices, Redis, Kafka, Kubernetes.
- App mobile.

## Mô hình dữ liệu

Cơ sở dữ liệu có 9 bảng chính và 3 bảng nối (`paper_authors`, `paper_tags`, `paper_collections`). Mọi truy vấn đều lọc theo người dùng, trực tiếp qua `user_id` hoặc gián tiếp qua paper, để mỗi người chỉ truy cập dữ liệu của mình. Mọi bảng có `id` (UUID), `created_at`, `updated_at`.

| Bảng | Cột chính | Quan hệ |
|---|---|---|
| users | email (unique), password_hash, full_name | 1–n papers, tags, collections |
| papers | user_id, title, doi (unique theo user), year, venue, abstract, read_status, pdf_path, search_vector (tsvector) | n–n authors, tags, collections; 1–n notes, processing_jobs |
| authors | name | n–n papers qua paper_authors (có author_order) |
| tags | user_id, name (unique theo user), color | n–n papers qua paper_tags |
| collections | user_id, name, description | n–n papers qua paper_collections |
| notes | paper_id, content (Markdown), page_number | n–1 papers |
| processing_jobs | paper_id, status, attempt_count, next_run_at, error_message, started_at, finished_at | n–1 papers |
| ai_extractions | paper_id, job_id, summary, problem, method, datasets, metrics, limitations, review_status | 1–1 với job |
| refresh_tokens | user_id, token_hash, expires_at, revoked | n–1 users |

Quy ước: `read_status` ∈ {UNREAD, READING, READ}; `review_status` ∈ {PENDING_REVIEW, APPROVED}; xoá paper thì xoá kèm notes, jobs, extractions và file PDF. Schema quản lý bằng Flyway migration, không dùng `ddl-auto=update`.

## Luồng xử lý PDF bất đồng bộ

Upload PDF trả về ngay (HTTP 202) kèm mã job; việc tách text và gọi LLM chạy nền để người dùng không phải chờ.

Vòng đời job xử lý PDF (5 trạng thái). Job lỗi được thử lại tối đa 3 lần; kết quả AI chỉ lưu khi người dùng duyệt.

```mermaid
stateDiagram-v2
    [*] --> PENDING: Upload PDF (người dùng)
    PENDING --> PROCESSING: worker nhận job
    PROCESSING --> DONE: tách text, gọi LLM xong (kết quả chờ duyệt)
    PROCESSING --> FAILED: lỗi (ghi lỗi + số lần thử)
    FAILED --> PENDING: tự retry, tối đa 3 lần
    DONE --> APPROVED: người dùng duyệt/sửa
```

Thử lại 3 lần vẫn lỗi thì job dừng ở FAILED; người dùng bấm Retry để chạy lại từ đầu.

Worker chạy mỗi 5 giây, lấy job PENDING bằng `SELECT … FOR UPDATE SKIP LOCKED` để hai worker không nhận trùng một job. Lần thử lại tự động cách nhau 1, 2, 4 phút (exponential backoff); mọi lần chuyển trạng thái đều ghi `started_at`, `finished_at`, `error_message`. Job bị kẹt ở PROCESSING quá 10 phút (do ứng dụng tắt giữa chừng) được đưa về PENDING. Chỉ gửi cho LLM phần abstract, introduction và conclusion thay vì cả bài, để giới hạn chi phí và độ dài ngữ cảnh.

Đây là phần nên viết một file quyết định kỹ thuật trong `docs/decisions/`: vì sao dùng bảng job trong PostgreSQL thay vì RabbitMQ/Kafka (một người dùng, tải thấp, bớt một thành phần phải vận hành).

## API chính

REST API có tiền tố `/api/v1`, trả JSON; mọi endpoint trừ `/auth/**` cần header `Authorization: Bearer <token>`. Tài liệu đầy đủ tự sinh bằng springdoc-openapi tại `/swagger-ui.html`.

| Method | Đường dẫn | Mục đích |
|---|---|---|
| POST | `/auth/register`, `/auth/login`, `/auth/refresh` | Đăng ký, đăng nhập, làm mới token |
| GET | `/papers?q=&tag=&collection=&status=&year=&page=&size=` | Danh sách + tìm kiếm + lọc, có phân trang |
| POST | `/papers` | Tạo bài báo thủ công |
| POST | `/papers/import-doi` | Nhập theo DOI (gọi Crossref) |
| GET / PUT / DELETE | `/papers/{id}` | Xem, sửa, xoá |
| POST | `/papers/{id}/pdf` | Upload PDF (multipart, tối đa 20 MB) → tạo job |
| GET | `/papers/{id}/pdf` | Tải PDF để đọc |
| GET / POST | `/papers/{id}/notes` | Ghi chú của bài |
| PUT / DELETE | `/notes/{id}` | Sửa, xoá ghi chú |
| GET / POST / PUT / DELETE | `/tags`, `/collections` | Quản lý tag và collection |
| PUT | `/papers/{id}/tags`, `/papers/{id}/collections` | Gán tag, collection cho bài |
| GET | `/papers/{id}/jobs/latest` | Trạng thái job xử lý PDF |
| POST | `/jobs/{id}/retry` | Chạy lại job FAILED |
| GET / PUT | `/papers/{id}/extraction` | Xem và duyệt/sửa kết quả AI |

Lỗi trả về theo một định dạng thống nhất, xử lý tập trung bằng `@RestControllerAdvice`:

```json
{ "code": "PAPER_NOT_FOUND", "message": "...", "timestamp": "..." }
```

## Cấu trúc repo

Dự án dùng một repo (monorepo) gồm backend, frontend và tài liệu.

```
paperflow/
├── CLAUDE.md                # quy tắc cho Claude Code
├── docs/
│   ├── SPEC.md              # tài liệu này
│   ├── erd.png
│   └── decisions/           # mỗi quyết định kỹ thuật 1 file ngắn
├── backend/                 # Spring Boot, Maven
│   └── src/main/java/com/paperflow/
│       ├── auth/  paper/  tag/  collection/  note/  job/  ai/
│       │   (mỗi gói: controller, service, repository, entity, dto)
│       └── common/          # exception, config, security
├── frontend/                # React + TypeScript + Vite
│   └── src/ (pages, components, api, hooks, types)
├── docker-compose.yml
└── README.md
```

## Quy ước code

- Backend: Java 21, Spring Boot bản ổn định mới nhất; tổ chức theo tính năng (package-by-feature), không theo tầng.
- Controller không chứa logic nghiệp vụ; không trả entity ra ngoài, luôn dùng DTO (Java record) + Bean Validation.
- Mỗi service có unit test (JUnit 5 + Mockito); repository test bằng Testcontainers PostgreSQL.
- Frontend: function component + hooks, gọi API qua một lớp `api/` dùng Axios, dữ liệu server quản lý bằng TanStack Query.
- Commit theo Conventional Commits (`feat:`, `fix:`, `docs:` …).

Vì mục tiêu là đi xin việc, phải hiểu từng dòng code: dùng Claude Code để giải thích và gợi ý, nhưng tự gõ lại những phần lõi (security, job xử lý PDF) để trả lời được khi phỏng vấn.

## Lộ trình và tiêu chí hoàn thành

Tổng thời gian khoảng 13–16 tuần với khoảng 3 giờ laptop mỗi ngày; chỉ sang giai đoạn sau khi đã tick hết tiêu chí của giai đoạn trước.

### Giai đoạn 0 – Nền tảng (2–3 tuần)

- [ ] Ôn Java core: OOP, Collections, Stream, Exception
- [ ] Viết một REST API CRUD nhỏ với Spring Boot + PostgreSQL

### Giai đoạn 1 – Backend lõi (4–5 tuần)

- [ ] ERD vẽ xong, lưu `docs/erd.png`; Flyway migration đầu tiên chạy được
- [ ] Đăng ký/đăng nhập JWT hoạt động, có test
- [ ] CRUD bài báo, nhập DOI qua Crossref, upload PDF
- [ ] Tag, collection, ghi chú, trạng thái đọc
- [ ] Tìm kiếm full-text + lọc + phân trang
- [ ] Swagger UI hiển thị đủ endpoint

### Giai đoạn 2 – Frontend (3–4 tuần)

- [ ] Màn hình Đăng nhập, Thư viện, Chi tiết bài báo (PDF + ghi chú cạnh nhau), Tìm kiếm
- [ ] Xử lý lỗi và trạng thái đang tải trên mọi màn hình

### Giai đoạn 3 – Xử lý PDF bằng AI (2–3 tuần)

- [ ] Job bất đồng bộ với đủ trạng thái, retry tối đa 3 lần
- [ ] Tóm tắt và trích xuất bằng LLM; màn hình duyệt/sửa kết quả
- [ ] Frontend hiển thị tiến trình job (polling mỗi 3 giây)

### Giai đoạn 4 – Hoàn thiện (1 tuần)

- [ ] `docker compose up` chạy toàn bộ hệ thống từ máy trống
- [ ] Deploy một bản online có tài khoản demo
- [ ] README có ảnh/GIF demo, sơ đồ kiến trúc, tech stack, link demo
- [ ] 3–5 file quyết định kỹ thuật trong `docs/decisions/`
