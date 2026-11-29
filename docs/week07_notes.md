# CourseHub Week 07 - Release Candidate

## Spec / Implementation
- Branch / PR / reviewer / commit: `week07-release-candidate` / (cập nhật link PR, reviewer và commit hash sau khi push)
- Feature, AC1..AC6 (PASS/FAIL):
  - AC1..AC6: PASS — `GET /sections` hỗ trợ `available_only` và `course_code`; giữ nguyên `POST /enrollments`, `DELETE /enrollments`, HTTP 409 và cấu trúc DB.
- Diff quan trọng và cách tự kiểm chứng:
  - `backend/app/section_filters.py`: hàm thuần Python `filter_sections` lọc theo `course_code` (trim + case-insensitive) và `available_only` (`remaining > 0`), giữ nguyên thứ tự và không sửa dữ liệu nguồn.
  - `backend/app/main.py`: bổ sung `course_code` vào `SELECT` từ `v_section_summary`, thêm 2 query param tùy chọn và gọi `filter_sections` trong `GET /sections`.
  - `frontend/src/App.jsx`: dùng `URLSearchParams` gửi `?available_only=true` khi tick checkbox, thêm `onlyAvailable` vào dependency array của `useEffect`, bỏ lọc local ở `rows`.

## Testing
- `pytest backend/tests -q`: 8 passed (gồm 6 unit test mới trong `backend/tests/test_section_filters.py` và các test Buổi 6).
- `npm test` / `npm run build`: `npm test` 2 passed; `npm run build` (`vite build`) thành công.
- Compose / smoke script: `python scripts/smoke_release.py` (chạy kiểm tra `/api/health` và `/api/sections?available_only=true` qua cổng `8080`).
- Regression 201/204/404/409 và SQL: (ghi lại kết quả kiểm tra thực tế trên Docker Compose local).

## AI / Security
- 1 đề xuất AI đã sử dụng và test xác minh: Viết hàm `filter_sections` thuần Python cùng 6 unit test độc lập DB; đã xác minh bằng `pytest` (6/6 passed).
- 1 điểm cần tự kiểm tra / chỉnh sửa: Bổ sung `course_code` vào câu `SELECT` của `GET /sections` (tránh `KeyError` khi lọc theo `course_code`) và dùng relative import `.section_filters` để tương thích cả local lẫn Docker.
- Demo có auth? read-only? dữ liệu có phải giả không?: Chưa có authentication/authorization; chạy local với dữ liệu thực hành; không public nguyên trạng lên Internet.

## Release / Demo
- URL local: `http://127.0.0.1:8080`
- Public URL (nếu có): Không (chỉ chạy local release candidate)
- Known issues / giới hạn / lệnh dựng lại:
  - Lọc thực hiện ở Python sau khi đọc view `v_section_summary`; với dữ liệu lớn cần đẩy `WHERE` và phân trang xuống SQL.
  - Chế độ local phụ thuộc PostgreSQL trên host theo cấu hình `backend/.env.docker`.
  - Lệnh dựng lại: `docker compose up --build`
