# Changelog

## 5.26.3 - 2026-12-28

- Lọc access log của gunicorn để các request polling thành công không còn làm đầy bộ đệm log Supervisor (1000 dòng, trước đây đầy sau khoảng 4 giờ): `GET/HEAD` trả dưới 400 tới `/api/integration/status` (15 giây/lần), `/api/health` (60 giây/lần) và `/api/state` (trình duyệt poll khi phát trên loa) không ghi vào access log. Response lỗi từ 400 trở lên trên các đường này, mọi request khác, log sự kiện/cast/relay và error log vẫn giữ nguyên.
- Thêm `gunicorn_logger.py` với `YouTubeProLogger` và `should_log_access()`; `run.sh` dùng `--logger-class gunicorn_logger.YouTubeProLogger`. Giữ 32 thread, Integration API v4 và tương thích custom integration 5.26.0.

## 5.26.2 - 2026-12-27

- Sửa lỗ hổng điều khiển thủ công qua integration: trước đây khi loa không có phiên YouTube Pro (hoặc phiên đã bị xóa do ứng dụng khác chiếm loa), `youtube_pro.pause`/`resume`, nút play/pause/stop/next/previous trên entity Media Browser và `POST /api/integration/control` vẫn gửi thẳng `media_play`/`media_pause`/`media_stop`/`media_next_track`/`media_previous_track` tới loa, có thể dừng hoặc phát tiếp nhạc Music Assistant. Nay các lệnh này yêu cầu đúng phiên của add-on; không có phiên thì trả HTTP 409 và không gửi lệnh nào. `pause`/`play`/`stop` kiểm tra thêm `media_content_id` hiện tại của loa để không tác động nội dung khác; nếu loa đã đổi nguồn thì xóa phiên và không gửi lệnh.
- Phiên đang chờ **Tiếp tục phát** sau khi add-on khởi động lại (chưa có active cast) sẽ tự resolve, phát lại và tua đúng `last_position` khi bấm phát, thay vì gửi `media_play` tới loa.
- Tăng gunicorn từ 16 lên 32 thread để có dư lượng cho các luồng relay dài hạn (mỗi loa một thread), kết nối SSE của trình duyệt và các request API đồng thời.
- Giữ nguyên Integration API v4 và tương thích custom integration **5.26.0**; không cần cập nhật integration.

## 5.26.1 - 2026-12-27

- Sửa trường hợp Music Assistant đổi bài trong lúc YouTube Pro chờ thử lại. Trước khi phát lại, đổi relay/direct hoặc chuyển bài nhóm, add-on kiểm tra lại phiên và `media_content_id` của từng loa. URL nguồn chưa gửi, URL relay khác và tiêu đề trùng không xác nhận phiên.
- Khi loa đổi nguồn, add-on xóa phiên và gỡ riêng loa đó khỏi nhóm. Không gửi `media_stop` hoặc tua nhạc của ứng dụng khác. Lệnh tự chuyển bài đã xếp hàng cũng bị hủy khi phiên dừng hoặc bị thay thế.
- Bỏ qua vị trí bằng 0, thiếu vị trí và lần đọc lặp lại cùng mốc `media_position_updated_at`. Đặt `auto_restart_stalled: false` để tắt cả phát lại và tự đổi đường truyền sau khi gửi lệnh phát. Không tự chuyển bài khi loa không còn báo ID của bài vừa phát.
- Không lưu URL cast, token phát hoặc mã lượt phát vào tệp phiên và bản sao lưu JSON. Phiên chờ người dùng khôi phục không tính là phiên đang hoạt động. Thanh phát ngừng theo dõi loa khi phiên bị xóa, và mở lại trang không tự gửi video cũ tới loa.
- Giữ Integration API v4. Dùng custom integration **5.26.0** để gọi `youtube_pro.clear_session`. Không cần tạo lại token integration.

## 5.26.0 - 2026-12-27

- **Sửa add-on tự phát lại bài cũ đè lên Music Assistant/ứng dụng khác**: chỉ nhận phiên và chỉ tự phát lại khi `media_content_id` của loa khớp đúng URL media add-on đã gửi cho token hiện tại (URL relay và URL upstream tương ứng của đúng token); bỏ so khớp theo tiêu đề. Khi loa phát `library://…`/nguồn khác, add-on buông phiên (`stopped`, `stop_requested`) và xóa `active_cast` nhưng **không gửi `media_stop`** tới loa, không can thiệp nhạc đang phát.
- **Không tự phát lại phiên đã dừng**: `playback_handle_state` không chuyển phiên `stopped`/`completed`/`error` về `playing` (kể cả khi URL cũ còn khớp); `restart_stalled_playback` từ chối phiên đã dừng/`stop_requested`/thiếu URL sở hữu.
- **Không coi vị trí 0 hoặc thiếu vị trí là đứng**: watchdog chỉ theo dõi khi loa báo `playing`, `media_content_id` khớp chính xác và `media_position > 0`; bỏ hẳn ước lượng/khởi động lại từ vị trí 0 hoặc thiếu. Thêm tùy chọn **`auto_restart_stalled`** (mặc định `true`; đặt `false` để tắt hoàn toàn việc tự phát lại khi đứng).
- **Dọn phiên cũ và entity đã mất**: khi khởi động chỉ khôi phục phiên dở còn mới (timestamp trong 24 giờ), bỏ phiên `stopped`/`completed`/`error`/quá hạn; tôn trọng `restore_playback: false` (xóa danh sách phiên đã lưu thay vì giữ lại). Worker dọn phiên định kỳ và xử lý 404/entity bị gỡ khỏi Home Assistant; xóa phiên `stopped` cũ hơn 24 giờ.
- **Integration API v4**: thêm `POST /api/integration/playback/clear` (Bearer token riêng) nhận `entity_id`, tùy chọn `stop_player` mặc định `false`; xóa phiên + `active_cast` + khỏi nhóm loa và lưu xuống đĩa mà không đụng nhạc bên ngoài. Custom integration 5.26.0 thêm service `youtube_pro.clear_session`.
- Kiểm thử add-on: **251 passed, 1 skipped** (thêm test khớp `media_content_id` tuyệt đối không theo tiêu đề, Music Assistant/nguồn khác không bị `media_stop`, không revive phiên stopped/restored, bỏ phiên cũ >24h và `restore_playback=false`, watchdog bỏ qua vị trí 0/thiếu/khác URL, `monitor_cast_stall` bỏ qua vị trí 0/thiếu, option `auto_restart_stalled=false`, API clear phiên, cleanup entity 404 + phiên stopped cũ, URL upstream đúng token relay); `node --check` qua; ruff **141** (không thêm mới).

## 5.25.0 - 2026-12-26

- **Integration API v3** (tương thích ngược API v2): thêm `POST /api/integration/catalog/search`, `GET /api/integration/catalog/discovery`, `POST /api/integration/podcast/feed`, `GET/POST /api/integration/nct/quality`; mọi route vẫn yêu cầu Bearer token riêng và đi qua license gate.
- **Trạng thái cho custom integration**: `/api/integration/status` bổ sung `sources`, `playback_groups`, `nct_quality`, `nct_account` (chỉ `logged_in`, `is_vip`, `vip_until` — không gồm token hay thông tin đăng nhập chi tiết).
- **MV NhacCuaTui qua Integration API**: resolve video dùng `resolve_video_any`; phiên phát, nhóm loa, prefetch và refresh stream nhận đúng MV NCT progressive thay vì chỉ YouTube.
- **Tìm kiếm/khám phá nguồn mới**: catalog hỗ trợ YouTube, Zing MP3, NhacCuaTui, Radio Browser và Podcast; giữ lọc bài không phát được của Zing/NCT và ưu tiên nội dung Việt Nam cho Radio/Podcast.
- Add-on tests: **238 passed, 1 skipped** (thêm test catalog/search, catalog/discovery, podcast feed, NCT quality, status fields, auth token, resolve MV NCT); `node --check` qua; `ruff` **141** (không thêm mới). Live local: catalog search NCT/Zing/Radio/Podcast OK, podcast feed 120 tập, resolve MV NCT trả `video/mp4` 720p, client integration gọi API v3 OK.

## 5.24.0 - 2026-12-22

- **Chọn chất lượng âm thanh NCT**: thêm bộ chọn trong tab NCT (Tự động ưu tiên 320kbps / 128kbps / 320kbps / Lossless FLAC nếu tài khoản VIP có quyền), lưu tùy chọn ở `/data/nct_settings.json`; client chọn đúng loại nếu NCT trả về, tự hạ về mức thấp hơn khi tài khoản không có quyền lossless.
- **Xem MV NhacCuaTui**: dùng endpoint `/api/v1/video/detail/<videoKey>` của NCT Flow, thêm `video_url` cho bài có `videoKey`; nút **Xem MV** trên hàng bài NCT phát mp4 progressive qua relay (hỗ trợ Range), dùng chung trình phát video, fallback audio khi cast tới thiết bị chỉ phát tiếng.
- **Hiệu ứng âm thanh / trình phát (bản nguyên bản, không sao chép asset app gốc)**: thêm preset EQ/DSP bằng Web Audio API (Phẳng, Bass Boost, Vocal rõ, Pop, Rock, Jazz, Classical, Nghe đêm, Live/Hall có reverb, AutoEQ cân bằng, 3D/Wide) kèm preamp chống clip, lưu preset trong localStorage; thêm bật/tắt **Sóng nhạc** (AnalyserNode + canvas) trong thanh trình phát. Chỉ áp dụng cho phát trên trình duyệt, không áp cho cast/loa.
- **Không hỗ trợ** đăng nhập Google của app NCT Flow (không dùng OAuth client của app bên thứ ba để giả lập đăng nhập) và không sao chép DSP/HRTF/preset có bản quyền từ APK; chỉ dùng tài khoản NCT trực tiếp.
- Kiểm thử: pytest **232 passed, 1 skipped** (thêm test quality route/preference, video_url, resolve MV, dispatch video API, contract UI DSP/MV); `node --check` qua; ruff **141** (không thêm mới). Live: video detail + resolve 720p mp4 HTTP 206; UI smoke 390px: đổi chất lượng, mở rộng trình phát, đổi preset bass (gain áp 6dB), bật sóng nhạc (canvas hiển thị), gửi yêu cầu resolve MV đúng `video_url`, 0 lỗi JS.

