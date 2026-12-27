# YouTube Pro 5.26.2

Add-on YouTube Pro cho Home Assistant, được tách riêng hoàn toàn khỏi YouTube Music Lite để có thể cài song song.

## Định danh riêng

- Add-on slug: `youtube_pro_addon`
- Cổng relay và Integration API: `2032/tcp`
- Custom integration: `youtube_pro`
- License Key: `YTP-XXXXX-XXXXX-XXXXX-XXXXX`
- Dữ liệu add-on, integration token, license installation và localStorage không dùng chung với bản Lite.

## Tính năng

- Giao diện Ingress phong cách YouTube Music và YouTube Video, tối ưu desktop và mobile.
- **Điều hướng mới**: **Trang chủ** là nơi phát nhạc chính, gộp **Hàng chờ / Thư viện / Hẹn giờ**; menu **YouTube** gộp **Nhạc** và **Video** thành một nguồn; **Zing**, **NCT** và **Radio & Podcast** là các nguồn riêng.
- **Khu vực “đang phát” có hoạt ảnh**: mâm đĩa than quay khi phát, tay cần hạ xuống đọc đĩa, equalizer động và ảnh bìa; đầy đủ nút điều khiển (trước/phát/tạm dừng/kế, ngẫu nhiên, lặp, tua, âm lượng).
- **Lời bài hát ngay cạnh đĩa**: hiển thị lời đồng bộ và tự tô sáng theo vị trí phát, tự cuộn trong khung; ẩn khi bài không có lời.
- Tìm kiếm, playlist, hàng chờ, lịch sử, yêu thích, hẹn giờ và phát trên điện thoại.
- **Queue Pro** cho phép chọn **Phát tiếp theo** hoặc **Thêm cuối**, quản lý đúng phiên phát của loa đang chọn, đổi thứ tự, xóa từng bài, xóa các bài tiếp theo, phát ngẫu nhiên và lưu hàng chờ thành playlist.
- **Smart Radio** tạo đài phát từ bài hát hoặc video hiện tại, lọc bài trùng với phiên phát/lịch sử và tự bổ sung đề xuất khi danh sách sắp hết.
- **Thêm nhạc vào playlist riêng**: nút trên mỗi bài (và trong hộp chi tiết) mở hộp chọn playlist có sẵn hoặc tạo playlist mới rồi thêm ngay.
- **Thống kê “Nghe nhiều”** đếm lượt nghe theo toàn cục từ lịch sử, hiển thị top bài/kênh trong Trang chủ → Thư viện.
- Tự lấy địa chỉ LAN của Home Assistant qua Supervisor; người dùng không phải nhập IP Hass.
- Tự phát tới Cast/Google Cast qua `media_player`, đồng thời nhận diện Apple TV/AirPlay/HomePod.
- **Loa MAIKA**: nhận diện integration `maika`, thử link HTTPS trực tiếp trước (tương thích các đời loa/firmware cũ), tự chuyển sang relay MP3/AUDIO_MPEG nếu loa không phát. Relay MP3 cần add-on truy cập được từ loa (LAN HTTP hoặc HTTPS proxy).
- **Phát nhiều loa cùng lúc**: tích nhiều loa/TV để phát chung một hàng chờ; đang phát thì tích thêm loa để loa đó vào đúng chỗ, bỏ tích để chỉ loa đó dừng. Mỗi loa có thanh âm lượng riêng và cả nhóm tự chuyển bài khi hết bài.
- **Mỗi bài hai nút Nghe / Xem**: nút **Nghe** phát chỉ tiếng, nút **Xem** mở video trên trình duyệt hoặc truyền tới Cast/TV.
- **Ẩn thiết bị**: loa mất kết nối tự ẩn và tự hiện lại khi kết nối; có nút ẩn/hiện thủ công cho từng loa, lưu trên trình duyệt.
- **Giữ trạng thái**: danh sách tìm kiếm, tab đang mở, bài đang nghe và video gần nhất được khôi phục khi mở lại add-on, kèm vị trí đã lưu.
- **Tab Zing MP3**: menu riêng để tìm bài hát hoặc chọn từ danh sách nổi bật (Zing Chart, Top 100, Nhạc mới) rồi phát qua add-on. Chỉ hiển thị các bài **nghe được miễn phí** (thường 128kbps); bài phải có tài khoản VIP (`streamingStatus` 2) được **lọc bỏ** nên không còn tình trạng bấm vào không phát được.
- **Tab NhacCuaTui (NCT)**: menu riêng, tìm bài hát hoặc chọn từ bảng xếp hạng (Top 50 thịnh hành, Nhạc Việt, Nhạc Hoa…), album/playlist rồi phát qua add-on; dùng API mới của NCT Flow (`graph.nct.vn`) và phát mp3 320kbps khi có. **Đăng nhập bằng tài khoản NCT hợp lệ** ngay trong tab NCT để phát các bài VIP mà tài khoản có quyền; add-on chỉ lưu JWT (file riêng quyền 600), không lưu mật khẩu. Có bộ chọn chất lượng 128/320/lossless (theo quyền tài khoản) và nút **Xem MV** khi NCT có MV (phát mp4 qua relay, dùng chung trình phát video). Không hỗ trợ đăng nhập Google của app NCT Flow và không sao chép DSP/HRTF/preset gốc; hiệu ứng âm thanh bên dưới là bản dựng nguyên bản bằng Web Audio.
- **Tab Radio & Podcast**: hai tab con **Radio Browser** và **Podcast**, **ưu tiên nội dung Việt Nam** (đài `countrycode=VN`/tiếng Việt và podcast storefront VN hoặc có dấu tiếng Việt lên trước, sau đó mới mở rộng quốc tế). Radio tìm đài theo tên/thể loại/quốc gia hoặc chọn top nghe nhiều/bình chọn, phát luồng trực tiếp MP3/AAC/OGG qua relay live; có sẵn 7 đài **VOV** (VOV1, VOV2, VOV3, VOV5, English 24/7, Giao thông, Sonata) chạy HLS được ffmpeg chuyển sang MP3 khi phát. Podcast tìm show qua iTunes rồi mở danh sách tập từ RSS và phát file audio. Cả hai **không cần đăng nhập/API key**; chỉ cho URL công khai (chặn mạng nội bộ/SSRF).
- **Lịch phát (Trang chủ → Hẹn giờ)**: playlist chạy hết rồi **tự dừng** (không lặp vô hạn); bật **Phát playlist ngẫu nhiên** sẽ chọn bài mở đầu và thứ tự ngẫu nhiên, ô này tự ẩn khi lịch là Dừng nhạc.
- **Dùng chung loa với Music Assistant**: khi loa báo nội dung khác, YouTube Pro xóa phiên của loa đó và gỡ loa khỏi nhóm mà không gửi lệnh dừng. Add-on so sánh `media_content_id` với đúng URL đã gửi tới từng loa. Cùng tiêu đề, cùng thời lượng, cùng máy chủ relay hoặc cùng URL nguồn phía sau relay đều không đủ để nhận phiên.
- **Hiệu ứng âm thanh (browser)**: chọn preset EQ/DSP nguyên bản (Bass Boost, Vocal, Pop, Rock, Jazz, Classical, Nghe đêm, Live/Hall, AutoEQ, 3D/Wide) qua Web Audio API, kèm bật/tắt sóng nhạc visualizer trong trình phát; hiệu ứng chỉ áp dụng khi nghe trên trình duyệt, không áp cho cast/loa ngoài.
- Video dùng progressive MP4 relay có Range support; HomePod/AirPlay tự dùng audio fallback.
- **Hình trong hình (PiP)** cho video khi phát trên trình duyệt, kèm nút bật/tắt và trạng thái trong trình phát.
- **Nghe tiếp khi tắt màn hình / chuyển app**: Media Session giữ phát nền, khoá màn hình có điều khiển; nhạc trên loa do add-on phát tiếp kể cả khi đóng trình duyệt.
- Media Browser 3.2 native, tìm kiếm, playlist, hàng chờ và điều khiển next/previous/repeat/shuffle.
- Integration API v4 dùng Bearer token riêng; API quản trị vẫn chỉ mở qua Home Assistant Ingress. API v4 giữ các route v3 (`catalog/search`, `catalog/discovery`, `podcast/feed`, `nct/quality`) và thêm `POST /api/integration/playback/clear` để xóa phiên theo loa mà mặc định không gửi `media_stop`; `/api/integration/status` trả `sources`, `playback_groups`, `nct_quality`, `nct_account` (không gồm token).
- License tự động có activation token, kiểm tra định kỳ và offline grace; add-on khóa bắt buộc khi chưa có key hợp lệ.

