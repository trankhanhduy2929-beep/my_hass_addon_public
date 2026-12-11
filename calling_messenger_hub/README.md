# Calling Messenger Hub

Trung tâm gọi, nhắn tin và báo động đa kênh cho Home Assistant. Quản lý Telegram, Discord, Signal, LINE Official Account, Zalo cá nhân và SIM 4G trong cùng một giao diện, dùng chung biểu mẫu gửi tin nhắn, ảnh, voice TTS và dịch vụ cho automation.

## Tính năng

- Gửi tin nhắn, SMS, ảnh và voice TTS qua nhiều dịch vụ.
- Gọi thoại Telegram, SIM 4G và Zalo một chiều; phát TTS khi người nhận nghe máy.
- Gọi lặp hoặc gửi voice TTS lặp làm chuông báo động.
- Trung tâm báo động với chính sách nhiều bước: gọi lần lượt nhiều người, leo thang khi không nghe máy, chống trùng, xác nhận, xử lý, hủy và lưu lịch sử.
- Quản lý nhiều tài khoản, xem trạng thái kênh, cuộc gọi và nhật ký trên một bảng điều khiển.
- Đồng bộ trạng thái và sự kiện theo thời gian thực qua SSE; Home Assistant nhận cuộc gọi, chuông, báo động, SMS/OTP gần như ngay lập tức, tự kết nối lại khi mất luồng và có cảm biến sức khỏe luồng SSE.
- Thông báo Home Assistant có nút xử lý nhanh: đánh dấu báo động đã xử lý, gọi lại số trong sự kiện, mở chat Telegram/Zalo, tắt chuông hoặc mở dashboard; hỗ trợ nhiều dịch vụ notify, lọc tài khoản/mức độ, giờ im lặng, chống trùng và định tuyến sự kiện nghiêm trọng.
- Device trigger cho từng loại sự kiện và blueprint mẫu để dựng automation trực tiếp trong giao diện Home Assistant, không cần viết YAML.
- Với SIM 4G: hội thoại SMS gộp tin đã gửi và đã nhận, bong bóng chat có nhãn gửi/nhận, thời gian theo đồng hồ điện thoại, tìm kiếm, tự ghép tin nhiều phần, soạn mới/trả lời trực tiếp, xoá từng tin hoặc toàn bộ hội thoại (SMS nhận trên SIM và tin đã gửi trong lịch sử add-on) và đọc OTP; tin gửi được lưu trên add-on, tin nhận đọc trực tiếp từ SIM; quản lý danh bạ trên SIM hoặc bộ nhớ module; xem nhà mạng, mức sóng, số dư, hạn dùng qua USSD (tự thử lại và fallback SMS số dư); tự phát hiện mất đăng ký mạng, thử lại nhà mạng đã chọn rồi fallback chọn mạng tự động với backoff để giữ kết nối ổn định.
- Với EC20/EC25 hai cổng AT: tách **cổng điều khiển** (AT, USSD, SMS) và **cổng sự kiện** (RING, +CLIP, +CMTI, DTMF) để cuộc gọi không bị chặn khi đang tra USSD; tự fallback về một cổng nếu cổng sự kiện lỗi.
- Tự động hóa SIM: CLIP, lệnh SMS, chuyển OTP, DTMF, cảnh báo mất điện/Internet, nuôi SIM, failover 4G và cảnh báo ngưỡng sức khỏe SIM qua Telegram/Home Assistant.
- Sao lưu và khôi phục tài khoản, phiên đăng nhập, token, lịch sử cảnh báo và cấu hình automation bằng tệp mã hóa AES-256-GCM.
- Điều khiển từ Home Assistant qua custom integration hoặc REST API.

## Kênh hỗ trợ

| Kênh | Tin nhắn | Ảnh | Voice TTS | Gọi | Chuông |
| --- | --- | --- | --- | --- | --- |
| Telegram | Có | Có | Có | Có | Có |
| Discord | Có | Có | Có | Không | Voice lặp |
| Signal | Có | Có | Có | Không | Voice lặp |
| LINE Official Account | Có | URL HTTPS | Không | Không | Không |
| Zalo cá nhân | Có | Có | Có | Một chiều | Không |
| SIM 4G | SMS | Không | Trong cuộc gọi | Có | Có |