## 5.23.0 - 2026-12-22

- **Sửa NhacCuaTui (NCT) dùng API mới của NCT Flow**: API cũ `graph.nhaccuatui.com` không còn phản hồi; client chuyển sang `https://graph.nct.vn/api/...` (kèm chữ ký HMAC/MD5 theo giao thức NCT Flow) cho tìm kiếm, chi tiết bài, bảng xếp hạng, album/playlist và luồng phát. Kết quả mp3 ưu tiên 320kbps; nhận diện luồng FLAC/lossless nếu tài khoản có quyền.
- **Đăng nhập tài khoản NCT hợp lệ**: thêm thẻ đăng nhập trong tab NCT (email/tên đăng nhập/số điện thoại + mật khẩu) và các route `/api/nct/account`, `/api/nct/login`, `/api/nct/logout`. Mật khẩu được băm MD5 đúng như app NCT khi gửi tới NCT, không lưu trong add-on; chỉ lưu JWT cùng tên/VIP vào `/data/nct_account.json` với quyền 600. Khi tài khoản có gói VIP, các luồng `onlyVIP` mà NCT trả về được phép phát; tài khoản thường vẫn phát bản miễn phí.
- **UI**: thêm trạng thái đăng nhập (tên, badge VIP, hạn VIP), nút Đăng xuất, thông báo lỗi rõ ràng (ví dụ “Mật khẩu sai. Hãy thử lại”); responsive 375/768/1440px, giữ theme sáng/tối và focus bàn phím.
- Phân tích APK NCT Flow 1.0.17 (`vn.nct.flow`, `analysis/nct-flow/`): xác định host `graph.nct.vn`, tiền tố `/api`, giao thức ký URL, endpoint đăng nhập `loginByAccount` và cấu trúc token; không vượt DRM/thanh toán, chỉ dùng tài khoản NCT hợp lệ.
- Kiểm thử: pytest **227 passed, 1 skipped** (thêm test ký API mới, login/account/logout routes, lưu phiên quyền 600, chọn luồng VIP khi đã đăng nhập, biểu đồ tải chi tiết, contract UI); `node --check` qua; ruff **141** (không thêm mới). Live: search/song/chart/playlist/resolve từ NCT Flow trả mp3 320kbps HTTP 206; UI smoke Playwright 375/768/1440px không tràn ngang, đăng nhập/đăng xuất (mock) hoạt động, 0 lỗi JS.

## 5.22.8 - 2026-12-15

- **Sửa MAIKA dừng sau khi hết một bài (không tự chuyển bài)**: kiểm chứng trên HA thật với 5.22.7 cho thấy relay MP3 phát đủ ~203 giây rồi MAIKA về `idle`; metadata bài dài 213 giây nên điều kiện `near_end` (thiếu 6 giây) không thỏa, add-on tưởng loa bị ngắt giữa bài và dừng phiên. Nay với thiết bị không báo `media_duration` (`reported_duration <= 0`, như MAIKA), trạng thái `idle` sau khi đang phát được coi là hết luồng và tự chuyển bài kế tiếp.
- Vẫn giữ nguyên hành vi cũ với thiết bị có báo duration: `idle` giữa bài thì dừng, không tự phát tiếp; TTS/nguồn khác chiếm loa vẫn bị nhận diện qua `id_mismatch` và dừng phiên; lệnh dừng của người dùng (`stop_requested`) vẫn được tôn trọng.
- Kiểm thử: pytest **218 passed, 1 skipped** (thêm test MAIKA idle sớm vẫn auto-next, thiết bị có duration idle giữa bài thì dừng); `node --check` qua; ruff **141** (không thêm mới).

## 5.22.7 - 2026-12-15

- **Sửa MAIKA không fallback relay khi direct lỗi**: `cast_state_matches()` trước đây coi trạng thái `paused` là đã phát thành công. MAIKA với link direct báo `playing` rồi `paused` ngay, nên add-on tưởng direct đã chạy, không chuyển sang relay MP3, sau đó loa về `idle` và phiên dừng. Nay chỉ `playing`/`buffering` mới tính là bắt đầu phát; direct lỗi sẽ fallback relay (semaphore MP3 đã sửa ở 5.22.6).
- **Vị trí ước lượng cho MAIKA khi có vị trí rác**: nếu loa không báo `media_duration` (hoặc báo 0) thì luôn dùng vị trí ước lượng theo đồng hồ của phiên cast, kể cả khi `media_position` khác 0/đứng yên; watchdog không cắt nhầm và auto-next vẫn đúng.
- Kiểm thử: pytest **216 passed, 1 skipped** (thêm test `paused` không tính là bắt đầu, vị trí ước lượng khi raw position khác 0); `node --check` qua; ruff **141** (không thêm mới).

## 5.22.6 - 2026-12-15

- **Sửa loa MAIKA tự ngắt sau một thời gian**: MAIKA luôn báo `media_position: 0` và không có `media_duration`. Watchdog tưởng luồng đứng yên, phát lại 2 lần rồi dừng hẳn với lỗi “Luồng phát bị đứng nhiều lần”; khi bài hát hết, vị trí 0 không được coi là gần cuối nên không tự chuyển bài. Nay `playback_handle_state` và watchdog dùng vị trí ước lượng theo đồng hồ của phiên cast khi loa không báo vị trí/duration (`tracked_cast_position`), nên không cắt nhầm và tự chuyển bài đúng lúc.
- **Sửa rò semaphore luồng MP3**: `RemuxStream.close()` trước đây luôn nhả `_slots` (semaphore video remux) thay vì `self._slots`; 3 lượt tải `/api/media-mp3` hoặc radio HLS là `_audio_slots` cạn vĩnh viễn, các lượt sau nhận 503 “Hệ thống đang bận xử lý luồng phát”. Loa MAIKA khi direct không khởi động sẽ fallback relay MP3 và bị 503 này. Nay nhả đúng semaphore của từng loại luồng; nếu `ffmpeg` không khởi động được (`Popen` lỗi) slot cũng được nhả ngay.
- Kiểm chứng trên HA thật (5.22.5): log cho thấy `Gửi cast direct/audio/mp4` → `Cast direct did not start; switched to relay` → `Relay mp3 ... 503 Hệ thống đang bận xử lý luồng phát`; state MAIKA khi đang phát luôn `media_position: 0.0`, `media_duration: None`.
- Kiểm thử: pytest **214 passed, 1 skipped** (thêm test nhả đúng semaphore, vị trí ước lượng MAIKA, auto-next khi idle gần cuối); `node --check` qua; ruff **141** (không thêm mới).

## 5.22.5 - 2026-12-07

- Sửa chuẩn hóa portal URL có path `/youtubepro` để nút License Center và
  claim URL mới hoạt động; API Worker/D1 không đổi.

## 5.22.4 - 2026-12-07

- License Center và nút kích hoạt mở trang mới
  `https://dkore.vndns.io.vn/youtubepro`.
- Giữ nguyên License API Worker/D1, Installation ID và dữ liệu license cũ.
- Link `/connect#token=...` cũ được portal chuyển tiếp sang trang kết nối mới,
  sau đó quay về tài khoản DKore.

## 5.22.3 - 2026-12-03

- **Fallback 360p khi HLS lỗi trên iOS**: nếu playlist/segment HLS không phát được (503, lỗi media, hoặc quá 15 giây chưa có metadata), trình phát tự gọi `/api/video/progressive` để lấy luồng MP4 progressive 360p và phát tiếp, không cần tải lại trang.
- Thêm tham số `allow_remux` cho `resolve_video`/`resolve_video_uncached` và route `/api/video/progressive` (giới hạn 480p, không remux) để phục vụ fallback; cache key vẫn tách riêng theo khả năng remux.
- Log thêm dòng “Bắt đầu HLS cho token …” để dễ kiểm tra trong nhật ký add-on.
- Kiểm thử: pytest **210 passed, 1 skipped** (thêm test tắt remux và route progressive); `node --check` qua; ruff **141** (không thêm mới).

## 5.22.2 - 2026-12-03

- **Sửa YouTube video không phát trên iPhone/iPad**: Safari iOS không phát ổn định luồng fMP4 chunked từ `/api/media-remux` (không có Range/Content-Length). Khi client là iOS/iPadOS (theo User-Agent hoặc hint `client: ios` từ trình duyệt cho iPadOS desktop), `/api/video/resolve` giờ trả playlist HLS `/api/video-hls/<token>/index.m3u8` thay vì remux MP4.
- Thêm route HLS nội bộ: ffmpeg ghép video-only + audio-only thành các segment MPEG-TS H.264/AAC, playlist kiểu event; segment phục vụ qua `send_file` có Range, tự dọn phiên sau 15 phút rỗi / 3 giờ, giới hạn 2 phiên đồng thời. iOS giới hạn yêu cầu tối đa 1080p để đảm bảo H.264.
- Trình phát bỏ qua seek khôi phục với HLS (tránh tua tới segment chưa tạo); video vẫn phát từ đầu và người dùng có thể tua trong phần đã sinh.
- Kiểm thử: pytest **208 passed, 1 skipped** (thêm test HLS command, iOS UA/hint, playlist/segment route, purge phiên); `node --check` qua; ruff **141** (không thêm mới). E2E cục bộ với ffmpeg static: playlist event + segment MPEG-TS H.264/AAC phát được, tiến trình thoát sạch và nhả slot.

## 5.22.1 - 2026-12-02

- **Sửa YouTube chỉ phát tối đa 360p**: format selector của chiến lược `visionos` chỉ yêu cầu progressive MP4 (`best[...][vcodec!=none][acodec!=none]`), mà YouTube hiện chỉ còn progressive 360p. `extract_info` báo “Requested format is not available”, add-on rơi xuống client `android` (tối đa 360p) nên remux 720p+ không bao giờ chạy.
- Thêm fallback `bestvideo*[height<=N]+bestaudio/best` vào format video; `visionos` trả đủ 48 format DASH, `pick_remux_pair` chọn được 720p H.264 + m4a và remux như thiết kế. Các mức 480/720/1080/1440/2160 trong bộ chọn giờ được tôn trọng (trong giới hạn `video_max_height` và ffmpeg của container).
- Kiểm chứng cục bộ với yt-dlp + metadata thật: visionos 48 format (360→2160), `pick_remux_pair(720)` trả video `232` 720p AVC + audio `140` m4a.
- Kiểm thử: pytest **200 passed, 1 skipped** (thêm test format strategy có fallback DASH); `node --check` qua; ruff **141** (không thêm mới).

