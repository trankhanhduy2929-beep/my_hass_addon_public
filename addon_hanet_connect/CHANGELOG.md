# Changelog

## 0.13.8 - 2026-12-07

- License Center và các liên kết kích hoạt mở trang mới
  `https://dkore.vndns.io.vn/hanetconnect`; add-on vẫn xác minh license qua
  portal Supabase hiện tại nên license và tài khoản cũ không đổi.
- Trang mới giữ tương thích link `/activate` và nhận đầy đủ Installation ID,
  public key, phiên bản add-on, loại client.

## 0.13.7 - 2026-11-26

- Webhook HANET nhớ ID đã nhận qua khởi động lại (tối đa 2.000 ID, lưu riêng
  theo tài khoản) nên HANET retry không tạo sự kiện trùng sau khi add-on restart.
- Thêm chẩn đoán webhook trong **Cài đặt**: số lần nhận/trùng/bị từ chối, lần
  nhận và lỗi gần nhất, số ID đã lưu, nút làm mới và nút **Gửi webhook thử**.
  `/health` chỉ trả bản tóm tắt an toàn, không lộ secret, payload hay event ID.
- Ghi nhận lý do từ chối (`invalid_hash`, `invalid_secret`, `invalid_json`,
  `invalid_body`, `storage_error`) để dễ kiểm tra cấu hình HANET Cloud.
- Nút **Gửi webhook thử** gọi endpoint được bảo vệ `POST /api/webhook/test`,
  xác minh chữ ký và chống trùng bằng hai lần gửi cùng ID; một sự kiện thử sẽ
  xuất hiện trong mục Sự kiện.
- Nếu không ghi được sự kiện webhook, add-on không đánh dấu ID đã nhận để lần
  retry sau vẫn được xử lý.

## 0.13.6 - 2026-11-26

- Nhận webhook trực tiếp từ HANET Cloud: xác thực
  `MD5(client_secret + id)`, chống trùng theo `id` và vẫn giữ header
  `X-HANET-Webhook-Secret` cho hệ thống nội bộ.
- Bổ sung tài liệu cấu hình `webhook_secret` và mô tả hai chế độ xác thực webhook.

## 0.13.5 - 2026-11-26

- Chuẩn hóa sự kiện webhook HANET: nhận diện đúng nhân viên, khách, người lạ,
  báo động và biển số từ `action_type`/`personType`; giữ nguyên cách hiểu mã
  sự kiện của API mobile hiện tại.

## 0.13.4 - 2026-10-25

- Không còn gắn nhãn "Người lạ" cho sự kiện chuyển động hoặc cảnh báo
  (`human`, `alarm`) và sự kiện không xác định.
- Sensor "Phát hiện người quen" và "Người nhận diện gần nhất" lấy sự kiện có
  FaceID gần nhất thay vì sự kiện mới nhất bất kỳ loại.
- Sensor "Phát hiện người lạ" chỉ bật khi thiết bị thực sự báo người lạ.
- Map mã sự kiện 25 (HA800) thành "Sự kiện khác" thay vì "Chấm công".

## 0.13.3 - 2026-10-06

- Khi popup kích hoạt không mở trong Home Assistant Ingress, giữ màn nhập key
  và hướng dẫn bấm liên kết mở ngoài; không điều hướng iframe vào portal.
- Giữ nguyên cache license, chu kỳ verify 6 giờ, monitoring giao diện 1 giờ
  và các chức năng camera hiện có.

## 0.13.2 - 2026-10-05

- Giảm tần suất gọi License Center (Vercel) từ ~16 lần/giờ xuống ~4 lần/ngày cho
  mỗi bản cài add-on:
  - vòng kiểm tra nền: 15 phút → 6 giờ;
  - giao diện không còn ép kiểm tra mỗi 5 phút, chỉ đọc trạng thái đã cache,
    kiểm tra lại mỗi 60 phút;
  - nút **Đồng bộ** (`POST /api/refresh`) không còn kèm một lượt verify license.
  Các nút kích hoạt/Kiểm tra giấy phép vẫn đối chiếu trực tiếp như trước.
- Cache entitlement vẫn có hiệu lực tới 72 giờ, và cửa sổ "đang online" nay khớp
  chu kỳ làm mới 6 giờ, nên giảm gọi mạng không làm mất quyền hay đổi trạng thái
  giả tạo.
- Chống burst: hai lượt verify liên tiếp cách nhau dưới 60 giây chỉ gửi một request.
- Cloud/live/PTZ/FaceID/SD card/license/custom component giữ nguyên chức năng.

## 0.13.1 - 2026-10-05

