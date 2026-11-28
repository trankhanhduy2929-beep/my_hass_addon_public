# Changelog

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