## 5.22.0 - 2026-12-02

- **Thêm 7 đài VOV cố định**: VOV1 Thời sự, VOV2 Văn hóa–Xã hội, VOV3 Âm nhạc, VOV5 Đối ngoại, VOV5 English 24/7, VOV Giao thông, VOV Sonata (kèm tần số, mô tả, ảnh). Các đài này đứng đầu mục **Việt Nam · Nghe nhiều** và được ưu tiên khi tìm kiếm (kể cả gõ không dấu: `vov`, `giao thong`).
- **Hỗ trợ luồng HLS của VOV**: thêm cờ `hls`/`remux_live`; `media_path` dùng `/api/media-mp3` để ffmpeg chuyển HLS → MP3 trực tiếp, phát được trên trình duyệt và mọi thiết bị qua relay. Khi relay bận, cast plan có fallback direct `application/x-mpegURL` cho thiết bị hỗ trợ HLS.
- **Tách giới hạn đồng thời**: ffmpeg audio (radio HLS) dùng semaphore riêng (3 tiến trình), không chặn remux video 1080p.
- Tìm kiếm curated không phân biệt dấu/hoa thường; VOV luôn nằm trước kết quả VN và quốc tế.
- Kiểm thử: pytest **199 passed, 1 skipped** (thêm test curated VOV, tìm `vov`, media_path remux_live, cast plan HLS). Live: discovery VN bắt đầu bằng VOV1→Sonata rồi RFI/M Radio; search “vov” trả 7 VOV đầu; resolve VOV1 trả `strategy=radio`, `media_path=/api/media-mp3/...`.
- Lưu ý: ffmpeg có sẵn trong container add-on; máy dev không có ffmpeg nên chưa chạy thử bước HLS→MP3 thực tế tại đây.

## 5.21.1 - 2026-12-02

- **Ưu tiên nội dung Việt Nam** cho Radio Browser & Podcast.
- Radio: khám phá thêm 2 mục đầu **Việt Nam · Nghe nhiều** và **Việt Nam · Được bình chọn** (lọc `countrycode=VN`, bổ sung `language=vietnamese`), rồi mới tới mục quốc tế; tìm kiếm ghép kết quả VN (theo quốc gia và ngôn ngữ) lên trước kết quả toàn cầu, khử trùng lặp. Chip tìm nhanh đổi sang V-Pop, bolero, nhạc vàng, tin tức, radio việt trước.
- Podcast: tìm trên iTunes storefront Việt Nam trước, sau đó storefront mặc định; xếp show có `country=VNM` hoặc tiêu đề/kênh có dấu tiếng Việt lên trước. Chip VN-first (Have A Sip, Tri Kỷ Cảm Xúc, Kinh tế vĩ mô, Tâm sự của người trẻ); trạng thái mặc định “Podcast Việt nổi bật”.
- Kiểm thử: pytest **195 passed, 1 skipped** (thêm test radio VN-first cho search/discovery, podcast VN-first; cập nhật mock discovery 4 mục). Live: discovery trả 2 mục VN (25 đài/mục) trước 2 mục quốc tế; podcast “podcast” trả Vui vẻ/Vân Anh/Hêu/Mắt Trí Tuệ trước; “Kinh tế vĩ mô” ra podcast Việt.

## 5.21.0 - 2026-12-02

- **Thêm menu Radio & Podcast** với hai tab con **Radio Browser** và **Podcast**, không cần đăng nhập hay API key.
- **Radio Browser**: tìm đài theo tên/thể loại/quốc gia, khám phá top nghe nhiều và top bình chọn; nhận diện `radio.youtube-pro.invalid` trong pipeline phát; chỉ nhận đài MP3/AAC/OGG không HLS. Thêm relay live (`/api/media` chế độ `live`) để chuyển tiếp luồng vô hạn không gửi Range, giữ `Icy-MetaData`; cast plan cho radio ưu tiên relay và tránh media type `music` trên AirPlay.
- **Podcast**: tìm show qua iTunes Search API (không key), lấy `feedUrl`; mở show để đọc RSS và liệt kê tập (tối đa 120), phát file audio enclosure. Thêm `podcast.youtube-pro.invalid` trong pipeline; link show phát tập mới nhất.
- **An toàn mạng**: thêm `public_net.py` kiểm tra URL chỉ trỏ tới IP công khai (chặn localhost/supervisor/mạng nội bộ) và theo dõi redirect thủ công; relay dùng validator này cho entry `allow_public` (radio/podcast), `media-mp3` cũng chấp nhận nguồn công khai.
- Frontend: menu thứ 5 **Radio**, banner/tab riêng, tìm kiếm/chips cho đài và podcast, mở danh sách tập và quay lại; nhãn nguồn "Radio"/"Podcast"/"Tập podcast"; lưu/khôi phục tab con.
- Kiểm thử: pytest **193 passed, 1 skipped** (thêm test public URL, radio map/resolve, podcast RSS/resolve, 4 route API, sanitize pseudo URL). Live smoke: radio discovery/search, podcast search/feed 120 tập, radio live relay 200 `audio/mpeg` stream 6s, podcast relay 206 `audio/mpeg`, phát radio AAC và podcast MP3 trên trình duyệt (currentTime chạy), 0 lỗi JS, không tràn ngang 375/768/1440px.

## 5.20.1 - 2026-12-02

- Bỏ panel **Riêng tư cục bộ / Không Google** khỏi mục Hẹn giờ trong Trang chủ cho gọn.
- Bỏ hero **YouTube Video** ("Xem điều bạn thích. Không bỏ lỡ khoảnh khắc...") trong tab YouTube → Video; tab Video vào thẳng ô tìm kiếm, chủ đề, chất lượng và danh sách video.
- Dọn CSS không còn dùng (`.privacy-panel`, `.privacy-list`, `.video-hero*`).
- Kiểm thử: pytest **184 passed, 1 skipped**; `node --check` qua; Playwright live xác nhận không còn panel privacy/hero video, tab Nhạc/Video và Trang chủ vẫn hoạt động, 0 lỗi JS.

## 5.20.0 - 2026-12-02

- **Tách nguồn YouTube ra menu riêng**: YouTube Music rời khỏi Trang chủ và gộp với YouTube Video thành menu **YouTube** với hai tab **Nhạc / Video**. Tìm kiếm ở thanh trên cùng khi đang ở YouTube Nhạc vẫn tìm nhạc; nút "Xem video" chuyển thẳng sang tab Video.
- **Trang chủ thành nơi phát nhạc chính**: gộp **Hàng chờ / Thư viện / Hẹn giờ** vào Trang chủ bằng thanh tab riêng; bỏ các mục Hàng chờ, Thư viện, Hẹn giờ khỏi menu điều hướng. Trang chủ vẫn giữ hero đang phát, điều khiển, lời bài hát và phát được track từ mọi nguồn qua hàng chờ/lịch sử/playlist.
- Menu còn 4 mục: **Trang chủ, YouTube, Zing, NCT**. Zing và NCT giữ nguyên như trước.
- Lưu/khôi phục tab đang mở theo cả tab con (Nhạc/Video) và khu vực Trang chủ (Hàng chờ/Thư viện/Hẹn giờ); link cũ `queue`/`library`/`timer`/`video` tự chuyển đúng chỗ.
- Kiểm thử: pytest **184 passed, 1 skipped** (thêm test contract Trang chủ gộp hàng chờ/thư viện/hẹn giờ, cập nhật test giao diện YouTube); Playwright live: menu 4 mục, hero + hàng chờ mặc định, chuyển Thư viện/Hẹn giờ, YouTube Nhạc 20 bài + YouTube Video 20 video, tìm từ Trang chủ tự sang YouTube Nhạc, Zing/NCT vẫn chạy, 0 lỗi JS, không tràn ngang 375/768/1440px.

## 5.19.0 - 2026-12-02

- **Thêm menu riêng NhacCuaTui (NCT)**: tab mới trong thanh điều hướng, có tìm kiếm riêng, gợi ý nhanh, bảng xếp hạng nổi bật và danh sách kết quả; phát qua loa hoặc nghe trên trình duyệt như YouTube/Zing.
- **Nguồn công khai, không cần đăng nhập**: dùng API công khai của NhacCuaTui (`graph.nhaccuatui.com`), chỉ lấy luồng mp3 miễn phí (ưu tiên 320kbps rồi 128kbps), lọc bỏ bài chỉ có luồng VIP hoặc không phát được.
- Backend: thêm `nhaccuatui_client.py` (tìm kiếm, chi tiết bài, bảng xếp hạng, playlist/album, kiểm tra luồng), route `/api/nct/search`, `/api/nct/discovery`, `/api/nct/link`; nhận diện URL `nhaccuatui.com`/`nct.vn` trong `resolve_track` và cho phép host `.nct.vn` qua relay.
- Frontend: tab `nct` với banner/logo riêng (teal), `renderNctDiscovery`, tìm kiếm và phát bài; nhãn nguồn "NhacCuaTui" trong trình phát, ẩn nút "Xem video" cho bài NCT.
- Kiểm thử: pytest **183 passed, 1 skipped**; smoke Playwright live trên server loopback: tab NCT tải bảng xếp hạng, tìm "son tung" ra kết quả, không lỗi JS, không tràn ngang 375/768/1440px; kiểm tra relay mp3 trả `206 audio/mpeg`.

## 5.18.4 - 2026-10-24