- Sửa lỗi `worker_stopped` khiến clip Thẻ SD không phát được (HTTP 502) trong
  0.13.0: backend đóng stdin của worker ngay sau khi gửi lệnh, mà worker hiểu
  đóng stdin là báo hủy từ phía add-on nên dừng giữa chừng. Nay stdin chỉ đóng sau
  khi relay truyền hết dữ liệu camera sang FFmpeg.
- Xác minh bằng tiến trình worker thật: đóng stdin sớm làm worker dừng ngay
  (`returncode 2`), giữ stdin mở thì tiến trình vẫn chạy.
- Xác minh luồng phát dần bằng FFmpeg thật: byte MP4 đầu tiên sau 0,46 giây,
  tệp có fragment `moof` thật và giải mã được tới cuối.
- Sửa hàng đợi truyền: dùng `FIRST_COMPLETED` nên khối MP4 đã sẵn sàng được gửi
  ngay thay vì chờ mỗi vòng 250 ms.
- Đóng generator khi bị hủy giữa lúc chờ ghi, và chờ dọn reader/watcher/pump trong
  lúc xử lý hủy lặp lại; không còn để sót tiến trình khi đóng hộp thoại.
- Clip rỗng hoặc lỗi sau khi đã gửi header sẽ báo lỗi bằng cách ngắt luồng thay
  vì trả 200 như thể clip hoàn chỉnh.
- Cloud/live/PTZ/FaceID/license/custom component giữ nguyên.

## 0.13.0 - 2026-10-04

- **Clip thẻ SD phát dần (progressive streaming).** Trước đây add-on chờ đọc
  xong toàn bộ clip từ camera rồi mới chuyển MP4 và trả một tệp duy nhất, nên phải
  chờ ~45 giây với clip 3-4 phút. Nay worker → FFmpeg → trình duyệt chạy song
  song: MP4 dạng fragment được trả ngay khi có dữ liệu. Đo với FFmpeg thật: byte
  MP4 đầu tiên xuất hiện sau 0,44 giây, tương ứng 5% dữ liệu camera.
- Log mới: `HANET SD stream: outcome=first_byte elapsed_ms=…`,
  `HANET SD transcode: stage=start mode=stream`, `HANET SD capture`/
  `HANET SD stream incomplete` giữ nguyên thông tin frames/position/stamps.
- Giữ nguyên kiểm tra chặt trước khi phát: FFmpeg/thư viện P2P, camera có clip
  trong ngày đã chọn, thời lượng hợp lệ và `<= 600s`. Các lỗi này vẫn trả JSON
  với mã tiếng Việt như cũ. Sau khi đã phát thì lỗi giữa chừng được ghi log
  `HANET SD stream aborted` (không còn là 500).
- Trình duyệt đóng hộp thoại hoặc đổi tab: route phát hiện ngắt kết nối (kể cả
  `ConnectionResetError` khi ghi) và hủy pipeline, giải phóng worker/FFmpeg/slot.
- Giao diện: đang phát thì hiển thị `Đang tải clip thẻ SD…`; nếu video lỗi, hiển
  thị hướng dẫn bấm **Tải clip** để xem nguyên nhân chi tiết hoặc kiểm tra log.
  Nút **Tải clip** vẫn tải tệp MP4 đầy đủ với thông báo lỗi cụ thể.
- Hạn chế: vì phát dần nên tua tới vùng chưa tải trong clip dài có thể không
  hoạt động ngay; muốn chắc chắn hãy dùng **Tải clip**. Cloud/live/PTZ/FaceID/
  license/custom component giữ nguyên.

## 0.12.7 - 2026-10-04

- Add-on chính thức: `config.yaml` đổi `stage` từ `experimental` sang `stable`.
- Log chuyển MP4 giờ ghi thêm `resolution` và `fps` của clip kết quả, để xác
  định chính xác clip chậm do độ phân giải hay do tần số khung hình thấp.
- Clip thẻ SD đọc đủ (`capture` đạt đúng `position=duration`) và trả 200 với
  dung lượng thật; thời gian chờ chia rõ: đọc camera, chuyển MP4, rồi tải.

## 0.12.6 - 2026-10-04

- Sửa lỗi `/api/media` (ảnh sự kiện, thumbnail) trả 500 kèm traceback khi
  HANET CDN không trả dữ liệu: nay trả mã rõ `media_timeout` (504) hoặc
  `media_unavailable` (502) và ghi log cảnh báo, không còn
  `Unhandled gateway request error`.
- Hộp thoại clip Thẻ SD phân biệt lỗi do **cổng truy cập Home Assistant**
  (Ingress) chặn với lỗi do add-on trả về, nói rõ nên thử lại hay mở add-on
  trực tiếp.
- Clip thẻ SD đã chạy được: log `HANET SD request outcome=success` kèm
  `HANET SD capture` (frames/position/stamps/duration) và
  `HANET SD transcode` (bytes/elapsed).

