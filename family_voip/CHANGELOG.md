# Changelog

## 0.5.3

- **Chế độ demo cho Google Play review**: màn hình đầu có nút **Dùng thử bản demo (không cần máy chủ)**. Bản demo mở giao diện Gọi Gia Đình thật trên WebView với dữ liệu mẫu cục bộ (gia đình Demo, 5 thành viên, nhóm trò chuyện, tin nhắn, lịch sử cuộc gọi, hồ sơ, cài đặt). Không cần máy chủ, không gọi mạng, không dùng micro/camera thật.
  - Mock REST API + WebSocket + native bridge trong `android/demo-assets/demo-mock.js`: gửi tin có tự động trả lời, gọi thoại/video mô phỏng (video canvas, lọc ồn, đường âm thanh, thông số), cuộc gọi đến thử, thêm/sửa thành viên, đổi tên nhà, tạo nhóm, gửi ảnh, đăng nhập lại hồ sơ khác.
  - Thanh **DEMO** cố định trên đầu giao diện: ghi rõ dữ liệu mẫu trên máy, nút **Gọi đến thử** và **Thoát demo** (trở lại màn hình nhập máy chủ). Giữ nguyên brand, light/dark, responsive 320–1920px.
  - Asset demo đóng gói lúc build từ `app/static` + `android/demo-assets`: task Gradle `prepareDemoAssets` và bước chuẩn bị trong `build_apk.sh`.
- **App Android 0.5.3**: `versionCode` 8; ký cùng upload key; cài đè trực tiếp 0.4.0/0.5.0/0.5.1/0.5.2. Thêm `DemoBridge` (JavaScript interface `FamilyVoipDemo`) và `DemoWebViewClient` phục vụ asset tại `https://demo.familyvoip.local/`.
- **Add-on 0.5.3**: bump version đồng bộ cùng kho mã; không đổi API, giao diện web, giao thức hay dữ liệu (Docker image mới chỉ đổi nhãn phiên bản và tài liệu/Android source). SDK Android giữ `0.5.1`.
- Tài liệu `PLAY_STORE.md`: hướng dẫn reviewer (App access), khai báo foreground service/quyền và checklist trước khi upload Play.

## 0.5.2

- **Sửa màn hình đen sau khi đăng nhập trên tablet Android 16**:
  - Gỡ toàn bộ `backdrop-filter` khỏi giao diện (sidebar, thanh điều hướng dưới, nền modal, nút gọi, thông số kết nối). Trên WebView Android 16 (nhất là tablet màn lớn), lớp blur dễ làm compositor vẽ đen cả trang sau khi vào giao diện chính; các bề mặt kính chuyển sang nền gần đặc (`--surface-glass` 0.96), giữ nguyên bảng màu ấm/xanh thông/gạch nung và light/dark.
  - **SDK Android 0.5.1**: bỏ ép `WebView.setLayerType(LAYER_TYPE_HARDWARE)`, dùng layer mặc định (`LAYER_TYPE_NONE`) để WebView không bị mất layer/đen sau hộp thoại quyền hoặc khi resume trên Android 16; UA `FamilyVoipAndroid/0.5.1-sdk`.
  - **App Android 0.5.2**: `versionCode` 7; bỏ `fitsSystemWindows` trùng với xử lý insets edge-to-edge.
  - Add-on 0.5.2; không đổi giao thức, dữ liệu hay cấu hình.

## 0.5.1

- **Cấu hình nhanh bằng tên miền**: tuỳ chọn `public_url` tự chuẩn hoá (tự thêm `https://` nếu thiếu, bỏ `/` cuối) để dùng ngay trong app và khi chia sẻ.
- **Web Cài đặt → Gọi trên điện thoại**: thêm nút **Mở nhanh trong app** cho địa chỉ công khai (`public_url`) và biểu tượng điện thoại cho từng địa chỉ LAN. Bấm là mở app Gọi Gia Đình qua liên kết `familyvoip://connect?url=...`, app tự điền máy chủ và kết nối ngay.
- **App Android 0.5.1**: nhận liên kết `familyvoip://connect?url=...` (từ nút trên web, QR/trình duyệt) để tự động kết nối; thêm nút **Dán địa chỉ đã sao chép** ở màn hình đầu (tự tách URL từ văn bản copy, chuẩn hoá, kết nối ngay). `versionCode` 6.
- Tài liệu hướng dẫn dùng tên miền riêng (subdomain trỏ tới add-on HTTPS 8443 qua Cloudflare Tunnel/reverse proxy) và đặt `public_url`.
- Không đổi SDK Android (vẫn `0.5.0`), không đổi giao thức hay dữ liệu.