- **Khôi phục direct-first cho loa MAIKA**: các bản trước 5.18.1 thử link HTTPS của YouTube trước và vẫn phát được trên nhiều đời loa. 5.18.1 ép relay-only nên một số firmware chặn HTTP LAN bị im lặng. Nay MAIKA thử `direct` với media type gốc (`audio/mp4`/`music`) trước, rồi tự fallback sang relay MP3 nếu loa không chuyển sang phát.
- Giữ nguyên relay MP3 và route `/api/media-mp3` đã sửa 403 ở 5.18.3 cho các trường hợp direct bị khóa IP/POT hoặc loa cần relay.
- Kiểm thử: 172 passed; cập nhật test MAIKA direct-first, fallback relay, và fallback khi cast không start.

## 5.18.3 - 2026-10-24

- **Sửa relay MP3 bị chặn 403 với IP LAN**: route `/api/media-mp3/...` chưa nằm trong nhóm endpoint media được phép truy cập ngoài Ingress, nên loa gọi từ `192.168.x.x` bị Flask trả 403 trước khi vào route. Nay route MP3 được xử lý như `/api/media` và `/api/media-remux`, kèm CORS cho trình phát.
- **Thêm log chẩn đoán**: log phiên bản lúc khởi động, log mọi request `/api/cast` kèm entity/remote, và log request `media-mp3` trước khi kiểm tra token để phân biệt "loa không gọi về" với "token hết hạn".
- Kiểm thử: thêm test loa LAN (`192.168.5.50`) tải `/api/media-mp3/...` trả 200 và `audio/mpeg`.

## 5.18.2 - 2026-10-24

- **Loa MAIKA phát MP3 thay vì AAC/m4a**: kho nội dung MAIKA dùng MP3 với `AUDIO_MPEG`, còn luồng m4a/AAC bị loa dừng ngay. Add-on chuyển audio nguồn sang MP3 trực tiếp bằng ffmpeg tại `/api/media-mp3/<token>/audio.mp3` khi thiết bị là MAIKA; vẫn giữ relay cho Cast/AirPlay/DLNA và video.
- Thêm log host:port của URL cast (`Gửi cast ... qua ...`) và log mọi lần loa tải stream MP3 để chẩn đoán khi loa không gọi về add-on.
- Kiểm thử: 170 passed; thêm test đường dẫn MP3, tham số ffmpeg `libmp3lame`, và media type `audio/mpeg`.

## 5.18.1 - 2026-10-24

- **Sửa cast nhạc lên loa MAIKA bị im lặng**: nhận diện entity của integration `maika` (platform `maika` hoặc tên/manufacturer MAIKA) và **chỉ dùng transport `relay`**, không thử `direct` và không fallback về `direct`. Link `googlevideo.com` bị khóa theo IP của Home Assistant (và thường cần chữ ký/POT), nên khi loa tự tải URL trực tiếp thì cloud MAIKA vẫn nhận lệnh nhưng loa không phát; relay để add-on tải hộ rồi phát lại qua mạng LAN.
- Thêm log INFO khi có thiết bị tải media qua relay (`Relay <file>: <IP> yêu cầu GET`) để kiểm tra loa đã lấy được stream hay chưa.
- Không đổi hành vi với Cast/AirPlay/DLNA/HomePod và các `media_player` khác.
- Kiểm thử: 168 passed; thêm test nhận diện hồ sơ MAIKA, kế hoạch cast chỉ có `relay`, gửi đúng URL relay (không gửi link `googlevideo`), và không fallback sang `direct` khi relay thất bại.

## 5.18.0 - 2026-10-19

- **Lùi lịch sử theo ngày/tháng/năm**: thêm thanh chọn phạm vi **Tất cả / Ngày / Tháng / Năm** cho mục Nghe gần đây. Khi chọn Ngày/Tháng/Năm có nút lùi/tiến một đơn vị, ô chọn ngày và nút **Hôm nay**; danh sách lọc theo `played_at`, nút tiến tự khóa khi đang ở hiện tại.
- Giữ mặc định **Tất cả** (20 bài mới nhất) như trước; bộ lọc chỉ áp dụng trên dữ liệu lịch sử local hiện có.
- Accessibility: chip có `aria-pressed`, nút lùi/tiến có `aria-label` theo đơn vị, nhãn khoảng thời gian `aria-live`; giữ focus-visible toàn cục.
- Kiểm thử: Playwright trên server loopback (dữ liệu giả) xác nhận lọc Ngày/Tháng/Năm, lùi ngày/tháng/năm, khóa nút tiến, không tràn ngang ở 375/768/1440px; `node --check` qua.

## 5.17.1 - 2026-10-17

- **Sửa lỗi không phát được trên DLNA/HomePod/Cast do `play_media` timeout**: Home Assistant đôi khi chưa trả lời `media_player.play_media` trong 12 giây (thiết bị đang tải media) nên add-on coi là lỗi, gửi lặp 4 lần rồi tự bỏ qua bài. Nay khi gặp `requests.exceptions.Timeout`, add-on kiểm tra trạng thái thật của loa (`wait_for_cast_start`, tối đa 15 giây); nếu loa đã phát đúng bài/URL thì coi là thành công và dừng thử lại, tránh phát chồng và auto-skip sai.
- Kiểm thử: 163 passed, 1 skipped; thêm test timeout-đã-phát-thành-công và timeout-không-phát-thất-bại.

## 5.17.0 - 2026-10-14

- **Bỏ tự phát tiếp sau khi bị chen ngang**: gỡ toàn bộ cơ chế `resume_after_interruption` (worker, hàng chờ gián đoạn, tự phát lại sau TTS/automation). Khi nguồn khác chiếm loa, add-on **buông loa**: dừng phiên, giữ vị trí, không tự phát tiếp — hết tình trạng bật/tắt liên tục hoặc phát lại từ đầu. Đã gỡ tùy chọn `resume_after_interruption` khỏi `config.yaml`.
- **Watchdog đứng luồng có giới hạn**: khi luồng không tiến triển, add-on chỉ thử phát lại tối đa 2 lần rồi dừng hẳn (trước đây có thể lặp vô hạn qua cơ chế gián đoạn).
- **Sửa phát qua loa DLNA/UPnP**: nhận diện `dlna_dmr`/UPnP thành `kind: "dlna"`, ưu tiên transport `relay` và media type `music` (giống AirPlay) để loa tải đúng stream, không bị YouTube chặn khi tự lấy URL.
- **Sửa cache giao diện sau khi cập nhật add-on**: tắt cache tài nguyên tĩnh (`SEND_FILE_MAX_AGE_DEFAULT=0` + `Cache-Control: no-cache`), thêm `meta[name="app-version"]`, và app tự so phiên bản với `/api/health` để tải lại giao diện mới thay vì hiển thị UI cũ/hỏng.
- Kiểm thử: xem mục tests; cập nhật README/CHANGELOG, version `5.17.0`.

## 5.16.0 - 2026-10-10

- Bỏ khối “Nhập từ YouTube / Dán link playlist hoặc album” trong Thư viện, xóa handler và CSS không còn dùng; giữ API nhập link và dữ liệu playlist hiện có.
- Thư viện gọn hơn: header nhỏ hơn, tab playlist có số bài, tổng số playlist/bài, tên dài được xử lý ở màn hẹp và hướng dẫn khi playlist trống.
- Tab playlist hỗ trợ bàn phím trái/phải, Home/End và focus rõ ràng. Chọn playlist không làm đổi chip lọc ở Trang chủ hay chip thống kê.
- Khi tải playlist lỗi hoặc dữ liệu không hợp lệ, giữ danh sách đã tải và hiển thị nút Thử lại. Xóa bài/playlist báo lỗi và trả focus về control còn dùng được.
- Kiểm thử: 159 test backend; Playwright trên server loopback, dữ liệu giả kiểm tra tạo/lưu/xóa playlist bằng API thật, YouTube/Zing, phát browser và gửi lệnh tới loa giả lập; sáng/tối ở 375/768/1440px không tràn ngang. Chưa kiểm tra trên HA/loa thật.

## 5.15.0 - 2026-10-10

- **Sửa “phát tiếp sau khi bị chen ngang” phát lại từ đầu**: khi có thông báo/TTS chiếm loa, add-on lấy `media_position` của nội dung đang phát (thường là 0 của bản tin) và lưu làm vị trí cần tiếp tục. Nay giữ đúng vị trí của bài mình (suy từ stream đang cast hoặc `last_position` đã lưu), nên loa phát tiếp **đúng chỗ bị dừng**, không quay về đầu.
- **Lịch phát dừng đúng lúc + ngẫu nhiên**: lịch “Phát playlist” không còn `repeat all` (hết playlist là **tự dừng**, không phát vòng mãi); khi bật phát ngẫu nhiên sẽ **chọn bài mở đầu ngẫu nhiên** và xáo thứ tự. Tùy chọn “Phát playlist ngẫu nhiên” chỉ hiện khi hành động là Phát (ẩn khi chọn Dừng).
- **Zing MP3 chỉ còn bài phát miễn phí**: lọc theo `streamingStatus` (2 = chỉ VIP) ngay ở `search`, khám phá Top 100/Nhạc mới/Zing Chart và danh sách album; chỉ giữ bài nghe được miễn phí. Bản VIP không còn hiện để bấm, hết tình trạng “bấm không phát được”.
- Kiểm thử: 157 test pytest (thêm test vị trí gián đoạn, repeat off + random start, lọc VIP) và smoke Playwright (hero đĩa than + lời, đổi hướng tìm kiếm theo tab, nhãn album, hiện/ẩn ô ngẫu nhiên) không lỗi JavaScript.

## 5.14.0 - 2026-09-18

- **Khu vực đầu trang thành “đang phát” có hoạt ảnh như app nhạc**: thay hero “Âm nhạc của bạn” bằng mâm đĩa than — đĩa quay khi phát và dừng khi tạm dừng, tay cần hạ xuống đọc đĩa, kèm equalizer động và ảnh bìa bài hát.
- **Lời bài hát ngay cạnh**: hero hiển thị lời (ưu tiên lời đồng bộ) bên phải, tự tô sáng theo vị trí phát và tự cuộn trong khung; ẩn khi bài không có lời; hoạt động cả YouTube lẫn Zing.
- **Điều khiển đầy đủ trên hero**: bài trước, phát/tạm dừng, bài kế, phát ngẫu nhiên, lặp lại, thanh tua và âm lượng; điều khiển cả trình duyệt lẫn loa đang chọn, đồng bộ trạng thái với thanh phát dưới.
- **Tối ưu không gian**: hero gọn, cân đối trên desktop và tự xếp dọc, không tràn ngang trên điện thoại.
- Giữ nguyên các tính năng 5.13.0 (Tạo đài phát, PiP, nghe nền) và nền tảng YouTube/Zing, nhóm loa, queue, playlist, phụ đề, SponsorBlock.

