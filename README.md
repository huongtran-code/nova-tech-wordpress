# NOVA TECH – Website Doanh Nghiệp (WordPress)

Dự án xây dựng website giới thiệu doanh nghiệp công nghệ **NOVA TECH** trên nền tảng **WordPress**, tập trung vào phong cách thiết kế **Modern Corporate – Professional Technology** với bố cục rõ ràng, hiển thị chuẩn Responsive trên máy tính và thiết bị di động.

> **Lưu ý bảo mật:** Repository này chỉ lưu trữ tài liệu dự án, ảnh chụp giao diện (screenshots) và mã nguồn tùy chỉnh (CSS/HTML). Mã nguồn lõi WordPress (`wordpress/`) và cơ sở dữ liệu (`*.sql`) được loại trừ hoàn toàn để đảm bảo an toàn thông tin.

---

## 1. Thông tin doanh nghiệp

- **Tên doanh nghiệp:** NOVA TECH
- **Địa chỉ:** 8A Tôn Thất Thuyết, Cầu Giấy, Hà Nội (tích hợp bản đồ Google Maps)
- **Email liên hệ:** [contact@novatech.vn](mailto:contact@novatech.vn)

---

## 2. Công nghệ & Plugin sử dụng

| Thành phần | Công cụ / Công nghệ | Vai trò |
|---|---|---|
| CMS | WordPress | Hệ quản trị nội dung chính |
| Theme | Astra | Giao diện tối ưu hiệu năng và chuẩn Responsive |
| Page Builder | Spectra | Xây dựng bố cục khối nội dung (Gutenberg blocks) |
| Form liên hệ | WPForms Lite | Biểu mẫu tiếp nhận thông tin và yêu cầu khách hàng |
| Tối ưu SEO | Rank Math SEO | Hỗ trợ tối ưu hóa công cụ tìm kiếm |
| Bản đồ | Google Maps Embed | Nhúng bản đồ vị trí doanh nghiệp tại trang Liên hệ |
| Tùy chỉnh | HTML / CSS | Xây dựng trang Tin tức bằng HTML và tùy chỉnh Footer |
| Môi trường dev | XAMPP & MySQL | Môi trường phát triển cục bộ trên Windows |

---

## 3. Cấu trúc website (6 trang chính)

1. **Trang chủ** — Tổng quan doanh nghiệp, dịch vụ nổi bật, lợi thế cạnh tranh và đánh giá khách hàng.
2. **Giới thiệu** — Thông tin doanh nghiệp, tầm nhìn và định hướng phát triển.
3. **Dịch vụ** — Danh mục các dịch vụ công nghệ cung cấp.
4. **Dự án** — Các dự án tiêu biểu đã triển khai.
5. **Tin tức** — Trang hiển thị tin tức được xây dựng bằng HTML tùy chỉnh.
6. **Liên hệ** — Form liên hệ WPForms, thông tin liên lạc (`contact@novatech.vn`) và bản đồ Google Maps (`8A Tôn Thất Thuyết, Cầu Giấy, Hà Nội`).

---

## 4. Bảng màu & Thiết kế giao diện

- **Xanh navy:** `#173B68`
- **Xanh dương:** `#2878D0`
- **Xám sáng:** `#F3F6FA`
- **Trắng:** `#FFFFFF`

---

## 5. Cấu trúc thư mục repository

```text
nova-tech-wordpress/
├── README.md                    # Giới thiệu tổng quan dự án
├── PROJECT_DOCUMENTATION.md     # Tài liệu chi tiết dự án
├── .gitignore                   # Loại trừ file hệ thống, file nhạy cảm và WordPress core
├── screenshots/                 # Ảnh chụp giao diện các trang và thành phần
│   ├── Trang chủ.png
│   ├── Giới thiệu.png
│   ├── Dịch vụ.png
│   ├── Dự án.png
│   ├── Tin tức.png
│   ├── Liên hệ .png
│   ├── Menu.png
│   └── Chân trang.png
├── custom-code/                 # Mã nguồn tùy chỉnh (CSS & HTML nhúng)
│   ├── custom.css               # CSS tùy chỉnh Footer và giao diện Astra
│   └── contact-map.html         # Mã nhúng bản đồ Google Maps (8A Tôn Thất Thuyết)
└── assets/                      # Tài nguyên hình ảnh thương hiệu (logo, banner, ...)
```

---

## 6. Ảnh chụp giao diện (Screenshots)

| Trang / Thành phần | Tệp ảnh |
|---|---|
| Trang chủ | [`screenshots/Trang chủ.png`](screenshots/Trang%20ch%E1%BB%A7.png) |
| Giới thiệu | [`screenshots/Giới thiệu.png`](screenshots/Gi%E1%BB%9Bi%20thi%E1%BB%87u.png) |
| Dịch vụ | [`screenshots/Dịch vụ.png`](screenshots/D%E1%BB%8Bch%20v%E1%BB%A5.png) |
| Dự án | [`screenshots/Dự án.png`](screenshots/D%E1%BB%B1%20%C3%A1n.png) |
| Tin tức | [`screenshots/Tin tức.png`](screenshots/Tin%20t%E1%BB%A9c.png) |
| Liên hệ | [`screenshots/Liên hệ .png`](screenshots/Li%C3%AAn%20h%E1%BB%87%20.png) |
| Thanh điều hướng (Menu) | [`screenshots/Menu.png`](screenshots/Menu.png) |
| Chân trang (Footer) | [`screenshots/Chân trang.png`](screenshots/Ch%C3%A2n%20trang.png) |

---

## 7. Tài liệu chi tiết

Xem đầy đủ quá trình triển khai, kiến trúc trang, kết quả đạt được và hướng phát triển tại [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md).
