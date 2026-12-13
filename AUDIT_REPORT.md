# AUDIT & VERIFICATION REPORT — MMC1104 CREATIVE LAB

## 1. TASK 01 — Audit 7 file HTML gốc (Source Integrity Preserved)

- **Thư mục gốc:** `.../03_Tai_lieu_Chung_va_Ke_hoach/MMC1104_Bo_Giao_An_Buoi_10_15_Creative_Pack/` (giữ nguyên 100%, đã đối chiếu SHA-256 trước và sau khi thực hiện: `ORIGINAL_FILES_INTEGRITY: True`).
- **Dependencies CSS / JS / Font / Hình ảnh / Thư viện:**
  - Tất cả 7 file là standalone single-file HTML/CSS/JS, **0 thư viện npm/CDN ngoài**, **0 Google Fonts**, **0 CSS framework**.
  - `Demo_B13_Break_Your_Website_Day.html` có 2 tham chiếu `https://khong-ton-tai.invalid/anh.jpg` trong JS là dữ liệu giả lập có chủ đích để minh họa đòn test ảnh lỗi 404.
- **Đường dẫn tuyệt đối máy Mac:** `0` lỗi (không phát hiện `/Users/`, `/Volumes/`, `file://`, hay `C:\`).
- **Khả năng chạy trên Windows / macOS / Mobile & GitHub Pages:**
  - Chạy trực tiếp trên Windows/macOS/iOS/Android và GitHub Pages không cần backend.
  - Phát hiện & gia cố ở bản copy deployment:
    1. `Demo_B10`, `Demo_B13`, `Demo_B15`: cập nhật `minmax(360px/320px, 1fr)` → `minmax(min(100%, ...), 1fr)` để tránh tràn ngang ở màn hình hẹp `320px–390px`.
    2. Tất cả 7 bản copy + `index.html`: bổ sung `:focus-visible` đạt chuẩn điều hướng bàn phím.
- **Khả năng nhúng `<iframe>` vào Gamma:**
  - Tất cả đều hoạt động tốt trong iframe tĩnh; riêng `Demo_B12_Make_It_Feel_Real.html` được bọc thêm `safeStorage` (`try/catch` fallback sang bộ nhớ RAM) để không lỗi khi Gamma/Safari chặn `localStorage` bên thứ ba.
  - Các demo dùng Web Audio (`Demo_B10`, `Countdown_Arena`, `Demo_B14`, `Demo_B15`) cần click đầu tiên của người dùng để mở khóa `AudioContext`.
- **Bảo mật & Dữ liệu cá nhân:**
  - `0` MSSV, `0` email cá nhân, `0` API key, `0` đường dẫn Drive nội bộ trong toàn bộ 8 file.

---

## 2. TASK 05 — Kết quả kiểm thử tự động trên Local HTTP Server (`http://127.0.0.1`)

Kiểm thử bằng Python `http.server` + `node --check` + Headless Google Chrome (`--dump-dom` và chụp màn hình Desktop `1440×900`, Mobile `390×844`):

| Tệp | Kích thước | HTTP | JS Syntax | Chrome Render | Responsive (`viewport`, không tràn lưới) | A11y (`lang="vi"`, `title`, `h1=1`, `:focus-visible`) | Broken Links | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `index.html` | 25,274 B | 200 OK | PASS | PASS | PASS | PASS | 0 (11/11 OK) | **PASS** |
| `Demo_B10_Make_It_Feel_Alive.html` | 18,046 B | 200 OK | PASS | PASS | PASS | PASS | 0 | **PASS** |
| `Demo_B11_AI_Creative_Partner_3_Directions.html` | 19,484 B | 200 OK | PASS | PASS | PASS | PASS | 0 | **PASS** |
| `Demo_B12_Make_It_Feel_Real.html` | 17,466 B | 200 OK | PASS | PASS | PASS | PASS | 0 | **PASS** |
| `Demo_B13_Break_Your_Website_Day.html` | 11,211 B | 200 OK | PASS | PASS | PASS | PASS | 0 | **PASS** |
| `Demo_B13_B14_Countdown_Arena.html` | 6,977 B | 200 OK | PASS | PASS | PASS | PASS | 0 | **PASS** |
| `Demo_B14_UX_Surgery_Room.html` | 10,426 B | 200 OK | PASS | PASS | PASS | PASS | 0 | **PASS** |
| `Demo_B15_Creative_Expo_Stage.html` | 13,205 B | 200 OK | PASS | PASS | PASS | PASS | 0 | **PASS** |

- **Trạng thái GitHub / Publish:** Chưa `git push`, chưa tạo remote repo, chưa publish online (chờ xác nhận từ Giảng viên).