## 0.12.5 - 2026-10-04

- Hoàn tác dung sai của 0.12.4: clip thẻ SD không còn được coi là hoàn tất khi
  mới tới giây `N-1`. Log thật cho thấy camera gửi đủ mốc tới đúng thời lượng
  (`position=143 duration=143`), nên điều kiện đúng là đạt `>= N` như trước.
  Bản 0.12.4 có thể cắt cụt phần cuối clip.
- Ghi nhật ký rõ bước chuyển MP4: `HANET SD transcode: stage=start bytes=…` và
  `stage=done bytes=… elapsed_ms=…`, cùng mã trả về FFmpeg khi chuyển mã lỗi.

## 0.12.4 - 2026-10-04

- Worker phát `P2P_SD_PROGRESS` mỗi 5 giây và ngay trước khi dừng: số khung hình,
  số byte, vị trí, tổng thời lượng, số khung có mốc thời gian và lý do dừng.
- Lỗi đọc clip thẻ SD giờ trả kèm chẩn đoán `stage=capture` và `progress`, log
  `HANET SD failure` ghi rõ `frames/position/stamps/reason`, UI hiển thị số khung
  hình, vị trí/thời lượng và cảnh báo khi camera không gửi mốc thời gian.
- Nhật ký thành công ghi `HANET SD capture` với frames/position/stamps/duration.
- Hộp thoại SD ghi rõ camera phát lại theo thời lượng thật nên có thể mất vài
  phút, tránh tưởng treo.
- Cloud, live, PTZ, FaceID, license, custom component giữ nguyên.

## 0.12.3 - 2026-10-04

- Sửa lỗi mọi lỗi phát lại Thẻ SD hiển thị là `request_failed`: UI nay giữ mã
  tiếng Việt theo loại lỗi (mất mạng, HTTP lỗi, hết thời gian chờ, chuyển mã
  MP4, camera từ chối, thiếu dữ liệu…) và hiển thị HTTP cùng bước
  `listing/capture/credentials/transcode` an toàn.
- Nút **Tải clip** tự đổi thành **Thử lại** khi chuẩn bị SD thất bại; trạng thái
  tải cho biết đang chờ camera, không còn kẹt nút bị khóa sau lỗi.
- Bổ sung deadline nhất quán 12 phút cho cả lượt mở/phát clip SD và tăng thêm 30
  giây margin so với ngân sách backend, tránh hết thời gian chờ phía trước.
- Backend SD dùng một deadline bao trọn các bước kiểm tra công cụ, lấy danh sách,
  chờ lượt camera, lấy thông tin P2P, nhận video và chuyển MP4; lỗi quá thời hạn
  trả `sd_timeout` thay vì để request chạy vô hạn.
- Sửa khóa thẻ SD: camera cùng một camera chờ trước, không còn chiếm slot
  camera khác; các request khác vẫn đi song song nhưng không bị starvation.
- Sửa browser abort không khiến backend dừng tiến trình SD: route video SD theo
  dõi client disconnect và cancel handler, giải phóng worker/slot; log chẩn đoán
  an toàn ghi `operation/code/http_status/elapsed_ms`, không ghi device ID, file,
  token hay thông tin cloud.
- Sửa spawn FFmpeg lỗi hoặc credential P2P thất bại làm request SD chết không
  có mã rõ; giờ báo `sd_transcode_failed` hoặc `p2p_credentials_unavailable`
  với stage trong log.
- Cloud, live, PTZ, FaceID, license, custom component giữ nguyên.

## 0.12.2 - 2026-10-04

- Sửa lỗi phát hành lại clip **Thẻ SD**: một số camera HANET lưu tệp với phần mở
  rộng `.hat` (dạng `112-YYYY-MM-DD-HH-MM-SS.hat`). Worker trước đây dùng
  `fullmatch` chỉ nhận `.mp4/.h264/.hevc` nên từ chối tên hợp lệ và trả
  `sd_invalid_file` (worker returncode 2).
- Chuyển kiểm tra tên clip sang `match` prefix timestamp; vẫn giữ toàn bộ ràng buộc
  an toàn: không traversal, không ký tự điều khiển, không khoảng trắng đầu/cuối, tối
  đa 255 byte, tên có ngày-giờ camera hợp lệ.
- Danh sách và tải clip Thẻ SD giờ chấp nhận tên không có phần mở rộng hoặc có
  phần mở rộng bất kỳ (`.hat`, `.HAT`, `.mp4`, …) mà vẫn giữ đúng tên camera yêu
  cầu khi gọi SDK.
- Cloud, live, PTZ, FaceID, license, custom component giữ nguyên.

## 0.12.1 - 2026-10-04

