
# A!HOC — Hệ thống Quản lý Học tập & Hỗ trợ Đánh giá theo Minh chứng

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg)](https://www.python.org/)
[![React 18](https://img.shields.io/badge/React-18.3-61DAFB.svg)](https://react.dev/)
[![PostgreSQL 16](<https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-336791.svg>)](https://www.postgresql.org/)

**Bản chạy thử trực tuyến:** [https://ahoc.leducnguyen.id.vn/](https://ahoc.leducnguyen.id.vn/)

**A!HOC** là nền tảng giáo dục đại học mã nguồn mở xây dựng trên **kiến trúc Lõi Mở 2 tầng DX-OS**, giúp giảng viên theo sát quá trình tự học, chấm điểm lớp đông nhanh và công bằng dựa trên chuỗi bằng chứng xác thực, đồng thời cho phép từng trường tùy biến linh hoạt theo quy chế đào tạo riêng.

---

## 1. Bốn Vấn đề của Giảng viên & Giải pháp A!HOC

| Nút thắt thực tế khi đứng lớp                                                                                                                                                                                       | Giải pháp thiết kế của A!HOC                                                                                                                                                                                                                                                                                                        |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Vận hành phân mảnh, gom điểm thủ công:** Điểm danh, học liệu, bài tập và thi cử tách rời; cuối kỳ phải ghép bảng tính bằng tay để xét điểm liệt và quy đổi tín chỉ.         | **Khép kín về một Sổ điểm chuẩn quy chế:** Liên thông toàn bộ dữ liệu lớp học; tự động đồng bộ điểm thành phần, xét điểm liệt, khóa sổ chống sửa nhầm và xuất thẳng báo cáo cho Phòng Đào tạo.                                                                                        |
| **2. Không nắm được tình hình tự học:** Chỉ biết sinh viên đã bấm mở tài liệu/video, không biết cả lớp đang hổng kiến thức ở chương nào cho đến khi chấm thi.                       | **Kiểm soát nhịp học & Bản đồ nhiệt lỗ hổng:** Giảng viên duyệt nhanh câu hỏi điểm dừng ngay trên học liệu; hệ thống tổng hợp điểm bế tắc khi học và lỗi thi sai thành **Bản đồ nhiệt theo chuẩn đầu ra** cùng danh sách sinh viên cần hỗ trợ riêng.                          |
| **3. Thiếu bằng chứng đánh giá công bằng:** Nhận một tệp đồ án cuối không đủ căn cứ biết ai thực sự làm, hiểu bài đến đâu và từng thành viên nhóm đóng góp ra sao.             | **Tự động gom chuỗi bằng chứng gắn vào từng điểm:** Thu sẵn bản khai báo mức độ dùng AI, báo cáo kiểm tra cấu trúc & đóng góp mã nguồn, cùng biên bản vấn đáp ngắn tách riêng từng thành viên nhóm — mọi điểm số đều truy ngược lại đúng bằng chứng gốc.                   |
| **4. Quá tải khi chấm lớp đông theo chuẩn đầu ra:** Đọc bài, rà soát minh chứng và đối chiếu từng tiêu chí chấm cho hàng trăm sinh viên tốn nhiều công sức và dễ thiếu nhất quán. | **Màn hình chấm điểm tập trung 2 cột có trợ lý tham mưu:** Đặt bài nộp cạnh toàn bộ chuỗi bằng chứng cùng **điểm và nhận xét đề xuất** theo từng tiêu chí (cảnh báo ngay nếu bài nộp tốt nhưng vấn đáp mâu thuẫn). **Giảng viên luôn giữ toàn quyền chốt điểm.** |

---

## 2. Luồng Vận hành 5 Giai đoạn (Góc nhìn Giảng viên)

Dữ liệu đầu ra của từng giai đoạn tự động nối liền sang giai đoạn tiếp theo:

| Giai đoạn                                            | Giảng viên thao tác                                                                                                                                                                                  | Hệ thống tự động xử lý                                                                                                                                                                                                                                                                     |
| :----------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Thiết lập lớp học**                     | Tạo môn mới hoặc nhân bản đề cương mẫu (không dính dữ liệu cũ); nhập chuẩn đầu ra, dùng cơ cấu 4 nhóm điểm mặc định (có thể chỉnh tỷ lệ) và cấp mã lớp 6 ký tự. | Khởi tạo sẵn sổ điểm chuẩn quy chế, ánh xạ chuẩn đầu ra và tự động ghi danh sinh viên qua mã 6 ký tự.                                                                                                                                                                        |
| **2. Triển khai học liệu & theo dõi**        | Mở điểm danh bằng mã QR/mã xoay vòng theo thời gian; đăng tài liệu (PDF, PPTX, DOCX, Markdown), video có điểm dừng và duyệt một chạm câu hỏi gợi mở.                            | Khóa bài tiếp theo nếu chưa qua điểm dừng; hỗ trợ **trợ lý đối thoại gợi mở 3 lượt** (không giải hộ) và ghi nhận điểm bế tắc của lớp.                                                                                                                         |
| **3. Nộp bài có kiểm chứng & thi an toàn** | Đặt luật kiểm tra kho mã nguồn và bảng tiêu chí 4 mức cho đồ án; hoặc tạo kỳ thi trực tuyến từ ngân hàng câu hỏi (mật khẩu ca thi, trộn đề).                               | Thu cam kết trung thực, tự đóng gói kiểm tra kho Git công khai và mở **vòng vấn đáp ngắn cách ly** (khóa dán) riêng từng thành viên. Khi thi trực tuyến: đóng băng đề riêng từng thí sinh, khóa toàn bộ trợ lý AI và tự động lưu bài liên tục. |
| **4. Chấm điểm tập trung**                   | Mở **màn hình chấm điểm tập trung 2 cột** xem bài nộp song song với bằng chứng và điểm đề xuất theo từng tiêu chí; chỉnh sửa và chốt điểm.                            | Đối chiếu chéo bằng chứng, gắn cờ cảnh báo sai lệch giữa bài làm và vấn đáp, liên kết chặt điểm cuối cùng về hồ sơ minh chứng gốc.                                                                                                                                  |
| **5. Khóa sổ & cải tiến giảng dạy**        | Khóa sổ điểm an toàn; xuất bảng điểm 2 trang tính (PDF/Excel/CSV) và xem bản đồ nhiệt chuẩn đầu ra để điều chỉnh bài giảng khóa sau.                                          | Tính tổng điểm theo trọng số, xét điểm liệt, lưu vết lịch sử tính toán và xuất bảng điểm tín chỉ kèm hồ sơ năng lực theo chuẩn đầu ra.                                                                                                                             |

> **Vận hành song song phía Nhà trường:** Bộ phận kỹ thuật sử dụng **Màn hình Quản trị Hệ thống** riêng để theo dõi sức khỏe dịch vụ, lưu lượng, hàng đợi tác vụ nền, sao lưu kho tệp tin và tra cứu nhật ký kiểm toán. Khi không cấu hình khóa AI bên ngoài, hệ thống tự chuyển sang **chế độ dự phòng chạy ngoại tuyến ổn định**.

---

## 3. Kiến trúc Hệ thống, Tính Tổng quát & Khả năng Mở rộng

### 3.1. Kiến trúc Lõi Mở 2 Tầng (`DX-OS Open-Core`)

![Kiến trúc Mô-đun 2 Tầng DX-OS Open-Core](./architecture/system-architecture.png)

- **Tầng 1 — Nền tảng Lõi dùng chung** *(hoàn toàn không chứa khái niệm lớp học, sinh viên hay điểm số; đi kèm Màn hình Quản trị Hệ thống)*:
  1. **Cổng tiếp nhận & điều hướng:** Kiểm soát bảo mật biên mạng và điều tiết lưu lượng.
  2. **Định danh & phân quyền:** Cấp thẻ phiên đăng nhập, kiểm tra vai trò và thu hồi phiên.
  3. **Quản trị dữ liệu & kho tệp tin:** Dữ liệu giao dịch có cấu trúc, tìm kiếm ngữ nghĩa (`pgvector`) và kho tệp dung lượng lớn chuẩn S3.
  4. **Điều phối việc ngầm, Nhật ký kiểm toán & Cổng kết nối AI:** Chạy tác vụ nền không sót sự kiện, lưu vết kiểm toán và làm cầu nối gọi mô hình AI (có cơ chế tự ngắt khi lỗi & dự phòng ngoại tuyến).
- **Tầng 2 — Ứng dụng minh họa A!HOC** *(tách 2 nhánh, giao tiếp qua cổng chuẩn & sự kiện nền)*:
  - **Nhánh Quy trình (6 mô-đun độc lập, tách vùng dữ liệu riêng):** Lớp học (`course`), Điểm danh (`attendance`), Học liệu (`learning`), Bài tập (`assessment`), Thi cử (`examination`), Sổ điểm (`gradebook`).
  - **Nhánh Trí tuệ (6 thành phần gắn ngoài — chỉ đọc và tham mưu, không sửa dữ liệu gốc hay tự chốt điểm):** Bóc tách tài liệu, Đối thoại gợi mở, Kiểm toán mã nguồn, Vấn đáp ngắn, Đề xuất điểm chấm bài, Bản đồ nhiệt lỗ hổng kiến thức.

#### Tính Tổng quát, Khả năng Tùy biến & Mở rộng

| Nhu cầu triển khai thực tế                                                  | Cách đáp ứng của kiến trúc 2 tầng                                                                                                                                                               | Mức độ hiện tại                    |
| :------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------- |
| **1. Dùng hệ thống đăng nhập / lưu trữ sẵn có của trường**   | Trỏ lại cổng kết nối định danh hoặc lưu trữ ở **Tầng 1**, giữ nguyên hoàn toàn Tầng 2.                                                                                           | Mở rộng kiến trúc                   |
| **2. Dựng ứng dụng ngành khác (nhân sự, bệnh án, hành chính)** | Tái sử dụng trọn bộ 4 nhóm dịch vụ lõi **Tầng 1** và Màn hình Quản trị Hệ thống.                                                                                                 | Mở rộng kiến trúc                   |
| **3. Tùy chỉnh quy chế đào tạo theo từng trường**                | Đổi trọng số 4 nhóm điểm (ví dụ 10–20–20–50 hoặc tỷ lệ khác), điểm liệt, bảng tiêu chí, luật kiểm tra mã nguồn, bật/tắt vấn đáp hay gợi mở trực tiếp qua cấu hình. | **Đã triển khai (cấu hình)** |
| **4. Đổi hẳn công thức quy đổi điểm riêng**                     | Thay đúng mô-đun Sổ điểm (`gradebook`) theo cổng chuẩn mà Điểm danh, Học liệu, Thi cử không bị ảnh hưởng.                                                                         | Mở rộng kiến trúc                   |
| **5. Thêm phân hệ mới hoặc kiểm tra bài nộp ngành khác**        | Cắm thêm phân hệ (như quản lý thực tập doanh nghiệp) vào luồng sự kiện chung, hoặc gắn thêm bộ kiểm tra cho ngành kiến trúc, kế toán.                                           | Mở rộng kiến trúc                   |
| **6. Đổi AI đám mây sang mô hình chạy nội bộ tại trường**    | Đổi đầu nối tại lớp **Cổng kết nối AI** để bảo mật dữ liệu, hoặc tắt khóa API để chạy ngoại tuyến.                                                                        | **Đã triển khai (Cổng AI)**   |
| **7. Tách phần tải nặng khi toàn trường thi đồng loạt**         | Tách riêng mô-đun Thi cử (`examination`) ra máy chủ độc lập mà không phải viết lại hệ thống.                                                                                         | Mở rộng kiến trúc                   |

---

### 3.2. Luồng Xử lý Dữ liệu 5 Lớp

![Luồng Xử lý Dữ liệu 5 Lớp A!HOC](./architecture/layered-data-flow.png)

|       Lớp       | Thành phần                                   | Nhiệm vụ chính trong luồng xử lý                                                                                                 |
| :--------------: | :--------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **Lớp 1** | **Giao diện**                           | Ứng dụng web React 18 & Màn hình Quản trị — tiếp nhận thao tác người dùng và hiển thị kết quả.                       |
| **Lớp 2** | **Biên mạng & Định danh**            | Cổng Kong & GoTrue — kiểm soát truy cập, điều tiết lưu lượng, xác thực đúng vai trò và đúng lớp.                   |
| **Lớp 3** | **Xử lý Nghiệp vụ**                  | Lõi FastAPI — kiểm tra quy chế học vụ (hạn nộp, cam kết trung thực, khóa đề thi, khóa sổ điểm).                       |
| **Lớp 4** | **Tiền xử lý & Trí tuệ Nhân tạo** | Tách riêng các tác vụ nặng: bóc tách tài liệu, đóng gói mã nguồn, đối thoại gợi mở, vấn đáp, đề xuất điểm. |
| **Lớp 5** | **Lưu trữ**                            | PostgreSQL 16 + `pgvector` (dữ liệu giao dịch & ngữ nghĩa) và Zenko CloudServer S3 (tệp tin & sao lưu).                      |

**Giá trị thiết kế:** Tách các tác vụ nặng xuống **Lớp 4** giúp giao diện (Lớp 1) và nghiệp vụ cốt lõi (Lớp 3) không bị nghẽn, đảm bảo mượt mà ngay cả khi cả lớp nộp bài hoặc thi đồng loạt.

---

## 4. Hạn chế Hiện tại & Định hướng Phát triển

### Hạn chế hiện tại (đối chiếu 4 vấn đề ban đầu)

- **Vấn đề 1 (Quản lý phân mảnh):** Đã khép kín trong phạm vi A!HOC, nhưng chưa đồng bộ hai chiều tự động với phần mềm quản lý đào tạo sẵn có của từng trường.
- **Vấn đề 2 (Theo dõi học liệu):** Đọc tốt video và tài liệu có sẵn chữ, nhưng chưa hỗ trợ nhận diện chữ từ hình ảnh (OCR) đối với tài liệu scan hoặc ảnh chụp.
- **Vấn đề 3 (Bằng chứng đánh giá):** Vòng vấn đáp mới dừng ở gõ văn bản theo bộ câu hỏi tạo sẵn (chưa có vấn đáp giọng nói hỏi xoáy liên hoàn); bộ kiểm tra bài nộp mới tập trung vào mã nguồn phần mềm; chống gian lận mới kiểm soát trong trình duyệt chứ chưa chặn được thiết bị bên ngoài.
- **Vấn đề 4 (Giảm tải chấm bài):** Kết quả đánh giá chéo giữa các thành viên nhóm mới lưu lại để giảng viên xem tham khảo, chưa tự động gộp vào phần đề xuất điểm của trợ lý AI.

### Định hướng phát triển mã nguồn mở *(kế hoạch tương lai)*

1. **Mở rộng hệ sinh thái cộng đồng:** Chuẩn hóa tài liệu để các trường và doanh nghiệp tự viết, chia sẻ công khai **gói quy chế tính điểm riêng**, **bộ kiểm tra bài nộp đa ngành** (tài chính, xây dựng, thiết kế), **đầu nối đồng bộ bảng điểm hai chiều** về phần mềm đào tạo sẵn có, và tùy biến cho **đào tạo nội bộ doanh nghiệp**.
2. **Nâng cấp chiều sâu tính năng hỗ trợ giảng viên:** Bổ sung **công cụ đọc chữ tài liệu scan (OCR mã nguồn mở)**; nâng cấp lên **vấn đáp giọng nói thích ứng liên hoàn**; và tự động tích hợp **đánh giá chéo nhóm** vào phần gợi ý điểm cho giảng viên.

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

**Chạy Backend (`http://localhost:8080/docs`), Repomix (`http://localhost:3000`) và Frontend (`http://localhost:3000`):**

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

Khi chạy thử trả về `dry_run_ok` và nạp thành công trả về `SEEDED_P0_OK`, `SEEDED_P1_OK`. Truy cập [http://localhost:5174](http://localhost:5174) (với cài đặt thủ công, chạy `python scripts/seed_demo.py --assets-dir demo-assets --profile p1`). Nguồn tài sản mẫu ghi nhận tại [ATTRIBUTIONS.md](../demo-assets/07-manifest/ATTRIBUTIONS.md).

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

- **Quản trị kho mã nguồn:** Phát triển công khai trên GitHub với nhánh phát hành chính `main` (gắn thẻ `v1.0.0`, `v1.0.1`), nhánh tích hợp `develop` và các nhánh tính năng riêng của 3 thành viên. Đóng gói sẵn phông chữ `@fontsource` và `DejaVuSans.ttf` để chạy hoàn toàn ngoại tuyến.
- **Đóng góp:** Xem quy tắc ứng xử, chuẩn mã và quy trình gửi Pull Request tại [CONTRIBUTING.md](../CONTRIBUTING.md).
- **Giấy phép:** 100% mã nguồn tự viết tuân thủ **MIT License** (xem [LICENSE](../LICENSE)) có khai báo bản quyền ở đầu mỗi tệp; thông tin bản quyền thư viện bên thứ ba xem tại [COPYRIGHT.txt](../COPYRIGHT.txt) và [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
- **Nhóm Tác giả:** **TLU-TNU** (Trường Đại học Thủy Lợi) — `Nguyễn Hà Phương Uyên`, `Lê Đức Nguyên`, `Nguyễn Thị Phương Thảo` · **Kho mã nguồn:** [https://github.com/Uyen211/TLU_TNU](https://github.com/Uyen211/TLU_TNU)
