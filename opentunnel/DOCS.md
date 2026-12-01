# OpenTunnel Remote Access

Add-on chạy OpenTunnel CLI để tạo URL HTTPS công khai cho Home Assistant mà
không cần mở cổng trên router. TLS được kết thúc trên máy bạn; máy chủ
OpenTunnel không giữ khóa riêng của chứng chỉ và không thấy nội dung HTTP đã
giải mã. Đây là add-on cộng đồng, không phải sản phẩm chính thức của Anomaly.

## Cài đặt và chạy lần đầu

1. Trong Home Assistant, mở **Cài đặt → Add-ons → Add-on Store**.
2. Mở menu **⋮ → Kho add-on (Repositories)**, thêm
   `https://github.com/trankhanhduy2929-beep/my_hass_addon_public`.
3. Tải lại trang, cài **OpenTunnel Remote Access**, bấm **Bắt đầu** và mở panel
   **OpenTunnel**.

Lần đầu add-on tạo tunnel và xin chứng chỉ TLS. Quá trình này có thể mất vài
phút. Panel hiển thị **Đang chờ chứng chỉ** cho tới khi xong. Có thể đóng panel;
add-on vẫn tiếp tục chạy.

## Tùy chọn

| Tùy chọn | Mặc định | Mô tả |
| --- | --- | --- |
| `route_name` | `random` | `random` tạo tên 16 ký tự ngẫu nhiên và giữ nguyên qua các lần chạy. `@` dùng thẳng hostname tunnel; hoặc nhãn DNS viết thường như `ha` để có `https://ha.<tunnel>.opentunnel.xyz`. |
| `target` | `homeassistant:8123` | Dịch vụ cần công khai, dạng `host:port` hoặc `port`. Phân giải bên trong container add-on. Phải là HTTP thuần; OpenTunnel đã kết thúc TLS. |
| `api` | rỗng | URL máy chủ OpenTunnel tự dựng. Để trống dùng `https://opentunnel.xyz`. |
| `ca_cert` | rỗng | Tệp PEM trong `/ssl` để tin cậy thêm CA (proxy chặn TLS hoặc máy chủ tự dựng). |
| `log_level` | `info` | `debug`, `info`, `warn` hoặc `error`. |
| `auto_stop_minutes` | `0` | Tự tạm dừng tunnel sau số phút không có kết nối. `0` là tắt. |
| `protect` | `false` | Bật HAProxy nội bộ: giới hạn request theo IP, bỏ header giả và chuyển IP thật tới Home Assistant. Không phải lớp chống DDoS toàn diện. |
| `rate_limit_per_minute` | `600` | Số request tối đa trong 60 giây cho mỗi IP khi `protect: true`. Giới hạn dùng chung cho mọi route. `0` là không giới hạn. Tăng nếu nhiều người dùng chung IP hoặc mở nhiều dịch vụ. |
| `extra_routes` | `[]` | Danh sách route phụ dạng `route=host:port`, ví dụ `zigbee=zigbee2mqtt:8080`. Một chứng chỉ wildcard bao phủ tất cả route. Tối đa 128 route gồm route chính. |

Sau khi lưu tùy chọn, Home Assistant khởi động lại add-on.

## Mở thêm add-on/dịch vụ

Một tunnel có chứng chỉ wildcard cho `<tunnel>.opentunnel.xyz`; thêm route con
trong `extra_routes` để mở nhiều dịch vụ:

```yaml
extra_routes:
  - zigbee=zigbee2mqtt:8080
  - nodered=homeassistant:1880
```

Tạo ra `https://zigbee.<tunnel>.opentunnel.xyz` và
`https://nodered.<tunnel>.opentunnel.xyz`. Đích phải truy cập được từ container
add-on; add-on chỉ có Ingress có thể không mở cổng riêng. Mỗi dịch vụ vẫn cần
xác thực riêng. Khi bật `protect`, mọi route dùng chung bảng giới hạn request
theo IP. Panel hiển thị danh sách route phụ và URL tương ứng sau khi tunnel có
chứng chỉ.

## Tăng cường bảo mật

- Bật `protect: true` để giới hạn request theo IP và chuyển IP thật qua
  HAProxy. Đây là lớp giảm lạm dụng ở mức HTTP, không chống được DDoS dung
  lượng lớn.
- Cân nhắc `auto_stop_minutes: 30` nếu chỉ dùng truy cập từ xa theo lúc.
- Add-on luôn khởi động ở trạng thái bật; tạm dừng chỉ có hiệu lực trong phiên
  hiện tại.