## 5.13.0 - 2026-09-18

- **Sửa nút “Tạo đài phát”**: `create_radio` còn truyền thừa tham số hồ sơ cho `generate_radio_tracks` (đã gỡ ở 5.12.0) khiến `/api/radio` trả 502; đã bỏ tham số thừa và thêm test hồi quy cho endpoint.
- **Hình trong hình (Picture-in-Picture)**: nút “Hình trong hình” trong trình phát video mở/đóng cửa sổ PiP khi phát video trên trình duyệt, tự đổi nhãn và cập nhật trạng thái khi vào/ra PiP.
- **Nghe tiếp khi tắt màn hình / chuyển app**: giữ Media Session `playing` khi ẩn trang, không tạm dừng, đồng bộ lại vị trí khi quay lại; lưu trạng thái bài/video khi rời trang (`pagehide`) để mở lại là tiếp tục. Nhạc trên loa vẫn do add-on phát tiếp (server-side).
- Giữ nguyên các tính năng 5.12.0 (playlist riêng, gỡ hồ sơ gu, menu 6 mục) và nền tảng YouTube/Zing, nhóm loa, remux, phụ đề, SponsorBlock.

## 5.12.0 - 2026-09-18

- **Gỡ “Không gian riêng / Nhạc cá nhân học theo gu”**: bỏ tab Nhạc cá nhân, Mix cá nhân, hồ sơ nghe và các nút thích/không thích/ẩn bài/kênh. Các API cũ (`/api/personal-mix`, `/api/preferences*` và bản `/api/integration/*`) trả `410 feature_removed` với thông báo rõ; dữ liệu hồ sơ cũ vẫn được giữ trên đĩa, không ghi thêm và không xoá.
- **Thêm nhạc vào playlist riêng**: mỗi bài có nút **Thêm vào playlist** (và nút tương tự trong hộp chi tiết) mở hộp chọn playlist hiện có hoặc tạo playlist mới rồi thêm ngay; báo “Đã có bài này” nếu trùng.
- **Thống kê “Nghe nhiều”** chuyển sang đếm lượt nghe toàn cục từ lịch sử (`play_stats`) thay vì dựa vào hồ sơ gu; vẫn hiển thị top bài/kênh trong Thư viện.
- **Smart Radio** vẫn hoạt động theo bài gốc + lịch sử (không còn chấm điểm theo gu).
- **Thu gọn menu**: bỏ tab Nhạc cá nhân, sắp xếp lại điều hướng còn 6 mục: Trang chủ → Zing → Video → Hàng chờ → Thư viện → Hẹn giờ; bảng điều khiển mobile chỉnh lại theo 6 mục.
- Giữ nguyên playback YouTube/Zing, nhóm loa, remux video, phụ đề, SponsorBlock, hàng chờ, playlist, hẹn giờ và khôi phục phiên.

## 5.11.2 - 2026-09-18

- **Sửa mục Top 100/album không phát được**: bảng xếp hạng Top 100 là album, không phải bài hát; giờ bấm vào mở đúng danh sách bài (`/api/zing/link`) rồi chọn bài, thay vì resolve nhầm thành một bài. `item_type` được nhận diện và giữ trong `sanitize_track` (kể cả track cũ chưa có trường này).
- **Album badge + không prefetch nhầm**: hàng album hiện nhãn “Album”, không resolve nền khi hover/focus; nút nghe ghi rõ “Mở danh sách bài”.
- **Nhận diện Zing MP3 chuẩn**: thay icon tự vẽ bằng asset `static/zing-logo.svg` và chỉnh palette Zing (tím `#9b4de0`/`#8d22c3`, nền `#170f23`/`#34224f`) trên banner, chips và mục điều hướng.

## 5.11.1 - 2026-09-17

- **Sửa tìm kiếm ở tab Zing**: thanh tìm kiếm chung trên đầu trước đây luôn tìm trên YouTube; giờ theo đúng tab đang mở (Zing → Zing MP3, Video → YouTube Video, còn lại → YouTube Music).
- **Tab Zing báo rõ khi trống/lỗi**: danh sách kết quả/khám phá luôn hiện thông báo phù hợp (chưa có nhạc, danh sách trống hoặc lỗi kết nối Zing) thay vì trống trơn; tự cuộn tới kết quả sau khi tìm.
- Placeholder thanh tìm kiếm đổi theo nguồn (Zing MP3 trên tab Zing).

## 5.11.0 - 2026-09-17

- **Tab Zing MP3 độc lập, không cần dán link**: bỏ ô nhập link; tab Zing mở ra đã có sẵn danh sách nhạc (Zing Chart ở phần kết quả, Top 100 và Nhạc mới ở khu khám phá) và ô tìm kiếm riêng như tab YouTube.
- **Chips tìm nhanh**: thêm các nút gợi ý (Sơn Tùng M-TP, Top nhạc trẻ, US-UK hits, Remix Việt, Ballad Việt, Chill) bấm là tìm ngay trên Zing.
- Giữ nguyên nguồn Zing công khai miễn phí, nhóm loa, remux video, phụ đề, SponsorBlock và tính năng cũ.

## 5.10.0 - 2026-09-17

- **Tab Zing MP3**: thêm menu riêng “Zing” để tìm bài hát, dán link bài/album và phát qua add-on như nguồn YouTube (dùng chung trình phát, hàng chờ, bàn giao loa, nhóm loa và lịch sử).
- **Tìm kiếm Zing MP3**: ô tìm kiếm riêng cùng khu “Zing MP3 nổi bật” (Top 100, Nhạc mới, Zing Chart), danh sách kết quả dùng lại giao diện bài hát (ẩn nút Xem video vì là nguồn nhạc).
- **Phát nhạc công khai miễn phí**: backend `zing_client.py` gọi API công khai của Zing (chữ ký request theo thuật toán hiện hành) để lấy luồng mp3 128kbps và tiếp sóng qua relay `/api/media/<token>`; bài chỉ có luồng VIP sẽ báo rõ và không phát, không mở khóa DRM.
- **Dán link Zing**: nhập link bài hát hoặc album/playlist Zing để lấy danh sách bài (`/api/zing/link`).
- **Hợp nhất nguồn nhạc**: bài Zing có `source: zing`, đi qua đúng luồng sanitize/queue/playlist/history; host luồng Zing được thêm vào allowlist relay.
- Giữ nguyên playback, nhóm loa, remux video, phụ đề, SponsorBlock, Mix cá nhân, lyrics, thống kê, license và Media Browser.

## 5.9.0 - 2026-09-17

- **Mỗi bài hai nút Nghe / Xem**: mỗi dòng bài hát có nút **♪ Nghe** (chỉ tiếng, dùng luồng audio) và **▶ Xem** (mở video, phát trên trình duyệt hoặc truyền tới Cast/TV); nút Nghe phát tới thiết bị đang chọn như trước.
- **Ẩn thiết bị**: loa/TV đang `unavailable`/`unknown` tự ẩn khỏi danh sách chọn và tự hiện lại khi kết nối; mỗi loa trong dialog “Phát ra nhiều loa” có nút ẩn/hiện thủ công, kèm nút “Hiện loa đã ẩn (N)”; danh sách ẩn được lưu trên trình duyệt.
- **Giữ trạng thái khi rời trang/mở lại**: danh sách kết quả tìm kiếm, tab đang mở, bài đang nghe và video gần nhất được lưu cục bộ (localStorage, hết hạn sau 7 ngày) và khôi phục khi mở lại add-on; bài/video được nạp ở trạng thái sẵn sàng (không tự phát tiếng) kèm vị trí đã lưu.
- **Ổn định nhóm loa**: “Dừng nhóm” gỡ hẳn nhóm và phiên của các loa; khi một loa lỗi trong lúc chuyển bài, các loa còn lại vẫn phát và vai trò loa dẫn nhóm được chuyển sang loa phát được; lỗi khi thêm một loa vào nhóm không ảnh hưởng các loa khác.
- Giữ nguyên playback, queue, khôi phục phiên, remux video, phụ đề, SponsorBlock, Mix cá nhân, lyrics, thống kê, license, Media Browser và tính năng cũ.

## 5.8.0 - 2026-09-17

- **Phát ra nhiều loa cùng lúc**: chọn nhiều loa/TV và phát chung một hàng chờ; loa đầu làm leader, các loa còn lại chia sẻ chung luồng đã resolve (một lần lấy luồng cho cả nhóm). Endpoint `/api/playback/group/start`, `/api/playback/group/join`, `/api/playback/group/leave`.
- **Đang phát mà tích thêm loa**: loa mới tự vào đúng bài, đúng vị trí đang phát; bỏ tích dừng đúng loa đó, các loa còn lại tiếp tục. Loa dẫn nhóm tự được chuyển khi loa cũ rời nhóm.
- **Tự chuyển bài cho cả nhóm**: khi một loa hết bài, backend chuyển bài cho toàn nhóm (kể cả khi đã đóng trình duyệt), dùng lại đúng luồng đã lấy; bài trước/sau và đổi chế độ phát áp dụng cho cả nhóm qua `/api/playback/control` với `group_id`.
- **Âm lượng từng loa**: mỗi loa đã tích có thanh trượt âm lượng riêng (Cast và DLNA giữ mức riêng, không ép chung).
- **Giao diện nhóm**: dialog “Phát ra nhiều loa” trong thanh phát, hiển thị trạng thái nhóm và số loa; đồng bộ nhóm qua `/api/status` mục `playback_groups` và sự kiện SSE `groups` nên card ở trình duyệt khác thấy đúng nhóm.
- **Home Assistant/Assist**: `/api/integration/play` và `/api/integration/play-playlist` nhận danh sách `entities` để phát ra nhiều loa trong một lệnh.
- Giữ nguyên playback, queue, khôi phục phiên, remux video, phụ đề, SponsorBlock, Mix cá nhân, lyrics, thống kê, license, Media Browser và tính năng cũ.