- Sửa lỗi worker SD tự abort khi Python đóng pipeline (giữ stdin mở lúc đọc),
  khiến mọi danh sách SD báo `sd_worker_failed` dù camera trả dữ liệu hợp lệ.
- Không còn coi phản hồi IOCTRL độ dài 0 là lỗi; danh sách SD kết thúc đúng khi
  gặp `}` kể cả khi có CRLF/khoảng trắng/NUL phía sau.
- Giữ nguyên mã chẩn đoán an toàn (kết quả SDK, IOCTRL, mã trả về tiến trình) và
  báo tiếng Việt cụ thể thay vì gom hết về `sd_worker_failed`.
- Cloud, PTZ, live, FaceID, license và custom component giữ nguyên.

## 0.12.0 - 2026-10-03

- Tách **Ghi hình** thành hai nguồn: **Cloud** (mặc định, giữ nguyên) và
  **Thẻ SD** đọc trực tiếp qua P2P. Chọn camera để đọc thẻ; camera cần online.
- Clip thẻ SD hiển thị ngày/giờ camera, có nút phát và **Tải clip** như cloud;
  tệp tải về là `.mp4` chỉ video, tên bắt đầu `HANET-SD-`.
- Nếu camera/SDK không trả đủ mốc kết thúc hoặc thời lượng clip, add-on báo rõ
  mã lỗi tiếng Việt (ví dụ chưa xác minh được thời lượng) thay vì trả clip dở.
- Giới hạn an toàn: clip SD tối đa 600 giây, huỷ tải khi đóng hộp thoại, không
  lưu tệp tạm và không đổi luồng cloud.

## 0.11.0 - 2026-10-03

- Nâng cấp toàn diện giao diện add-on: một bộ CSS duy nhất, sidebar chức năng
  trên desktop và thanh dưới trên mobile, nút/ô nhập cao 44px, thẻ cùng nhịp và
  bảng chấm công cuộn ngang có cột ghim.
- Giữ nguyên toàn bộ chức năng: camera, sự kiện, ghi hình, tải clip, FaceID,
  phòng ban, biển số, chấm công, RTSP, license và console API.
- Giữ nội dung đang nhập và tiêu điểm khi realtime cập nhật; phản hồi cũ không
  còn ghi đè hộp thoại đã đóng hoặc form vừa mở lại.
- Đóng hộp thoại sẽ dừng video và hủy tải clip đang chờ; phiên hết hạn hoặc
  license mất hiệu lực đóng mọi hộp thoại.
- Sửa lỗi hiển thị: trạng thái tải không còn làm nhảy bố cục, nút phụ có nền rê
  rõ hơn, license không còn kẹt trạng thái "đang kiểm tra".
- Không thay đổi backend, API, payload, license hay custom component.

## 0.10.7 - 2026-10-02

- Thêm nút **Tải clip** dưới trình phát ghi hình, dùng chung cho clip mở từ sự kiện.
- Tải tệp `.mp4` với tên an toàn gồm camera và thời gian.
- Giữ nguyên xác thực/license qua gateway; hiển thị trạng thái bận và thông báo
  lỗi để thử lại.
- Không thay đổi luồng phát video.

## 0.10.6 - 2026-10-01

- Chặn thao tác khi thân request JSON hỏng: trả 400 thay vì tự bỏ phòng ban.
- Giới hạn tổng dung lượng multipart (16 MiB, tối đa 64 part) để không lách
  giới hạn bằng nhiều part nhỏ.
- WebSocket đóng khi session giao diện bị thu hồi hoặc hết hạn.
- Không replay sự kiện cũ khi lịch sử vượt ngưỡng dedup; giữ đúng loại sự kiện
  và không rò dữ liệu tài khoản HANET cũ.
- Xác minh lại chữ ký/binding cache license khi nạp offline và bắt `InvalidTag`.
- Ổn định pipeline media: drain stderr, dọn phiên an toàn, timeout khung hình,
  tự thử H264/HEVC.
- Giữ nguyên giao diện, FaceID, phòng ban, clip, P2P và custom component.

## 0.10.5 - 2026-08-28

- Không chặn giao diện khi license lifetime đã được xác minh trước đó nhưng
  cache đang ở chế độ offline; xác minh License Center tiếp tục chạy nền trong
  giới hạn offline grace 72 giờ.
- Giữ đúng license đã ký trong cache và chỉ yêu cầu kích hoạt lại khi key hết hạn,
  bị thu hồi hoặc vượt thời gian offline grace.
- Tăng thời gian chờ readback RTSP cho camera đồng bộ chậm; nếu HANET đã nhận
  mutation nhưng chưa trả cấu hình mới, add-on giữ credential vừa nhập ở trạng
  thái `pending_verification` thay vì xóa và báo lỗi giả.
- Giữ nguyên FaceID, phòng ban, clip, P2P, đăng nhập HANET và custom component.

