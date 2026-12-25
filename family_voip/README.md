# Family VoIP — Gọi Gia Đình

Tổng đài gọi thoại, gọi video và nhắn tin **nội bộ gia đình**, tự host ngay trong Home Assistant. Không cần tài khoản mạng xã hội, không cần số điện thoại, không có cloud trung gian: tín hiệu cuộc gọi đi qua add-on trong nhà, còn tiếng/hình đi trực tiếp P2P giữa các thiết bị (WebRTC) nên gần như tức thì trong LAN.

## Tính năng

- **Thẻ gọi nhanh gia đình**: mỗi người thân một thẻ avatar riêng (ảnh tải lên hoặc biểu tượng + màu), trạng thái **Đang ở nhà / Vắng nhà / Đang đổ chuông / Đang bận gọi**, chạm thẻ là gọi thoại ngay; nút riêng cho gọi video và nhắn tin.
- **Gọi thoại & video WebRTC P2P**: một chạm để gọi, chuông báo, rung, nhận máy `Nghe máy` / `Trả lời video` / `Chỉ nghe` / `Từ chối`. Hỗ trợ nhiều thiết bị của cùng một người (điện thoại + tablet); thiết bị nào nhận trước thắng, máy kia tự tắt chuông. Có huỷ khi đang đổ chuông, từ chối, hết chuông báo nhỡ và lịch sử cuộc gọi trong chat.
- **Chat nhóm cả nhà & chat riêng**: tin nhắn văn bản, gửi ảnh (tối đa 8 MB mặc định), xem ảnh lớn, trạng thái đang nhập, đã gửi / đã xem, số tin chưa đọc, tải tin cũ hơn, lưu lịch sử trong SQLite.
- **Lọc âm thanh & chống nhiễu**: WebRTC bật sẵn `echoCancellation`, `noiseSuppression`, `autoGainControl`; thêm chuỗi Web Audio gồm lọc thông cao 90–120 Hz, nén động và cổng ồn (noise gate) thích nghi. Ba chế độ: **Tự động** (phòng khách), **Mạnh** (nơi ồn ào) và **Tắt**; đổi nhanh ngay trong cuộc gọi bằng nút “Lọc ồn”.
- **Tự tối ưu băng thông**: theo dõi RTT, mất gói và băng thông khả dụng mỗi 2 giây để tự hạ độ phân giải / khung hình / bitrate video (1,1 Mbps → 480 kbps → 220 kbps) và ưu tiên tiếng (Opus 64 → 40 → 28 kbps). Có bảng thông số kết nối (độ trễ, mất gói, tốc độ, độ phân giải) khi bấm vào chip chất lượng.
- **Không cần tài khoản, không số điện thoại**: tạo hồ sơ bằng tên gọi trong nhà; mỗi hồ sơ có thể đặt PIN 4–6 chữ số để mở trên thiết bị khác. Người đầu tiên là quản trị gia đình (thêm/sửa/xoá người thân, đổi tên nhà).
- **Giao diện trên Home Assistant**: add-on có ingress riêng, xuất hiện ở thanh bên với tên **Gọi Gia Đình**, tự dùng HTTPS sẵn có của Home Assistant nên micro/camera hoạt động ngay trên điện thoại và trình duyệt.
- **App Android riêng**: WebView native nhẹ, tự dò máy chủ trong LAN qua UDP broadcast, xin quyền micro/camera, giữ màn hình sáng khi gọi, chọn ảnh để gửi. Mã nguồn nằm trong thư mục `android/` của repo riêng (xem `android/README.md`), build APK bằng một lệnh.

## Không cần gì?

- Không cần Telegram/Discord/Signal/Zalo, không cần số điện thoại, không cần tài khoản đám mây, không cần license.
- Chỉ cần add-on chạy trên Home Assistant (amd64 hoặc aarch64) và các thiết bị cùng mạng LAN (hoặc cùng mạng Tailscale/WireGuard nếu muốn gọi xa).

## Kiến trúc ngắn gọn

```text
Điện thoại/trình duyệt A ── WebSocket (tín hiệu) ──► Add-on Family VoIP ◄── WebSocket ── Thiết bị B
          │                                                                                    │
          └────────────────── WebRTC P2P (tiếng + hình, trong LAN) ──────────────────────────┘
```