## 5.7.0 - 2026-09-17

- **Bật video phân giải cao theo thiết bị**: `video_high_resolution` mặc định `true` cho trình duyệt và thiết bị Cast phát được video; AirPlay/Apple TV/HomePod giữ progressive/audio. Remux tự tạm tắt 6 giờ nếu ffmpeg lỗi liên tiếp (`REMUX_FAILURE_THRESHOLD=3`), trạng thái hiển thị trong `/api/status` mục `remux`; cache video tách theo chính sách thiết bị.
- **Phụ đề cho YouTube Video**: endpoint `/api/video/subtitles` lấy phụ đề (ưu tiên tiếng Việt rồi tiếng Anh, cache 24h), hiển thị lớp phụ đề trên trình phát kèm nút bật/tắt; tùy chọn `video_subtitles`.
- **SponsorBlock**: endpoint `/api/video/sponsorblock` lấy đoạn tài trợ từ sponsor.ajay.app và tự tua qua khi phát trên trình duyệt; tùy chọn `sponsorblock` và `sponsorblock_categories`.
- Giữ nguyên playback, queue, khôi phục phiên, bàn giao thiết bị, Mix cá nhân, lyrics, thống kê, license, Media Browser và tính năng cũ.

## 5.6.0 - 2026-09-17

- **Khôi phục phiên phát sau restart/mất mạng**: vị trí đang phát được lưu định kỳ xuống đĩa; khi add-on khởi động lại, phiên dở được giữ lại kèm vị trí và tự phát tiếp khi loa rảnh đúng bài/đúng chỗ, không giành loa đang dùng cho TTS/automation khác. Có banner “Tiếp tục phát” và API `/api/playback/resume`; tùy chọn `restore_playback`.
- **Bàn giao phiên giữa trình duyệt và loa/TV**: nút *Phát ra loa/TV* và *Phát trên máy này* chuyển bài đang nghe kèm đúng vị trí; chỉ dừng thiết bị cũ sau khi thiết bị mới phát thành công nên không bị mất nhạc hoặc phát trùng. `/api/cast` và `/api/video/cast` nhận `start_position` và tua ngay sau khi cast.
- **Chất lượng video trung thực**: độ phân giải hiển thị là mức format thực tế (không lặp lại mức yêu cầu), trần độ phân giải được tôn trọng và giữ nguyên khi gia hạn stream; UI báo rõ khi nguồn chỉ có mức thấp hơn.
- **Video độ phân giải cao (thử nghiệm, tắt mặc định)**: tùy chọn `video_high_resolution` cho phép ghép luồng hình/tiếng tách rời thành MP4 phân mảnh bằng ffmpeg (stream copy, có giới hạn đồng thời), phục vụ qua `/api/media-remux/<token>`; tự hạ cấp progressive/audio khi thiếu ffmpeg hoặc không tương thích. Cần kiểm thử trên thiết bị thật trước khi bật.
- Giữ nguyên playback, queue, Mix cá nhân, lyrics, thống kê, license, Media Browser và tính năng cũ.

## 5.5.0 - 2026-09-17

- **Lọc và sắp xếp kết quả tìm kiếm**: thanh công cụ trên danh sách kết quả cho phép lọc nhanh bài ngắn (<4 phút) hay dài (≥4 phút) và sắp xếp theo tên A→Z hoặc thời lượng; lựa chọn được lưu lại cho lần sau.
- **Chọn chất lượng video**: trình chọn 360p–2160p trong tab YouTube Video gửi `height` tới `/api/video/resolve` và `/api/video/cast`; cache video tách theo độ phân giải nên đổi chất lượng không lẫn stream cũ.
- **Kéo thả sắp xếp hàng chờ**: các bài trong tab Hàng chờ có thể kéo-thả để đổi thứ tự, dùng chung endpoint `/api/queue/items` với nút lên/xuống hiện có.
- **Banner lỗi phát nhạc**: khi phiên phát chuyển `error`, một banner nổi hiển thị lỗi kèm nút Thử lại, Bỏ qua (sang bài kế) và Đóng; tự ẩn khi phát lại bình thường.
- Giữ nguyên playback, queue, Mix cá nhân, lyrics, thống kê, license, Media Browser và tính năng cũ.

## 5.4.0 - 2026-09-16

- **Lyrics đồng bộ**: endpoint `/api/lyrics` lấy lời từ lrclib.net (cache 24h) và hiển thị trong dialog chi tiết, tự highlight theo vị trí phát.
- **Import playlist từ link**: `/api/playlists/import-url` nhập tối đa 500 bài từ link YouTube/YT Music công khai; thêm ô nhập trong tab Thư viện.
- **Export/Import playlist JSON**: `/api/playlists/export` và `/api/playlists/import` (chế độ merge/replace).
- **Thống kê nghe**: `/api/stats` tổng hợp lượt nghe theo bài/kênh từ hồ sơ nghe local-first, có panel trong tab Thư viện.
- **Auto-skip bài lỗi**: khi resolve/cast lỗi, tự chuyển bài kế tiếp (tối đa `AUTO_SKIP_MAX_FAILURES`), tùy chọn `auto_skip_failed`.
- **Watchdog playback**: `playback_watchdog_worker` phát hiện vị trí đứng yên khi loa báo `playing` và tự phát tiếp.
- **Khôi phục âm lượng sau ngắt quãng**: lưu volume trước khi bị TTS/automation chiếm loa và khôi phục khi phát tiếp.
- **Sleep timer fade-out**: giảm dần âm lượng trong 20 giây cuối rồi mới dừng, khôi phục âm lượng gốc sau khi tắt.
- **Chất lượng video cấu hình**: option `video_max_height` (mặc định 720).
- **PWA + phím tắt**: manifest để cài như app; Space play/pause, `n`/`p` chuyển bài, `←`/`→` tua, `/` tìm kiếm.
- Giữ nguyên playback, queue, Mix cá nhân, license, Media Browser và tính năng cũ.

## 5.3.4 - 2026-09-16

- **Tự phát tiếp sau khi bị ngắt ngang**: khi một automation/TTS/thông báo khác chiếm loa, add-on giữ nguyên phiên phát và tự phát tiếp đúng bài, tua lại đúng vị trí sau khi loa rảnh.
- Phát hiện ngắt ngang bằng cách so `media_content_id` với stream của mình, kèm theo dõi trạng thái loa trở về `idle`; worker nền kiểm tra mỗi 2 giây.
- Chỉ phát tiếp khi chưa bấm Stop trong add-on; bấm Stop sẽ hủy chờ. Khi loa bị tắt (`off`/`unavailable`) coi như dừng.
- Giới hạn số lần phát tiếp (`INTERRUPTION_RESUME_MAX=5`) để tránh lặp vô hạn; hết `INTERRUPTION_MAX_HOLD` (30 phút) thì bỏ chờ.
- Thêm tùy chọn `resume_after_interruption` (mặc định `true`) để tắt hành vi này.
- Không thay đổi playback, video, queue, Mix cá nhân, license, Media Browser và custom integration.

## 5.3.3 - 2026-09-16

- **Relay tự phục hồi giữa stream**: nếu kết nối googlevideo đứt hoặc timeout giữa bài, relay tự mở lại kết nối với `Range: bytes=<offset>-` để phát tiếp thay vì dừng loa; có refresh stream khi gặp 401/403/410 và giới hạn số lần nối lại.
- **Tự phát hiện buffering kéo dài trên Google Cast**: sau khi direct phát thành công, add-on theo dõi `media_position`; nếu loa buffering liên tục mà vị trí không tiến thì tự cooldown `direct` và chuyển sang `relay`.
- **Tùy chọn codec/bitrate audio**: thêm `audio_prefer_m4a` (mặc định `true`) và `audio_max_bitrate_kbps` (mặc định `0` = không giới hạn) để ưu tiên AAC/m4a ổn định cho Cast và giới hạn bitrate khi cần.
- Thêm `parse_range_bounds` để tính đúng offset khi client dùng `Range` (kể cả suffix range) và khi nối lại.
- Giữ nguyên playback, video, queue, Mix cá nhân, license, Media Browser và custom integration.

## 5.3.2 - 2026-09-16

- Sửa lỗi loa Google Cast bị giật/buffering khi phát.
- Nguyên nhân: googlevideo throttle rất mạnh (chỉ còn khoảng 32KB/s) với full GET không kèm `Range`, còn `Range` bất kỳ (kể cả `bytes=0-`) thì không bị throttle.
- Relay media nay tự thêm `Range: bytes=0-` khi client (đặc biệt là Google Cast) không gửi Range, rồi vẫn trả `200` với `Content-Length` đầy đủ cho trình phát; throughput thực đo tăng từ ~0.03 MB/s lên hơn 35 MB/s.
- Giữ nguyên việc chuyển tiếp `Range`/`206` khi client chủ động yêu cầu Range.
- Thiết bị Google Cast mặc định ưu tiên transport `relay` để hưởng cơ chế chống throttle; `direct` vẫn là dự phòng và preference cũ được reset một lần qua generation mới.
- Tăng thread gunicorn từ 8 lên 16 để SSE và nhiều phiên relay không tranh chấp worker.
- Giữ nguyên playback, video, queue, Mix cá nhân, license, Media Browser và custom integration.

## 5.3.1 - 2026-08-30

- Cho phép tài khoản Home Assistant không phải quản trị mở panel YouTube Pro bằng cách tắt giới hạn `panel_admin`.
- Giữ nguyên Home Assistant Ingress và không thêm `auth_api` hoặc quyền Supervisor mới; các request vẫn phải đi qua phiên đăng nhập Home Assistant.
- Giữ nguyên playback, Cast/AirPlay/HomePod, video, Mix cá nhân, Media Browser, license và custom integration.

## 5.3.0 - 2026-08-29

