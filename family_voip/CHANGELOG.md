# Changelog

## 0.2.0

- **Nhóm trò chuyện tự tạo**: tạo nhóm với tên, biểu tượng, màu và thành viên; chat văn bản/ảnh, đang nhập, chưa đọc, lịch sử riêng cho từng nhóm. Người tạo hoặc quản trị trong nhóm đổi tên/màu/thành viên hoặc xoá nhóm; thành viên tự rời nhóm; chuyển quyền người tạo khi người tạo rời nhóm; xoá người thân tự cập nhật nhóm.
- **Gọi từ xa qua 4G**: bật sẵn STUN Google/Cloudflare; hỗ trợ TURN riêng (mật khẩu tĩnh hoặc `turn_secret` sinh mã tạm thời 24 giờ) và Cloudflare Realtime TURN (`cf_turn_key_id` + `cf_turn_secret`, cache mã 12 giờ, tự fallback STUN khi lỗi). Thêm tuỳ chọn `public_url` hiển thị địa chỉ ngoài mạng trong Cài đặt; bảng thông số cuộc gọi hiển thị đường truyền P2P hay qua TURN.
- **Quản trị đổi PIN**: quản trị gia đình đổi/đặt lại PIN của chính mình mà không cần PIN cũ (ở cả Cài đặt và sửa hồ sơ); vẫn đặt lại PIN người khác như trước. Thành viên thường tự đổi PIN cần nhập PIN hiện tại; sửa hồ sơ của mình có thêm ô PIN hiện tại khi cần.
- Cập nhật giao diện Cài đặt (trạng thái gọi 4G, địa chỉ ngoài mạng), gợi ý cuộc gọi, tài liệu và kiểm thử backend/E2E.
- Nâng cấp DB tự động: thêm bảng `chat_groups`, `chat_group_members`; dữ liệu gia đình, tin nhắn và ảnh cũ giữ nguyên.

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