## Yêu cầu

- Home Assistant có add-on store, chạy `amd64` hoặc `aarch64`.
- License key còn hạn cho các thao tác gửi, gọi và báo động.
- Telegram: `api_id` và `api_hash` tạo tại <https://my.telegram.org/apps>.
- Discord: token phiên của tài khoản người dùng, không phải bot token. Chỉ nên dùng tài khoản phụ.
- Signal: một signal-cli REST API đã liên kết thiết bị.
- LINE: Messaging API channel access token.
- Zalo: ứng dụng Zalo trên điện thoại để quét QR.
- SIM 4G: module SIMCom A7670C-LANS hoặc Quectel EC20/EC2x, kết nối USB/UART hoặc TCP serial bridge; tắt PIN và dùng SIM đã đăng ký mạng.

## Cài add-on

### Từ repository add-on

1. Settings > Add-ons > Add-on Store.
2. Menu 3 chấm > Repositories.
3. Thêm `https://github.com/trankhanhduy2929-beep/my_hass_addon_private`.
4. Cài **Calling Messenger Hub**, sau đó bấm **Start**.

### Copy thủ công

Copy thư mục `calling_messenger_hub/` vào thư mục add-ons của Home Assistant, bấm **Check for updates**, rồi cài và start add-on.

### Sau khi cài

1. Mở **Open Web UI**. Không cần cấu hình trong tab **Configuration** của add-on.
2. Vào **Cài đặt → License**, nhập license key. Add-on tự dùng máy chủ license hiện tại để xác thực; nút mua/quản lý license mở DKore.
3. Vào **Cài đặt → API token cho custom integration**, sao chép token nếu dùng Home Assistant integration.
4. Trong **Cài đặt → Mặc định add-on**, chỉnh giọng/tốc độ TTS, thời gian chờ và số lần gọi nếu cần.
5. Mở **Tài khoản & kênh** để thêm tài khoản.

## Hướng dẫn sử dụng

### Thêm tài khoản

- **Telegram:** nhập `api_id`, `api_hash`, số điện thoại, OTP và mật khẩu 2FA nếu có.
- **Discord:** dán token phiên và chọn người nhận mặc định nếu cần.
- **Signal:** nhập số E.164 và URL signal-cli REST API.
- **LINE:** nhập channel access token và channel secret nếu dùng webhook.
- **Zalo:** bấm **Thêm Zalo**, quét QR và xác nhận trên điện thoại.
- **SIM 4G:** chọn cổng serial/TCP, dòng module hoặc để tự nhận diện.
  - EC20/EC25 thường dùng `/dev/ttyUSB2`; A7670 dùng `/dev/ttyUSB2` hoặc `/dev/ttyACM0`.
  - Với EC20/EC25, đặt **Cổng điều khiển** và **Cổng sự kiện** khác nhau nếu firmware tạo hai cổng AT, ví dụ `ttyUSB2` và `ttyUSB3`. Bấm **Quét cổng USB** để xem cổng đang map và gợi ý vai trò. Để trống nếu chỉ có một cổng.
  - Cổng sự kiện đọc URC liên tục; SMS vẫn được đối chiếu định kỳ 30 giây và ngay khi có `+CMTI`. Nếu firmware không route URC riêng, add-on tự quay lại chế độ poll một cổng.
  - Không dùng `/dev/bus/usb/...` cho pyserial. Add-on có thể tự đổi đường dẫn này sang cổng tty, nhưng nên nhập trực tiếp cổng tty.
  - Add-on đã bật `uart: true` và `kernel_modules: true`; tự nạp driver `option`/`usbserial` để EC20/EC25 tạo `/dev/ttyUSB*`. Không cần bật `usb: true` chỉ để gửi AT command.
  - Nếu vẫn báo “chưa tạo cổng tty”, kiểm tra `lsusb` và `ls -l /dev/ttyUSB* /dev/ttyACM*`. Modem ở chế độ chỉ QMI/ECM sẽ không có cổng AT; cần đổi USB composition sang chế độ có serial.

Giao diện có hướng dẫn ngắn cho từng loại tài khoản.

### Theo dõi kết nối SIM

