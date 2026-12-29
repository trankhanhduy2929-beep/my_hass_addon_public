# Family VoIP — Gọi Gia Đình

Tổng đài gọi thoại, gọi video và nhắn tin **nội bộ gia đình**, tự host ngay trong Home Assistant. Không cần tài khoản mạng xã hội, không cần số điện thoại, không có cloud trung gian: tín hiệu cuộc gọi đi qua add-on trong nhà. Trong LAN, tiếng và hình truyền trực tiếp P2P giữa các thiết bị (WebRTC); khi một máy dùng 4G hoặc khác mạng, add-on tự dùng STUN và có thể dùng TURN để nối cuộc gọi qua NAT.

## Tính năng

- **Thẻ gọi nhanh gia đình**: mỗi người thân một thẻ avatar riêng (ảnh tải lên hoặc biểu tượng + màu), trạng thái **Đang ở nhà / Vắng nhà / Đang đổ chuông / Đang bận gọi**, chạm thẻ là gọi thoại ngay; nút riêng cho gọi video và nhắn tin.
- **Gọi thoại & video WebRTC P2P**: một chạm để gọi, chuông báo, rung, nhận máy `Nghe máy` / `Trả lời video` / `Chỉ nghe` / `Từ chối`. Hỗ trợ nhiều thiết bị của cùng một người (điện thoại + tablet); thiết bị nào nhận trước thắng, máy kia tự tắt chuông. Có huỷ khi đang đổ chuông, từ chối, hết chuông báo nhỡ và lịch sử cuộc gọi trong chat.
- **Chat nhóm cả nhà & chat riêng**: tin nhắn văn bản, gửi ảnh (tối đa 8 MB mặc định), xem ảnh lớn, trạng thái đang nhập, đã gửi / đã xem, số tin chưa đọc, tải tin cũ hơn, lưu lịch sử trong SQLite.
- **Nhóm trò chuyện tự tạo**: bấm dấu **+** trong mục Tin nhắn để đặt tên, chọn biểu tượng, màu và thành viên. Người tạo nhóm (hoặc quản trị đang ở trong nhóm) đổi tên, thêm/bớt thành viên, xoá nhóm; thành viên khác tự rời nhóm. Tin nhắn, ảnh, đang nhập và số chưa đọc chỉ đến đúng thành viên nhóm.
- **Gọi từ xa qua 4G**: bật sẵn STUN công khai (Google, Cloudflare) để điện thoại dùng 4G gọi về nhà. Cần chắc chắn hơn khi NAT đối xứng hoặc CGNAT thì cấu hình TURN riêng, TURN dùng `turn_secret`, hoặc Cloudflare TURN. Bảng thông số cuộc gọi hiển thị đường truyền đang là P2P trực tiếp hay qua TURN.
- **Lọc âm thanh & chống nhiễu**: WebRTC bật sẵn `echoCancellation`, `noiseSuppression`, `autoGainControl`; thêm chuỗi Web Audio gồm lọc thông cao 90–120 Hz, nén động và cổng ồn (noise gate) thích nghi. Ba chế độ: **Tự động** (phòng khách), **Mạnh** (nơi ồn ào) và **Tắt**; đổi nhanh ngay trong cuộc gọi bằng nút “Lọc ồn”.
- **Tự tối ưu băng thông**: theo dõi RTT, mất gói và băng thông khả dụng mỗi 2 giây để tự hạ độ phân giải / khung hình / bitrate video (1,1 Mbps → 480 kbps → 220 kbps) và ưu tiên tiếng (Opus 64 → 40 → 28 kbps). Có bảng thông số kết nối (độ trễ, mất gói, tốc độ, độ phân giải) khi bấm vào chip chất lượng.
- **Không cần tài khoản, không số điện thoại**: tạo hồ sơ bằng tên gọi trong nhà; mỗi hồ sơ có thể đặt PIN 4–6 chữ số để mở trên thiết bị khác. Người đầu tiên là quản trị gia đình (thêm/sửa/xoá người thân, đổi tên nhà, đặt lại PIN cho mọi người kể cả chính mình mà không cần PIN cũ). Thành viên thường tự đổi PIN cần nhập PIN hiện tại.
- **Giao diện trên Home Assistant**: add-on có ingress riêng, xuất hiện ở thanh bên với tên **Gọi Gia Đình**, tự dùng HTTPS sẵn có của Home Assistant nên micro/camera hoạt động ngay trên điện thoại và trình duyệt.
- **App Android riêng**: WebView native nhẹ, tự dò máy chủ trong LAN qua UDP broadcast, xin quyền micro/camera, giữ màn hình sáng khi gọi, chọn ảnh để gửi. Service chạy nền giữ kết nối WebSocket riêng, hiện thông báo thường trực, đổ chuông cuộc gọi đến, báo **tin nhắn mới** và **cuộc gọi nhỡ** (có nút Gọi lại) khi app đóng; trả lời hoặc từ chối ngay từ thông báo. Có nút chọn loa ngoài/ống nghe/tai nghe/Bluetooth trong cuộc gọi, công tắc tắt trực tuyến nền để tiết kiệm pin, tự bật lại sau khi khởi động lại máy, mã hoá token nền bằng Android Keystore và nút kiểm tra bản cập nhật. Từ 0.5.0, app dùng foreground service type `microphone`/`camera` khi đang gọi để Android 12–16 không cắt tiếng khi khoá màn hình/chuyển app, xử lý edge-to-edge và có bảng **Chạy nền & quyền micro** trong Cài đặt. Mã nguồn nằm trong thư mục `android/` (SDK Android dùng chung ở repo `family_voip_android_sdk`); bản APK phát hành 0.5.3 ký bằng upload key: `family_voip-android-0.5.3-release.apk`.
- **Giao diện tối ưu theo thiết bị**: sidebar thu gọn thành dải icon trên màn 961–1260px; điện thoại dùng thẻ gọn 2 cột, chat mở hội thoại full màn hình (ẩn thanh điều hướng), Cài đặt một cột; tablet/màn rộng chia cột Cài đặt cân bằng, lưới thẻ tự lấp đầy; cuộc gọi không rớt nút ở màn 320px và gọn trên màn thấp/xoay ngang; modal dạng tấm trượt từ đáy trên điện thoại.