## Cài add-on

1. Chép thư mục `youtube_pro_addon` vào repository add-on local.
2. Reload add-on store rồi cài **YouTube Pro 5.26.2**.
3. Giữ port host `2032` nếu không có dịch vụ khác sử dụng cổng này. Không cần điền `media_base_url` trong cấu hình thông thường.
4. Khởi động add-on và mở Web UI.

`media_base_url` chỉ là override tùy chọn cho mạng đặc biệt; mặc định add-on tự phát hiện địa chỉ LAN:

```yaml
media_base_url: "http://192.168.1.20:2032"
```

### Tùy chọn chất lượng audio

- `audio_prefer_m4a` (mặc định `true`): ưu tiên định dạng AAC/m4a, ổn định nhất cho Google Cast và AirPlay/HomePod.
- `audio_max_bitrate_kbps` (mặc định `0`): giới hạn bitrate audio tối đa, `0` là không giới hạn. Ví dụ `128` để tiết kiệm băng thông.
- `auto_skip_failed` (mặc định `true`): tự bỏ qua bài khi resolve/cast lỗi lặp lại.
- `auto_restart_stalled` (mặc định `true`): đặt `false` để tắt cả phát lại khi đứng và tự đổi giữa relay/direct sau khi gửi lệnh phát. Khi bật, add-on bỏ qua vị trí bằng 0, vị trí thiếu và các lần đọc lại cùng một mốc thời gian. Nếu thiết bị ẩn hoặc đổi `media_content_id`, tính năng tự phát lại và tự chuyển bài có thể không hoạt động. Bạn vẫn có thể chọn bài mới theo cách thủ công.
- `sleep_fade` (mặc định `true`): giảm dần âm lượng trước khi sleep timer dừng nhạc.
- `restore_playback` (mặc định `true`): khi khởi động lại, chỉ giữ phiên dở trong 24 giờ để bạn chủ động bấm **Tiếp tục phát**. Đặt `false` để bỏ các phiên đã lưu lúc khởi động. Tùy chọn này không xóa playlist, lịch sử hay hàng chờ chung.
- `video_max_height` (mặc định `720`): giới hạn chiều cao video tối đa cho trình chọn chất lượng.
- `video_high_resolution` (mặc định `true`): độ phân giải 1080p/1440p/2160p được ghép từ luồng hình và tiếng tách rời bằng ffmpeg (stream copy). Chỉ áp dụng cho trình duyệt và thiết bị Cast phát được video; AirPlay/Apple TV giữ progressive/audio. Tự tạm tắt 6 giờ nếu ffmpeg lỗi liên tiếp và tự hạ cấp khi không tương thích.
- `video_subtitles` (mặc định `true`): tải phụ đề (ưu tiên tiếng Việt, rồi tiếng Anh) cho YouTube → Video và hiển thị trên trình phát; cache 24 giờ.
- `sponsorblock` (mặc định `true`): tự bỏ qua các đoạn tài trợ/quảng cáo bằng dữ liệu SponsorBlock.
- `sponsorblock_categories` (mặc định `"sponsor,selfpromo,interaction"`): danh sách hạng mục SponsorBlock sẽ bỏ qua.

