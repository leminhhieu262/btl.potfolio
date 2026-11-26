# Nhật ký sử dụng AI (AI Usage Log)

- **Dự án:** Website Portfolio Cá nhân (Single-Page)
- **Sinh viên thực hiện:** Lê Minh Hiếu
- **Mã sinh viên:** 2071020075
- **Đơn vị:** Ngành Công nghệ Thông tin – Đại học Đại Nam
- **Công cụ AI sử dụng:** Gemini
- **Ngày cập nhật:** 26/11/2026

---

## 1. Khởi tạo cấu trúc HTML5 và thanh điều hướng (`Navbar`)
- **Mục đích:** Xây dựng bộ khung HTML5 chuẩn ngữ nghĩa (`<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) và thanh điều hướng cố định đầu trang.
- **Prompt đã sử dụng:**
  > "Tạo khung HTML5 cho trang web Portfolio cá nhân dạng một trang cuộn dọc gồm thanh điều hướng sticky và 5 khu vực: Giới thiệu, Về tôi, Kỹ năng, Dự án, Liên hệ."
- **Kết quả AI hỗ trợ:** Gợi ý cấu trúc thẻ ngữ nghĩa và hệ thống đặt tên class theo chuẩn BEM (`navbar__inner`, `navbar__brand`, `navbar__links`).
- **Chỉnh sửa thủ công:** Việt hóa toàn bộ nhãn điều hướng, gắn liên kết neo (`#gioi-thieu`, `#ve-toi`, `#ky-nang`, `#du-an`, `#lien-he`) và đặt tên thương hiệu `LMH.Potfolio`.

## 2. Xây dựng phần mở đầu (`Hero`) và thông tin cá nhân (`Về tôi`)
- **Mục đích:** Tạo khu vực giới thiệu nổi bật kèm ảnh đại diện và bảng thông tin sinh viên.
- **Prompt đã sử dụng:**
  > "Thiết kế section Hero chia 2 cột gồm lời chào, 2 nút kêu gọi hành động và khung ảnh đại diện bo tròn; tiếp theo là section Về tôi chia 2 cột gồm định hướng nghề nghiệp và danh sách thông tin cá nhân."
- **Kết quả AI hỗ trợ:** Tạo cấu trúc lưới `.hero__grid` và `.about__grid` cùng danh sách `.info-list`.
- **Chỉnh sửa thủ công:**
  - Cập nhật thông tin cá nhân thực tế: Họ tên **Lê Minh Hiếu**, MSV **2071020075**, quê quán **Phú Thọ**, định hướng **Full-stack Developer**.
  - Thay đường dẫn ảnh mẫu bằng ảnh cá nhân `lmh.JPG` và bổ sung thuộc tính `alt` mô tả.

## 3. Hoàn thiện các mục Kỹ năng, Dự án tiêu biểu và Liên hệ
- **Mục đích:** Trình bày năng lực chuyên môn, các sản phẩm đã làm và kênh liên lạc trực tiếp.
- **Prompt đã sử dụng:**
  > "Tạo bố cục lưới 3 cột bằng CSS Grid cho các thẻ Kỹ năng, Dự án tiêu biểu (có ảnh minh họa) và thẻ thông tin Liên hệ."
- **Kết quả AI hỗ trợ:** Cung cấp mẫu thẻ `.skill-box`, `.project-card` và `.contact-card` đồng bộ về khoảng cách và bo góc.
- **Chỉnh sửa thủ công:**
  - Biên tập nội dung 3 nhóm kỹ năng: *HTML5 & CSS3 (Frontend)*, *JavaScript Cơ bản (Logic)*, *Git & GitHub (Công cụ)*.
  - Cập nhật 3 dự án cá nhân: *Portfolio V1*, *Web Quản lý bán hàng* và *Robot tránh vật cản*.
  - Tích hợp liên kết gọi nhanh (`tel:0981201175`), gửi email (`mailto:leminhhieu2628@gmail.com`) và thông tin bản quyền năm 2026 ở `<footer>`.

## 4. Tách tệp CSS (`styles.css`) và tối ưu hiển thị đa thiết bị (Responsive)
- **Mục đích:** Tách riêng phần định dạng khỏi HTML và đảm bảo giao diện hiển thị tốt trên cả máy tính lẫn điện thoại.
- **Prompt đã sử dụng:**
  > "Tách CSS ra file styles.css riêng, sử dụng tông màu xanh ngọc chủ đạo (#0f766e), hiệu ứng hover nâng thẻ và viết media query cho màn hình dưới 850px và 550px."
- **Kết quả AI hỗ trợ:** Khai báo hệ thống biến màu `:root`, hiệu ứng kính mờ cho `.navbar`, và các điểm ngắt `@media` chuyển lưới nhiều cột thành 1 cột trên thiết bị nhỏ.
- **Chỉnh sửa thủ công:** Kiểm tra hiển thị trên trình duyệt (DevTools), tinh chỉnh kích thước ảnh đại diện (`280px` trên desktop, `210px` trên mobile) và dùng `order: -1` để đưa ảnh lên trên phần chữ ở màn hình điện thoại.

---

## 5. Tổng kết mức độ sử dụng AI
- **Phần AI hỗ trợ:** Gợi ý khung HTML ngữ nghĩa, quy ước đặt tên class BEM, các thuộc tính CSS Grid/Flexbox và cấu trúc Media Queries.
- **Phần tự thực hiện:** Toàn bộ nội dung hồ sơ cá nhân, lựa chọn dự án/kỹ năng, liên kết ảnh thật, kiểm thử giao diện trên các kích thước màn hình và quản lý mã nguồn qua Git/GitHub.