## Không cần gì?

- Không cần Telegram/Discord/Signal/Zalo, không cần số điện thoại, không cần tài khoản đám mây, không cần license.
- Chỉ cần add-on chạy trên Home Assistant (amd64 hoặc aarch64) và các thiết bị cùng mạng LAN (hoặc cùng mạng Tailscale/WireGuard nếu muốn gọi xa).

## Kiến trúc ngắn gọn

```text
Điện thoại/trình duyệt A ── WebSocket (tín hiệu) ──► Add-on Family VoIP ◄── WebSocket ── Thiết bị B
          │                                                                                    │
          └────────────────── WebRTC P2P (tiếng + hình, trong LAN) ──────────────────────────┘
```

- Add-on giữ hồ sơ, trạng thái online, hộp thư SQLite, nhóm trò chuyện, ảnh tải lên và chuyển tiếp tín hiệu gọi (SDP/ICE).
- App Android mở thêm một WebSocket nền (`device=android-bg`) từ foreground service. Kết nối này giữ trạng thái online, nhận `call:incoming`, `call:ended` và `chat:message` để báo cuộc gọi, cuộc gọi nhỡ và tin nhắn mới khi app đóng; khi bạn trả lời hoặc mở thông báo, WebView mở lại và đảm nhận WebRTC/chat như bình thường.
- Trong LAN, tiếng và hình không đi qua add-on mà truyền trực tiếp giữa hai thiết bị, nên độ trễ rất thấp và add-on rất nhẹ.
- Khi gọi qua 4G hoặc khác mạng, add-on cấp danh sách ICE gồm STUN mặc định và TURN (nếu bạn cấu hình) để thiết bị tìm đường đi xuyên NAT. Thiết bị vẫn phải truy cập được HTTPS của add-on để kết nối tín hiệu (xem phần Gọi từ xa qua 4G).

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
| `stun_url` | rỗng | Danh sách STUN cách nhau bằng dấu phẩy. Để trống dùng mặc định `stun:stun.l.google.com:19302`, `stun:stun1.l.google.com:3478`, `stun:stun.cloudflare.com:3478` |
| `turn_url` | rỗng | URL TURN riêng, ví dụ `turn:turn.example.com:3478,turns:turn.example.com:5349?transport=tcp`. Có giá trị này thì add-on dùng TURN riêng thay cho Cloudflare |
| `turn_username`, `turn_password` | rỗng | Tài khoản TURN tĩnh (chỉ gửi cho thành viên đã đăng nhập) |
| `turn_secret` | rỗng | Bí mật dùng chung kiểu coturn `use-auth-secret` (TURN REST API). Add-on tự sinh username/password hết hạn sau 24 giờ cho từng thành viên; ưu tiên hơn `turn_username`/`turn_password` |
| `cf_turn_key_id`, `cf_turn_secret` | rỗng | TURN key của Cloudflare Realtime TURN. Khi không có `turn_url`, add-on dùng cặp này để lấy mã TURN tạm thời (cache 12 giờ). Cloudflare có hạn mức miễn phí 1.000 GB/tháng, cần tài khoản Cloudflare |
| `public_url` | rỗng | Địa chỉ HTTPS công khai của add-on để hiển thị kèm nút sao chép trong Cài đặt, dùng khi nhập máy chủ vào app trên 4G. Chỉ là gợi ý, không ảnh hưởng kết nối |