## 0.10.4 - 2026-08-28

- Sửa luồng lưu RTSP: chỉ gửi các trường thay đổi, không bật/tắt RTSP ngoài ý
  muốn khi đổi credential và không gửi mutation rỗng.
- Giữ payload `device/set-user-config` tương thích APK Android `4.1.21`; readback
  password dạng `********` được xử lý đúng sau khi server đã nhận mutation.
- License key đã lưu dùng cache hợp lệ ngay khi mở add-on; xác minh online chạy nền
  và không hiện form nhập key trong thời gian chờ xác minh tạm thời.

## 0.10.3 - 2026-08-28

- Sửa lỗi `device/set-user-config` gửi sai content type khiến camera trả HTTP 200
  nhưng không lưu username/password RTSP; request giờ khớp APK Android 4.1.21:
  `application/x-www-form-urlencoded`, `device_id` và `config` JSON string.
- Không còn chấp nhận password bị che như bằng chứng read-after-write; URL chỉ được
  cập nhật khi cloud trả lại đúng credential, tránh báo thành công giả.
- Nếu camera không xác nhận thay đổi, add-on xóa credential cache cũ và giao diện
  tự tải lại cấu hình cloud thực tế, không giữ username/password hoặc URL vừa nhập.
- Giữ nguyên RTSP enable, P2P, FaceID, phòng ban, clip, license, HANET login và
  custom component.

## 0.10.2 - 2026-08-28

- Add per-camera RTSP username/password editing using the exact Android 4.1.21
  `device/set-user-config` JSON-string payload and read-after-write verification.
- Show the complete legacy camera URL with percent-encoded credentials and a Copy
  button for NVR/DVR setup, plus explicit LAN/VLAN and TCP port 554 guidance.
- Add authenticated GET/PUT RTSP endpoints while preserving the legacy
  `{ "enabled": true }` toggle response and the existing HANET P2P live transport.
- Keep RTSP credentials outside public device state; redact camelCase, nested and
  JSON-encoded RTSP secrets/URLs from snapshots, WebSocket and generic APIs.
- Abort in-flight RTSP requests when the camera dialog closes so sensitive URLs do
  not repopulate the browser cache after the user leaves the screen.
- Leave FaceID, departments, recordings, licensing, HANET login and the custom
  component unchanged.

## 0.10.1 - 2026-08-28

- Bắt buộc License Key trước khi mở dashboard hoặc sử dụng API nghiệp vụ; bỏ các
  option người dùng có thể dùng để tắt enforcement hoặc đổi portal production.
- Thêm activation gate toàn màn hình với link `/activate` tự gắn installation ID,
  public key, `client_type=addon` và phiên bản add-on.
- Tự mở License Center khi installation chưa có key; hỗ trợ copy ID, dán key,
  kiểm tra lại và tự quay về gate khi license hết hạn, bị khóa hoặc bị thu hồi.
- Giữ nguyên xác minh chữ ký Ed25519, proof-of-possession, mã hóa key local,
  cache offline 72 giờ và khả năng dùng chung một key cho addon/custom component.
- Không thay đổi luồng camera, P2P, FaceID, phòng ban, clip, HANET login hoặc
  custom component.

## 0.10.0 - 2026-08-24

- Phân tích lại XAPK HANET Connect Android `4.1.21` build `770` và đối chiếu
  trực tiếp contract FaceID, phòng ban, video, sự kiện và chấm công.
- Ưu tiên payload snake_case đúng app: xóa `person_id` dạng chuỗi; tạo FaceID
  multipart đầy đủ; update dùng `department_id` int64; membership dùng
  `department_id` + `person_ids` CSV.
- Giữ fallback có giới hạn cho tenant trả `expected string/int64`, binder lỗi,
  thiếu field hoặc 404; form-urlencoded chỉ chạy sau payload 4.1.21 và mọi
  mutation vẫn được đọc lại cloud để xác nhận/rollback.
- Sửa fallback không chạy khi HANET trả HTTP 500 kèm `returnMessage`, ưu tiên
  `person.person_id` trong row membership lồng nhau và không báo lỗi giả sau khi
  create FaceID thành công nhưng response không có mã người.
- Đổi phòng có đủ profile sẽ thử `person/update` đúng APK trước, xác minh phòng
  mới và phòng cũ rồi mới dùng membership; thêm endpoint nâng cao
  `device_set_alert` và sửa route đăng ký thành `/auth/register` theo AOT.
- Sửa parser clip lồng nhau kế thừa `event_id`/`timestamp` group cha, bỏ `count`
  khỏi tổng phân trang và không mặc định ghi đè `type`/`sex` khi client cũ bỏ
  trống.
- Thêm gửi yêu cầu **Xuất báo cáo chấm công** theo `place_id`, `day_from`,
  `day_to`, `export_type`; catalog nâng lên 102 endpoint.
