QUAY SỐ MAY MẮN – PWA

Cấu trúc:
- index.html: ứng dụng quay số
- manifest.webmanifest: thông tin cài đặt PWA
- sw.js: lưu cache để chạy offline
- icons/: biểu tượng ứng dụng

CÀI ĐẶT:
PWA cần được phục vụ qua HTTPS (hoặc localhost). Không thể cài PWA bằng cách mở file:// trực tiếp.

Cách đơn giản: GitHub Pages
1. Đăng nhập https://github.com và tạo repository mới, ví dụ: quay-so-may-man
2. Upload toàn bộ NỘI DUNG thư mục này (index.html, manifest.webmanifest, sw.js và thư mục icons) vào thư mục gốc repository.
3. Vào Settings > Pages.
4. Ở Build and deployment, chọn Deploy from a branch.
5. Chọn branch main và folder /(root), nhấn Save.
6. Đợi GitHub Pages xuất bản website. Đường dẫn thường có dạng:
   https://TEN-TAI-KHOAN.github.io/quay-so-may-man/
7. Mở đường dẫn đó bằng Chrome trên Android. Nhấn ⋮ > Cài đặt ứng dụng / Thêm vào màn hình chính.

Sau lần mở online đầu tiên, service worker sẽ cache các thành phần cần thiết để app có thể mở offline.
Nếu vừa cập nhật app mà vẫn thấy bản cũ, đóng app rồi mở lại hoặc xóa dữ liệu trang trong Chrome.