### Gọi từ xa qua 4G

Cuộc gọi qua 4G cần hai đường:

1. **Tín hiệu (WebSocket + HTTPS)**: điện thoại phải mở được giao diện add-on qua Internet. Mở cổng 8443/TCP trên router (nên có tên miền + chứng chỉ hợp lệ), dùng reverse proxy, hoặc truy cập qua địa chỉ HTTPS công khai của Home Assistant. Nhập địa chỉ đó vào app Android hoặc đặt vào `public_url` để hiện trong Cài đặt.
2. **Tiếng và hình (WebRTC)**: add-on luôn gửi kèm STUN mặc định để hai bên tìm địa chỉ công khai. Phần lớn mạng Wi-Fi nhà và 4G nối trực tiếp được qua STUN. Nếu nhà mạng dùng CGNAT hoặc NAT đối xứng làm cuộc gọi kẹt ở "Đang kết nối", cấu hình TURN:
   - **TURN riêng**: cài coturn trên VPS có IP công khai, mở 3478 UDP/TCP và dải cổng relay. Điền `turn_url` + `turn_username`/`turn_password`, hoặc cấu hình coturn `use-auth-secret` rồi điền `turn_secret`.
   - **Cloudflare TURN**: tạo TURN key trong Cloudflare Dashboard → Realtime → TURN Server, điền `cf_turn_key_id` và `cf_turn_secret`. Add-on tự gọi API Cloudflare để lấy mã tạm thời cho từng phiên đăng nhập; mã không lộ ra ngoài máy chủ và trình duyệt/app thành viên.
   - Nếu đã điền `turn_url`, add-on bỏ qua Cloudflare và chỉ dùng TURN riêng.
- Trong cuộc gọi, bấm vào chip chất lượng để xem **Đường truyền**: "Trực tiếp P2P" hay "Qua TURN (4G/NAT)".
- Tiếng và hình luôn được WebRTC mã hoá đầu-cuối (DTLS-SRTP). TURN chỉ chuyển tiếp các gói đã mã hoá và không đọc được nội dung.

## Sử dụng

### Gọi nhanh

