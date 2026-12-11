# Changelog

## 3.4.4

- **Trang tài khoản/mua license mới**: mở `https://dkore.vndns.io.vn/hanetmqtt`
  thay cho portal cũ. Đăng nhập bằng tài khoản Hanet License hiện có; license,
  đơn hàng và thiết bị đã kích hoạt vẫn nằm trong dữ liệu cũ.
- Thêm tùy chọn `license_web_url` để đổi trang tài khoản/mua license. API
  kích hoạt/kiểm tra vẫn dùng `license_portal_url`.
- DKore tạo đơn PayOS mới và ghi order + license về Hanet License qua HMAC;
  retry không cấp trùng key.

## 3.4.3

- Tăng giới hạn payload sự kiện MQTT lên 256 KB, hỗ trợ `msg_id`/`event_id`
  và chuẩn hóa thời gian sự kiện.
- Trang Sự kiện MQTT tải payload khi mở, lọc topic và xuất JSONL.