- Trang **SIM & số dư** tự đọc lại trạng thái mô-đun khoảng 2,5 giây một lần, hiển thị thời điểm đồng bộ và độ trễ phản hồi.
- Add-on giữ nhịp kết nối bằng lệnh `AT` mỗi 5 giây và làm mới sóng/nhà mạng mỗi 15 giây khi SIM đang rảnh.
- Khi mất kết nối, add-on đóng cổng cũ, chuyển sang **Đang kết nối lại** và tự thử lại sau 2, 4, 8, 16 rồi tối đa 30 giây; không cần bấm kết nối lại thủ công.
- Với cầu TCP, nhập host dạng `.local` hoặc IP LAN; add-on tự dò sensor IP của thiết bị trên Home Assistant và theo dõi khi DHCP đổi IP, không cần địa chỉ tĩnh.
- Trong cuộc gọi, add-on tạm dừng nhịp kiểm tra để không làm gián đoạn thoại.
- Khi tra cứu USSD, add-on chờ phản hồi đến muộn, tự thử lại một lần nếu rỗng, tự kết nối lại nếu cổng serial/TCP mất kết nối giữa chừng và dùng SMS số dư nhận trong 30 phút gần nhất nếu nhà mạng trả kết quả qua SMS.

### Vận hành và giám sát

- **MQTT Discovery:** mở **Cài đặt → MQTT & Home Assistant**, bật cầu nối, nhập host/port/tài khoản và lưu. Add-on tự công bố cảm biến cho tài khoản online, cuộc gọi đang hoạt động, cảnh báo chưa xác nhận, sức khỏe SIM, bản cập nhật và cường độ sóng từng SIM. Topic mặc định `calling_messenger_hub/#`, discovery prefix `homeassistant`.
- **Prometheus:** scrape `http://<add-on>:3030/metrics`. Endpoint trả `cmh_*` cho uptime, tài khoản, cuộc gọi, cảnh báo, SIM, MQTT và bản cập nhật. `/metrics` không yêu cầu token; chỉ mở cổng 3030 trong LAN tin cậy hoặc đặt sau reverse proxy có xác thực.
- **Sức khỏe SIM:** trang **SIM & số dư** hiển thị badge tổng hợp; mặc định cảnh báo khi SIM offline, dữ liệu cũ quá 15 phút, sóng dưới 25% hoặc hạn dùng còn ≤ 7 ngày. Có thể bật cảnh báo sóng yếu, số dư thấp, sắp hết hạn và mất kết nối với ngưỡng riêng trong **Tự động hóa SIM → Cảnh báo sức khỏe SIM**; gửi qua Telegram và/hoặc action Home Assistant.
- **Kiểm tra cập nhật:** nút trong **Cài đặt** gọi GitHub Releases và báo phiên bản mới; add-on không tự cài đặt.
- **Sự kiện realtime:** integration mở `GET /api/events/stream` để nhận sự kiện qua SSE. Add-on gửi heartbeat mỗi 15 giây; integration tự kết nối lại với backoff 1–30 giây và vẫn dùng polling làm phương án dự phòng. Trạng thái luồng, sự kiện gần nhất và số lần kết nối lại có entity riêng; nút **Khởi động lại luồng SSE** buộc kết nối mới khi cần.

### Gửi tin nhắn, ảnh và voice

1. Mở tab gửi tin.
2. Chọn tài khoản gửi.
3. Nhập người nhận.
4. Chọn gửi văn bản, ảnh hoặc voice TTS.
5. Bấm gửi.

Với ảnh, có thể dùng URL, tải file lên hoặc chọn file trong `/data/media`. LINE chỉ nhận URL HTTPS công khai.

### SMS trên SIM