- Thẻ người thân hiển thị avatar, tên, vai trò, trạng thái và thời gian online gần nhất.
- Chạm thân thẻ (hoặc nút **Gọi**) để gọi thoại; nút camera để gọi video; nút bong bóng để nhắn tin.
- Người nhận thấy màn hình cuộc gọi đến cùng chuông và rung. Với cuộc gọi video có thể chọn **Chỉ nghe** để nhận thoại và tắt camera hai phía.
- Trong cuộc gọi: tắt/bật micro, tắt/bật camera (video), đổi nhanh chế độ lọc ồn, xem chất lượng mạng và thông số kết nối, kết thúc cuộc gọi.

### Chat

- **Nhà Mơ** (tên gia đình): nhóm chat chung của cả nhà.
- **Nhóm tự tạo**: trong mục **Tin nhắn**, bấm nút **+** cạnh số người để tạo nhóm. Đặt tên, chọn biểu tượng, màu và đánh dấu những người tham gia. Trong nhóm, bấm nút **Thành viên** ở đầu khung chat:
  - Người tạo nhóm (hoặc quản trị gia đình đang là thành viên) đổi tên, biểu tượng, màu, thêm/bớt thành viên, xoá nhóm.
  - Mọi thành viên bấm **Rời nhóm** để rời; người tạo rời thì quyền người tạo chuyển cho thành viên còn lại.
  - Xoá một người thân khỏi gia đình sẽ tự gỡ họ khỏi các nhóm; nhóm không còn thành viên nào sẽ bị xoá.
- Chọn từng người để nhắn riêng. Tin nhắn riêng chỉ người gửi và người nhận thấy; ảnh được lưu dưới tên ngẫu nhiên khó đoán.
- “Đã xem” chỉ hiển thị trong chat riêng, khi thiết bị kia đã mở hội thoại. Chat nhóm có số tin chưa đọc riêng cho từng người.

### Mẹo chất lượng

- Ưu tiên Wi-Fi 5 GHz hoặc cắm dây cho Home Assistant; giữ điện thoại gần router khi gọi video.
- “Tự tối ưu băng thông” bật sẵn; khi mạng yếu, video tự giảm còn 480p/360p/180p trong khi tiếng vẫn mượt.
- Chế độ lọc ồn **Mạnh** hữu ích khi có quạt, tivi hoặc tiếng ồn nền; nếu giọng bị cắt quá mức, dùng **Tự động**.
- Trên trình duyệt, nếu chưa nghe thấy tiếng, chạm nhẹ vào màn hình một lần để trình duyệt mở khoá âm thanh (chính sách autoplay).

## App Android

Mã nguồn ở thư mục `android/` của repo riêng (xem `android/README.md`). SDK Android dùng chung nằm ở module `familyvoip-client`, phát hành riêng tại repo private `family_voip_android_sdk`.

Build AAB/APK phát hành (ký bằng upload key trong `android/keystore/`, không commit):

```bash
cd family_voip/android
ANDROID_HOME=/opt/apk-lab/tools/android/sdk \
  /tmp/opencode/gradle/gradle-8.14.3/bin/gradle --no-daemon \
  :familyvoip-client:assembleRelease :app:bundleRelease :app:assembleRelease
```

Build nhanh APK debug không cần Gradle (ký bằng `debug.keystore`):

```bash
cd family_voip/android
./build_apk.sh
# → build/family_voip-android-debug.apk
```

APK phát hành cho người dùng là bản `app-release.apk` ký bằng upload key (cùng khoá với AAB trên Google Play). Bản sideload 0.2.0 cũ ký debug key nên người dùng phải gỡ bản cũ một lần trước khi cài bản 0.4.0 trở lên; từ 0.4.0 các bản 0.5.x cài đè trực tiếp giữ dữ liệu.

Cài APK lên điện thoại Android 7.0+ (cho phép cài từ nguồn không xác định). Lần đầu mở:

1. Bấm **Tìm máy chủ trong LAN** → chọn máy chủ hiện ra (app tự dùng IP nguồn của gói UDP nên đúng cả khi add-on chạy Docker bridge).
2. Hoặc nhập tay `https://<IP-HA>:8443` rồi bấm **Kết nối**.
3. Cấp quyền micro, camera và thông báo; chọn hồ sơ và nhập PIN nếu có.
4. Trong app, **Cài đặt → Gọi trên điện thoại → Đổi máy chủ** để đổi máy chủ hoặc tải lại app.