### Trang chủ → Thư viện và playlist

- Mục **Thư viện** trong Trang chủ tập trung vào playlist đã lưu, nghe gần đây và thống kê; không còn khối “Nhập từ YouTube / Dán link playlist hoặc album”.
- **Nghe gần đây** có thanh lùi thời gian: chọn **Tất cả / Ngày / Tháng / Năm**, lùi/tiến từng đơn vị, chọn ngày cụ thể hoặc bấm **Hôm nay**. Mặc định **Tất cả** hiển thị 20 bài mới nhất.
- Mỗi tab playlist hiển thị số bài; chọn bằng chuột hoặc phím mũi tên trái/phải, Home/End. Khi tải lỗi, danh sách cũ được giữ và có nút **Thử lại**.
- Bấm **+ Playlist mới** để tạo bộ sưu tập, rồi chọn **Thêm vào playlist** trên từng bài ở Trang chủ, Zing hoặc NCT. Dữ liệu playlist hiện có giữ nguyên.
- API nhập link `/api/playlists/import-url` và export/import JSON `/api/playlists/export`, `/api/playlists/import` vẫn giữ để tương thích; chỉ gỡ phần nhập link trên giao diện.
- Panel **Nghe nhiều** tổng hợp lượt nghe theo bài/kênh từ dữ liệu local-first.
- Dialog chi tiết bài có phần **Lời bài hát** với highlight theo vị trí phát (nguồn lrclib.net).