- Thêm menu **Nhạc cá nhân** riêng cạnh Trang chủ và chuyển toàn bộ Mix cá nhân, Hồ sơ nghe cùng thao tác tạo/đổi tên/xóa hồ sơ sang trang này.
- Làm gọn Trang chủ để tập trung vào tìm kiếm, khám phá và phát nhạc thông thường.
- Chỉ tạo Mix khi người dùng mở tab Nhạc cá nhân; vẫn nạp nhẹ hồ sơ nghe để giữ nguyên phản hồi thích/không thích trong player.
- Giữ nguyên ID giao diện, API, dữ liệu hồ sơ local-first, playback, Cast/AirPlay/HomePod, video, queue, license và custom integration hiện có.
- Tối ưu thanh điều hướng mobile cho sáu menu, gồm nhãn rút gọn trên màn hình rất hẹp.

## 5.2.1 - 2026-08-28

- Sửa lỗi mở lại add-on bị kẹt ở màn hình kiểm tra key dù license vẫn còn hợp lệ.
- Nạp trạng thái license hợp lệ đã cache ngay khi render trang; kiểm tra server tiếp tục chạy nền và không chặn giao diện.
- Giữ lại offline grace có giới hạn; license không được duy trì vô thời hạn khi server không thể xác minh hoặc đã hết grace.
- Tự sao lưu và khôi phục activation token để không mất liên kết installation khi file token chính bị thiếu.
- Thêm khóa chống validation đồng thời, bảo đảm refresh thủ công vẫn có thể nhận trạng thái thu hồi từ server.
- Giữ nguyên playback, Cast/AirPlay/HomePod, video, queue, Media Browser, custom integration và các API hiện có.

## 5.2.0 - 2026-08-27

- Thêm **Mix cá nhân local-first** với hồ sơ nghe riêng, xếp hạng theo lịch sử/thích/không thích và cache có thể làm mới.
- Thêm phản hồi đề xuất trong player và dialog chi tiết: thích, không thích, ẩn bài, ẩn kênh và hoàn tác.
- Thêm service/API `play_personal_mix`, `listener_feedback`; Smart Radio nhận `profile_id`.
- Media Browser 3.2 thêm mục **Mix cá nhân**.
- Bỏ hoàn toàn luồng đăng nhập Google/Google OAuth khỏi giao diện; portal license chỉ dùng email/mật khẩu.
- Ẩn giao diện nhập YouTube cookie để người dùng không phải đăng nhập tài khoản Google; backend tương thích cũ vẫn được giữ an toàn.
- Giữ nguyên playback, Cast/AirPlay/HomePod, video, queue, license và API cũ.

## 5.1.0 - 2026-08-27

- Thêm **Queue Pro**: phát tiếp theo, thêm cuối hàng chờ, đổi thứ tự, xóa, xáo trộn và lưu hàng chờ thành playlist.
- Queue theo phiên phát giữ nguyên bài hiện tại, tự chuyển về hàng chờ chung khi phiên đã dừng và giới hạn an toàn 300 bài.
- Thêm **Smart Radio** cho audio/video: tạo đề xuất từ bài gốc, loại bài trùng với phiên/lịch sử, tự refill khi sắp hết và chống race khi phiên bị thay thế.
- Thêm service/API `youtube_pro.start_radio`, mở rộng `youtube_pro.enqueue` với `position` và `entity_id`.
- Media Browser lấy đúng queue của loa đích; giao diện mobile gọn hơn khi có nhiều thao tác trên một bài.
- Giữ nguyên license enforcement, Cast/AirPlay/HomePod, video, Media Browser và các API cũ.

## 5.0.1 - 2026-08-26

- Tối ưu phát nhạc trên trình duyệt: bỏ lượt probe mạng dư trước khi phát, để audio bắt đầu ngay khi relay nhận được dữ liệu đầu tiên.
- Relay audio nhả chunk nhỏ hơn và tắt buffering trung gian; không cần chờ tải hết bài hát.
- Tăng prefetch sáu kết quả đầu và tách cache browser/loa để thao tác bấm phát phản hồi nhanh mà Cast vẫn được xác minh đầy đủ.
- Mở rộng Integration API cho tìm kiếm, resolve, play và enqueue video bằng trường `media_kind` tùy chọn; audio vẫn là mặc định để không phá client cũ.
- Trả thêm danh mục `video_discovery` cho custom integration YouTube Pro 5.0.1 và tự hạ video xuống audio khi đích phát chỉ hỗ trợ âm thanh.
- Giữ nguyên đường phát Cast/AirPlay/HomePod và toàn bộ đường Video.

## 5.0.0 - 2026-08-25

- Tự phát hiện địa chỉ LAN qua Supervisor; bỏ nhu cầu nhập IP Home Assistant cho relay.
- Tự quét và phân loại `media_player` Cast, Apple TV, AirPlay và HomePod từ state/registry của Home Assistant.
- Thêm resolver video độc lập, cache video riêng và progressive MP4 relay có Range support.
- Thêm tab **YouTube Video** với tìm kiếm, chủ đề khám phá, thumbnail grid, watch view và related navigation.
- Cast TV nhận video; HomePod/AirPlay tự chuyển audio fallback để không gửi video không tương thích tới loa chỉ có âm thanh.
- Giữ nguyên license enforcement, nhạc, playlist, queue, timer, Media Browser 3.2 và Integration API.

## 4.2.0 - 2026-08-25

- Bỏ hoàn toàn nhu cầu cấu hình `license_server_url`; add-on dùng endpoint production tích hợp sẵn và chỉ cho phép override qua biến môi trường khi debug.
- Đổi link kết nối sang URL fragment, không gửi claim token trong HTTP request hoặc log Vercel.
- Luồng **Kích hoạt tự động** đăng ký installation trực tiếp Cloudflare Worker, portal liên kết tài khoản một lần và add-on tự nhận activation token bằng installation ID + secret.
- Rút polling sau khi người dùng quay lại add-on xuống khoảng 1,25 giây; giữ polling nền 30 giây và offline grace an toàn.
- Giữ nguyên enforcement, playback, Media Browser 3.2, queue, playlist, timer và Integration API hiện có.

## 4.1.0 - 2026-08-25

- Bắt buộc nhập License Key hợp lệ trước khi truy cập hoặc sử dụng toàn bộ tính năng YouTube Pro; option `license_enforcement` cũ chỉ còn để tương thích cấu hình nâng cấp và không thể tắt khóa.
- Giữ lại duy nhất các route cần cho health, giao diện kích hoạt, icon và API license; queue, playlist, Media Browser, Integration API, relay và playback đều trả `402 license_required` khi chưa active key.
- Khi license hết hạn, bị thu hồi hoặc bị khóa, add-on dừng playback/cast đang chạy và xóa cache resolve/stream; worker kiểm tra nền định kỳ để không giữ phiên phát trái phép.
- Làm lại màn hình kích hoạt toàn màn hình, không tải dữ liệu ứng dụng trước khi xác minh; polling license tự đóng audio/realtime khi trạng thái chuyển invalid.
- Đồng bộ Portal/Worker 1.3.0: quick connect gọi thẳng Cloudflare Worker bằng một RPC gộp, có fallback Vercel, trạng thái loading/error rõ ràng và chống bấm lặp.

## 4.0.0 - 2026-08-25

- Tách thành add-on độc lập **YouTube Pro**, không thay thế hoặc dùng chung slug với YouTube Music Lite.
- Đổi cổng add-on, relay và Integration API sang `2032`.
- Tách domain Home Assistant thành `youtube_pro`, localStorage trình duyệt, integration token và dữ liệu license riêng.
- Đổi prefix License Key sang `YTP` để không dùng nhầm key của bản Lite.
- Giữ nguyên playback engine, Media Browser 3.2 và giao diện YouTube Music đã ổn định từ bản Lite.
- Kết nối mặc định tới portal YouTube Pro trên Vercel; backend license dùng Cloudflare Worker + D1 riêng, không dùng chung tài nguyên Hanet/Maika.

## 3.3.0 - 2026-08-25

- Thêm License Manager opt-in, mặc định `license_enforcement: false` để không ảnh hưởng playback hiện tại khi nâng cấp.
- Sinh installation ID/secret và activation token riêng, lưu file quyền `0600`; License Key không được ghi vào state hoặc log.
- Thêm panel License trong tab Hẹn giờ: mở portal, liên kết installation, nhập key, refresh trạng thái và deactivate.
- Thêm validate nền, offline grace tối đa 72 giờ và chỉ chặn search/resolve/playback mới khi chủ hệ thống chủ động bật enforcement.
- Giới hạn trạng thái license trên Integration API để không lộ claim URL, activation token hoặc installation secret.
- Bổ sung portal Next.js + PayOS trong `projects/youtube_license_portal`, gồm auth, trial, thanh toán QR, webhook tự cấp key, dashboard và admin; backend production đã chuyển sang Cloudflare Worker + D1.
- Bộ hồi quy add-on tăng lên 26 test; production build portal, 3 test crypto, typecheck, lint, Media Browser và Chromium desktop/mobile đều qua.

## 3.2.0 - 2026-08-24

- Nâng Integration API lên v2 với library, playlist items, queue, history, YouTube search, resolve relay và playback control dành riêng cho Media Browser.
- Thêm Media Source native `media-source://youtube_music_lite`, cho phép duyệt playlist, hàng chờ, lịch sử, khám phá và tìm kiếm gần đây trên mọi media player hỗ trợ Home Assistant Media Browser.
- Thêm entity ảo **YouTube Music Lite Media Browser** hỗ trợ `BROWSE_MEDIA`, `SEARCH_MEDIA`, `PLAY_MEDIA`, next/previous, repeat và shuffle; kết quả tìm kiếm được phát qua playback engine tới loa mặc định đã chọn.
- Thêm tùy chọn chọn `media_player` mặc định ngay lúc cấu hình hoặc qua **Configure**, tương thích cả config entry nâng cấp từ 3.1.0.
- Lưu tối đa 12 từ khóa tìm kiếm gần đây tại `/data/search_history_v320.json` và đưa chúng vào Media Browser; dữ liệu này có trong backup nhưng không chứa token hay URL stream.
- Thiết kế lại toàn bộ Ingress UI theo phong cách YouTube Music: sidebar desktop, bottom navigation mobile, hero, quick search, album rail, artwork animation và glass mini-player responsive.
- Dùng icon YouTube người dùng cung cấp xuyên suốt favicon, header, hero và player; dark mode là mặc định, vẫn hỗ trợ light mode thủ công.
- Thêm phím `/` để focus tìm kiếm, quick search theo mood, số lượng queue/playlist/history thời gian thực và mini-player mobile thu gọn mặc định.
- Kiểm tra giao diện bằng Chromium tại 1440×1000 và 390×844, không tràn ngang hoặc lỗi console; bộ hồi quy add-on tăng lên 22 test.
- Xác minh Media Source và virtual player bằng Home Assistant `2026.2.3`, gồm browse, search, resolve, phát playlist, phát URL và playback control.

