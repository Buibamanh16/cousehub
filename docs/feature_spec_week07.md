# Feature Spec - Week 07: Optional Filtering for GET /sections

## 1. Yêu cầu nghiệp vụ & API Contract

Mở rộng endpoint `GET /sections` bằng 2 query parameter tùy chọn. Khi không có tham số, API giữ nguyên hành vi, thứ tự và tên trường như Buổi 5–6.

| Request | Kết quả mong đợi |
|---|---|
| `GET /sections` | Danh sách và thứ tự như trước khi sửa; HTTP 200 |
| `GET /sections?available_only=true` | Chỉ các dòng `remaining > 0`; HTTP 200, có thể trả `[]` |
| `GET /sections?course_code=INT2204` | Chỉ lớp của học phần `INT2204`; chấp nhận chữ thường và khoảng trắng đầu/cuối |
| `GET /sections?course_code=INT2204&available_only=true` | Thỏa cả hai điều kiện; không thay tên trường trả về |
| `GET /sections?course_code=INT9999` | Không có lớp phù hợp: HTTP 200 và `[]` (không trả 404) |

## 2. Acceptance Criteria

- **AC1 – Không tham số:** Kết quả cũ và thứ tự hiển thị được giữ nguyên.
- **AC2 – `available_only=true`:** Không còn lớp `remaining = 0` hoặc âm.
- **AC3 – `course_code`:** Lọc đúng, không phân biệt chữ hoa/thường, loại khoảng trắng ở đầu/cuối.
- **AC4 – Kết quả rỗng:** Trả về `[]` và HTTP 200; không biến thành 404.
- **AC5 – Không phá nghiệp vụ cũ:** Không thay bảng, view, dữ liệu, `POST /enrollments`, `DELETE /enrollments` hay HTTP 409.
- **AC6 – Frontend:** Bấm checkbox "Chỉ hiện lớp còn chỗ" ở React tạo request có query parameter, nhận dữ liệu mới từ server; không chỉ lọc state tại client.

## 3. Ví dụ Input -> Expected Output (cho Unit Test)

Dữ liệu đầu vào giả lập:
- `WEB-01` (`course_code="INT2204"`, `remaining=0`)
- `WEB-02` (`course_code="INT2204"`, `remaining=2`)
- `DM-01` (`course_code="INT2205"`, `remaining=1`)

Kết quả mong đợi:
- Không tham số -> `[WEB-01, WEB-02, DM-01]`
- `available_only=true` -> `[WEB-02, DM-01]`
- `course_code=" int2204 "` -> `[WEB-01, WEB-02]`
- `course_code="INT2204", available_only=true` -> `[WEB-02]`
- `course_code="INT9999"` -> `[]`