## 0.5.0

- **Giao diện tối ưu theo thiết bị**: bố cục mới dùng đúng không gian trên điện thoại nhỏ (320–430px), điện thoại xoay ngang, tablet, laptop và màn hình rộng:
  - Sidebar tự thu thành dải icon ở màn 961–1260px để nhường chỗ cho nội dung; màn rộng trên 1260px giữ sidebar đầy đủ.
  - Điện thoại: thẻ gọi nhanh gọn 2 cột (1 cột dưới 360px), nhãn trạng thái góc thẻ; mở hội thoại sẽ ẩn topbar và bottom nav để chat full màn hình, ô soạn tin luôn nằm trên bàn phím; mục Cài đặt xếp một cột, mục "Gọi trên điện thoại" đưa lên đầu.
  - Tablet/màn rộng: mục Cài đặt chia cột cân bằng; lưới thẻ gọi tự lấp đầy bề ngang; trang đăng nhập/chọn hồ sơ gọn hơn trên màn thấp.
  - Cuộc gọi: hàng nút điều khiển co giãn, không còn rớt hàng ở màn 320px; màn hình thấp/xoay ngang thu gọn avatar, dock điều khiển và danh sách cuộc gọi đến.
  - Modal trên điện thoại chuyển dạng tấm trượt từ đáy, ô nhập dùng cỡ 16px để không bị tự phóng to; giữ nguyên bảng màu ấm, nút chính xanh thông và light/dark mode.