### Dùng thử bản demo (không cần máy chủ)

Từ APK 0.5.3, màn hình nhập máy chủ có nút **Dùng thử bản demo (không cần máy chủ)**. Người đánh giá Google Play hoặc người mới cài app có thể xem toàn bộ giao diện mà chưa cần Home Assistant:

- Bản demo mở giao diện Gọi Gia Đình thật với dữ liệu mẫu nằm trên máy: gia đình Demo, 5 thành viên, nhóm trò chuyện, tin nhắn, lịch sử cuộc gọi, hồ sơ và cài đặt.
- Gửi tin nhắn sẽ có trả lời tự động; gọi thoại/video, lọc ồn, thông số kết nối và cuộc gọi đến đều được mô phỏng. Không có dữ liệu nào rời khỏi thiết bị, không dùng micro/camera thật.
- Thanh **DEMO** trên đầu màn hình ghi rõ dữ liệu mẫu; nút **Gọi đến thử** mô phỏng cuộc gọi đến, nút **Thoát demo** quay lại màn hình nhập máy chủ.
- Từ app đã cấu hình máy chủ: **Cài đặt → Gọi trên điện thoại → Đổi máy chủ** để mở lại màn hình đầu và bấm **Dùng thử bản demo**.
- Hướng dẫn dành cho Google Play Console (App access, khai báo FGS/quyền, data safety) nằm trong [`PLAY_STORE.md`](PLAY_STORE.md).

### Kết nối nhanh bằng tên miền riêng (4G, ngoài LAN)

Nếu đã có tên miền (ví dụ `home.example.com` đang trỏ vào Home Assistant), tạo thêm một **subdomain** trỏ tới add-on để app dùng một địa chỉ HTTPS cố định. Không dùng thẳng tên miền HA hiện tại vì địa chỉ đó đang phục vụ giao diện Home Assistant, không phải add-on.

1. **Tạo subdomain** (khuyên dùng Cloudflare Tunnel đang dùng cho HA): thêm Public Hostname, ví dụ `voip.example.com` → service `https://<IP-HA>:8443` (hoặc `https://localhost:8443` nếu cloudflared chạy chung host) với **No TLS Verify**; bật WebSocket. Không đặt Cloudflare Access/login cho hostname này (nếu có, app sẽ bị chặn ở trang đăng nhập). Cách khác: reverse proxy Nginx/Caddy trỏ `voip.<tên-miền>` tới cổng `8443`, giữ nguyên HTTPS.
2. Trong Home Assistant, mở add-on Family VoIP → **Cấu hình** → đặt `public_url` = `https://voip.example.com` (chỉ cần nhập `voip.example.com`, add-on tự thêm `https://`) → lưu và khởi động lại add-on.
3. Mở giao diện **Gọi Gia Đình → Cài đặt → Gọi trên điện thoại**. Địa chỉ ngoài mạng sẽ hiện kèm nút **Mở nhanh trong app**:
   - Trên điện thoại đã cài app: bấm **Mở nhanh trong app** → app tự điền máy chủ và kết nối ngay (liên kết `familyvoip://connect?url=...`). Hoặc bấm **Sao chép địa chỉ**, mở app lần đầu và bấm **Dán địa chỉ đã sao chép**.
   - Trong LAN không cần tên miền: bấm **Tìm máy chủ trong LAN** hoặc bấm biểu tượng điện thoại cạnh địa chỉ LAN.
4. Sau lần đầu, app nhớ máy chủ và phiên đăng nhập; chỉ cần chọn hồ sơ để vào nhà (nhập PIN nếu có). Khi ra ngoài dùng 4G, địa chỉ `public_url` hoạt động miễn phí qua Cloudflare Tunnel/reverse proxy mà không cần mở cổng router.

### Nhận cuộc gọi, tin nhắn mới và cuộc gọi nhỡ khi app không mở