- Bổ sung regression test cho envelope lỗi HTTP, ID membership lồng nhau, profile
  update, create không trả ID và schema `device_set_alert`.
- Không thay đổi custom component, camera/P2P, Ingress, đăng nhập HANET hoặc
  License Center; `license_required` tiếp tục mặc định `false`.

## 0.9.9 - 2026-08-24

- Sửa thêm Face nhân viên/khách có chọn phòng ban trên tenant trả
  `This field is required` dù ID đã gửi dạng chuỗi.
- Sửa đổi phòng ban cho FaceID trên tenant trả
  `Invalid type: expected string but got number` ở API JSON nội bộ.
- Sau các fallback JSON cũ, gateway tự chuyển sang API form-urlencoded dùng
  `token`, `departmentID` và `personIDs/personID`, thử cả route V4 và route
  tương thích cùng host.
- Đọc membership qua form API có phân trang tối đa 50 người/trang rồi vẫn giữ
  read-after-write, nên không báo thành công giả và không thay đổi custom component.

## 0.9.8 - 2026-08-24

- Sửa xóa FaceID khi route mobile `/business/person/delete` trả 404: ưu tiên
  `personID`, thử cả chuỗi/số, sau đó fallback form-urlencoded tới endpoint
  `/person/removePersonByID` hoặc `/person/remove` trên cùng HANET host.
- Không còn ép mọi `departmentID`, `personID` và `placeID` chuỗi thành JSON number;
  từng mutation giờ thử cả kiểu số và chuỗi theo đúng lỗi schema cloud trả về.
- Sửa tạo phòng ban, đổi phòng ban và thêm Face nhân viên/khách có chọn phòng ban
  trên tenant báo `Invalid type: expected string but got number`.
- Giữ xác minh read-after-write để chỉ báo thành công khi FaceID hoặc membership
  thực sự thay đổi trên cloud.

## 0.9.7 - 2026-08-24

- Mở giao diện trực tiếp qua Home Assistant Ingress, không còn yêu cầu mật khẩu
  dashboard riêng; dữ liệu khóa cũ cũng được tự chuyển sang trạng thái tắt.
- Sửa lỗi `Invalid type: expected int64 but got string` khi cập nhật FaceID và
  membership phòng ban bằng payload numeric cùng fallback schema có kiểm chứng.
- Cho phép khách và nhân viên cùng tạo, chọn, đổi hoặc bỏ phòng ban; CRUD phòng
  ban dùng payload tối thiểu `placeID`/`id` trước khi thử biến thể mobile cũ.
- Nút **Xem clip cùng ngày** ưu tiên `event_id`, fallback theo camera/thời gian và
  tự tua video tới thời điểm xảy ra sự kiện.

## 0.9.6 - 2026-08-24

- Thêm License Center HANET tự động: trial 1 ngày, PayOS QR, webhook đối soát,
  cấp key tự động, dashboard khách hàng và admin lifecycle.
- Add-on tạo installation identity Ed25519 riêng, proof-of-possession mỗi lần
  verify, cache offline 72 giờ và lưu key local bằng AES-GCM.
- Mặc định `license_required: false` để rollout không làm gián đoạn gateway;
  có thể bật enforcement sau khi đã cấu hình portal.
- Giữ license cũ còn hiệu lực nếu người dùng thử nhập một key thay thế không hợp
  lệ; bổ sung option/translation và tài liệu rollout production.

## 0.9.5 - 2026-08-23

- Sửa xóa FaceID khi HANET trả HTTP 200 nhưng `returnCode` báo lỗi; gateway tiếp
  tục thử payload khác và chỉ xác nhận khi FaceID biến mất khỏi danh sách cloud.
- Ưu tiên `personID` hơn `id` chung, bổ sung `faceID`, UUID và các biến thể
  singular/plural để tương thích nhiều tenant mobile API.
- Sửa đổi phòng ban bằng schema chính thức `departmentID`, `personIDs` và
  `personID`; chấp nhận cloud cập nhật membership trễ trước khi thử fallback.
- Thêm menu chọn phòng ban trực tiếp trên từng thẻ nhân viên trong danh sách.
- Audit tài liệu Developer API chính thức: giữ catalog mobile hiện tại, chưa trộn
  endpoint Partner API khác host/auth; ưu tiên tiếp theo là lọc chấm công theo
  người/thời gian và thao tác phòng ban hàng loạt.

## 0.9.4 - 2026-08-23

- Sửa lỗi Face ID bị mất phòng ban sau khi thêm hoặc cập nhật.
- Đồng bộ membership qua `department/list-person`, `department/add-person` và
  `department/remove-person`, có fallback payload cho các phiên bản HANET khác nhau.