1. Mở **SIM 4G**, chọn mô-đun và bấm **Tải hội thoại**.
2. Chọn hội thoại để xem tin đã nhận/đã gửi, tìm theo số, tên hoặc nội dung, rồi nhập nội dung và bấm **Gửi SMS**. Bấm **Tin nhắn mới** để nhập số nhận khác. Bấm biểu tượng thùng rác trên bong bóng để xoá từng tin, hoặc bấm **Xoá hội thoại** trên tiêu đề chat để xoá toàn bộ hội thoại với người đó: tin nhận bị xoá khỏi SIM, tin gửi bị xoá khỏi lịch sử add-on (không thu hồi được ở người nhận).
3. Thời gian tin nhận lấy từ đồng hồ của mô-đun/SIM; tin gửi được lưu trong lịch sử add-on để hiển thị cùng hội thoại. SMS gửi đi dùng chính mô-đun SIM đang chọn; tối đa 1.000 ký tự và có thể chia nhiều phần theo chuẩn GSM.
4. Trong **Danh bạ SIM & module**, chọn **Lưu trên** là **SIM** hoặc **Bộ nhớ module**, bấm **Tải danh bạ** để xem liên hệ, rồi thêm/sửa/xoá. Nếu mô-đun không hỗ trợ bộ nhớ `ME`, mục này báo không khả dụng nhưng danh bạ SIM vẫn hoạt động bình thường.

### Tự động hóa SIM

Mở **SIM 4G → Tự động hóa SIM** để cấu hình:

- **CLIP:** gọi action Home Assistant khi có cuộc gọi từ số tin cậy; có thể tự từ chối để tránh cước.
- **Lệnh SMS:** số tin cậy gửi lệnh, add-on gọi action HA và trả lời SMS.
- **OTP:** chuyển mã OTP qua Telegram hoặc đọc trên media player.
- **DTMF:** gán phím 1/2/9 trong cuộc gọi cảnh báo; phím 9 có thể kết thúc cuộc gọi.
- **Mất điện/Internet:** gọi cảnh báo TTS khi entity nguồn tắt hoặc URL Internet lỗi.
- **Nuôi SIM:** gửi SMS hoặc nháy máy định kỳ hằng tháng và tra cứu số dư.
- **Failover 4G:** gọi action HA khi Internet chính lỗi. Việc đổi route/WAN do script hoặc `shell_command` trên host Home Assistant thực hiện.
- **Cảnh báo sức khỏe SIM:** đặt ngưỡng sóng, số dư, ngày hết hạn, thời gian mất kết nối và chống lặp; gửi Telegram, action HA hoặc cả hai. MQTT vẫn công bố `binary_sensor.sim_health` và cảm biến sóng từng SIM.

### Sao lưu và khôi phục

Mở **Cài đặt → Sao lưu & khôi phục**, nhập mật khẩu tối thiểu 8 ký tự rồi tải tệp `.cmhb`. Tệp chứa tài khoản, phiên đăng nhập, token, cấu hình automation, lịch sử cảnh báo và License state; dữ liệu được mã hóa AES-256-GCM bằng khóa PBKDF2-SHA256. Cache TTS và media không được đưa vào bản backup.

Để khôi phục, chọn tệp, nhập đúng mật khẩu và xác nhận. Add-on ghi đè các tệp trùng tên; khởi động lại add-on sau khi hoàn tất. Không có mật khẩu thì không thể giải mã bản backup.

### Gọi và chuông báo động

- **Gọi TTS:** chọn tài khoản, người nhận và lời thoại. Người nhận phải bấm nghe máy thì TTS mới phát.
- **Chuông:** chọn số lần lặp, khoảng nghỉ và thời gian đổ chuông.
- **Kết thúc:** dùng nút kết thúc cuộc gọi hoặc service `hangup`.

Telegram gọi thoại thật. SIM gọi cảnh báo và phát TTS một chiều; add-on không truyền mic/loa. Discord và Signal gửi voice TTS lặp. Zalo đổ chuông và phát TTS một chiều, không nghe mic.

### Trung tâm báo động

1. Mở tab **Báo động**.
2. Bấm **Tạo chính sách**.
3. Đặt tên, mức ưu tiên, lời thoại mặc định và số vòng lặp.
4. Thêm các bước theo thứ tự: chọn dịch vụ, hành động, tài khoản, người nhận và thời gian chờ.
5. Lưu chính sách.

Khi chạy, các bước được thực hiện lần lượt. Bước gọi thất bại hoặc không nghe máy sẽ chuyển sang bước kế tiếp. Có người nghe máy thì báo động được xác nhận và dừng leo thang, trừ khi bật **Vẫn chạy tiếp sau khi nghe máy**.

Có thể kích hoạt, xác nhận, đánh dấu đã xử lý hoặc hủy ngay trong giao diện, hoặc dùng service của integration.

### Lịch sử

