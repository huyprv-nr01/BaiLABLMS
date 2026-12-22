# 89244020125 - Nguyễn Long Huy | Website Bán Vé / Phim (ASP.NET Core MVC)

Đồ án cá nhân môn **Phát triển ứng dụng Web / Thương mại điện tử** — xây dựng website quản lý và đặt phim theo phong cách giao diện tối (Dark Emerald Green `#22c55e`) bằng **ASP.NET Core MVC (.NET 10)**.

## Thông tin sinh viên
* **Họ và tên:** Nguyễn Long Huy
* **MSSV:** `89244020125`
* **Trường:** Đại học Kinh tế TP. Hồ Chí Minh (UEH)

## Liên kết
* **Website Live (Somee):** https://uehptudw89244020125.somee.com
* **Source Code (GitHub):** https://github.com/huyprv-nr01/BaiLABLMS

## Công nghệ sử dụng
* **Framework:** ASP.NET Core MVC (.NET 10)
* **Cơ sở dữ liệu:** SQL Server (`PTUDW_89244020125`) với Entity Framework Core
* **Xác thực:** ASP.NET Core Identity (Đăng ký / Đăng nhập)
* **Giỏ hàng:** Session Cart
* **Gửi email:** Gmail SMTP (gửi xác nhận đơn hàng sau khi Checkout)
* **Giao diện:** HTML5, CSS3, JavaScript, Bootstrap (tùy biến theme tối & xanh ngọc lục bảo `#22c55e`)

## Chức năng chính
* **Trang chủ & Banner:** Hero Carousel tự động chuyển slide, hiển thị danh sách phim theo thể loại.
* **Quản lý phim (CRUD):** Thêm, sửa, xóa, xem chi tiết thông tin phim và kiểm tra dữ liệu (Validation).
* **Giỏ hàng & Thanh toán (Checkout):** Thêm/xóa phim, cập nhật số lượng bằng Session, lưu đơn hàng vào `HoaDons`, `ChiTietHoaDons`, `ShippingDetails` và gửi email xác nhận qua Gmail.
* **Tài khoản người dùng:** Đăng ký và đăng nhập bằng ASP.NET Core Identity.
* **Chính sách bảo mật:** Trang Privacy và footer thông tin sinh viên.

## Cấu trúc thư mục
├── Areas/Identity/Pages/       # Giao diện & cấu hình Identity
├── Controllers/                # Các Controller xử lý nghiệp vụ
├── Data/                       # DbContext và cấu hình dữ liệu
├── Extension/                  # Các lớp mở rộng (Session helper, ...)
├── Migrations/                 # Lịch sử EF Core Migrations
├── Models/                     # Các lớp thực thể & ViewModel
├── Properties/                 # Cấu hình chạy ứng dụng (launchSettings)
├── Validation/                 # Custom Validation Attributes
├── Views/                      # Giao diện Razor Views
├── wwwroot/                    # Tài nguyên tĩnh (CSS, JS, hình ảnh, lib)
├── .gitignore                  # Chặn bin, obj, publish, appsettings.json, app.db
├── 89244020125_NguyenLongHuy.csproj
└── Program.cs                  # Điểm khởi chạy và cấu hình dịch vụ