- Đọc ngược membership khi tải Face ID để phòng ban hiển thị đúng dù
  `person/list` không trả metadata tổ chức.
- Cho phép bỏ phòng ban khỏi nhân viên và thêm route
  `PUT /api/people/{id}/department` cho automation.
- Audit catalog 100 endpoint; ghi nhận CRUD biển số và thống kê chấm công nâng cao
  là ưu tiên tiếp theo vì schema mutation chưa được xác minh trên thiết bị thật.

## 0.9.3 - 2026-08-22

- Rotate the built-in dashboard password hash without exposing the password in
  the UI, source documentation or regression tests.
- Migrate both previous built-in hash records to the new record and re-enable
  the dashboard lock while preserving custom passwords and saved lock state.
- Refresh the Ingress dashboard with a brighter, smoother Liquid Glass visual
  system and accessible light color contrast.

## 0.9.2 - 2026-08-22

- Require the built-in dashboard password on first use, then allow the
  authenticated user to change it or persistently disable/re-enable the lock.

## 0.9.1 - 2026-08-22

- Split employee FaceID and visitor FaceID into independent identity tabs.
- Fix FaceID deletion with compatible identifier payload fallbacks and a
  dedicated local delete route.
- Accept JPEG, PNG, WebP, GIF, BMP, TIFF, HEIC, HEIF and AVIF uploads, converting
  non-JPEG/PNG images to cloud-compatible JPEG through bundled FFmpeg.
- Fix close and cancel controls in dialogs containing required fields.

## 0.9.0 - 2026-07-29

- Add a separate dashboard password lock without coupling it to HANET Cloud or
  the custom integration.
- Store the built-in password as a PBKDF2-SHA256 hash and persist custom hashes
  in `/data/ui_auth.json` with owner-only permissions.
- Add 12-hour `HttpOnly` sessions, password rotation, logout and temporary
  lockout after repeated failed attempts.
- Require a minimum of four characters for replacement dashboard passwords.
- Redesign the Ingress dashboard with an Aurora/Glass visual system, responsive
  metric cards, a dedicated unlock screen and a security settings panel.
- Stop accepting webhook secrets in query strings so they cannot enter access
  logs; the `X-HANET-Webhook-Secret` header is now required.
- Bind persisted HANET refresh tokens to the configured username so switching
  add-on accounts cannot silently continue the previous cloud session.
- Expand Vietnamese installation, usage, feature, security, API and
  troubleshooting documentation.

## 0.8.0

- Bundle the multi-architecture TUTK runtime in the custom component so Home
  Assistant opens camera P2P video directly without an add-on URL or media key.
- Bundle Alpine's per-architecture gcompat runtime for the isolated custom P2P
  worker, allowing the glibc TUTK SDK to load inside Home Assistant Core's musl
  container without changing or preloading the main Home Assistant process.
- Implement the APK's native PTZ protocol using IOCTRL `4097` and the exact
  direction codes, with a reusable control session and an automatic stop guard.
- Prefer native P2P PTZ in both packages while retaining cloud command fallbacks
  for cameras or accounts that do not expose P2P credentials.
- Verify every camera setting mutation by reading it back from HANET before the
  UI reports success; failed or ignored changes now return a useful error.
- Synchronize camera status/settings and cloud event history every five seconds
  in the add-on when HANET's SSE route is unavailable, and update open setting
  panels from WebSocket state.
- Simplify custom component setup to its own HANET username/password and polling
  interval, with automatic migration away from the retired add-on media proxy.

## 0.7.0

- Fix PTZ with the mobile app's `start_ptz`/`stop_ptz` command lifecycle,
  press-and-hold controls and a legacy firmware fallback.
- Let Home Assistant Core reach P2P media through the internal port 9091 path;
  migrate old media URLs, expose bridge connectivity and keep optional key
  validation for external URLs.
- Add familiar/stranger detection entities, recognition timestamps, per-person
  FaceID images and richer Vietnamese event names.
- Turn discovered writable boolean and numeric camera settings into native
  Home Assistant controls while retaining every scalar diagnostic sensor.
- Replace the Ingress interface with a responsive camera operations dashboard
  and verify camera cards and PTZ controls at desktop and mobile sizes.

## 0.6.0

- Fix FaceID image upload by sending HANET's required multipart `file` field
  instead of the incompatible `image` field.
- Prefer a place containing cameras when creating or bulk-importing FaceIDs.
- Make the Home Assistant integration authenticate directly with HANET Cloud;
  the add-on URL and key are now optional and used only for P2P media.
- Expose all model-specific scalar settings as diagnostic sensors and add nested
  setting controls plus aliases for recording, detection, security and PTZ.
- Preserve online state and placement while merging partial device-detail
  responses.

## 0.5.0

