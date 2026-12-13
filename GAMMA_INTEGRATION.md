# HƯỚNG DẪN TÍCH HỢP MMC1104 – CREATIVE LAB VÀO GAMMA

Tài liệu này hướng dẫn Giảng viên nhúng trực tiếp các bản Demo Buổi 10–15 vào slide **Gamma** mà **không cần chép file sang ổ C trên máy trường**.

---

## 1. Bảng URL dự kiến trên GitHub Pages

Gốc Hub trung tâm: **`https://nguyennamloc.github.io/mmc1104-creative-lab/`**

| Buổi | Tên Demo | URL trực tiếp để dán vào Gamma |
| :--- | :--- | :--- |
| Hub | MMC1104 Creative Lab (Tất cả Demo) | `https://nguyennamloc.github.io/mmc1104-creative-lab/` |
| Buổi 10 | Make It Feel Alive | `https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B10_Make_It_Feel_Alive.html` |
| Buổi 11 | AI Creative Partner – 3 Directions | `https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B11_AI_Creative_Partner_3_Directions.html` |
| Buổi 12 | Make It Feel Real | `https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B12_Make_It_Feel_Real.html` |
| Buổi 13 | Break Your Website Day | `https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B13_Break_Your_Website_Day.html` |
| Buổi 14 | UX Surgery Room | `https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B14_UX_Surgery_Room.html` |
| Buổi 15 | Creative Expo Stage | `https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B15_Creative_Expo_Stage.html` |
| Special Tool | Countdown Arena (05/12/03/45 phút) | `https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B13_B14_Countdown_Arena.html` |

---

## 2. Cách nhúng trực tiếp vào Gamma Slide (3 bước)

1. Mở slide Gamma của Buổi học (ví dụ Buổi 10), tạo một card mới hoặc chọn vị trí sau Slide Demo.
2. Gõ lệnh `/embed` hoặc `/webpage` (hoặc bấm thanh công cụ phải **Apps & webpages → Embed webpage**).
3. Dán **URL trực tiếp** của buổi tương ứng từ bảng trên (ví dụ `https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B10_Make_It_Feel_Alive.html`), chọn **Embed as interactive webpage** thay vì chỉ tạo bookmark card.

> **Mẹo nhanh:** Thầy cũng có thể mở trang Hub `https://nguyennamloc.github.io/mmc1104-creative-lab/` và bấm nút **Copy Gamma** trên đúng thẻ buổi học cần dán.

---

## 3. Mã `<iframe>` tham khảo (nếu nhúng vào LMS / Notion / Web khác)

Các thẻ `<iframe>` dưới đây đã chuẩn hóa thuộc tính `title` (WCAG 4.1.2) và cho phép cuộn/phóng toàn màn hình:

```html
<!-- Buổi 10: Make It Feel Alive -->
<iframe
  title="Demo Buổi 10: Make It Feel Alive"
  src="https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B10_Make_It_Feel_Alive.html"
  width="100%" height="680"
  style="border:0;border-radius:16px;"
  loading="lazy" allow="fullscreen; autoplay">
</iframe>

<!-- Buổi 11: AI Creative Partner – 3 Directions -->
<iframe
  title="Demo Buổi 11: AI Creative Partner – 3 Directions"
  src="https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B11_AI_Creative_Partner_3_Directions.html"
  width="100%" height="720"
  style="border:0;border-radius:16px;"
  loading="lazy" allow="fullscreen">
</iframe>

<!-- Buổi 12: Make It Feel Real -->
<iframe
  title="Demo Buổi 12: Make It Feel Real"
  src="https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B12_Make_It_Feel_Real.html"
  width="100%" height="700"
  style="border:0;border-radius:16px;"
  loading="lazy" allow="fullscreen">
</iframe>

<!-- Buổi 13: Break Your Website Day -->
<iframe
  title="Demo Buổi 13: Break Your Website Day"
  src="https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B13_Break_Your_Website_Day.html"
  width="100%" height="660"
  style="border:0;border-radius:16px;"
  loading="lazy" allow="fullscreen">
</iframe>

<!-- Buổi 14: UX Surgery Room -->
<iframe
  title="Demo Buổi 14: UX Surgery Room"
  src="https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B14_UX_Surgery_Room.html"
  width="100%" height="680"
  style="border:0;border-radius:16px;"
  loading="lazy" allow="fullscreen; autoplay">
</iframe>

<!-- Buổi 15: Creative Expo Stage -->
<iframe
  title="Demo Buổi 15: Creative Expo Stage"
  src="https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B15_Creative_Expo_Stage.html"
  width="100%" height="700"
  style="border:0;border-radius:16px;"
  loading="lazy" allow="fullscreen; autoplay">
</iframe>

<!-- Special Tool: Countdown Arena -->
<iframe
  title="Công cụ Countdown Arena Buổi 10–15"
  src="https://nguyennamloc.github.io/mmc1104-creative-lab/Demo_B13_B14_Countdown_Arena.html"
  width="100%" height="620"
  style="border:0;border-radius:16px;"
  loading="lazy" allow="fullscreen; autoplay">
</iframe>
```

