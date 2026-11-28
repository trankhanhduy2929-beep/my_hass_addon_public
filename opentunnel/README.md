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
- Tạm dừng / bật lại tunnel ngay trong panel; trạng thái được giữ qua lần khởi
  động.
- Tự tạm dừng sau số phút không có kết nối (tùy chọn, mặc định tắt).
- Đổi URL ngẫu nhiên khi URL bị lộ, có xác nhận trước khi đổi.
- Tùy chọn luôn khởi động ở trạng thái tạm dừng; thao tác từ panel được ghi log
  kèm người dùng Home Assistant.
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
| `start_paused` | `false` | Luôn tạm dừng tunnel sau mỗi lần add-on khởi động; phải bấm **Bật tunnel** mới mở URL. Nên bật nếu không cần truy cập từ xa liên tục. |

`target` được phân giải **bên trong container của add-on**, không phải trên máy
host. `127.0.0.1:8123` trỏ vào chính container add-on, không phải Home
Assistant. Muốn trỏ dịch vụ khác, dùng hostname của add-on đó trên mạng nội bộ
Home Assistant.

Đích phải là **HTTP thuần**, vì OpenTunnel đã kết thúc TLS ở phía add-on. Nếu
Home Assistant đang bật SSL nội bộ trên cổng 8123, hãy dùng cổng HTTP khác hoặc
tắt SSL nội bộ khi đi qua add-on này.

Sau khi đổi tùy chọn, Home Assistant sẽ khởi động lại add-on. Route được ghi lại
từ tùy chọn mỗi lần khởi động; không sửa trực tiếp tệp TOML trong `/data`.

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
- Bật `start_paused: true` nếu muốn add-on không tự công khai sau mỗi lần
  reboot; tunnel sẽ ở trạng thái tạm dừng cho tới khi bạn bật trong panel.
- Panel chỉ nhận request từ Supervisor; các thao tác thay đổi trạng thái cần
  header nội bộ và được ghi audit log kèm user Home Assistant (khi có).
- Nếu cần lớp xác thực thứ hai trước Home Assistant, dùng Cloudflare Access
  hoặc Tailscale; OpenTunnel vẫn chỉ dựa vào đăng nhập của Home Assistant.
- Mặc định `random` giữ URL ngoài certificate transparency log. Chọn `@` hoặc tên dễ đoán làm URL dễ bị quét hơn, tuy vẫn cần đăng nhập Home Assistant.

Các điểm cần biết khi chạy sau tunnel:

- **Home Assistant thấy IP của add-on**, không thấy IP của khách. Client
  OpenTunnel chuyển tiếp nguyên văn HTTP và không thêm `X-Forwarded-For`. Vì
  vậy log của Home Assistant không có IP thật, và tính năng chặn IP
  (`ip_ban_enabled`) sẽ chặn chung IP add-on — có thể khoá mọi người nếu một
  người đăng nhập sai nhiều lần. Cân nhắc tắt `ip_ban_enabled` hoặc hiểu rõ hệ
  quả này.
- Không bật `trusted_networks` dựa trên địa chỉ nguồn khi đi qua tunnel.
- Không dựa vào header `X-Forwarded-*` của khách để quyết định tin cậy.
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

- Bật `start_paused` để tunnel luôn tạm dừng sau khi add-on/HA khởi động lại.
- Đặt `auto_stop_minutes` (ví dụ `30`) nếu chỉ dùng truy cập từ xa theo lúc.
- Giữ `route_name: random`; đổi URL ngay nếu URL bị lộ.
- Bật 2FA, dùng mật khẩu mạnh và không thêm IP add-on vào `trusted_proxies`.
- Với nhu cầu bảo mật cao, đặt Cloudflare Access hoặc Tailscale trước
  OpenTunnel.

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

Home Assistant thấy mọi request đến từ IP của add-on. Nếu `ip_ban_enabled` đang
bật và ai đó đăng nhập sai, Home Assistant có thể chặn IP add-on. Tắt
`ip_ban_enabled` hoặc gỡ IP đó khỏi danh sách chặn, rồi khởi động lại add-on
nếu cần.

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
Home Assistant core — homeassistant:8123
```

Add-on gồm hai phần:

- `opentunnel serve` chạy nền, giữ tunnel và áp dụng route.
- Một HTTP server nhỏ phục vụ panel Ingress và API trạng thái.

Tiến trình Python quản lý vòng đời: lần đầu chạy `opentunnel up` để tạo định
danh và chứng chỉ, dừng tiến trình nền do lệnh đó tạo ra, rồi chạy
`opentunnel serve` ở foreground để Home Assistant giám sát.

## Giấy phép

Mã add-on này theo giấy phép MIT. OpenTunnel là dự án mã nguồn mở MIT của
[Anomaly](https://github.com/anomalyco/opentunnel).