- **Sửa lỗi Android 12–16 chặn chạy nền và cắt micro**:
  - Foreground service khai báo thêm type `microphone` và `camera` cùng quyền `FOREGROUND_SERVICE_MICROPHONE`, `FOREGROUND_SERVICE_CAMERA`. Khi bắt đầu cuộc gọi lúc app đang mở, service nâng type để Android 11+ không cắt micro (và camera với gọi video) khi người dùng chuyển app, khoá màn hình hoặc vuốt khỏi đa nhiệm; kết thúc cuộc gọi hạ về `specialUse`.
  - Cuộc gọi vẫn giữ FGS micro/camera kể cả khi người dùng đã tắt công tắc **Trực tuyến nền**; service chỉ sống trong thời gian cuộc gọi.
  - Bọc an toàn mọi lệnh khởi động foreground service (`ForegroundServiceStartNotAllowedException`, `SecurityException`): nếu hệ thống chặn thì không crash app; `BootReceiver` kiểm tra lại sau 2,5 giây và đăng thông báo nhắc mở app khi bị Android 15/16 hoặc ROM hãng chặn tự bật lại.
  - WebView chỉ cấp quyền micro/camera cho đúng origin máy chủ add-on đã cấu hình.
  - `MainActivity` xử lý edge-to-edge và insets (thanh hệ thống, camera cutout, bàn phím) cho targetSdk 36, không còn nội dung bị che.
  - Yêu cầu miễn tối ưu pin trực tiếp (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`), kiểm tra `isBackgroundRestricted()`, thêm nút mở cài đặt tự khởi chạy theo ROM hãng (Xiaomi, Huawei/Honor, OPPO/Realme/OnePlus, vivo/iQOO, Asus, Meizu) và mở cài đặt ứng dụng.
  - Web gọi trước quyền micro/camera trước khi tạo/nghe cuộc gọi trên app Android; thiếu quyền sẽ xin quyền và báo rõ thay vì thất bại im lặng.
  - Mục **Chạy nền & quyền micro** trong Cài đặt hiển thị trạng thái từng mục (micro, camera, tối ưu pin, hạn chế chạy nền, thông báo, toàn màn hình) kèm nút sửa nhanh và tự cập nhật khi quay lại từ cài đặt hệ thống.
- **SDK Android 0.5.0**: thêm bridge `hasMicrophonePermission`, `hasCameraPermission`, `hasCallPermissions`, `requestCallPermissions`, `requestNotificationPermission`, `isBackgroundRestricted`, `hasAutoStartSettings`, `openAutoStartSettings`, `openAppSettings`; callback `__familyVoipNativePermissionsChanged`; `startCallAudio`/`stopCallAudio` tự nâng/hạ foreground service type; manifest SDK tự gộp quyền mới. Chi tiết trong repo `family_voip_android_sdk` phát hành `v0.5.0`.
- **App Android 0.5.0**: `versionCode` 5, ký upload key; cài đè trực tiếp lên 0.4.0. Không đổi cơ sở dữ liệu, không cần nâng cấu hình add-on.

## 0.4.0

- **Thông báo tin nhắn mới và cuộc gọi nhỡ khi app đóng**: service nền xử lý thêm `chat:message` và `call:ended`, hiện thông báo “Tin nhắn mới từ Mẹ” (hoặc tên nhóm) và “Cuộc gọi nhỡ từ Bố”. Bấm thông báo tin nhắn mở đúng hội thoại; thông báo cuộc gọi nhỡ có nút **Gọi lại** và bấm thân thông báo mở trang Gọi nhanh. Khi app đang mở trước mắt người dùng, giao diện web tiếp tục xử lý để tránh thông báo trùng.
- **Tự bật lại trực tuyến nền sau khi khởi động lại máy**: thêm `BootReceiver` cho `BOOT_COMPLETED` và `MY_PACKAGE_REPLACED`. Android 15 và một số ROM hãng có thể chặn khởi động foreground service từ nền; khi đó mở app để bật lại.
- **Tối ưu pin**: service chỉ giữ wake lock và Wi-Fi lock khi app chạy nền, nhả khoá khi app đang mở; Cài đặt → Gọi trên điện thoại có công tắc **Trực tuyến nền** để tắt hẳn kết nối nền khi muốn tiết kiệm pin. Chưa có số đo tiêu hao 24 giờ trên thiết bị thật.
- **Điều khiển âm thanh trong cuộc gọi**: nút **Âm thanh** chuyển giữa loa ngoài, ống nghe, tai nghe có dây và Bluetooth (Android 12+; lần đầu chọn Bluetooth sẽ xin quyền `BLUETOOTH_CONNECT`).
- **Kiểm tra bản cập nhật**: nút **Kiểm tra bản cập nhật** trong Cài đặt mở trang GitHub Releases của repo APK.
- **Bảo mật**: token trực tuyến nền được mã hoá AES-GCM bằng khoá trong Android Keystore (tự mã hoá lại token văn bản thường của bản 0.3.0); thêm mục **Thiết bị đang đăng nhập** trong Cài đặt để xem thiết bị và thu hồi phiên từ xa (quản trị thấy được toàn bộ gia đình). Thu hồi phiên sẽ đóng WebSocket của thiết bị đó ngay.
- **Đăng nhập có tên thiết bị**: phiên mới lưu nhãn thiết bị/trình duyệt để dễ nhận biết khi quản lý.
- **Giao thức WebSocket**: `chat:message` gửi kèm `conversation` (`key`, `kind`, `name`); `call:ended` gửi kèm `status`. Tương thích ngược với client cũ.
- **App Android 0.4.0**: `versionCode` 4, ký bằng upload key cho bản phát hành; người đang cài APK debug 0.2.0 cần gỡ bản cũ một lần. Thay đổi API SDK: xem repo `family_voip_android_sdk` phát hành `v0.4.0`.

## 0.3.0

- **App Android chạy nền nhận cuộc gọi (APK 0.2.0)**: thêm foreground service với thông báo thường trực “Gọi Gia Đình đang trực tuyến”. Service tự giữ một kết nối WebSocket riêng, wake lock và Wi-Fi lock nên điện thoại vẫn online khi app thu nhỏ, khoá màn hình hoặc bị vuốt khỏi đa nhiệm.
- **Chuông và trả lời từ màn hình khoá**: cuộc gọi đến hiện thông báo ưu tiên cao (full-screen khi được phép) kèm chuông, rung và nút **Nghe máy** / **Trả lời video** / **Chỉ nghe** / **Từ chối**. Bấm trả lời sẽ mở app, khôi phục lời mời gọi và kết nối WebRTC; bấm từ chối xử lý ngay trên service. WebView và app Android cũ vẫn tương thích.
- **Đồng bộ giao diện**: khi app Android đang mở, chuông do service phát để không bị trùng; Cài đặt → Gọi trên điện thoại hiển thị trạng thái chạy nền và nút mở cài đặt tối ưu pin khi cần. Đăng xuất hoặc phiên hết hạn sẽ tắt service và xoá token lưu nền.
- **Xử lý mất WebView**: nếu người dùng vuốt app khỏi đa nhiệm khi đang trong cuộc gọi, service gửi tín hiệu kết thúc qua WebSocket nền để máy bên kia không bị treo; nếu chỉ đang đổ chuông, service vẫn tiếp tục báo cuộc gọi đến để trả lời từ thông báo.
- Không đổi cơ sở dữ liệu, dữ liệu gia đình, ảnh và cấu hình hiện có được giữ nguyên khi nâng cấp.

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
