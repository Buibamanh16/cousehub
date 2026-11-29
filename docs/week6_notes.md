# Buổi 6 - Docker, Testing, CI

## Môi trường

- OS: Windows
- Docker version: 29.2.1 (Docker Desktop)
- Python / Node version: Python 3.12 / Node 22

## Kết quả local

- pytest backend/tests -q: 2 passed
- npm test: 8 passed
- npm run build: Thành công (tạo thư mục dist/)
- docker compose up --build: Backend healthy, Frontend chạy tại cổng 8080

## Một luồng tích hợp đã kiểm tra

- Request: Đăng ký lớp WEB-01 cho sinh viên 22000004 qua http://127.0.0.1:8080/api/enrollments
- HTTP status: 201 Created (và 204 No Content khi hủy đăng ký)
- SQL xác nhận: Bảng enrollments và view v_section_summary cập nhật đúng số lượng và hoàn tác về trạng thái ban đầu

## Debug / AI

- Lỗi gặp phải:
  1. Docker daemon chưa khởi động (`failed to connect to the docker API`) -> Mở Docker Desktop chờ Engine running.
  2. Thiếu `frontend/Dockerfile` khi chạy Compose -> Tạo bổ sung file multi-stage build.
  3. `pytest` báo `ModuleNotFoundError: No module named 'backend'` -> Thêm `__init__.py` vào `backend/` và `backend/tests/`.
- Bằng chứng đã xem: Output terminal `docker info`, log build Compose và traceback của `pytest`.
- Nếu dùng AI: AI hỗ trợ giải thích cấu hình `.env.docker.example`, cách gỡ lỗi daemon/import package và đã tự chạy lệnh xác minh trên máy local.

## Pull Request / CI

- PR: (Điền link PR sau khi tạo ở Bước 4)
- Reviewer: (Tên thành viên review)
- CI run: (Điền trạng thái pass/fail sau khi push)

## Kết quả Bài tập mở rộng (Bài 1 - Bài 4)

### Bài 1: Kiểm thử hợp đồng OpenAPI & CI bắt lỗi

- Đã bổ sung assertion kiểm tra `"/sections" in paths` và `"get" in paths["/sections"]` trong `backend/tests/test_openapi_contract.py`.
- Khi cố tình đổi `"get"` thành `"post"` và push, GitHub Actions job `backend` báo đỏ ngay tại bước `pytest` (`AssertionError`), chặn không cho chạy tiếp job `docker`. Sau khi khôi phục về `"get"`, toàn bộ pipeline xanh trở lại.

### Bài 2: Lỗi cấu hình có kiểm soát (`DB_HOST=localhost`)

- Hiện tượng: Container `backend` báo trạng thái `unhealthy`; trình duyệt gọi `/api/sections` qua cổng `8080` nhận mã lỗi `502 Bad Gateway`.
- Log ghi nhận: `psycopg.OperationalError: connection to server at "127.0.0.1", port 5432 failed: Connection refused` do `localhost` trong container trỏ vào chính container thay vì máy host.
- Cách sửa: Đổi `DB_HOST=host.docker.internal` trong `backend/.env.docker` và chạy `docker compose up -d`.

### Bài 3: Kiểm thử dựng lại trên máy thành viên khác

- Thành viên nhóm đã thực hiện `git checkout week06-docker-ci`, tạo `backend/.env.docker` từ file mẫu theo `README.md` và chạy thành công `docker compose up --build` trên máy độc lập, truy cập ổn định tại `http://127.0.0.1:8080`.

### Bài 4: Mở rộng CI bằng bước Lint (`ruff check backend`)

- Giá trị thực tế: Bước `ruff check backend` tự động phát hiện sớm các lỗi tĩnh phổ biến trong mã nguồn Python mà `compileall` hay `pytest` dễ bỏ sót như: import không sử dụng (`F401`), biến khai báo nhưng không dùng (`F841`), tham chiếu biến chưa định nghĩa (`F821`), hoặc lỗi cú pháp/format trước khi đóng gói Docker image.
