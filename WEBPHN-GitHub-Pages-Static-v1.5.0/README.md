# WEBPHN — GitHub Pages static export

Đây là bản HTML/CSS/JS tĩnh được xuất từ giao diện WEBPHN Agency v1.5.0 để chạy trên GitHub Pages.

## Cách xuất bản

1. Giải nén ZIP này.
2. Mở repository GitHub `webphn2.2`.
3. Chọn **Add file → Upload files**.
4. Upload **toàn bộ nội dung bên trong thư mục đã giải nén** lên thư mục gốc của repository (cùng cấp với `README.md`), không upload cả thư mục bọc `static-export`.
5. Commit changes.
6. Vào **Settings → Pages**, chọn `Deploy from a branch`, branch `main`, folder `/(root)`, rồi Save.

Trang chủ: `index.html`
Trang dịch vụ: `dich-vu/index.html`
Trang sứ mệnh: `su-menh/index.html`

## Lưu ý chức năng

- Bản này giữ lại giao diện, CSS, JavaScript, video và hình ảnh từ theme nguồn.
- GitHub Pages chỉ phục vụ nội dung tĩnh; các chức năng phụ thuộc PHP/WordPress (quản trị, bài viết động, lưu brief vào WordPress) không có backend trong bản này. Biểu mẫu brief phía trình duyệt có thể tạo nội dung để sao chép/tải xuống, nhưng không tự gửi/lưu vào WordPress.
- Đường dẫn tài nguyên được cấu hình cho repository `webphn2.2` tại tài khoản `namphps34322-netizen`. Nếu đổi tên repository hoặc tài khoản, cần cập nhật base URL trong HTML.