## 3.1.0 - 2026-08-24

- Thêm Integration API biệt lập tại `/api/integration/*`, xác thực bằng Bearer token sinh ngẫu nhiên và so sánh constant-time.
- Lưu token tại `/data/integration_api_token` với quyền `0600`; thêm giao diện xem, sao chép và rotate token chỉ qua Ingress.
- Giữ nguyên hàng rào mạng cũ: bearer integration không thể truy cập giao diện, cookie, backup hoặc API quản trị.
- Thêm endpoint health/status, phát URL, phát playlist, enqueue và set timer cho Home Assistant custom integration.
- Tạo custom integration `youtube_music_lite` với config flow, re-auth, coordinator polling, 5 sensor chẩn đoán và 4 service automation.
- Thêm brand icon 256/512px từ logo YouTube người dùng cung cấp.
- Bổ sung test chống lộ token và chống auto-next cũ nhảy phiên mới; tổng bộ hồi quy add-on tăng lên 18 test.
- Xác minh custom integration bằng Ruff và Home Assistant `2026.2.3` trong môi trường tạm; chưa kiểm thử trên Home Assistant/loa thật.

## 3.0.0 - 2026-08-24

- Thêm playback engine phía backend theo từng `media_player`, hỗ trợ auto-next, previous, repeat `off/all/one`, shuffle và prefetch bài kế tiếp.
- Lưu phiên phát, queue và chế độ phát tại `/data/playback_sessions_v300.json`; khôi phục an toàn sau khi add-on khởi động lại.
- Theo dõi `state_changed` qua Home Assistant WebSocket và tự dùng REST polling làm fallback khi WebSocket mất kết nối.
- Thêm SSE `/api/events` để giao diện đồng bộ bài, artwork, trạng thái và tiến độ khi backend tự chuyển bài.
- Mở rộng `/api/cast` để nhận toàn bộ ngữ cảnh phát; thêm API start/session/control dành cho playback engine.
- Nâng timer để phát toàn playlist, chỉ đánh dấu hoàn tất sau khi thực thi thành công và retry có throttle khi gặp lỗi.
- Sửa race Stop có thể kích hoạt auto-next và sửa tiến độ không nhận thao tác tua lùi.
- Thêm `websocket-client 1.9.0` và mở rộng bộ hồi quy lên 12 test.

## 2.5.0 - 2026-08-24

- Thêm adaptive cast profile theo từng `media_player`, ghi nhớ direct/relay, MIME thành công và cooldown transport lỗi lặp lại.
- Giảm thời gian chờ fallback direct xuống khoảng 3 giây và tự thử transport còn lại nếu loa không chuyển sang trạng thái phát.
- Thêm PO Token Provider tùy chọn với plugin `bgutil-ytdlp-pot-provider 1.3.2` và add-on provider Deno đi kèm.
- Thêm Media Session cho metadata, màn hình khóa, tai nghe và các lệnh play/pause/next/previous/seek trên trình duyệt hỗ trợ.
- Tìm kiếm theo block 40 kết quả, tái sử dụng các trang đã tải và giới hạn cache ở 32 truy vấn.
- Nâng Flask lên 3.1.3, Gunicorn lên 26.1.0 và Requests lên 2.34.2.

## 2.4.1 - 2026-08-24

- Thay icon add-on bằng logo YouTube do người dùng cung cấp và chuyển sang PNG vuông 128×128 đúng chuẩn Home Assistant.

## 2.4.0 - 2026-08-21

- Cast loa ưu tiên URL audio trực tiếp tương thích với bản gốc, gửi stream dạng `BUFFERED` và tự chuyển sang relay LAN nếu lệnh direct thất bại.
- Sửa relay audio để tự nhận IP LAN từ Supervisor, hỗ trợ `HEAD`, HTTP Range, CORS và `Content-Disposition: inline`, giúp loa nhận được kích thước stream và dữ liệu audio ổn định hơn.
- Thêm thanh thời gian, trạng thái phát và tua bằng `media_player.media_seek` cho loa Home Assistant hỗ trợ `SEEK`.
- Tăng kích thước artwork trong danh sách và player, đồng thời làm nút điều khiển cast dễ chạm hơn trên điện thoại.

## 2.3.0 - 2026-08-21

- Dừng audio trên điện thoại ngay khi chọn bài khác; với loa Home Assistant, lệnh dừng được gửi ngay và lệnh phát mới được xếp sau để không phát chồng.
- Chặn race khi bấm nhanh nhiều bài: chỉ yêu cầu mới nhất được quyền cập nhật trình phát hoặc gửi lệnh cast.
- Tăng cache frontend từ 6 lên 10 bài, làm nóng 3 kết quả tìm kiếm đầu và 2 bài tiếp theo trong ngữ cảnh đang phát.
- Bỏ chờ xóa hàng chờ trước khi chuyển bài và đánh dấu trực tiếp bài đang tải/đang phát trên mọi danh sách.
- Rút kiểm tra stream từ hai request Range xuống một request `bytes=0-`, vẫn đọc dữ liệu thật trước khi cấp token.
- Viết lại CSS mobile-first theo phong cách glass/premium, tối ưu thanh phát thu gọn và điều hướng đáy.
- Thêm dark/light mode theo hệ thống, ghi nhớ lựa chọn và cập nhật màu giao diện trình duyệt.

## 2.2.1 - 2026-08-21

- Sửa lỗi tìm kiếm có kết quả nhưng bấm Play không phát do URL format 140 chỉ đọc được đoạn đầu rồi trả HTTP 403.
- Nâng `yt-dlp` từ `2026.7.4` lên `2026.8.19` để loại các HTTPS format thiếu GVS PO token không an toàn.
- Kiểm tra `Range: bytes=0-` và byte ở giữa stream trước khi cache/trao token cho trình phát.
- Ưu tiên `visionos` audio nhẹ; tự fallback sang MP4 `android` hoặc `android_vr` nếu stream audio không phát liên tục được.
- Mở khóa audio ngay trong thao tác chạm để tránh chính sách autoplay của Home Assistant WebView/Safari chặn lần phát đầu.
- Giữ MIME cast `audio/mp4` tương thích với các media player Home Assistant hiện có.

## 2.2.0 - 2026-08-10

- Thêm adaptive extractor: ghi nhớ chiến lược thành công gần nhất và thử trước ở các bài tiếp theo.
- Tạm làm nguội 10 phút với extractor lỗi lặp lại, tránh phải chờ nhiều lần fallback khi chuyển bài.
- Gộp các yêu cầu resolve trùng URL đang chạy và dùng connection pool cho audio relay.
- Sửa prefetch sai bài khi phát từ playlist, hàng chờ hoặc lịch sử; làm nóng bài ngay từ thao tác chạm và prefetch đúng bài kế tiếp.
- Không chờ cập nhật lịch sử trước khi bắt đầu prefetch bài sau.
- Thêm API `/api/details`, nút `ⓘ` trên mọi bài và trình phát, cùng hộp chi tiết video tối ưu điện thoại.
- Bổ sung channel, lượt xem, ngày đăng, mô tả và chẩn đoán thời gian từng lần resolve.

## 2.1.0 - 2026-08-09

- Thêm cache resolve 60 phút và prefetch giới hạn để giảm thời gian chờ khi phát lại/bài kế tiếp.
- Thêm player thu gọn dạng thanh mini, ghi nhớ trạng thái trên điện thoại.
- Đổi danh sách tìm kiếm sang infinite scroll tự tải thêm khi gần cuối trang.
- Nâng giới hạn kết quả tìm kiếm liên tục lên 300 mục và trả cờ `has_more` cho frontend.

## 2.0.2 - 2026-08-09

- Khôi phục hành vi không cookie của addon gốc bằng cách ưu tiên riêng client `android_vr`.
- Thêm fallback no-cookie lần lượt qua `visionos` và client `android` với MP4 360p kiểu bản gốc.
- Chỉ sử dụng cookie sau khi toàn bộ chiến lược không cookie thất bại.
- Chuyển cache yt-dlp sang `/tmp` để dữ liệu extractor cũ không tồn tại qua các lần cập nhật addon.
- Nâng `yt-dlp-ejs` từ `0.3.1` lên `0.8.0` và hiển thị extractor/format vừa phát thành công.

## 2.0.1 - 2026-08-07

- Thêm nhập và xóa `cookies.txt` trực tiếp trong giao diện Ingress để xử lý lỗi xác minh bot của YouTube.
- Kiểm tra định dạng Netscape, trạng thái hết hạn và cookie đăng nhập trước khi lưu.
- Chỉ giữ cookie thuộc `youtube.com`, đặt quyền file `0600` và xóa cache stream sau khi thay cookie.
- Trả thông báo tiếng Việt dễ hiểu khi YouTube yêu cầu xác thực.
- Dùng danh sách player client mặc định của phiên bản yt-dlp hiện tại thay cho cấu hình client cứng.

## 2.0.0 - 2026-08-07

- Viết lại backend theo hướng audio-only và giảm mạnh số route/tính năng phụ.
- Thêm Deno và `yt-dlp-ejs` để hỗ trợ JavaScript challenge của YouTube.
- Thêm audio relay token có HTTP Range, tự refresh URL khi gặp 401/403/410.
- Cast loa qua cổng LAN của addon thay vì gửi URL Google Video trực tiếp.
- Viết lại toàn bộ giao diện mobile-first bằng HTML/CSS/JavaScript thuần.
- Giữ playlist, queue, history và timer từ dữ liệu 1.x; migrate lịch nâng cao cũ sang timer cơ bản.
- Giảm quyền addon, giới hạn API qua Ingress và chỉ mở route media token ra LAN.
