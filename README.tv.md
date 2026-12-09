
# A!HOC — Hệ thống Quản lý Học tập và Hỗ trợ Chấm điểm theo Minh chứng

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg)](https://www.python.org/)
[![React 18](https://img.shields.io/badge/React-18.3-61DAFB.svg)](https://react.dev/)
[![PostgreSQL 16](<https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-336791.svg>)](https://www.postgresql.org/)

**Bản chạy thử trực tuyến:** [https://ahoc.leducnguyen.id.vn/](https://ahoc.leducnguyen.id.vn/)

**A!HOC** — Hệ thống Quản lý Học tập và Hỗ trợ Chấm điểm theo Minh chứng (`DX-OS Open-Core`).

---

## 1. Bốn Vấn đề của Giảng viên & Giải pháp của A!HOC

### 1.1. Bốn vấn đề thực tế giảng viên gặp phải khi đứng lớp

- **Vận hành học vụ phân mảnh, cuối kỳ phải gom điểm thủ công:** Điểm danh một nơi, bài giảng một nơi, thu bài và thi cử ở các công cụ tách biệt khiến dữ liệu không nối được với nhau; cuối kỳ giảng viên phải tự ghép vào bảng tính để xét điểm liệt và quy đổi theo quy chế, rất tốn công và dễ sai sót.
- **Giảng viên không nắm được tình hình tự học trước giờ lên lớp:** Khi đưa tài liệu hay video lên các hệ thống thông thường, giảng viên chỉ biết ai đã bấm mở chứ không biết sinh viên có thực sự hiểu hay đang vướng ở chương nào, dẫn đến việc phát hiện lỗ hổng kiến thức quá muộn.
- **Thiếu chuỗi bằng chứng khách quan để đánh giá công bằng:** Với bài tập lập trình hay đồ án nhóm, nếu chỉ nhận một tệp nộp cuối cùng, giảng viên không có căn cứ biết sinh viên tự làm đến đâu, hiểu bài thế nào và từng thành viên trong nhóm đóng góp ra sao — rất khó giải trình khi có thắc mắc điểm.
- **Quá tải khi chấm bài lớp đông theo chuẩn đầu ra:** Việc tự đọc toàn bộ bài nộp, rà soát các minh chứng liên quan rồi đối chiếu từng tiêu chí chấm điểm cho hàng chục, hàng trăm sinh viên tốn rất nhiều thời gian và dễ thiếu nhất quán.

### 1.2. Giải pháp A!HOC hỗ trợ trực tiếp Giảng viên & Nhà quản lý

- **Khép kín toàn bộ quy trình về một Sổ điểm chuẩn quy chế:** Gom tổ chức lớp, điểm danh, học liệu, thi cử và bài tập về cùng một dòng chảy dữ liệu; tự động đồng bộ điểm thành phần, xét điểm liệt, khóa sổ an toàn và xuất thẳng báo cáo cho Phòng Đào tạo.
- **Giúp giảng viên kiểm soát nhịp học và nhìn rõ lỗ hổng của cả lớp:** Giảng viên duyệt nhanh câu hỏi điểm dừng ngay trên tài liệu mình tải lên để buộc người học tương tác đúng trọng tâm; đồng thời hệ thống tổng hợp các chỗ sinh viên bế tắc khi học cùng câu thi sai thành **Bản đồ nhiệt theo chuẩn đầu ra** và danh sách sinh viên cần hỗ trợ riêng cho giảng viên.
- **Tự động thu thập chuỗi bằng chứng gắn vào từng con điểm:** Trước khi giảng viên chấm, hệ thống đã gom sẵn bản khai báo mức độ dùng trí tuệ nhân tạo, báo cáo kiểm tra cấu trúc mã nguồn cùng đóng góp từng thành viên nhóm, và biên bản vấn đáp ngắn riêng cho từng người — mọi điểm số cuối cùng đều liên kết ngược lại đúng bài nộp và chuỗi bằng chứng đó.
- **Giảm tải chấm bài với màn hình tập trung và trợ lý tham mưu:** Đặt cạnh nhau bài nộp và toàn bộ chuỗi bằng chứng trên một màn hình duy nhất, kết hợp trợ lý **đề xuất điểm và nhận xét tham khảo** theo từng tiêu chí (cảnh báo ngay nếu bài nộp tốt nhưng vấn đáp mâu thuẫn). **Giảng viên luôn giữ quyền quyết định cuối cùng**, AI chỉ làm khâu đọc chéo để thầy cô chấm nhanh và chắc tay hơn.

---

## 2. Luồng Vận hành từ Góc nhìn Giảng viên

- **Bước 1 — Thiết lập lớp học gọn nhẹ:** Giảng viên tạo môn (hoặc sao chép đề cương từ môn mẫu mà không dính dữ liệu cũ), nhập chuẩn đầu ra, dùng ngay cơ cấu 4 nhóm điểm mặc định chuẩn quy chế (có thể chỉnh tỷ lệ) và cấp mã 6 ký tự cho sinh viên vào lớp.
- **Bước 2 — Triển khai học liệu và theo dõi lỗ hổng lớp:** Giảng viên mở mã điểm danh xoay vòng theo thời gian, đăng video có điểm dừng nhanh và duyệt một chạm các câu hỏi gợi mở trên tài liệu; hệ thống tự khóa bài sau nếu sinh viên chưa qua và ghi nhận các điểm bế tắc của lớp.
- **Bước 3 — Tổ chức nộp bài có kiểm chứng và thi cử an toàn:** Khi giao bài tập, giảng viên chỉ định luật kiểm tra mã nguồn và bảng tiêu chí; sinh viên nộp bài kèm cam kết trung thực, hệ thống tự kiểm tra cấu trúc và mở vòng vấn đáp ngắn độc bản tách riêng từng thành viên nhóm. Khi tổ chức thi trực tuyến, đề thi được đóng băng riêng từng thí sinh, khóa toàn bộ trợ lý hỗ trợ và lưu bài liên tục chống mất dữ liệu.
- **Bước 4 — Chấm điểm tập trung có tham mưu:** Giảng viên mở một màn hình chấm duy nhất đã gom sẵn bài nộp, kết quả kiểm tra mã nguồn, biên bản vấn đáp và mức điểm đề xuất theo từng tiêu chí để rà soát, chỉnh sửa và chốt điểm.
- **Bước 5 — Khóa sổ, xuất báo cáo đào tạo và điều chỉnh giảng dạy:** Cuối kỳ, giảng viên xác nhận khóa sổ điểm an toàn chống sửa nhầm, xuất bảng điểm 2 trang tính (điểm tín chỉ cho Phòng Đào tạo và hồ sơ năng lực theo chuẩn đầu ra), đồng thời xem bản đồ nhiệt để điều chỉnh bài giảng cho khóa sau.
- **Song song phía quản trị nhà trường:** Bộ phận kỹ thuật của trường có một màn hình quản trị riêng để theo dõi sức khỏe hệ thống, kiểm soát lưu lượng, sao lưu dữ liệu và tra cứu nhật ký kiểm toán.

---

## 3. Kiến trúc Hệ thống, Tính Tổng quát & Khả năng Mở rộng

### 3.1. Đường đi dữ liệu qua 5 lớp tách biệt (`layered-data-flow.png`)

![A!HOC 5-Layer Data Processing Flow](./docs/architecture/layered-data-flow.png)

Sơ đồ trên minh họa cách dữ liệu (chẳng hạn một bài nộp của sinh viên gửi lên để giảng viên chấm) đi qua 5 lớp tách biệt từ trên xuống dưới:
- **Lớp 1 (Giao diện):** Tiếp nhận thao tác người dùng và hiển thị kết quả trả về trên trình duyệt.
- **Lớp 2 (Biên mạng và Định danh):** Kiểm soát truy cập và xác thực quyền hạn đúng lớp, đúng vai trò (giảng viên, sinh viên hoặc quản trị viên).
- **Lớp 3 (Xử lý nghiệp vụ):** Kiểm tra các quy chế học vụ như hạn nộp bài, cam kết trung thực hoặc trạng thái khóa sổ.
- **Lớp 4 (Tiền xử lý và Trí tuệ nhân tạo):** Tách riêng các tác vụ nặng như đọc tài liệu, đóng gói mã nguồn hay chạy trợ lý đề xuất điểm cho giảng viên.
- **Lớp 5 (Lưu trữ):** Lưu trữ dữ liệu sạch và tệp tin, sau đó trả kết quả về màn hình.

Cách phân tách 5 lớp này giúp hệ thống vừa đảm bảo an toàn, bảo mật cho nhà trường, vừa giữ cho giao diện của giảng viên luôn phản hồi mượt mà ngay cả khi cả lớp nộp bài hoặc thi đồng loạt.

### 3.2. Kiến trúc Lõi Mở 2 Tầng, Tính Tổng quát & Khả năng Mở rộng (`dxos-core-decoupling.png`)

![Kiến trúc Mô-đun 2 Tầng DX-OS Open-Core](./docs/architecture/dxos-core-decoupling.png)

- **Tầng 1 — Nền tảng Lõi dùng chung (4 nhóm dịch vụ + Màn hình quản trị cho Nhà trường):**
  - *Định nghĩa:* Là lớp nền chạy ngầm qua các cổng giao tiếp chuẩn, hoàn toàn không chứa khái niệm lớp học, sinh viên hay điểm số. Đáp ứng đủ **4 nhóm dịch vụ lõi** của đề thi DX-OS:
    1. **Cổng tiếp nhận và điều hướng:** Tiếp nhận yêu cầu từ bên ngoài, kiểm soát bảo mật và điều tiết lưu lượng truy cập.
    2. **Định danh và phân quyền:** Cấp thẻ phiên đăng nhập, kiểm tra quyền hạn theo vai trò và thu hồi phiên khi cần.
    3. **Quản trị dữ liệu và kho tệp tin:** Lưu dữ liệu giao dịch có cấu trúc, dữ liệu tìm kiếm ngữ nghĩa và kho lưu trữ tệp dung lượng lớn.
    4. **Điều phối việc ngầm và Cổng trí tuệ nhân tạo:** Chạy các tác vụ nền không để sót sự kiện, ghi nhật ký kiểm toán phục vụ quản lý và làm cầu nối gọi mô hình trí tuệ nhân tạo (có chế độ dự phòng khi ngoại tuyến).
  - Đi kèm một **màn hình quản trị riêng** cho quản trị viên kỹ thuật của trường theo dõi sức khỏe và vận hành 4 nhóm trên.
- **Tầng 2 — Ứng dụng minh họa A!HOC (Chia 2 nhánh Quy trình và Trí tuệ):**
  - **Nhánh Quy trình (6 mô-đun độc lập):** Lớp học, Điểm danh, Học liệu, Bài tập, Thi cử và Sổ điểm. Mỗi mô-đun giữ vùng dữ liệu riêng và chỉ trao đổi với nhau qua cổng giao tiếp chuẩn hoặc sự kiện nền, đảm bảo tính toàn vẹn dữ liệu và dễ bảo trì.
  - **Nhánh Trí tuệ (6 thành phần gắn ngoài):** Bóc tách tài liệu, Đối thoại gợi mở, Kiểm toán mã nguồn, Vấn đáp ngắn, Đề xuất điểm và Bản đồ nhiệt lỗ hổng kiến thức. Tất cả đóng vai trò gắn ngoài: chỉ đọc dữ liệu để tham mưu cho giảng viên và sinh viên, tuyệt đối không tự ý sửa dữ liệu gốc hay chốt điểm thay giảng viên.

---

## 4. Hạn chế Hiện tại & Hướng Phát triển Mã nguồn mở

- **Một số điểm chưa giải quyết triệt để so với 4 vấn đề đặt ra:**
  - *Với vấn đề 1 (Quản lý & vận hành phân mảnh):* Hệ thống đã khép kín quy trình trong phạm vi khóa học trên A!HOC, nhưng chưa đồng bộ hai chiều tự động với các phần mềm quản lý đào tạo sẵn có bên ngoài của từng trường.
  - *Với vấn đề 2 (Theo dõi quá trình học trên tài liệu):* Đã xử lý tốt video và tài liệu có sẵn văn bản, nhưng chưa hỗ trợ đọc chữ từ tài liệu dạng ảnh chụp hoặc bản scan để tạo câu hỏi tương tác.
  - *Với vấn đề 3 (Chuỗi bằng chứng đánh giá công bằng):* Vòng vấn đáp mới thực hiện qua gõ văn bản theo bộ câu hỏi tạo sẵn từ bài nộp chứ chưa có vấn đáp giọng nói hỏi xoáy liên hoàn, còn bộ kiểm tra cấu trúc bài nộp mới tập trung cho mã nguồn phần mềm; đồng thời chỉ kiểm soát trong trình duyệt chứ chưa chặn được hành vi gian lận từ thiết bị bên ngoài.
  - *Với vấn đề 4 (Giảm tải chấm bài cho giảng viên):* Kết quả đánh giá chéo giữa các thành viên trong nhóm mới dừng ở mức lưu lại để giảng viên xem tham khảo, chưa tự động tổng hợp thành một căn cứ trong phần đề xuất điểm của trợ lý.
- **Hướng phát triển mã nguồn mở (2 hướng rõ ràng, không trùng lặp):**
  1. **Mở rộng hệ sinh thái đóng góp từ cộng đồng các trường và tổ chức:** Chuẩn hóa tài liệu hướng dẫn để giảng viên và lập trình viên ở các đơn vị khác có thể tự viết rồi chia sẻ công khai cho cộng đồng dùng chung: các **gói quy chế tính điểm** riêng của từng trường, các **bộ kiểm tra bài nộp** cho nhiều ngành ngoài công nghệ thông tin (như tài chính, xây dựng, thiết kế), **đầu nối đồng bộ bảng điểm** về phần mềm đào tạo sẵn có của nhà trường, cũng như tùy biến sang bài toán đào tạo nội bộ tại doanh nghiệp.
  2. **Nâng cấp chiều sâu các tính năng hỗ trợ giảng viên (khắc phục các điểm còn thiếu ở trên):** Bổ sung công cụ nhận diện chữ nguồn mở để đọc được **tài liệu ảnh chụp hoặc bản scan**; mở rộng vòng vấn đáp sang **hỏi đáp bằng giọng nói liên hoàn** theo câu trả lời của sinh viên; và tự động đưa kết quả **đánh giá chéo giữa các thành viên nhóm** vào phần gợi ý điểm cho giảng viên.

---

## 5. Tài liệu Kỹ thuật, Cài đặt & Vận hành

### 5.1. Công nghệ Sử dụng

- **Backend:** Python 3.11+, FastAPI 0.111.0, SQLAlchemy 2.0 (async), AsyncPG 0.29.0, PostgreSQL 16 + `pgvector`, `pypdf`, `ReportLab` (`DejaVuSans.ttf`), `pypdfium2`, `openpyxl`, `python-docx`, `python-pptx`.
- **Frontend:** React 18.3.1, TypeScript 5.9, Vite 5.4, Tailwind CSS 3.4, Zustand 5.1, React Router 6, Tiptap 2.27, KaTeX 0.19, Three.js 0.154, Lucide React, `qrcode.react`.
- **Hạ tầng & Dịch vụ hỗ trợ:** Kong API Gateway 3.9, Supabase GoTrue `v2.158.1` & Supabase Studio, Zenko CloudServer `latest-7.10.19` (S3), Node.js 20+ & Repomix 0.2.43.

### 5.2. Cấu trúc Kho Mã nguồn

```text
TLU_TNU/
│
├── 📁 .github/                                   # CI/CD workflows & community templates
│   ├── 📁 ISSUE_TEMPLATE/                        # Bug report & feature request templates
│   ├── 📁 workflows/                             # PoF CI (pof-ci.yml) & Release CD (release.yml)
│   └── PULL_REQUEST_TEMPLATE.md                  # Pull request checklist
│
├── 📁 backend/                                   # FastAPI core application engine
│   ├── 📁 app/
│   │   ├── 📁 assets/fonts/                      # Bundled DejaVuSans.ttf open font
│   │   ├── 📁 core/                              # Config, database, security, exceptions
│   │   ├── 📁 modules/
│   │   │   ├── 📁 ai_gateway/                    # Gemini REST client & deterministic fallback
│   │   │   ├── 📁 analytics/                     # Bayesian heatmap, student dashboard, PDF/XLSX/CSV reporting
│   │   │   ├── 📁 assessment/                    # Assignments, groups, submissions, Repomix ingestion, Viva
│   │   │   ├── 📁 attendance/                    # QR/code check-in sessions, leave requests, exports
│   │   │   ├── 📁 course/                        # Courses, rosters, learning objectives, lifecycle
│   │   │   ├── 📁 examination/                   # Question banks, quiz sessions, grading sync
│   │   │   ├── 📁 gradebook/                     # Weighted categories, locking, calculation provenance
│   │   │   ├── 📁 identity/                      # Authentication, profiles, activation
│   │   │   ├── 📁 learning/                      # Materials, Socratic tutor, section extractor, checkpoints
│   │   │   └── 📁 system/                        # Gateway admin, storage backups, health probes
│   │   └── main.py                               # FastAPI application entry point
│   ├── Dockerfile                                # Backend container configuration
│   ├── docker-entrypoint.sh                      # Auto-migration and Uvicorn startup script
│   └── requirements.txt                          # Python dependencies
│
├── 📁 frontend/                                  # React 18 + TypeScript web client
│   ├── 📁 src/
│   │   ├── 📁 apps/
│   │   │   ├── 📁 admin-console/                 # System administration & monitoring UI
│   │   │   └── 📁 main-app/                      # Instructor & student workspace pages
│   │   ├── 📁 components/                        # Shared UI & Tiptap rich-text editor
│   │   ├── 📁 design-system/                     # Theme tokens & reusable primitives
│   │   ├── 📁 services/                          # Typed HTTP API clients
│   │   ├── 📁 stores/                            # Zustand state stores
│   │   ├── index.css                             # Global Tailwind styles
│   │   └── main.tsx                              # React entry point with self-hosted @fontsource fonts
│   ├── Dockerfile                                # Multi-stage Vite build + Nginx server
│   ├── index.html                                # HTML shell (100% offline-ready)
│   ├── package.json                              # Frontend dependencies and scripts
│   └── pnpm-lock.yaml                            # Pinned frontend lockfile
│
├── 📁 infra/                                     # Infrastructure & supporting services
│   ├── 📁 database/
│   │   ├── 📁 init-scripts/                      # Initial PostgreSQL schemas & seed SQL
│   │   └── 📁 migrations/                        # Ordered SQL migrations & Python runner
│   ├── 📁 gateway/config/kong.yml                # Kong declarative routing configuration
│   └── 📁 repomix-service/                       # Node.js microservice for repository packing
│       ├── Dockerfile
│       ├── package.json
│       ├── pnpm-lock.yaml
│       └── server.mjs
│
├── 📁 data/                                      # Local backup storage directory
├── 📁 demo-assets/                               # Seeded demo courses, PDF/PPTX assets & attributions
├── 📁 docs/                                      # Architecture diagrams, guides, and third-party notices
│   ├── 📁 architecture/                          # Visual system architecture & layered flow PNGs
│   └── THIRD_PARTY_NOTICES.md                    # Complete 5-column dependency & license inventory
│
├── 📁 scripts/                                   # Seeders, contract checks, SPDX & release tooling
├── 📁 tests/                                     # Unit & integration test suites
├── .env.example                                  # Example environment variables
├── .mailmap                                      # Contributor attribution map
├── CHANGELOG.md                                  # Versioned release history
├── CONTRIBUTING.md                               # Contribution guidelines
├── COPYRIGHT.txt                                 # Third-party library & data copyright notice
├── docker-compose.yml                            # Multi-container platform orchestration
├── LICENSE                                       # MIT License full text
├── Makefile                                      # Developer task shortcuts
└── README.md                                     # Main project documentation
```

### 5.3. Hướng dẫn Cài đặt & Khởi chạy

#### Yêu cầu hệ thống

- **Phát triển cục bộ:** Python 3.11+, Node.js 20.x+ & `pnpm` 9.x+, PostgreSQL 16 có `pgvector`.
- **Triển khai Docker:** Docker Engine 24.0+, Docker Compose 2.20+.

#### Tải mã nguồn

```bash
git clone https://github.com/Uyen211/TLU_TNU.git
cd TLU_TNU
```

#### Cách 1: Triển khai trọn bộ bằng Docker *(khuyên dùng)*

```bash
cp .env.example .env   # Chỉnh sửa nếu cần tùy biến cổng, thông tin đăng nhập hoặc GEMINI_API_KEY
docker compose up --build -d
docker ps
```

Các container khởi chạy trong mạng nội bộ `adlas-network`:

| Dịch vụ    | Container          |   Cổng   | Mô tả                                                                 |
| :----------- | :----------------- | :-------: | :---------------------------------------------------------------------- |
| `kong`     | `adlas-gateway`  | `8002` | Định tuyến biên tập trung & API Gateway                            |
| `backend`  | `adlas-backend`  | `8080` | Lõi ứng dụng FastAPI & Swagger UI                                    |
| `frontend` | `adlas-frontend` | `5174` | Giao diện web người dùng & Màn hình Quản trị Hệ thống (Nginx) |
| `studio`   | `adlas-studio`   | `54323` | Giao diện quản trị cơ sở dữ liệu                                 |
| `postgres` | `adlas-postgres` | `5432` | Cơ sở dữ liệu PostgreSQL 16 + `pgvector`                          |
| `storage`  | `adlas-storage`  | `9000` | Lưu trữ đối tượng tương thích S3 (Zenko CloudServer)           |
| `repomix`  | `adlas-repomix`  | `3001` | Dịch vụ đóng gói XML kho mã nguồn cách ly                       |

#### Cách 2: Cài đặt thủ công

**Cấu hình biến môi trường (PowerShell — Windows):**

```powershell
Copy-Item .env.example .env
$env:DATABASE_URL = "postgresql+asyncpg://adlas_admin:adlas_secure_password@localhost:5432/adlas_db"
$env:UPLOAD_DIR   = "$PWD\uploads"
$env:GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"   # Bỏ trống để chạy chế độ dự phòng ngoại tuyến
```

**Cấu hình biến môi trường (Linux/macOS):**

```bash
cp .env.example .env
export DATABASE_URL="postgresql+asyncpg://adlas_admin:adlas_secure_password@localhost:5432/adlas_db"
export MINIO_ENDPOINT="http://localhost:9000"
export REPOMIX_SERVICE_URL="http://localhost:3000"
export UPLOAD_DIR="$(pwd)/uploads"
export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"   # Bỏ trống để chạy chế độ dự phòng ngoại tuyến
```

**Chạy Backend (`http://localhost:8080/docs`), Repomix (`http://localhost:3000`) và Frontend (`http://localhost:5173`):**

```bash
# Backend
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate | Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8080

# Dịch vụ đóng gói mã nguồn Repomix
cd infra/repomix-service
pnpm install --frozen-lockfile --prod
node server.mjs

# Frontend
cd frontend
pnpm install --frozen-lockfile
pnpm run lint
pnpm run dev
```

#### Di trú cơ sở dữ liệu, Nạp dữ liệu mẫu & Kiểm thử

```bash
# 1. Chạy di trú tường minh (entrypoint của backend đã tự chạy khi khởi động)
docker compose exec backend sh -c 'python infra/database/migrations/runner.py --database-url "$DATABASE_URL" auto-upgrade'

# 2. Nạp dữ liệu mẫu (dùng --profile p0 cho bản gọn IT301, --profile p1 cho cả IT201/IT301/IT401)
docker compose exec backend mkdir -p /app/scripts /tmp/olp_assets
docker compose cp scripts/seed_demo.py backend:/app/scripts/seed_demo.py
docker compose cp demo-assets/. backend:/tmp/olp_assets/
docker compose exec backend python scripts/seed_demo.py --assets-dir /tmp/olp_assets --profile p1 --dry-run
docker compose exec backend python scripts/seed_demo.py --assets-dir /tmp/olp_assets --profile p1

# 3. Kiểm tra bản quyền mã nguồn & chạy kiểm thử tự động (từ thư mục gốc với môi trường ảo đã bật)
python scripts/verify_copyright_headers.py
python -m pytest tests/unit/
pnpm --dir frontend test
```

Khi chạy thử trả về `dry_run_ok` và nạp thành công trả về `SEEDED_P0_OK`, `SEEDED_P1_OK`. Truy cập [http://localhost:5174](http://localhost:5174) (với cài đặt thủ công, chạy `python scripts/seed_demo.py --assets-dir demo-assets --profile p1`). Nguồn tài sản mẫu ghi nhận tại [ATTRIBUTIONS.md](./demo-assets/07-manifest/ATTRIBUTIONS.md).

#### Tài khoản mẫu *(mật khẩu chung: `OlpDemo2026!`, học phần: `IT301`, `IT201`, `IT401`)*

| Vai trò                       | Email                                                | Kịch bản / Hồ sơ mẫu                                                                 |
| :----------------------------- | :--------------------------------------------------- | :---------------------------------------------------------------------------------------- |
| **Quản trị viên**     | `olp.admin@example.com`                            | Quản trị hệ thống (`ADMIN`, giám sát & lưu trữ)                                 |
| **Giảng viên**         | `olp.gv01@example.com`                             | Phụ trách cả 3 học phần (`IT301`, `IT201`, `IT401`)                            |
| **Sinh viên (Nhóm A)** | `olp.sv01@example.com` .. `olp.sv05@example.com` | Năng lực tốt (`GRADED`, `MASTERED`)                                                |
| **Sinh viên (Nhóm B)** | `olp.sv06@example.com` .. `olp.sv10@example.com` | Dùng AI hợp lý, hiểu bài (`VIVA_COMPLETED`, sẵn sàng chấm)                      |
| **Sinh viên (Nhóm C)** | `olp.sv11@example.com` .. `olp.sv14@example.com` | Mâu thuẫn bằng chứng (`VIVA_COMPLETED`, gắn cờ cảnh báo)                        |
| **Sinh viên (Nhóm D)** | `olp.sv15@example.com` .. `olp.sv19@example.com` | Người học tiến bộ (lịch sử hội thoại gợi mở 3 lượt)                          |
| **Sinh viên (Nhóm E)** | `olp.sv20@example.com` .. `olp.sv24@example.com` | Gặp khó khăn (`BLIND_SPOT` trên Bản đồ nhiệt)                                   |
| **Sinh viên (Nhóm F)** | `olp.sv25@example.com` .. `olp.sv27@example.com` | Nguy cơ rớt môn (`ABSENT_UNEXCUSED`, thiếu bài, có cảnh báo)                    |
| **Sinh viên (Nhóm G)** | `olp.sv28@example.com` .. `olp.sv30@example.com` | Làm việc nhóm (`IT401` Nhóm 3, đánh giá chéo & vấn đáp riêng từng người) |

### 5.4. Các Điểm cuối REST API Cốt lõi

URL gốc qua Kong Gateway: **http://localhost:8002/api/v1** (hoặc backend trực tiếp **http://localhost:8080/api/v1**; Swagger tại `/docs`, ReDoc tại `/redoc`).

- **Sức khỏe & Hạ tầng (`/health`, `/system`):** `GET /health`, `GET /api/v1/health`, `GET /api/v1/system/infrastructure/health`.
- **Định danh (`/auth`):** `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`, `GET /api/v1/auth/me`, `PATCH /api/v1/auth/profile`.
- **Học phần & Điểm danh (`/courses`, `/attendance`):** `GET/POST /api/v1/courses`, `GET /api/v1/courses/{course_id}`, `PUT /api/v1/courses/{course_id}/syllabus`, `POST /api/v1/courses/clone`, `POST /api/v1/attendance/sessions`, `POST /api/v1/attendance/check-in`.
- **Học liệu & Trợ lý gợi mở (`/learning`):** `GET /api/v1/learning/courses/{course_id}/materials`, `POST /api/v1/learning/materials/{material_id}/tutor/dialogue`.
- **Đánh giá, Kiểm tra mã nguồn & Vấn đáp (`/assessments`):** `GET /api/v1/assessments/courses/{course_id}/assignments`, `POST /api/v1/assessments/milestones/{milestone_id}/submission-drafts`, `POST /api/v1/assessments/submission-drafts/{draft_id}/submit`.
- **Thi trực tuyến, Sổ điểm & Phân tích (`/examinations`, `/gradebook`, `/heatmap`):** `GET /api/v1/examinations/courses/{course_id}/exams`, `GET /api/v1/gradebook/courses/{course_id}`, `GET/POST /api/v1/courses/{course_id}/heatmap[/recompute]`, `GET /api/v1/courses/{course_id}/at-risk`, `GET /api/v1/courses/{course_id}/analytics/student-dashboard`.

---

## 6. Quản trị Mã nguồn, Đóng góp, Giấy phép & Tác giả

- **Nhánh làm việc trên GitHub:** Nhánh chính phát hành là `main` (gắn tag `v1.0.0` và `v1.0.1`), nhánh tích hợp chung là `develop`, cùng các nhánh tính năng riêng của 3 thành viên.
- **Chuẩn nguồn mở:** 100% mã nguồn tự viết tuân thủ giấy phép `MIT` có khai báo ở đầu mỗi tệp, chạy trọn bộ bằng một lệnh Docker, đóng gói sẵn phông chữ để dùng ngoại tuyến và có bộ kiểm thử tự động đi kèm.
- **Đóng góp:** Xem quy tắc ứng xử, chuẩn mã và quy trình gửi Pull Request tại [CONTRIBUTING.md](./CONTRIBUTING.md).
- **Giấy phép & Bản quyền bên thứ ba:** Xem [LICENSE](./LICENSE), [COPYRIGHT.txt](./COPYRIGHT.txt) và [THIRD_PARTY_NOTICES.md](./docs/THIRD_PARTY_NOTICES.md).
- **Nhóm Tác giả:** **TLU-TNU** (Trường Đại học Thủy Lợi) — `Nguyễn Hà Phương Uyên`, `Lê Đức Nguyên`, `Nguyễn Thị Phương Thảo` · **Kho mã nguồn:** [https://github.com/Uyen211/TLU_TNU](https://github.com/Uyen211/TLU_TNU)
