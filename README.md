# MMC1104 – CREATIVE LAB

Bộ **7 ứng dụng Web Demo tương tác** phục vụ giảng dạy học phần **MMC1104 – Thiết kế giao diện** (Buổi 10 → Buổi 15) tại UEF, kèm trang trung tâm điều hướng `index.html` tối ưu cho trình chiếu máy chiếu, tích hợp Gamma Slides và trải nghiệm trên Desktop / Mobile.

- **URL dự kiến (GitHub Pages):** `https://nguyennamloc.github.io/mmc1104-creative-lab/`
- **Repository:** `nguyennamloc/mmc1104-creative-lab`
- **Kiến trúc:** 100% Static Client-Side HTML/CSS/JS (không cần backend, không phụ thuộc CDN/thư viện ngoài).

---

## Danh sách tệp trong gói triển khai

| STT | Buổi / Vai trò | Tên tệp | Trọng tâm tương tác |
| :--- | :--- | :--- | :--- |
| Hub | Trung tâm điều hướng | `index.html` | Tìm kiếm, lọc buổi, xem trước modal & copy link/iframe Gamma |
| 01 | Buổi 10 | `Demo_B10_Make_It_Feel_Alive.html` | So sánh Web tĩnh (A) vs Motionsite (B), Luật 300ms, Confetti & Audio |
| 02 | Buổi 11 | `Demo_B11_AI_Creative_Partner_3_Directions.html` | 3 Art Directions, Blur Check 5s, Roast mode & Live Remix PA 4 |
| 03 | Buổi 12 | `Demo_B12_Make_It_Feel_Real.html` | X-Ray `localStorage` (có fallback an toàn trong iframe), Offline mock, Undo |
| 04 | Buổi 13 | `Demo_B13_Break_Your_Website_Day.html` | 7 đòn test biên: Spam click, tên 120 ký tự, ảnh 404, 320px, sai định dạng |
| 05 | Buổi 14 | `Demo_B14_UX_Surgery_Room.html` | Ca mổ im lặng 3 phút, bộ đếm phạm quy & Triage 4 lựa chọn |
| 06 | Buổi 15 | `Demo_B15_Creative_Expo_Stage.html` | Xoay vòng Expo 2 lượt, Lễ trao 10 giải thưởng & Checklist Gate 5 |
| 07 | Công cụ chung | `Demo_B13_B14_Countdown_Arena.html` | Đồng hồ đếm ngược 05:00 / 12:00 / 03:00 / 45:00 kèm chuông Web Audio |
| GV | Giữa kỳ (B08–09) | `van-dap-giua-ky.html` | Công cụ Điều phối Vấn đáp & Điểm cộng Hỏi chéo (dữ liệu mã hóa AES-256-GCM, chỉ mở bằng mã Giảng viên) |

---

## Chạy kiểm thử cục bộ (Local HTTP Server)

```bash
cd mmc1104-creative-lab
python3 -m http.server 8080
```

Mở trình duyệt tới `http://localhost:8080/`.

---

## Hướng dẫn Deploy lên GitHub Pages (Sau khi Giảng viên phê duyệt)

1. Khởi tạo Git và commit trong thư mục `mmc1104-creative-lab`:
   ```bash
   git init -b main
   git add .
   git commit -m "feat: initial MMC1104 Creative Lab GitHub Pages package"
   ```
2. Tạo repository `mmc1104-creative-lab` trên tài khoản GitHub `nguyennamloc` và push:
   ```bash
   git remote add origin https://github.com/nguyennamloc/mmc1104-creative-lab.git
   git push -u origin main
   ```
3. Vào **Settings → Pages → Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)` → **Save**.
4. Sau 1–2 phút, truy cập `https://nguyennamloc.github.io/mmc1104-creative-lab/` và dùng trực tiếp trong Gamma (xem `GAMMA_INTEGRATION.md`).
