# Changelog

## 0.3.4 - 2026-12-02

- Thêm liên kết nhỏ “Hệ sinh thái DKore” ở cuối panel.

## 0.3.3 - 2026-12-02

- Bản x86_64 được build lại từ source với CPU feature detection của ring bị tắt,
  tránh SIGILL trên CPU cũ (AMD Jaguar/A6-5200, Ivy Bridge, VM CPUID thiếu AVX2/ADX/BMI2).
- arm64 tiếp tục dùng binary chính thức của OpenTunnel 0.7.0.
- Không thay đổi cấu hình, API hay luồng tunnel.

## 0.3.2 - 2026-12-02

- Ghi mã thoát và tên tín hiệu khi CLI dừng, thay vì chỉ dòng tiến trình cuối.
- Tự chạy curl từ bên trong container sau lỗi tạo tunnel, ghi DNS/IP, mã HTTP,
  thời gian kết nối/TLS để phân biệt lỗi mạng container với lỗi CLI.
- Không thay đổi cấu hình hay luồng tạo tunnel hiện tại.

## 0.3.0 - 2026-12-01

- Thêm `extra_routes` để mở nhiều add-on/dịch vụ dưới cùng một tunnel; một
  chứng chỉ wildcard bao phủ tất cả route.
- Mỗi route có URL riêng dạng `https://<route>.<tunnel>.opentunnel.xyz` và
  được hiển thị trong panel.
- Lớp bảo vệ HAProxy tạo frontend riêng cho từng route nhưng dùng chung bảng
  giới hạn request theo IP.
- Tăng mặc định `rate_limit_per_minute` lên 600 cho nhiều dịch vụ.
- Thêm kiểm thử route phụ, cấu hình nhiều frontend/backend và smoke test
  HAProxy định tuyến hai route.

## 0.2.0 - 2026-11-28

- Thêm lớp bảo vệ tùy chọn `protect` dùng HAProxy trên loopback và PROXY
  protocol từ OpenTunnel.
- Giới hạn request theo IP qua `rate_limit_per_minute` (mặc định 300/phút).
- Xoá `Forwarded`/`X-Forwarded-*` do khách gửi và đặt lại IP thật cho Home
  Assistant; hỗ trợ `trusted_proxies` của HA.
- Thêm trạng thái lớp bảo vệ trong panel và hướng dẫn cấu hình HAProxy,
  `trusted_proxies`, giới hạn DDoS.
- Bump add-on lên 0.2.0; dùng base Python Alpine 3.24 và cài HAProxy.

## 0.1.3 - 2026-11-28

- Bỏ tùy chọn `start_paused`; add-on luôn khởi động ở trạng thái bật.
- Tạm dừng tunnel chỉ có hiệu lực trong phiên hiện tại, không lưu qua restart.
- Giữ nguyên audit log, chống CSRF và các security headers của 0.1.2.

## 0.1.2 - 2026-11-28

- Thêm tùy chọn `start_paused` luôn khởi động ở trạng thái tạm dừng.
- Chống CSRF cho các thao tác từ panel bằng header nội bộ.
- Ghi audit log thao tác kèm user Home Assistant khi có.
- Siết thêm security headers và ẩn chi tiết phiên bản server.
- Bổ sung hướng dẫn tăng cường bảo mật và lớp xác thực thứ hai.

## 0.1.1 - 2026-11-28

- Thêm nút tạm dừng / bật lại tunnel, lưu trạng thái qua lần khởi động.
- Thêm tùy chọn `auto_stop_minutes` tự tạm dừng khi không có kết nối.
- Thêm đổi URL ngẫu nhiên có xác nhận để vô hiệu hóa URL cũ.
- Build trên base Python Alpine 3.24 thay vì Alpine 3.19 đã hết hỗ trợ.
- Thêm unit test cho helper và smoke test image trong CI.

## 0.1.0 - 2026-11-28

- Bản đầu tiên của add-on OpenTunnel Remote Access.
- Tạo URL HTTPS công khai cho Home Assistant, giữ khóa TLS trên máy chủ nhà.
- Panel Ingress hiển thị URL, QR, trạng thái tunnel, chứng chỉ và nhật ký.
- Tự tạo tunnel, tự kết nối lại và có watchdog cho tiến trình quản lý.
- Tùy chọn máy chủ OpenTunnel tự dựng, CA riêng và mức nhật ký.
