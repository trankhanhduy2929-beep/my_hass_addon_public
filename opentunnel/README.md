# OpenTunnel Remote Access cho Home Assistant

Add-on Home Assistant dựng một địa chỉ HTTPS công khai dạng
`https://<tunnel>.opentunnel.xyz` cho Home Assistant bằng
[OpenTunnel](https://opentunnel.xyz) — không cần mở cổng trên router, không cần
IP tĩnh.

Add-on chạy **OpenTunnel CLI** ngay trên máy Home Assistant. TLS được kết thúc
tại máy bạn, khóa riêng của chứng chỉ không rời khỏi thiết bị; máy chủ
OpenTunnel chỉ chuyển tiếp luồng TCP đã mã hóa.

Đây là add-on cộng đồng, không phải sản phẩm chính thức của Anomaly.

## Tính năng

- Tạo tunnel lần đầu tự động, chứng chỉ TLS tự cấp và tự gia hạn.
- Giữ kết nối khi mạng đổi, tự thử lại khi mất mạng.
- Panel trong Home Assistant: xem URL công khai, mã QR, trạng thái kết nối,
  chứng chỉ, máy đích và nhật ký.
- Tự khởi động lại cùng Home Assistant; có watchdog cho tiến trình quản lý.
- Tạm dừng / bật lại tunnel ngay trong panel.
- Tự tạm dừng sau số phút không có kết nối (tùy chọn, mặc định tắt).
- Lớp bảo vệ tùy chọn bằng HAProxy: giới hạn request theo IP, loại bỏ header
  giả và chuyển IP thật của khách tới Home Assistant.
- Mở thêm nhiều dịch vụ/add-on qua các route phụ dưới cùng một tunnel; một
  chứng chỉ wildcard bao phủ tất cả route.
- Đổi URL ngẫu nhiên khi URL bị lộ, có xác nhận trước khi đổi.
- Thao tác từ panel được ghi audit log kèm người dùng Home Assistant.
- Hỗ trợ máy chủ OpenTunnel tự dựng qua tùy chọn `api`, và CA riêng cho proxy
  TLS-inspecting qua `ca_cert`.

## Yêu cầu

- Home Assistant OS hoặc Home Assistant Supervised (có Add-on Store).
- Kiến trúc `aarch64` hoặc `amd64`.
- Máy có kết nối Internet ra ngoài tới `opentunnel.xyz` (hoặc máy chủ tự dựng).
- Tài khoản Home Assistant đã bật mật khẩu mạnh; nên bật xác thực 2 lớp.

> OpenTunnel chưa phát hành binary Linux cho `armv7`, nên add-on không hỗ trợ
> Raspberry Pi chạy hệ điều hành 32-bit. Dùng HA OS 64-bit (`aarch64`).

## Cài đặt

Add-on được phát hành qua kho add-on công khai:

```text
https://github.com/trankhanhduy2929-beep/my_hass_addon_public
```

1. Trong Home Assistant, mở **Cài đặt → Add-ons → Add-on Store**.
2. Mở menu **⋮ → Kho add-on (Repositories)**, dán URL trên và thêm.
3. Tải lại trang Add-on Store, tìm **OpenTunnel Remote Access** và bấm **Cài
   đặt**.
4. Mở tab **Cấu hình** nếu muốn đổi tùy chọn, rồi bấm **Bắt đầu**.
5. Mở panel **OpenTunnel** ở thanh bên.

Kho nguồn phát triển là repo riêng; ảnh add-on được build tự động và metadata
được đồng bộ sang kho công khai sau mỗi lần phát hành.

Lần chạy đầu, OpenTunnel tạo tunnel và xin chứng chỉ. Quá trình này có thể mất
vài phút; add-on vẫn chạy và panel hiển thị trạng thái **Đang chờ chứng chỉ**.
Khi xong, URL công khai xuất hiện trong panel.

## Cấu hình

| Tùy chọn | Mặc định | Mô tả |
| --- | --- | --- |
| `route_name` | `random` | `random` tạo và giữ một tên 16 ký tự ngẫu nhiên (không xuất hiện trong certificate transparency log). `@` dùng thẳng hostname tunnel — URL ngắn nhất nhưng hostname công khai trong CT log. Hoặc nhãn DNS viết thường như `ha` để có `https://ha.<tunnel>.opentunnel.xyz`. |
| `target` | `homeassistant:8123` | Dịch vụ nội bộ cần công khai, dạng `host:port` hoặc `port`. Với Home Assistant core, giữ `homeassistant:8123`. |
| `api` | rỗng | Máy chủ OpenTunnel tự dựng, ví dụ `https://tunnel.example.com`. Để trống dùng `https://opentunnel.xyz`. |
| `ca_cert` | rỗng | Đường dẫn PEM tin cậy thêm, dùng khi có proxy chặn TLS. Thư mục `/ssl` được gắn vào add-on. |
| `log_level` | `info` | `debug`, `info`, `warn` hoặc `error`. Mức `info` ghi sự kiện kết nối, có thể gồm địa chỉ khách; `warn`/`error` ít chi tiết hơn. |
| `auto_stop_minutes` | `0` | Tự tạm dừng tunnel sau số phút không có kết nối nào. `0` là tắt. Bật lại bằng nút trong panel. |
| `protect` | `false` | Bật lớp HAProxy nội bộ: giới hạn request theo IP, bỏ header `Forwarded`/`X-Forwarded-*` do khách gửi và đặt lại IP thật. Nên bật khi URL công khai. |
| `rate_limit_per_minute` | `600` | Số request tối đa trong 60 giây cho mỗi IP khi `protect: true`. Giới hạn dùng chung cho mọi route. `0` là không giới hạn. Tăng nếu nhiều người dùng chung một IP (NAT) hoặc mở nhiều dịch vụ. |
| `extra_routes` | `[]` | Danh sách route phụ, mỗi dòng dạng `route=host:port`, ví dụ `zigbee=zigbee2mqtt:8080`. Dùng một nhãn DNS viết thường; không dùng `random` hoặc `@`. Tối đa 128 route gồm route chính. |

`target` được phân giải **bên trong container của add-on**, không phải trên máy
host. `127.0.0.1:8123` trỏ vào chính container add-on, không phải Home
Assistant. Muốn trỏ dịch vụ khác, dùng hostname của add-on đó trên mạng nội bộ
Home Assistant.

Đích phải là **HTTP thuần**, vì OpenTunnel đã kết thúc TLS ở phía add-on. Nếu
Home Assistant đang bật SSL nội bộ trên cổng 8123, hãy dùng cổng HTTP khác hoặc
tắt SSL nội bộ khi đi qua add-on này.

Sau khi đổi tùy chọn, Home Assistant sẽ khởi động lại add-on. Route được ghi lại
từ tùy chọn mỗi lần khởi động; không sửa trực tiếp tệp TOML trong `/data`.

### Mở thêm add-on/dịch vụ

Mỗi tunnel có một chứng chỉ wildcard cho `<tunnel>.opentunnel.xyz`, nên có thể
gắn nhiều route con mà không cần cấp chứng chỉ riêng cho từng add-on:

```yaml
extra_routes:
  - zigbee=zigbee2mqtt:8080
  - nodered=homeassistant:1880
```

Các URL sẽ có dạng:

- `https://zigbee.<tunnel>.opentunnel.xyz`
- `https://nodered.<tunnel>.opentunnel.xyz`

`host:port` phải là địa chỉ dịch vụ truy cập được **từ container của add-on
OpenTunnel**. Với add-on khác, dùng hostname/port dịch vụ của add-on đó; không
dùng `127.0.0.1` cho dịch vụ nằm ngoài container này. Add-on chỉ có Ingress
không nhất thiết mở cổng riêng; khi đó nên dùng giao diện Home Assistant đã có
thay vì tạo route trực tiếp.

Route phụ dùng chung tunnel, chứng chỉ và (nếu bật) lớp bảo vệ. Hãy bảo đảm
từng dịch vụ có xác thực riêng; nhiều add-on không có đăng nhập.

### Đổi tên miền công khai

Tên miền tunnel (`<tunnel>.opentunnel.xyz`) do OpenTunnel cấp và gắn với dữ liệu
định danh trong `/data` của add-on. Muốn nhận tên miền mới, gỡ add-on và xoá dữ
liệu add-on (nếu Home Assistant hỏi), sau đó cài lại. Đổi `route_name` chỉ đổi
phần nhãn phía trước, không đổi tên miền gốc.

## Bảo mật — đọc trước khi dùng

Địa chỉ OpenTunnel **không phải lớp xác thực**. Bất kỳ ai có URL đều thấy trang
đăng nhập Home Assistant. Hãy:

- Bật **xác thực 2 lớp** cho tài khoản Home Assistant.
- Dùng mật khẩu mạnh, không dùng lại mật khẩu ở nơi khác.
- Chỉ gửi URL cho người thật sự cần truy cập.
- Không coi tên route ngẫu nhiên là bảo mật thay cho mật khẩu.
- Nếu URL bị lộ, dùng **Đổi URL** trong panel để vô hiệu hóa URL cũ; hoặc tạm
  dừng tunnel khi không cần truy cập từ xa.
- Add-on luôn khởi động ở trạng thái bật; nếu tạm dừng, tunnel sẽ tự bật lại
  sau khi add-on/Home Assistant khởi động lại.
- Panel chỉ nhận request từ Supervisor; các thao tác thay đổi trạng thái cần
  header nội bộ và được ghi audit log kèm user Home Assistant (khi có).
- Bật `protect: true` để giới hạn request theo IP và chuyển IP thật qua
  HAProxy. Lớp này giảm lạm dụng/brute-force phân tán ở mức request nhưng
  **không chống được DDoS dung lượng lớn**.
- Nếu cần lớp xác thực thứ hai trước Home Assistant, dùng Cloudflare Access
  hoặc Tailscale; OpenTunnel vẫn chỉ dựa vào đăng nhập của Home Assistant.
- Mặc định `random` giữ URL ngoài certificate transparency log. Chọn `@` hoặc tên dễ đoán làm URL dễ bị quét hơn, tuy vẫn cần đăng nhập Home Assistant.

Các điểm cần biết khi chạy sau tunnel:

- **Khi `protect: false`**, Home Assistant thấy IP của add-on, không thấy IP
  của khách. Client OpenTunnel chuyển tiếp nguyên văn HTTP và không thêm
  `X-Forwarded-For`. Log Home Assistant không có IP thật, và tính năng chặn IP
  (`ip_ban_enabled`) sẽ chặn chung IP add-on — có thể khoá mọi người nếu một
  người đăng nhập sai nhiều lần. Cân nhắc tắt `ip_ban_enabled` hoặc hiểu rõ hệ
  quả này.
- **Khi `protect: true`**, HAProxy nhận IP thật từ PROXY protocol của
  OpenTunnel, bỏ header giả và gửi `X-Forwarded-For`/`X-Real-IP` đã đặt lại.
  Home Assistant chỉ dùng các header này nếu bạn bật `use_x_forwarded_for` và
  thêm dải IP add-on vào `trusted_proxies` (ví dụ `172.30.32.0/23`). Chỉ làm vậy
  khi bạn hiểu rằng mọi add-on trong dải đó có thể giả IP. Giới hạn request
  theo IP vẫn hoạt động dù HA có tin header hay không. Khi bật, nhật ký add-on
  có thêm IP khách và đường dẫn request do HAProxy ghi.
- Không dựa vào header `X-Forwarded-*` do khách gửi để quyết định tin cậy;
  lớp bảo vệ đã xoá các header này trước khi chuyển tiếp.
- Không đặt `protect: true` nếu `target` trỏ tới chính cổng proxy nội bộ
  `127.0.0.1:18123`.
- OpenTunnel thấy metadata kết nối (tên miền tunnel, thời điểm, IP công khai của
  khách) nhưng không thấy nội dung HTTP đã giải mã và không giữ khóa riêng TLS.
- Panel OpenTunnel chỉ dành cho quản trị viên Home Assistant và chạy qua
  Ingress. Không mở cổng `8099` của add-on ra ngoài.
- Dữ liệu add-on chứa token tunnel và khóa riêng TLS. Bản sao lưu Home Assistant
  cũng chứa những tệp này; hãy bảo vệ bản sao lưu như mật khẩu.

## Sử dụng

1. Mở panel **OpenTunnel**.
2. Bấm **Sao chép** hoặc quét **QR** để lấy URL.
3. Mở URL trên điện thoại khi đang dùng 4G/5G để kiểm tra truy cập từ ngoài.
4. Trong ứng dụng Home Assistant Companion, thêm máy chủ với URL mới.

### Tăng cường bảo mật

- Đặt `auto_stop_minutes` (ví dụ `30`) nếu chỉ dùng truy cập từ xa theo lúc.
- Tạm dừng chỉ có hiệu lực trong phiên hiện tại; add-on luôn bật lại khi khởi
  động.
- Giữ `route_name: random`; đổi URL ngay nếu URL bị lộ.
- Bật 2FA, dùng mật khẩu mạnh; chỉ thêm IP add-on vào `trusted_proxies` khi
  bạn cần HA thấy IP thật và hiểu rõ đánh đổi.
- Bật `protect: true` và chỉnh `rate_limit_per_minute` cho phù hợp. IP dùng
  chung (NAT) có thể cần tăng giới hạn.
- Với nhu cầu bảo mật cao hoặc chống DDoS, đặt Cloudflare Access hoặc Tailscale
  trước OpenTunnel; add-on không thể chống DDoS dung lượng lớn.

### Tạm dừng và đổi URL

- Nút **Tạm dừng** ở đầu thẻ địa chỉ công khai sẽ dừng tunnel; URL vẫn hiển thị
  nhưng không truy cập được. Bấm **Bật tunnel** để dùng lại.
- Khi `auto_stop_minutes` lớn hơn 0, tunnel tự tạm dừng nếu không có kết nối
  nào trong khoảng thời gian đó. Lý do tự dừng hiển thị trong panel.
- Nút **Đổi URL** chỉ hiện khi `route_name` là `random`. URL cũ ngừng hoạt động
  ngay sau khi xác nhận; người đang dùng URL cũ cần URL mới.

Tunnel chỉ hoạt động khi add-on đang chạy. Nếu dừng add-on, URL ngừng truy cập
nhưng vẫn được giữ cho lần bật lại.

## Xử lý sự cố

### Kẹt ở “Đang chờ chứng chỉ”

- Kiểm tra máy Home Assistant có Internet và phân giải được `opentunnel.xyz`.
- Xem **Nhật ký** trong panel hoặc log của add-on.
- Nếu mạng có proxy chặn TLS, đặt `ca_cert` trỏ tới tệp PEM của CA trong `/ssl`.
- Nếu chờ quá lâu hoặc lỗi lặp lại, khởi động lại add-on. Trạng thái cấp chứng
  chỉ đang chờ được lưu và sẽ tiếp tục sau khi khởi động lại.

### Tunnel báo đã kết nối nhưng mở URL bị lỗi

- Xem mục **Máy đích** trong panel. Nếu báo không kết nối được, kiểm tra
  `target` và bảo đảm Home Assistant đang chạy.
- Với Home Assistant core, dùng `homeassistant:8123`. Không dùng
  `127.0.0.1:8123`.
- Kiểm tra log Home Assistant nếu trang trả lỗi 400/403.

### Đăng nhập bị lặp hoặc mất phiên

Cookie của Home Assistant gắn với từng hostname. Phiên đăng nhập qua URL
OpenTunnel tách biệt với phiên qua IP LAN. Đăng nhập lại trên từng địa chỉ và
xoá cookie cũ nếu cần.

### IP của khách bị chặn

Khi `protect: false`, Home Assistant thấy mọi request đến từ IP của add-on.
Nếu `ip_ban_enabled` đang bật và ai đó đăng nhập sai, Home Assistant có thể
chặn IP add-on. Tắt `ip_ban_enabled` hoặc gỡ IP đó khỏi danh sách chặn.

Khi `protect: true` nhưng Home Assistant vẫn thấy IP add-on, kiểm tra
`use_x_forwarded_for` và `trusted_proxies` trong cấu hình `http:` của Home
Assistant. Đừng thêm dải IP quá rộng nếu không cần.

### Bị 429 hoặc lớp bảo vệ báo lỗi

- 429 là giới hạn `rate_limit_per_minute` theo IP. Tăng giới hạn nếu nhiều
  người dùng chung IP, hoặc giảm nếu bị lạm dụng.
- Nếu panel báo **Lỗi lớp bảo vệ**, xem nhật ký. Kiểm tra cổng nội bộ `18123`
  không bị chiếm, HAProxy có trong image và `target` không trùng cổng proxy.
- Tắt `protect` rồi khởi động lại add-on để quay về route trực tiếp nếu cần.

### Muốn dùng máy chủ OpenTunnel tự dựng

Đặt `api` thành URL máy chủ của bạn (ví dụ `https://tunnel.example.com`) và
khởi động lại add-on. Nếu máy chủ dùng CA riêng, đặt `ca_cert` trỏ tới PEM
tương ứng trong `/ssl`.

## Kiến trúc

```text
Trình duyệt
    │ HTTPS tới <tunnel>.opentunnel.xyz
    ▼
Máy chủ OpenTunnel (Fly.io hoặc tự dựng)
    │ chuyển tiếp TLS nguyên vẹn qua WebSocket
    ▼
Add-on OpenTunnel trên máy HA
    │ kết thúc TLS, chuyển tiếp HTTP/WebSocket đã giải mã
    ▼
HAProxy nội bộ (tùy chọn, protect: true)
    │ mỗi route một frontend, loopback + PROXY protocol
    ▼
Home Assistant core — homeassistant:8123
```

Add-on gồm các phần:

- `opentunnel serve` chạy nền, giữ tunnel và áp dụng route.
- HAProxy tùy chọn trên loopback khi `protect: true`; mỗi route có frontend
  riêng, chỉ nhận kết nối có PROXY protocol từ OpenTunnel và dùng chung bảng
  giới hạn request.
- Một HTTP server nhỏ phục vụ panel Ingress và API trạng thái.

Tiến trình Python quản lý vòng đời: lần đầu chạy `opentunnel up` để tạo định
danh và chứng chỉ, dừng tiến trình nền do lệnh đó tạo ra, rồi chạy
`opentunnel serve` ở foreground để Home Assistant giám sát.

## Giấy phép

Mã add-on này theo giấy phép MIT. OpenTunnel là dự án mã nguồn mở MIT của
[Anomaly](https://github.com/anomalyco/opentunnel).