- Panel chỉ nhận request từ Supervisor; thao tác thay đổi trạng thái được ghi
  audit log kèm user Home Assistant khi Supervisor cung cấp.
- OpenTunnel vẫn dựa vào đăng nhập Home Assistant. Cần lớp xác thực thứ hai thì
  dùng Cloudflare Access hoặc Tailscale phía trước.
- Khi URL bị tấn công, dùng **Tạm dừng** để cắt truy cập ngay; sau đó **Đổi
  URL** nếu URL đã bị lộ.

## Tạm dừng và đổi URL

- **Tạm dừng** ở panel dừng tunnel nhưng giữ URL; bấm **Bật tunnel** để dùng lại.
- **Tự tạm dừng** (tùy chọn) kích hoạt khi không có kết nối nào trong thời gian
  cấu hình.
- **Đổi URL** chỉ có khi `route_name=random`; URL cũ mất hiệu lực ngay.

## Bảo mật

URL công khai **không phải xác thực**. Ai có URL đều thấy trang đăng nhập Home
Assistant. Hãy bật xác thực 2 lớp, dùng mật khẩu mạnh và chỉ chia sẻ URL với
người tin cậy.

Khi `protect: false`, Home Assistant thấy request đến từ IP của add-on, không
thấy IP khách. Vì vậy log không có IP thật và tính năng chặn IP
(`ip_ban_enabled`) có thể chặn chung IP add-on. Cân nhắc tắt tính năng này hoặc
hiểu rõ hệ quả.

Khi `protect: true`, HAProxy nhận IP thật từ PROXY protocol, xoá
`Forwarded`/`X-Forwarded-*` do khách gửi và đặt lại `X-Forwarded-For`/
`X-Real-IP`. Home Assistant chỉ dùng các header này khi bật
`use_x_forwarded_for: true` và thêm dải IP add-on vào `trusted_proxies`, ví dụ:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 172.30.32.0/23
```

Chỉ thêm dải đủ hẹp và hiểu rằng add-on khác trong dải đó có thể giả IP. Giới
hạn request theo IP vẫn hoạt động dù Home Assistant có tin header hay không.
Khi bật `protect`, nhật ký add-on có thêm IP khách và đường dẫn request do
HAProxy ghi.

Không dùng `trusted_networks` hay header `X-Forwarded-*` của khách để quyết định
tin cậy khi đi qua tunnel. Panel OpenTunnel chỉ dành cho quản trị viên và không
mở cổng `8099` ra ngoài.

## Xử lý sự cố

- **Kẹt ở Đang chờ chứng chỉ:** kiểm tra Internet, DNS tới `opentunnel.xyz`, xem
  nhật ký; nếu mạng có proxy chặn TLS, đặt `ca_cert`.
- **Tunnel kết nối nhưng không vào được Home Assistant:** kiểm tra `target` và
  bảo đảm Home Assistant đang chạy. Với HA core dùng `homeassistant:8123`, không
  dùng `127.0.0.1:8123`.
- **Đăng nhập lặp lại:** cookie gắn với hostname; đăng nhập lại khi đổi giữa URL
  LAN và URL OpenTunnel.
- **Bị chặn IP:** gỡ IP add-on khỏi danh sách chặn hoặc tắt `ip_ban_enabled`.
  Nếu đã bật `protect`, kiểm tra `trusted_proxies` để HA thấy IP thật.
- **429 / lớp bảo vệ lỗi:** tăng `rate_limit_per_minute` nếu nhiều người dùng
  chung IP; xem nhật ký nếu HAProxy không chạy; tắt `protect` để quay về route
  trực tiếp.
- **URL bị lộ:** dùng **Đổi URL** hoặc **Tạm dừng** trong panel.

## Giới hạn

- Chỉ hỗ trợ `aarch64` và `amd64`; chưa có binary `armv7`.
- Cần Home Assistant OS hoặc Supervised để cài add-on.
- OpenTunnel CLI được ghim trong `Dockerfile`; cập nhật bằng cách tăng
  `OPENTUNNEL_VERSION`.
- Lớp bảo vệ `protect` chỉ giới hạn request/connection ở tầng HTTP và dựa trên
  IP. Nó không chống DDoS dung lượng lớn, không thay thế WAF/Cloudflare Access
  và không bảo vệ nếu kẻ tấn công dùng nhiều IP phân tán.

## Giấy phép

Mã add-on theo MIT. OpenTunnel là dự án MIT của Anomaly.