---

## 4. Phương án mở Demo toàn màn hình (Khuyên dùng khi chiếu máy chiếu)

Khi thuyết trình trong Gamma, khung iframe đôi khi bị giới hạn chiều ngang card slide (khoảng 900–1040px):
- **Cách 1 ngay trong Gamma:** Rê chuột lên góc phải khung embed và bấm biểu tượng **Open in new tab / Expand** để bung demo ra tab trình duyệt mới, nhấn **`F11` (Windows)** hoặc **`Ctrl + Cmd + F` (macOS)** để toàn màn hình.
- **Cách 2 từ trang Hub:** Mở sẵn `https://nguyennamloc.github.io/mmc1104-creative-lab/` ở tab kế bên Gamma; khi tới giờ Demo chỉ cần bấm `Cmd/Ctrl + Tab` sang Hub và bấm **Launch Demo ↗**.

---

## 5. Checklist kiểm thử các chức năng bên trong Iframe

Trước buổi dạy, mở slide Gamma ở chế độ **Present** và kiểm tra nhanh 4 điểm sau:
1. **Âm thanh Web Audio (`Demo_B10`, `Countdown_Arena`, `Demo_B14`, `Demo_B15`):** Trình duyệt chặn tự phát âm thanh trước khi có click của người dùng; hãy bấm nút đầu tiên (ví dụ nút `🔔 Chuông báo hiệu` hoặc `Bật Âm Thanh`) trong iframe để mở khóa `AudioContext`.
2. **Lưu trữ trong iframe (`Demo_B12`):** Trên trình duyệt bật chế độ ẩn danh hoặc Safari chặn third-party storage, bản triển khai đã tích hợp lớp dự phòng `safeStorage` (in-memory) nên tính năng Yêu thích / Giữ chỗ / Soi X-Quang vẫn hoạt động bình thường, không bị lỗi JS; nếu cần test F5 giữ dữ liệu vĩnh viễn hãy mở Demo ở tab riêng.
3. **Bố cục bên trong thẻ slide hẹp:** Kiểm tra `Demo_B11` (có phone preview 310px bên phải) và `Demo_B12` (có panel X-Ray 340px bên phải) đảm bảo cột tự xếp xuống gọn nếu card Gamma hẹp hơn 920px.
4. **Test ảnh lỗi 404 (`Demo_B13`):** Đòn số 3 cố tình gán URL `https://khong-ton-tai.invalid/anh.jpg` để minh họa fallback ảnh hỏng — đây là hành vi mong muốn của bài học, không phải lỗi hệ thống.

---

## 6. Phương án dự phòng khi phòng học mất Internet

Vì cả 7 Demo + `index.html` hoàn toàn **không phụ thuộc thư viện hay font ngoài mạng**, Thầy có 2 phương án dự phòng tức thì:
1. **Dự phòng tại chỗ trên trình duyệt (0 giây):** Trước giờ vào lớp, mở sẵn URL Hub và tab các buổi cần dùng trên trình duyệt máy trường; nếu giữa giờ mất Wi-Fi, toàn bộ nút bấm, confetti, âm thanh Web Audio và bộ đếm vẫn chạy bình thường 100%.
2. **Dự phòng cục bộ từ USB / Drive (khi mất mạng từ đầu buổi):** Chép cả thư mục `mmc1104-creative-lab` vào máy trường (ví dụ `C:\MMC1104_Creative_Lab\`), nhấp đúp mở thẳng `index.html` trên Chrome/Edge — mọi nút **Launch Demo ↗** đều dùng đường dẫn tương đối (`./Demo_...html`) nên chạy mượt ngay không cần server hay Internet.