- Discover owned and shared places through both HANET mobile APIs and the
  authenticated HANET Connect web inventory; camera IDs are no longer required.
- Expose complete employee and visitor FaceID collections, per-person recognition
  sensors, event entities and latest-event image entities in Home Assistant.
- Add Vietnamese entity/action translations plus account, hardware, storage,
  network and recognition sensors.
- Add FaceID create, update, delete and bulk-import actions, with local image path
  validation, and add employee/department management to the Ingress interface.
- Add recording-history actions and reconnect the same MJPEG response when a
  transient P2P session ends.
- Improve desktop/mobile identity filters, quick event/clip review and responsive
  controls while keeping live playback only in the Home Assistant camera entity.

## 0.4.0

- Load and merge both HANET FaceID categories: employees (`type=0`) and visitors
  (`type=1`), instead of showing only the four default employee records.
- Map cloud tracking codes to employee, visitor, stranger, alarm and human events;
  retain the original type code and recognition state.
- Raise the daily event ceiling to 2,000 and add fast filters for date, camera,
  event type, source, search text and recording time period.
- Link event details to cloud clips from the same camera/day and link each clip
  back to its matching event list.
- Remove live viewing from the add-on UI while preserving the P2P/MJPEG gateway
  endpoint used by the Home Assistant camera entity.
- Add per-camera Home Assistant sensors for latest event, latest person and event
  type, including event image, time, place and recognition attributes.

## 0.3.1

- Fix the modern TUTK Linux client output structure used by Home Assistant add-on
  hosts; the old undersized structure could corrupt memory before video arrived.
- Share one native P2P/FFmpeg pipeline per camera across Ingress, Home Assistant
  camera entities and additional browser tabs instead of competing for sessions.
- Keep an idle stream briefly for quick reconnects and retry once with fresh cloud
  credentials when the initial P2P handshake or first frame fails.
- Serve active frames or cloud event images to snapshot polling without opening a
  second P2P session that interrupts live playback.
- Increase the Home Assistant MJPEG proxy read tolerance and explicitly close its
  upstream response when a viewer leaves.

## 0.3.0

- Stream remote HANET cameras through their cloud-issued TUTK P2P session; the
  gateway no longer requires Home Assistant and the camera to share a LAN.
- Add isolated native P2P workers for `amd64`, `aarch64` and `armv7`, HEVC
  keyframe synchronization, FFmpeg MJPEG conversion and clean session shutdown.
- Serialize video sessions per camera so thumbnail requests cannot interrupt live
  playback, while different cameras can still connect in parallel.
- Add a clear per-camera RTSP switch backed by HANET Cloud. RTSP is a firmware
  option and is not used as the gateway's live transport.
- Replace the raw dashboard with focused Camera, Events, Recordings, Identity and
  Settings workspaces, responsive navigation and local Lucide icons.
- Show detection images, playable cloud recordings, Face ID cards, attendance,
  PTZ controls and model-specific settings without exposing raw JSON by default.
- Move the add-on image to glibc-based Debian for the native runtime and fix the
  container healthcheck without adding another system utility.

## 0.2.0

- Replace raw response tables with task-focused camera, event, Face ID, recording,
  license plate and attendance views.
- Load cloud event history with the required case-sensitive `Day` field and display
  HANET detection images through a restricted media proxy.
- Fix truncated image/video responses and avoid sending API Bearer tokens to HANET
  static object-storage hosts.
- Add cloud recording thumbnails and playable MP4 clips for each camera and day.
- Add an FFmpeg RTSP-to-MJPEG bridge with recent-event snapshot fallback.
- Fix the mobile API schemas for device settings and user notification settings.
- Preserve device settings between polls and load hardware/user settings together.
- Normalize webhook, SSE, Face ID, plate and attendance records for readable UI cards.
- Proxy MJPEG through the companion integration without exposing the gateway key in
  a stream URL.

## 0.1.3

- Recover cloud places omitted by `place/list` from optional camera IDs.
- Load every device in a recovered place after resolving its numeric `place_id`.
- Recognize the mobile API's `is_active` field as the camera online state.

## 0.1.2

- Use the verified `POST /stream/checkin` SSE endpoint with numeric `place_ids`.
- Ignore SSE heartbeat events and stop retrying the nonexistent `/event-stream` route.
- Show an explicit gateway notice when HANET Cloud returns zero devices.

## 0.1.1

- Preserve string IDs in Home Assistant while sending numeric database IDs to HANET as `int64`.
- Use the working profile endpoint for account details.
- Change the gateway, Ingress and integration port to `9091`.

## 0.1.0

- Initial HANET Connect 4.1.10 API catalog.
- Ingress dashboard, persistent token refresh and event stream bridge.
- Device settings, commands, media, FaceID, LPR, attendance and raw API access.