Add-on tự phát hiện và bỏ qua nếu một định dạng không khớp; nó vẫn có danh sách dự phòng nên không làm hỏng khả năng phát.

### Quyền truy cập tài khoản Home Assistant

Panel YouTube Pro được mở cho mọi tài khoản Home Assistant đã đăng nhập, không chỉ tài khoản quản trị. Add-on vẫn chạy qua Home Assistant Ingress (`ingress: true`), nên không mở thêm một cổng quản trị không xác thực và không yêu cầu `auth_api`. Chỉ cấp tài khoản Home Assistant cho những người dùng đáng tin cậy trong gia đình; dữ liệu playlist, queue, lịch sử và cấu hình add-on là dữ liệu dùng chung của installation.

## Cài custom integration

1. Chép `projects/youtube_pro/custom_components/youtube_pro` vào `/config/custom_components/youtube_pro`.
2. Khởi động lại Home Assistant.
3. Trong add-on, mở **Trang chủ → Hẹn giờ → Home Assistant integration** và sao chép token.
4. Thêm integration **YouTube Pro**, giữ URL là `auto` (khuyến nghị), dán token, chọn loa mặc định và nguồn tìm kiếm Media Browser. Integration tự dò add-on qua Supervisor/DNS nội bộ; chỉ nhập URL thủ công khi mạng có cấu hình đặc biệt.

Custom integration **5.26.0** dùng với add-on **5.26.2** (Integration API v4): duyệt và tìm kiếm YouTube, Zing MP3, NhacCuaTui, Radio Browser, Podcast; phát nhóm nhiều loa qua `entity_id` dạng danh sách; đổi chất lượng âm thanh NCT; xem chất lượng hiện tại qua sensor; xóa phiên cũ của từng loa bằng `youtube_pro.clear_session`. Các service:

- `youtube_pro.play` (nhận một hoặc nhiều `entity_id`, URL YouTube/NCT/Zing/Radio/Podcast, `media_kind: audio|video`)
- `youtube_pro.play_playlist` (nhận một hoặc nhiều `entity_id`)
- `youtube_pro.enqueue`
- `youtube_pro.start_radio`
- `youtube_pro.set_timer`
- `youtube_pro.set_quality` (`auto|128|320|lossless`)
- `youtube_pro.clear_session` (`entity_id`, tùy chọn `stop_player: false`)
- `youtube_pro.pause`
- `youtube_pro.resume`