Tab báo động hiển thị báo động đang chạy và lịch sử gần đây, gồm các bước đã gọi, trạng thái và người xác nhận.

## Tích hợp Home Assistant

1. HACS > Integrations > Custom repositories.
2. Thêm `https://github.com/trankhanhduy2929-beep/calling_messenger_hub`, category **Integration**.
3. Cài **Calling Messenger Hub** và restart Home Assistant.
4. Settings > Devices & services > Add integration > **Calling Messenger Hub**.
5. Nhập URL add-on và API token.

URL thường dùng:

```text
http://local-calling-messenger-hub:3030
```

Ví dụ automation:

```yaml
action: calling_messenger_hub.trigger_alert
data:
  policy_id: "a1b2c3d4e5"
  source: "automation cua_chinh"
  dedupe_key: "cua-chinh"
```

Integration tạo các sensor:

- `sensor.calling_messenger_hub_accounts_online`
- `sensor.calling_messenger_hub_active_calls`
- `sensor.calling_messenger_hub_alerts_active`
- `sensor.calling_messenger_hub_alerts_unacknowledged`

Sensor sức khỏe luồng SSE:

- `sensor.calling_messenger_hub_event_stream_last_event`: thời điểm sự kiện SSE gần nhất, kèm loại sự kiện và số sự kiện đã nhận.
- `sensor.calling_messenger_hub_event_stream_reconnects`: số lần kết nối lại, trạng thái kết nối và lỗi gần nhất.

Các entity bổ sung:

- `binary_sensor`: kết nối API, kết nối luồng SSE, license, MQTT, sự cố SIM, bản cập nhật.
- `button`: làm mới trạng thái, khởi động lại luồng SSE, kiểm tra cập nhật.
- `switch.calling_messenger_hub_mqtt_bridge`: bật/tắt cầu nối MQTT.
- `event.calling_messenger_hub_activity`: cuộc gọi, chuông, báo động, tin nhắn, SMS/OTP, tài khoản, automation và các sự kiện khác. Sự kiện SMS/OTP không chứa nội dung tin nhắn hoặc mã OTP.
- Mỗi tài khoản có `binary_sensor` online riêng; mỗi tài khoản SIM có thêm cảm biến sóng, nhà mạng, số dư và hạn dùng. Entity được thêm hoặc gỡ tự động khi danh sách tài khoản thay đổi.

### Thông báo có nút thao tác

Mở **Settings → Devices & services → Calling Messenger Hub → Configure** để cấu hình:

- **Nhiều dịch vụ thông báo:** danh sách service notify, cách nhau dấu phẩy hoặc xuống dòng, ví dụ `notify.mobile_app_dien_thoai, notify.mobile_app_may_tinh_bang`. Ô dịch vụ đơn cũ vẫn được dùng khi danh sách này để trống.
- **Dịch vụ cho mức nghiêm trọng:** nếu đặt, sự kiện `critical` chỉ gửi tới danh sách này thay vì danh sách chính.
- **Loại sự kiện:** mặc định gồm báo động, OTP, SMS và cuộc gọi.
- **Lọc theo tài khoản:** chỉ gửi khi tài khoản khớp ID, tên, số điện thoại hoặc loại dịch vụ; để trống để nhận tất cả.
- **Mức độ gửi:** chọn `info`, `warning`, `critical`; sự kiện không có mức được coi là `info`.
- **Giờ im lặng:** nhập `HH:MM` theo múi giờ Home Assistant cho bắt đầu và kết thúc. Sự kiện `critical` vẫn gửi xuyên qua giờ im lặng.
- **Chống trùng:** bỏ qua thông báo trùng cùng loại, tài khoản và người gửi trong số giây đã đặt; `0` là tắt.
- **URL mở:** dashboard hoặc trang web mở khi bấm **Mở**.

Các nút trên thông báo, tối đa 3 nút theo thứ tự ưu tiên:

- **Đã xử lý:** resolve báo động hoặc xóa thông báo.
- **Gọi lại:** mở trình gọi điện với số của người gửi SMS/OTP hoặc cuộc gọi SIM. Không dùng ID Telegram/Zalo và không tự gọi phía server.
- **Mở chat:** mở hội thoại Telegram (`https://t.me/...` hoặc `tg://user?id=...`) hoặc Zalo (`https://zalo.me/...`) khi sự kiện có username/ID hợp lệ.
- **Tắt chuông:** kết thúc cuộc gọi hoặc chuông đang chạy.
- **Mở:** mở `notify_url` đã cấu hình.