- Add-on giữ hồ sơ, trạng thái online, hộp thư SQLite, ảnh tải lên và chuyển tiếp tín hiệu gọi (SDP/ICE).
- Tiếng và hình không đi qua add-on; chúng truyền trực tiếp giữa hai thiết bị. Vì vậy trong LAN độ trễ rất thấp và add-on rất nhẹ.
- Muốn gọi qua Internet khi hai thiết bị không cùng mạng LAN, điền TURN vào cấu hình add-on (xem bên dưới) hoặc dùng chung một mạng ảo như Tailscale/WireGuard.

## Cài đặt add-on

1. Home Assistant → **Settings → Add-ons → Add-on Store**.
2. Menu 3 chấm → **Repositories**, thêm `https://github.com/trankhanhduy2929-beep/my_hass_addon_private`.
3. Cài **Family VoIP - Gọi nội bộ gia đình**, bấm **Start**, rồi mở **Gọi Gia Đình** ở thanh bên.
4. Lần đầu mở: đặt tên gia đình, tên của bạn, biểu tượng + màu, PIN nếu muốn → **Vào nhà**.
5. Vào **Cài đặt → Người thân trong nhà → Thêm người thân** để thêm các thành viên. Mỗi người có thể tự đổi ảnh/biểu tượng/PIN trong **Cài đặt → Hồ sơ của bạn** trên thiết bị của họ.

### Cổng mạng

| Cổng | Giao thức | Mục đích |
| --- | --- | --- |
| 8095 | TCP | Web/API HTTP cho ingress Home Assistant (và trình duyệt trong LAN nếu chấp nhận không có micro) |
| 8443 | TCP | Web/API + WebSocket HTTPS nội bộ (app Android, trình duyệt LAN dùng micro/camera) |
| 8096 | UDP | App Android phát hiện máy chủ trong LAN (tùy chọn) |

Add-on tự tạo chứng chỉ TLS tự ký trong `/data/tls`, gồm tên miền nội bộ và các IP LAN phát hiện được. App Android chỉ tự chấp nhận chứng chỉ này cho đúng máy chủ bạn đã cấu hình (không bỏ qua TLS cho trang khác).

### Tuỳ chọn cấu hình

| Tuỳ chọn | Mặc định | Ý nghĩa |
| --- | --- | --- |
| `ring_timeout` | `35` | Số giây đổ chuông trước khi báo cuộc gọi nhỡ (10–120) |
| `max_upload_mb` | `8` | Dung lượng ảnh tối đa gửi trong chat (1–25 MB) |
| `https_enabled` | `true` | Bật HTTPS nội bộ cổng 8443 cho app/trình duyệt LAN |
| `discovery_enabled` | `true` | Bật UDP 8096 để app Android tự tìm máy chủ |
| `lan_host` | rỗng | IP/tên LAN của máy Home Assistant để tạo chứng chỉ và gợi ý URL (nên đặt nếu add-on chạy Docker bridge và muốn URL LAN chính xác) |
| `stun_url` | rỗng | URL STUN, ví dụ `stun:stun.l.google.com:19302` (không bắt buộc trong LAN) |
| `turn_url` | rỗng | URL TURN, ví dụ `turn:turn.example.com:3478` (cần cho gọi qua Internet khi không cùng mạng) |
| `turn_username`, `turn_password` | rỗng | Tài khoản TURN (chỉ gửi cho thành viên đã đăng nhập) |

## Sử dụng

### Gọi nhanh

- Thẻ người thân hiển thị avatar, tên, vai trò, trạng thái và thời gian online gần nhất.
- Chạm thân thẻ (hoặc nút **Gọi**) để gọi thoại; nút camera để gọi video; nút bong bóng để nhắn tin.
- Người nhận thấy màn hình cuộc gọi đến cùng chuông và rung. Với cuộc gọi video có thể chọn **Chỉ nghe** để nhận thoại và tắt camera hai phía.
- Trong cuộc gọi: tắt/bật micro, tắt/bật camera (video), đổi nhanh chế độ lọc ồn, xem chất lượng mạng và thông số kết nối, kết thúc cuộc gọi.

### Chat

- **Nhà Mơ** (tên gia đình): nhóm chat chung của cả nhà.
- Chọn từng người để nhắn riêng. Tin nhắn riêng chỉ người gửi và người nhận thấy; ảnh được lưu dưới tên ngẫu nhiên khó đoán.
- “Đã xem” chỉ hiển thị trong chat riêng, khi thiết bị kia đã mở hội thoại.