Service `youtube_pro.enqueue` nhận `entity_id` tùy chọn và `position: next|end`. Service `youtube_pro.start_radio` tạo đài phát cho đúng `media_player`, hỗ trợ audio/video và chế độ thay thế hoặc nối cuối hàng chờ.

### Xóa phiên cũ trên một loa

Trong **Công cụ nhà phát triển → Hành động**, thay `media_player.loa_phong_khach` bằng ID của loa thực, không dùng entity Media Browser ảo:

```yaml
action: youtube_pro.clear_session
data:
  entity_id: media_player.loa_phong_khach
  stop_player: false
```

Lệnh này chỉ xóa phiên của YouTube Pro. Nếu bạn chọn `stop_player: true`, add-on 5.26.2 chỉ gửi `media_stop` khi xác nhận loa đang phát đúng URL của phiên đó. Khi HA trả 404 hoặc báo đã gỡ entity, add-on tự xóa phiên. Lỗi mạng hoặc `unavailable` không đồng nghĩa với việc gỡ loa.

Các lệnh `youtube_pro.pause`/`youtube_pro.resume` và nút điều khiển trên entity Media Browser chỉ tác động khi loa còn phiên YouTube Pro và vẫn báo đúng URL của phiên. Không có phiên thì add-on trả lỗi `Chưa có phiên phát cho thiết bị` (HTTP 409) và không gửi play/pause/stop/next/previous tới loa. Phiên đang chờ **Tiếp tục phát** sau khi add-on khởi động lại sẽ tự resolve và phát lại đúng vị trí đã lưu khi bạn bấm phát.

## License

Add-on 5.16.0 tự kết nối tới License API/Portal production đã tích hợp sẵn; không cần và không có option `license_server_url` trong Home Assistant. Bấm **Kích hoạt tự động**, đăng nhập bằng email trên trang mở ra, rồi quay lại add-on; add-on tự nhận quyền qua installation secret, không cần copy/dán key và không dùng tài khoản Google.

Khi mở lại add-on, license hợp lệ đã lưu được nạp ngay từ dữ liệu cục bộ trong thời gian offline grace; việc kiểm tra server chạy nền nên không còn làm kẹt màn hình kiểm tra key. Activation token có bản sao dự phòng riêng để tự khôi phục nếu file chính bị thiếu. Nếu server xác nhận key bị thu hồi hoặc hết offline grace, add-on vẫn khóa đúng theo chính sách license.

URL activation dùng fragment bảo mật (`#token=...`) nên claim token không đi vào request HTTP hoặc log máy chủ. Nhập License Key thủ công vẫn có trong mục thu gọn để dự phòng. `license_enforcement` chỉ còn để tương thích cấu hình cũ và không thể tắt khóa.

Add-on không chứa PayOS secret, database secret, service token hoặc admin secret.

## Lưu ý

- Bản Lite tại `ket_qua/youtube_cast_addon` không bị sửa.
- Bản Pro và Lite có thể chạy đồng thời trên `2032` và `2232`.
- HomePod cần được Home Assistant nhận diện qua Apple TV/AirPlay integration; add-on không lưu pairing credential và không quảng bá mDNS trực tiếp.
- Từ 5.12.0 add-on không còn hồ sơ gu nghe/Mix cá nhân; Smart Radio chạy theo bài gốc và lịch sử, không dùng Google OAuth và không đồng bộ tài khoản YouTube. Playlist, lịch sử và hàng chờ lưu cục bộ trong add-on; dữ liệu hồ sơ cũ vẫn được giữ nguyên trên đĩa.
- Chưa tuyên bố kiểm thử phát thực tế trên loa Cast/HomePod nếu chưa có thiết bị tương ứng trong môi trường chạy.