Sự kiện SMS/OTP chỉ gửi khi có người gửi; báo động chỉ gửi khi còn hoạt động.

### Device trigger và blueprint

Mỗi sự kiện SSE có device trigger tương ứng trên thiết bị **Calling Messenger Hub**, dùng được trong **Settings → Automations → Add trigger → Device**. Ví dụ chọn trigger `sms` để chạy automation khi SIM nhận SMS mới.

Repo integration có sẵn hai blueprint mẫu trong `blueprints/automation/calling_messenger_hub/`:

- `event_actions.yaml`: chọn event entity **Hoạt động** và loại sự kiện, sau đó chọn action.
- `device_trigger_actions.yaml`: chọn thiết bị **Calling Messenger Hub** và loại sự kiện, sau đó chọn action.

Có thể import blueprint trong **Settings → Automations → Blueprints → Import blueprint** bằng URL raw sau, sao chép vào `/config/blueprints/automation/calling_messenger_hub/`, hoặc giải nén gói `calling_messenger_hub_blueprints-<version>.zip` trong release vào `/config`:

- `event_actions.yaml`: `https://raw.githubusercontent.com/trankhanhduy2929-beep/calling_messenger_hub/main/blueprints/automation/calling_messenger_hub/event_actions.yaml`
- `device_trigger_actions.yaml`: `https://raw.githubusercontent.com/trankhanhduy2929-beep/calling_messenger_hub/main/blueprints/automation/calling_messenger_hub/device_trigger_actions.yaml`

Gửi thông báo qua notify:

```yaml
action: notify.calling_messenger_hub
data:
  title: "Home Assistant"
  message: "Cửa chính đang mở."
  target:
    - "@username"
  data:
    account: "+84901234567"
```

Danh sách service và ví dụ chi tiết nằm trong README của integration.

## Lưu ý

- Chưa hỗ trợ gọi đồng thời nhiều người. Chính sách báo động gọi lần lượt từng người.
- Telegram chỉ gọi 1:1, không gọi nhóm.
- Discord, Signal, LINE và Zalo không truyền thoại hai chiều.
- SIM gọi TTS, gửi/đọc SMS, gửi USSD và nhận DTMF trong cuộc gọi cảnh báo; không gửi ảnh hoặc TTS như tin nhắn.
- SIM chỉ điều khiển cuộc gọi qua lệnh AT và phát TTS một chiều. Add-on không hỗ trợ truyền mic/loa hai chiều qua thiết bị Home Assistant.
- Voice TTS dùng Edge TTS, tự dự phòng Google Translate TTS khi Edge lỗi; nội dung TTS được gửi tới dịch vụ tương ứng và cần Internet.
- Tự động gọi/nhắn tin có thể vi phạm điều khoản nền tảng và gây cước phí SIM. Chỉ dùng tài khoản bạn sở hữu hoặc tài khoản phụ, và chỉ gửi đến người đã đồng ý.

## Bảo mật

- API token có toàn quyền với add-on; không chia sẻ hoặc đưa vào file công khai.
- Token, phiên đăng nhập và danh sách tài khoản được lưu trong `/data` với quyền hạn chế.
- Không công khai log, ảnh chụp bảng điều khiển hoặc bản backup Home Assistant. Bản backup `.cmhb` chứa token và phiên đăng nhập; dù đã mã hóa, vẫn phải lưu ở nơi an toàn và dùng mật khẩu mạnh.
- Nếu không cần truy cập trực tiếp, không publish port `3030`.

## License

License key có dạng `CMH-XXXX-XXXX-XXXX-XXXX`. Nhập tại **Cài đặt → License**. Key gắn với một instance add-on; khi cần chuyển sang instance khác, reset liên kết trên trang quản trị license. Add-on cho phép dùng tạm tối đa 72 giờ khi mất mạng.

Trang mua/quản lý license mặc định: <https://dkore.vndns.io.vn/callingmessenger>.
API kích hoạt/kiểm tra vẫn dùng máy chủ Calling Messenger Hub License cũ; dữ liệu người mua không migrate.
