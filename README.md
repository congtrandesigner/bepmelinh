# Website Bếp MeLinh

Giao diện: HTML, CSS, JavaScript thuần. Nhận đơn, trang quản lý và gửi mail: PHP (từ 7.4, có `pdo_sqlite`, `mbstring`, `openssl`). Không cần cài MySQL.

- **Xem thử giao diện:** mở `index.html` bằng trình duyệt (đơn chỉ là chế độ thử).
- **Chạy thử đầy đủ trên máy:** mở terminal tại thư mục này, chạy `php -S localhost:8000`, rồi vào `http://localhost:8000` và `http://localhost:8000/admin/`.
- **Đưa lên mạng:** dùng hosting có PHP; tải toàn bộ nội dung thư mục này lên **thư mục gốc** của tên miền. Trang 404 dùng đường dẫn từ gốc nên không đặt trong thư mục con. Nếu máy chủ không tự nhận `404.html`, cần khai báo file này làm trang lỗi 404.

## Bắt buộc trước khi mở bán

1. **Cấu hình trong `server/config.php`:**
   - `mat_khau_admin`: mật khẩu trang `/admin/`, ít nhất 10 ký tự.
   - `mail_nhan`: mail nhận báo đơn.
   - `smtp`: hộp thư dùng để gửi. Với Gmail: bật xác minh 2 bước, tạo "Mật khẩu ứng dụng" và điền vào `mat_khau`.
   - `dia_chi_web`: để mail có link mở trang quản lý.

   Sau đó đặt thử một đơn, kiểm tra cả trang `/admin/` lẫn hộp thư (xem cả mục Spam).
2. **Số điện thoại:** đã điền `0903 666 554`. Nếu đổi số, thay cả `0903 666 554` và `0903666554` trong mọi file `.html` và trong `assets/js/app.js`. Số thứ hai `0793 333 234` chỉ nằm ở cuối mỗi file `.html`.
3. **Địa chỉ, link Facebook và Zalo:** đã điền. Nếu đổi, sửa ở cuối mỗi file `.html`.
4. **Kiểm tra lại nội dung món:** giá, vị pizza, thành phần, hạn dùng, dị ứng, chính sách bảo mật phải đúng với món thật của quán.
5. **Tên miền:** đã điền `https://bepmelinh.com` trong các file `.html`, `sitemap.xml` và `robots.txt`. Nếu đổi tên miền, thay ở cả ba nơi. Nếu hosting cho chọn, chuyển `www` và `http` về `https://bepmelinh.com`.
6. **Giấy phép font:** thêm `OFL.txt` của Roboto và Lobster vào `assets/fonts/`.

## Nhận đơn và quản lý

- Khách gửi đơn → `api/dat-hang.php` tính lại tiền theo bảng giá, lưu đơn, rồi gửi mail. Mail lỗi thì đơn vẫn được lưu, trang quản lý hiện lý do và nút "Gửi lại mail".
- `/admin/`: xem, tìm, lọc đơn theo trạng thái và ngày/tháng/năm, bấm gọi khách, đổi trạng thái, xoá đơn. Trang tự báo khi có đơn mới nếu đang mở.
- Đơn nằm trong `server/data/don-hang-….sqlite`. **Sao lưu file này thường xuyên. Khi cập nhật website, không xoá hay ghi đè `server/data/` và `server/config.php`.**
- Thư mục `server/data/` phải cho PHP ghi. Trên máy chủ Nginx (không đọc `.htaccess`), cần chặn truy cập `/server/` trong cấu hình.
- Website phải chạy HTTPS, vì có mật khẩu và thông tin khách.

## Sửa thường ngày: `assets/js/config.js`

| Việc | Cách sửa |
|---|---|
| Đổi giá | sửa số trong `flavors`, `combos` hoặc `price` |
| Hết cả món | `soldOut: true` |
| Hết một vị / lựa chọn | `soldOutOptions: ["Hải sản"]` |
| Giá cũ gạch ngang cạnh combo | `comboOld: { 5: 250000, 10: 500000 }` (chỉ hiển thị, không tính tiền) |
| Giới hạn một vị trong combo | `comboMax: { "Hải sản": { 5: 1, 10: 2 } }`: combo 5 bánh tối đa 1, combo 10 bánh tối đa 2. Ghi `"*"` thay tên vị để áp dụng cho mọi vị |
| Thêm video | chép file vào `assets/video/`, điền `video: "assets/video/pizza.mp4"` |

Giá hiển thị tự cập nhật theo file này. Riêng khối `application/ld+json` dành cho Google nằm trong `index.html` của từng món: khi đổi giá hoặc hết hàng lâu ngày, sửa cả ở đó.

## Để Google tìm thấy web

1. Khi web đã chạy trên tên miền thật, vào Google Search Console, thêm `bepmelinh.com` và gửi `https://bepmelinh.com/sitemap.xml`.
2. Tạo Google Business Profile (Google Maps) với đúng tên, địa chỉ, số điện thoại như cuối trang web.
3. Gắn link web vào trang Facebook và Zalo của quán.
4. Thêm trang món mới hoặc bài blog mới thì thêm một dòng vào `sitemap.xml`.
5. Không để file nén (`.zip`) của web trên hosting: trong đó có mật khẩu và đơn hàng.

## Thêm bài blog

1. Chép `blog/do-an-tiec-tat-nien-tai-nha-nau-nhanh-hcm.html` thành file mới trong `blog/`. Đặt tên file không dấu, các chữ nối bằng gạch ngang.
2. Sửa tiêu đề, mô tả, ngày, nội dung và ảnh. Sửa cả link `canonical`, `og:url` và các khối `application/ld+json` theo tên file mới.
3. Trong `blog/index.html`, chép một khối `<article class="post-card">` lên đầu danh sách (bài mới nhất đứng đầu), rồi sửa link, ảnh, ngày, tiêu đề, mô tả.
4. Thêm link bài vào `sitemap.xml`.

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang chủ |
| `pizza/20-cm/`, `pizza/16-cm/`, `pizza/12-cm/` | Chi tiết pizza |
| `my-y/`, `banh-gao-tobokki/`, `pho-mai-que-keo-soi/`, `cha-gio-hai-san-phu-bot-xu/` | Chi tiết các món khác |
| `gio-hang/`, `dat-hang-thanh-cong/` | Giỏ hàng, xác nhận đơn |
| `blog/` | Danh sách bài viết (`blog/index.html`) và từng bài (`blog/<ten-bai>.html`) |
| `chinh-sach-bao-mat/`, `404.html` | Chính sách, trang lỗi |
| `assets/css/tokens.css` | Màu, cỡ chữ, khoảng cách từ design tokens (Primitive + Semantic) |
| `assets/css/style.css`, `icons.css` | Giao diện, biểu tượng |
| `assets/js/app.js` | Giỏ hàng, biểu mẫu, popup |
| `api/dat-hang.php` | Nhận đơn |
| `admin/` | Trang quản lý đơn |
| `server/` | Cấu hình, dữ liệu đơn, gửi mail (PHPMailer 6.10.0, giấy phép LGPL 2.1) |
