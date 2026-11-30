# ILoveMovies - Website Cửa Hàng Phim Trực Tuyến (ASP.NET Core MVC)

- **Sinh viên thực hiện:** Ngô Hà Giang
- **MSSV:** 31241026193
- **Môn học:** Phát triển ứng dụng Thương mại điện tử
- **Giảng viên hướng dẫn:** TS. Nguyễn Mạnh Tuấn
- **Link website triển khai (Somee):** http://uehptudw31241026193.somee.com/

---

## 1. Mục tiêu website
Xây dựng ứng dụng web thương mại điện tử bán/cung cấp phim trực tuyến **ILoveMovies** theo kiến trúc ASP.NET Core MVC, cho phép người dùng duyệt danh mục phim theo thể loại, xem chi tiết sản phẩm, quản lý giỏ hàng, đặt hàng và nhận email xác nhận tự động, đồng thời hỗ trợ quản trị viên quản lý danh sách phim và thể loại.

## 2. Công nghệ sử dụng
- **Framework:** ASP.NET Core MVC (.NET 10.0)
- **Ngôn ngữ lập trình:** C#, HTML5, CSS3, JavaScript, Razor View
- **Cơ sở dữ liệu & ORM:** Microsoft SQL Server, Entity Framework Core (Code First & Migrations)
- **Xác thực người dùng:** ASP.NET Core Identity
- **Gửi email tự động:** SMTP Gmail (`System.Net.Mail`)
- **Triển khai (Deployment):** Hosting Somee (IIS)

## 3. Các chức năng chính
- **Trang chủ & Danh mục sản phẩm:** Hiển thị danh sách phim kèm poster, xếp hạng, giá bán, tóm tắt nội dung, ngày phát hành và thể loại.
- **Phân loại & Xem chi tiết:** Lọc phim theo từng thể loại (*Hoạt Hình*, *Phiêu Lưu*, *Lãng Mạn*, *Viễn Tưởng*) và xem thông tin chi tiết từng phim.
- **Quản lý phim & Thể loại (CRUD):** Thêm mới, chỉnh sửa, xem chi tiết, xóa phim (hỗ trợ upload ảnh poster) và quản lý danh mục thể loại.
- **Giỏ hàng & Thanh toán (Session & Checkout):** Thêm phim vào giỏ hàng, tính tổng số lượng/thành tiền bằng Session, lưu thông tin đơn hàng vào SQL Server và gửi email xác nhận đơn hàng cho khách hàng.
- **Đăng ký & Đăng nhập:** Quản lý tài khoản người dùng qua ASP.NET Core Identity.

## 4. Cấu trúc thư mục
```text
ASP-CORE/
├── README.md                          # Tài liệu hướng dẫn và mô tả dự án
├── SourceCode/                        # Mã nguồn ứng dụng ASP.NET Core MVC
│   └── 31241026193_NgoHaGiang/
│       ├── Controllers/               # Xử lý điều hướng và logic nghiệp vụ (Movies, Genres)
│       ├── Data/                      # ApplicationDbContext cấu hình EF Core & Identity
│       ├── Extension/                 # SessionExtensions hỗ trợ lưu trữ giỏ hàng
│       ├── Migrations/                # Các bản ghi khởi tạo và cập nhật lược đồ CSDL
│       ├── Models/                    # Các lớp thực thể (Movie, Genre, Cart, ShippingDetail...)
│       ├── Views/                     # Giao diện người dùng Razor (.cshtml)
│       ├── wwwroot/                   # Tài nguyên tĩnh (CSS, JS, thư viện và thư mục images/)
│       ├── appsettings.example.json   # File cấu hình mẫu (đã ẩn thông tin nhạy cảm)
│       └── Program.cs                 # Cấu hình dịch vụ và pipeline của ứng dụng
└── Report/                            # Báo cáo đồ án cá nhân
    ├── BaiTap_CaNhan_ASP_CORE_LMS.docx
    └── images/                        # Ảnh chụp màn hình minh chứng hệ thống