Từ APK 0.4.0 (và 0.5.0), sau khi đăng nhập, app bật một service chạy nền và hiện thông báo thường trực **“Gọi Gia Đình đang trực tuyến”**. Người khác vẫn thấy bạn online và app báo cho bạn khi:

- Chuyển app sang nền hoặc khoá màn hình.
- Vuốt app khỏi đa nhiệm (service vẫn sống).
- Có cuộc gọi đến: thông báo **Nghe máy / Trả lời video / Chỉ nghe / Từ chối**; bấm trả lời sẽ mở app và kết nối cuộc gọi.
- Có tin nhắn mới: thông báo **Tin nhắn mới từ Mẹ** (hoặc tên nhóm); bấm vào mở đúng hội thoại.
- Có cuộc gọi nhỡ (hết chuông, bị huỷ hoặc mất kết nối khi chưa trả lời): thông báo **Cuộc gọi nhỡ từ Bố** kèm nút **Gọi lại**; bấm thân thông báo mở trang Gọi nhanh.
- Khởi động lại điện thoại: service tự bật lại nếu trực tuyến nền đang bật (trừ khi app bị Force stop hoặc ROM chặn).

Giới hạn cần biết:

- **iPhone, web và app Home Assistant Companion** không có service nền kiểu này. Chúng chỉ nhận cuộc gọi/tin nhắn khi trang Gọi Gia Đình còn mở hoặc trình duyệt chưa treo WebSocket; muốn nhận ổn định khi đóng app thì dùng APK Android.
- Trên Android, nếu bạn **Force stop** app trong Cài đặt hệ thống thì service dừng và không tự bật lại sau reboot cho tới khi mở app. Android 15 và một số ROM hãng có thể chặn tự khởi động foreground service sau reboot; khi đó mở app để bật lại.
- Android 13+ cần quyền **Thông báo** để hiện thông báo trực tuyến, cuộc gọi, tin nhắn và cuộc gọi nhỡ. Android 14+ có thể giới hạn quyền **Toàn màn hình**; khi đó cuộc gọi vẫn đổ chuông và hiện thẻ thông báo để trả lời.
- Android 12+ lần đầu chọn đường tiếng Bluetooth trong cuộc gọi sẽ xin quyền **Thiết bị lân cận (Bluetooth)**.
- Từ APK 0.5.0, khi đang gọi, app giữ foreground service type `microphone` (và `camera` nếu gọi video) để Android 11+ không cắt micro lúc khoá màn hình/chuyển app; kết thúc cuộc gọi service hạ về `specialUse`. Nếu người dùng chưa cấp quyền Micro, app sẽ xin quyền trước khi gọi và báo rõ trong thông báo.
- Một số hãng điện thoại tắt service nền khá mạnh. Mở **Cài đặt → Gọi trên điện thoại → Chạy nền & quyền micro** để xem trạng thái từng mục (micro, camera, tối ưu pin, hạn chế chạy nền, thông báo, toàn màn hình) và bấm nút sửa nhanh; nên chọn **Không tối ưu hoá** và cho phép **Tự khởi chạy** nếu ROM có mục này.
- Đăng xuất khỏi app sẽ tắt service nền, xoá token lưu nền và đóng kết nối.
- Service giữ CPU và Wi-Fi tỉnh khi app chạy nền để không bỏ lỡ cuộc gọi. Khi app đang mở, service nhả các khoá này. Nếu không cần nhận cuộc gọi/tin nhắn khi đóng app, tắt công tắc **Trực tuyến nền** trong **Cài đặt → Gọi trên điện thoại**; bật lại khi cần. Chưa có số đo tiêu hao pin 24 giờ chính thức trên từng dòng máy.

Lưu ý khi dùng 4G: app Android cho phép nhập bất kỳ địa chỉ `https://...` nào ở màn hình máy chủ hoặc trong **Cài đặt → Gọi trên điện thoại → Đổi máy chủ**. Dùng địa chỉ công khai của add-on (xem `public_url`) khi điện thoại không ở Wi-Fi nhà; cuộc gọi qua 4G dùng STUN/TURN đã cấu hình trong add-on. Service nền cũng dùng chính địa chỉ máy chủ đó nên điện thoại cần gọi được HTTPS tới add-on để duy trì trạng thái trực tuyến.

