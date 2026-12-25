# Changelog

## 0.1.0

- Ra mắt **Family VoIP — Gọi Gia Đình**: tổng đài nội bộ tự host cho Home Assistant, không cần tài khoản mạng xã hội hay số điện thoại.
- Thẻ gọi nhanh gia đình với avatar ảnh/biểu tượng, màu riêng, trạng thái online/offline/đang đổ chuông/đang bận; chạm là gọi thoại, nút riêng cho video và chat.
- Gọi thoại & video WebRTC P2P trong LAN: chuông + rung, nhận máy kiểu video hoặc chỉ nghe, từ chối, huỷ, chế độ nhiều thiết bị, báo nhỡ và lịch sử cuộc gọi trong chat.
- Chat nhóm và chat riêng: văn bản, ảnh, đang nhập, đã gửi/đã xem, chưa đọc, tải tin cũ, xoá/hết hạn phiên.
- Lọc âm thanh: WebRTC chống vọng/khử ồn + bộ lọc Web Audio (high-pass, nén, cổng ồn) với ba chế độ Tự động/Mạnh/Tắt.
- Tự tối ưu băng thông theo RTT, mất gói, băng thông khả dụng; bảng thông số kết nối trực tiếp trong cuộc gọi.
- Quản trị gia đình: thêm/sửa/xoá người thân, PIN 4–6 chữ số, ảnh đại diện tải lên, tên gia đình.
- Giao diện ingress trên Home Assistant, tự phục vụ HTTPS nội bộ cổng 8443 (chứng chỉ tự ký) và tự dò máy chủ UDP 8096 cho app Android.
- App Android native WebView (mã nguồn trong `android/`): tự tìm máy chủ, xin quyền micro/camera, chọn ảnh, giữ màn hình sáng khi gọi, ký APK bằng script không cần Gradle.
- Kiểm thử backend (REST, WebSocket, gọi, chat, TLS, discovery) và kiểm thử trình duyệt end-to-end với WebRTC thật.