### Mẹo chất lượng

- Ưu tiên Wi-Fi 5 GHz hoặc cắm dây cho Home Assistant; giữ điện thoại gần router khi gọi video.
- “Tự tối ưu băng thông” bật sẵn; khi mạng yếu, video tự giảm còn 480p/360p/180p trong khi tiếng vẫn mượt.
- Chế độ lọc ồn **Mạnh** hữu ích khi có quạt, tivi hoặc tiếng ồn nền; nếu giọng bị cắt quá mức, dùng **Tự động**.
- Trên trình duyệt, nếu chưa nghe thấy tiếng, chạm nhẹ vào màn hình một lần để trình duyệt mở khoá âm thanh (chính sách autoplay).

## App Android

Mã nguồn ở thư mục `android/` của repo riêng (xem `android/README.md`). Build bằng Android SDK + JDK, không cần Gradle:

```bash
cd family_voip/android
./build_apk.sh
# → build/family_voip-android-debug.apk
```

Cài APK lên điện thoại Android 7.0+ (cho phép cài từ nguồn không xác định). Lần đầu mở:

1. Bấm **Tìm máy chủ trong LAN** → chọn máy chủ hiện ra (app tự dùng IP nguồn của gói UDP nên đúng cả khi add-on chạy Docker bridge).
2. Hoặc nhập tay `https://<IP-HA>:8443` rồi bấm **Kết nối**.
3. Cấp quyền micro và camera; chọn hồ sơ và nhập PIN nếu có.
4. Trong app, **Cài đặt → Gọi trên điện thoại → Đổi máy chủ** để đổi máy chủ hoặc tải lại app.

Lưu ý: APK build mặc định được ký bằng khoá debug trong `android/debug.keystore` (sinh tự động, không commit). Với bản phát hành riêng, bạn có thể ký lại APK bằng khoá của mình hoặc import mã nguồn vào Android Studio.

## Dữ liệu & sao lưu

- Toàn bộ dữ liệu nằm trong `/data` của add-on: `family_voip.db` (hồ sơ, phiên, tin nhắn, lượt đọc), `uploads/` (ảnh đã gửi), `tls/` (chứng chỉ tự ký).
- Backup add-on trong Home Assistant sẽ sao lưu các dữ liệu này. Không có dữ liệu nào gửi ra ngoài add-on (trừ TURN/STUN nếu bạn tự cấu hình).
- Mã PIN được băm PBKDF2-SHA256; phiên đăng nhập lưu trong localStorage của thiết bị và cookie không dùng.

## Xử lý sự cố

- **Trình duyệt LAN báo không có micro/camera**: dùng địa chỉ `https://<IP-HA>:8443` (chấp nhận cảnh báo chứng chỉ tự ký một lần) hoặc mở qua thanh bên Home Assistant.
- **App Android không tìm thấy máy chủ**: kiểm tra điện thoại cùng Wi-Fi, router không bật AP/Client Isolation, add-on đã map cổng `8096/udp`; nhập tay `https://<IP-HA>:8443`.
- **Không kết nối được cuộc gọi dù thấy online**: kiểm tra cả hai thiết bị đi ra Internet/LAN trực tiếp được; một số router chặn UDP giữa các client (AP isolation) sẽ chặn WebRTC P2P — tắt isolation hoặc dùng chung mạng ảo/TURN.
- **Gọi qua Internet (khác mạng)**: cấu hình TURN; STUN một mình chỉ hoạt động khi NAT cho phép hole-punching.
- **Add-on chiếm bao nhiêu RAM?** Chỉ vài chục MB khi rảnh; media không chạy qua add-on.

## Phát triển & kiểm thử

```bash
cd family_voip
python -m pytest tests -q     # backend: REST, WebSocket, gọi, chat, TLS, UDP discovery
ruff check app tests && ruff format --check app tests
cd android && ./build_apk.sh  # dựng APK bằng Android SDK
```

Môi trường CI của repo tự build ảnh đa kiến trúc (amd64/aarch64), publish lên GHCR và đồng bộ metadata sang repo public. Mã nguồn đầy đủ và app Android nằm trong repo riêng tư này.