Bản phát hành chính thức (APK sideload và AAB Google Play) dùng upload key riêng trong `android/keystore/` (đã ignore, không commit). Script `build_apk.sh` chỉ dùng để dựng bản debug nhanh với `android/debug.keystore`; không dùng khoá debug để phát hành.

Trong cuộc gọi, nút **Âm thanh** chuyển giữa loa ngoài, ống nghe, tai nghe có dây và Bluetooth. Nút **Kiểm tra bản cập nhật** trong Cài đặt mở trang GitHub Releases của repo APK.

## Dữ liệu & sao lưu

- Toàn bộ dữ liệu nằm trong `/data` của add-on: `family_voip.db` (hồ sơ, phiên, nhóm, tin nhắn, lượt đọc), `uploads/` (ảnh đã gửi), `tls/` (chứng chỉ tự ký). Bảng `chat_groups` và `chat_group_members` được tạo tự động khi nâng cấp từ 0.1.0, dữ liệu cũ giữ nguyên.
- Backup add-on trong Home Assistant sẽ sao lưu các dữ liệu này. Nội dung tin nhắn, ảnh và cuộc gọi không gửi ra ngoài add-on. Add-on có gọi các máy chủ STUN công khai (Google, Cloudflare) để tìm địa chỉ công khai khi gọi; nếu bạn cấu hình TURN hoặc Cloudflare TURN, gói media đã mã hoá sẽ đi qua máy chủ đó.
- Mã PIN được băm PBKDF2-SHA256; phiên đăng nhập lưu trong localStorage của trình duyệt/WebView và cookie không dùng. App Android lưu token phiên cho service nền dưới dạng đã mã hoá AES-GCM bằng khoá trong Android Keystore; token cũ dạng văn bản thường của bản 0.3.0 được tự mã hoá lại, token không ghi ra log và bị xoá khi đăng xuất hoặc phiên hết hạn.
- Trong **Cài đặt → Thiết bị đang đăng nhập**, mỗi người xem được các thiết bị đang đăng nhập vào hồ sơ mình và thu hồi phiên lạ; quản trị gia đình xem được toàn bộ thiết bị của gia đình. Thu hồi phiên có hiệu lực ngay, kể cả đóng WebSocket đang mở của thiết bị đó. Phiên vẫn tự hết hạn sau 120 ngày.

## Xử lý sự cố

- **Trình duyệt LAN báo không có micro/camera**: dùng địa chỉ `https://<IP-HA>:8443` (chấp nhận cảnh báo chứng chỉ tự ký một lần) hoặc mở qua thanh bên Home Assistant.
- **App Android không tìm thấy máy chủ**: kiểm tra điện thoại cùng Wi-Fi, router không bật AP/Client Isolation, add-on đã map cổng `8096/udp`; nhập tay `https://<IP-HA>:8443`.
- **Không kết nối được cuộc gọi dù thấy online**: kiểm tra cả hai thiết bị đi ra Internet/LAN trực tiếp được; một số router chặn UDP giữa các client (AP isolation) sẽ chặn WebRTC P2P — tắt isolation hoặc dùng chung mạng ảo/TURN.
- **Gọi qua 4G bị kẹt ở “Đang kết nối”**: kiểm tra điện thoại mở được HTTPS của add-on bằng 4G (tín hiệu đến được); sau đó cấu hình TURN riêng hoặc Cloudflare TURN trong tuỳ chọn add-on. Trong cuộc gọi, bấm chip chất lượng để xem đường truyền có phải “Qua TURN” hay không.
- **Không thấy nút tạo nhóm**: cần ít nhất một người thân khác trong nhà; nút **+** nằm ở đầu cột Trò chuyện (mục Tin nhắn).
- **App Android không đổ chuông hoặc không báo tin nhắn/cuộc gọi nhỡ khi đóng app**: kiểm tra thông báo thường trực **“Gọi Gia Đình đang trực tuyến”** còn hiện không; kiểm tra công tắc **Trực tuyến nền** đang bật; mở **Cài đặt → Gọi trên điện thoại → Chạy nền & quyền micro** để xem mục nào đang thiếu (micro, thông báo, tối ưu pin, hạn chế chạy nền, toàn màn hình) và bấm nút sửa; không chọn **Force stop** app. Nếu đang dùng iPhone hoặc Home Assistant Companion, hãy dùng APK Android để nhận thông báo khi app đóng.
- **Dùng thử mà không có máy chủ / gửi Google Play review**: mở app, bấm **Dùng thử bản demo (không cần máy chủ)** ở màn hình đầu; bản demo chạy cục bộ, dữ liệu mẫu, không cần Home Assistant. Chi tiết trong `PLAY_STORE.md`.
- **Màn hình đen sau khi đăng nhập trên tablet Android 16**: cập nhật add-on 0.5.3 và APK 0.5.3. Bản cũ dùng `backdrop-filter` cho sidebar/bottom nav/modal và ép WebView vào hardware layer — trên WebView Android 16 màn lớn hai thứ này có thể làm compositor vẽ đen sau khi vào giao diện. Bản 0.5.3 (và 0.5.2) bỏ blur, dùng nền gần đặc và layer mặc định; dữ liệu và cấu hình giữ nguyên. Nếu vẫn còn, gửi em tên máy và phiên bản **Android System WebView** trong Cài đặt → Ứng dụng.
- **Micro bị tắt khi khoá màn hình hoặc chuyển sang app khác (Android 12–16)**: cập nhật APK 0.5.0; cấp quyền **Micro**; vào **Cài đặt → Gọi trên điện thoại → Chạy nền & quyền micro**, bật **Tắt tối ưu pin** và thêm app vào **Tự khởi chạy** nếu ROM hãng có mục này. App đã khai báo FGS type `microphone`/`camera` khi đang gọi.
- **App Android không tự bật lại sau khi khởi động lại máy**: mở app một lần để bật lại; kiểm tra công tắc **Trực tuyến nền** và mục **Tự khởi chạy** của ROM. Android 15/16 hoặc ROM hãng có thể chặn khởi động service nền từ `BOOT_COMPLETED`; từ APK 0.5.0 app sẽ hiện thông báo nhắc mở app khi bị chặn thay vì im lặng.
- **Không chuyển được sang loa Bluetooth trong cuộc gọi**: đồng ý quyền **Thiết bị lân cận/Bluetooth** khi được hỏi; kiểm tra tai nghe/loa đã kết nối trong Cài đặt Bluetooth của máy.
- **Cài bản APK mới báo “Ứng dụng chưa được cài đặt”**: bản 0.4.0 trở lên ký bằng upload key thay cho khoá debug của bản 0.2.0. Gỡ bản 0.2.0 một lần rồi cài lại; dữ liệu trên add-on không mất. Từ 0.4.0/0.5.0/0.5.1/0.5.2 lên 0.5.3 cài đè trực tiếp.
- **Add-on chiếm bao nhiêu RAM?** Chỉ vài chục MB khi rảnh; media không chạy qua add-on.

## Phát triển & kiểm thử

```bash
cd family_voip
PYTHONPATH=. python -m pytest tests -q   # backend: REST, WebSocket, gọi, chat, nhóm, PIN, TURN/STUN, TLS, UDP discovery
ruff check app tests && ruff format --check app tests
python tests/e2e_playwright.py           # trình duyệt + WebRTC giả lập (cần server ở 127.0.0.1:18095)
cd android && ./build_apk.sh             # dựng APK bằng Android SDK
```

Môi trường CI của repo tự build ảnh đa kiến trúc (amd64/aarch64), publish lên GHCR và đồng bộ metadata sang repo public. Mã nguồn đầy đủ và app Android nằm trong repo riêng tư này.
