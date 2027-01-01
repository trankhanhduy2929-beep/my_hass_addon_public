# VieNeu Vietnamese TTS cho Home Assistant

Add-on Home Assistant đọc văn bản tiếng Việt bằng VieNeu-TTS v3 chạy trên CPU.
Add-on mở Wyoming TTS server để tích hợp **Wyoming** có sẵn của Home Assistant
nhận vào, kèm trang ingress để thử giọng và nhân bản giọng từ clip mẫu.

- Model: VieNeu-TTS v3 Turbo (48 kHz, 25 giọng dựng sẵn) hoặc v3 Nano (24 kHz, 11 giọng)
- Chạy ONNX Runtime trên CPU, không cần GPU hay PyTorch
- Giao thức: Wyoming (cổng 10400) + web ingress (cổng 8099)
- Không cần custom component, không cần quyền Supervisor
- Kiến trúc image: `amd64`, `aarch64`

## Yêu cầu

- Home Assistant OS hoặc Supervised (cài dạng add-on).
- CPU: dùng mặc định `v3turbo` + `precision: fp32`. Với i5 gen 7, **không dùng
  `int8`**: int8 cần CPU có VNNI (Alder Lake trở lên); i5 gen 7 không có nên có
  thể méo tiếng. Nếu cần nhanh hơn, đổi `mode: v3nano` (chất lượng thấp hơn,
  yếu hơn rõ ở tiếng Anh / song ngữ).
- RAM trống: khoảng 1,25–1,3 GB cho `v3turbo fp32`; khoảng 0,42–0,45 GB cho
  `v3nano` (RSS ổn định đo trên máy test, chưa tính cache trang của kernel).
  Lúc clone giọng có khử ồn, RAM đỉnh tăng tạm thời (~1,7 GB với turbo, ~0,88 GB
  với nano) rồi trả lại ngay sau khi clone xong. Clip sạch và bỏ tick **Khử ồn**
  sẽ giảm đáng kể RAM đỉnh và thời gian clone.
- Mạng tới `huggingface.co` ở lần chạy đầu để tải model (xấp xỉ 0,6 GB cho
  `v3turbo`, 0,3 GB cho `v3nano`; thêm ~0,1 GB khi nhân bản giọng lần đầu). Sau
  đó add-on chạy offline.

## Cài đặt

Repo private là nguồn phát triển; add-on được build image và đồng bộ metadata
sang repo public sau khi CI chạy xong.

1. Trong Home Assistant: **Cài đặt → Add-ons → Add-on Store → ⋮ → Repositories**,
   thêm URL:

   ```text
   https://github.com/trankhanhduy2929-beep/my_hass_addon_public
   ```

2. Tải lại trang Add-on Store, cài **VieNeu Vietnamese TTS**, bấm **Start**, mở
   tab **Log** và chờ dòng `Model ready` / `Warm-up complete`. Lần đầu tải model
   có thể mất vài phút tùy tốc độ mạng.
3. Vào **Cài đặt → Thiết bị & dịch vụ → Thêm tích hợp → Wyoming**:
   - Host: tên máy chủ ghi ở mục **Tên máy chủ** trong tab **Thông tin** của
     add-on (dạng `<mã>-vieneu-tts`, ví dụ `011a0c26-vieneu-tts`)
   - Port: `10400`

   Không dùng `local-vieneu_tts`: add-on cài từ repository GitHub được Supervisor
   cấp hostname dạng `<mã kho>-vieneu-tts`, không phải `local-...` (chỉ add-on
   đặt thủ công trong thư mục `addons/` mới có dạng `local-vieneu-tts`). Nếu HA
   Core không phân giải được hostname, dùng IP của Home Assistant; cổng 10400 đã
   được map ra host.
4. Home Assistant tạo entity `tts.vieneu_tts`. Gọi thử:

   ```yaml
   action: tts.speak
   target:
     entity_id: tts.vieneu_tts
   data:
     media_player_entity_id: media_player.loa_phong_khach
     message: Xin chào, đã đến giờ uống nước.
     options:
       voice: Hải Đăng
   ```

   Trong **Assist**, chọn `tts.vieneu_tts` ở phần Text-to-speech của pipeline.

Mở panel **VieNeu TTS** (ingress) để thử giọng, tải WAV và nhân bản giọng.

## Options

| Option | Mặc định | Mô tả |
| --- | --- | --- |
| `mode` | `v3turbo` | `v3turbo` (48 kHz, 25 giọng, chất lượng tốt nhất) hoặc `v3nano` (24 kHz, 11 giọng, nhanh hơn trên CPU yếu). |
| `precision` | `fp32` | Chỉ dùng cho `v3turbo` trên CPU. `fp32` cho chất lượng tốt nhất. `int8` nhanh hơn nhưng cần CPU có VNNI (Alder Lake trở lên); tránh dùng trên i5 gen 7. |
| `voice` | `Hải Đăng` | Giọng mặc định khi Home Assistant không chỉ định. Tên không có trong mode đang chạy sẽ quay về giọng mặc định của mode (`Hải Đăng` cho turbo, `Minh Quân` cho nano). Có thể đặt tên giọng đã nhân bản. |
| `threads` | `0` | Số luồng intra-op của ONNX Runtime. `0` = tự động (một nửa số nhân CPU, tối đa 8). |
| `speed` | `1.0` | Tốc độ đọc, 0.5–2.0 (1.0 = bình thường). `v3turbo` co giãn thời gian giữ nguyên cao độ sau khi sinh; `v3nano` đổi thời lượng sinh trực tiếp. |
| `download_on_start` | `true` | Tải và làm nóng model ngay khi add-on khởi động. Tắt để tải ở request đầu tiên. |
| `preload_clone` | `true` | Tải sẵn file graph nhân bản giọng khi khởi động để tạo giọng không cần mạng. Không giữ thêm session trong RAM (session clone được tạo khi cần và giải phóng ngay sau mỗi lần clone). Tắt để tiết kiệm ~70/140 MB đĩa cache; khi đó lần tạo giọng đầu tiên sẽ tải graph từ Hugging Face. |

Sau khi đổi option, bấm **Restart** add-on (Supervisor không tự restart khi lưu
cấu hình).

### Đổi giọng mặc định trong Home Assistant

Option `voice` của add-on chỉ dùng khi Home Assistant **không gửi kèm giọng cụ
thể**. Home Assistant lưu giọng đã chọn trong Assist pipeline (`tts_voice`) và
gửi kèm mỗi request; ngoài ra HA cache audio theo `message + options + engine`:

1. Trong add-on: đặt `voice: hamy` (trùng tên giọng clone, không phân biệt
   hoa/thường), **Restart** add-on. Dòng trạng thái trang ingress hiển thị
   `mặc định: hamy` khi add-on đã nhận đúng.
2. Vào **Cài đặt → Trợ lý giọng nói (Voice assistants)** → mở pipeline đang
   dùng → phần **Text-to-speech / Voice** → chọn `hamy` (hoặc giọng mới) → Lưu.
3. Với automation gọi `tts.speak`: nếu có `options.voice: <giọng cũ>` thì đổi
   sang `hamy` hoặc bỏ hẳn `options.voice`.
4. Xoá cache TTS của HA để các câu cũ không phát lại giọng cũ: **Công cụ dành
   cho nhà phát triển → Hành động** chạy `tts.clear_cache` (hoặc xoá các file
   trong thư mục `tts` của thư mục cấu hình HA).

## Giọng dựng sẵn

- **v3 Turbo (25):** Adam bựa, Trúc Ly, Thiện Minh, Mai Anh, Hải Đăng, Thùy Dung,
  Thiền Tâm Đức, Ngọc Huyền, Quang Sơn, Ngọc Trân, Minh Đức, Phạm Tuyên,
  Thái Sơn, Xuân Vĩnh, Thanh Bình, Ngọc Linh, Đoan Trang, Thục Đoan,
  Minh Triết, Mỹ Duyên, Quỳnh Anh, Đức Trí, Kim Thanh, Adam, Quốc Tuấn.
- **v3 Nano (11):** Adam, Ái Hân, Mỹ Duyên, Đức Trí, Hữu Quân, Xuân Tiên, Mai Anh,
  Trúc Ly, Anh Khôi, Minh Quân, Mạnh Dũng.

### Tag cảm xúc

Chèn trực tiếp trong văn bản, hoặc bấm các nút **Chèn cảm xúc** dưới ô văn bản
trong trang ingress:

| Tag | Cách xử lý |
| --- | --- |
| `[cười]` | Token cảm xúc thật của model (emotion 1). |
| `[thở dài]` | Token cảm xúc thật của model (emotion 2). |
| `[hắng giọng]` | Token cảm xúc thật của model (emotion 3). |
| `[ừm]` (hoặc `[um]`) | Add-on đổi thành chữ “ừm” để model đọc thành tiếng; model chưa có token cảm xúc riêng cho tiếng này. |
| `[shh]` (hoặc `[sh]`, `[shhh]`) | Add-on đổi thành “suỵt” để model đọc tiếng suỵt; model chưa có token cảm xúc riêng cho tiếng này. |

Tag cảm xúc của model là tính năng thử nghiệm của VieNeu-TTS v3; giọng vẫn tự
nhiên và phụ thuộc giọng đang chọn.

## Nhân bản giọng nói

Trong panel ingress, mở mục **Nhân bản giọng nói**, nhập tên giọng và chọn clip
3–8 giây: tải file lên (WAV, MP3, FLAC, OGG; tối đa 20 MB) **hoặc bấm Bắt đầu
thu để thu trực tiếp từ micro** (tối đa 8 giây, tự chuyển thành WAV mono 16-bit,
nghe lại trước khi tạo giọng). Tick **Khử ồn cho clip** nếu clip có tạp âm. Clip
càng sạch và càng giống giọng đọc mong muốn thì kết quả càng tốt.

- Thu micro dùng WebAudio của trình duyệt; trình duyệt chỉ cho phép dùng micro khi
  Home Assistant mở qua **HTTPS** (hoặc localhost). Nếu đang vào HA bằng HTTP
  trong LAN, hãy dùng cách tải file hoặc bật HTTPS.

- Server gọi `add_voice()` của SDK: khử ồn, trích speaker embedding và reference
  codes, thêm giọng vào danh sách Wyoming ngay lập tức.
- Giọng nhân bản lưu trong `/data/custom_voices_<mode>.json` (nằm trong `/data`
  của add-on nên còn sau khi restart). Xoá bằng nút **Xoá** trong UI.
- File lưu theo từng mode: đổi `v3turbo` ↔ `v3nano` cần clone lại giọng đó cho
  mode mới.
- Với `preload_clone: true` (mặc định), file graph nhân bản giọng (khoảng
  70 MB cho turbo, 140 MB cho nano) được tải sẵn ngay khi khởi động, nên lúc
  tạo giọng không cần mạng và không phải chờ tải. Nếu lúc khởi động mạng/DNS
  lỗi, UI hiện cảnh báo và lần tạo giọng đầu tiên sẽ thử tải graph lại; thông
  báo lỗi mạng bằng tiếng Việt thay vì treo.
- Session ONNX dùng để clone được tạo khi cần, chạy xong được giải phóng ngay
  (kèm trả bộ nhớ về hệ điều hành) nên RAM không tăng dần sau mỗi lần clone.
  Với clip đã sạch, bỏ tick **Khử ồn cho clip** để clone nhanh hơn và giảm RAM
  đỉnh.
- Với `preload_clone: false`, lần clone đầu tiên mới tải graph ONNX (khoảng
  70 MB cho turbo, 140 MB cho nano) nên chậm hơn các lần sau.

## API nội bộ (qua ingress)

| Method | Path | Mô tả |
| --- | --- | --- |
| GET | `/` | Trang web thử giọng / nhân bản giọng |
| GET | `/status` | JSON trạng thái model và danh sách giọng |
| GET | `/health` | `{"ok": true, "status": ...}` |
| POST | `/synthesize` | JSON `{"text": "...", "voice": "...", "speed": 1.0}` (voice/speed tùy chọn) → trả file WAV |
| POST | `/clone` | JSON `{"name": "...", "audio_base64": "...", "filename": "...", "denoise": true}` |
| POST | `/remove_voice` | JSON `{"name": "..."}` |

Wyoming dùng cổng 10400: `Describe`, `Synthesize`, và stream
`SynthesizeStart`/`SynthesizeChunk`/`SynthesizeStop`/`SynthesizeStopped`. Server
trả PCM 16-bit mono (48 kHz với turbo, 24 kHz với nano). Các request tổng hợp
được xếp hàng và chạy lần lượt để không vượt RAM của máy CPU.

## Hiệu năng và RAM/CPU

Máy lab: i5-7500, 2 vCPU ảo, 3,8 GB RAM, Debian, Python 3.13, ONNX Runtime
1.32.0, model đã cache sẵn. Số liệu chỉ để tham khảo; CPU 4 nhân thật (i5-7500
desktop) chạy nhanh hơn.

| Chế độ | Load model (cache) | TTFA | RTF | RSS ổn định | RSS đỉnh lúc clone (có khử ồn) |
| --- | --- | --- | --- | --- | --- |
| v3turbo fp32 | 7–9 giây | 0,60–0,71 giây | 1,0–1,26 | ~1,25–1,29 GB | ~1,7 GB (tạm thời) |
| v3nano | 2,7–3,4 giây | bằng thời gian cả câu (không stream từng khung) | ~0,76 | ~0,42–0,45 GB | ~0,88 GB (tạm thời) |

- RAM ổn định không tăng sau khi clone: session clone được giải phóng ngay sau
  mỗi lần tạo giọng.
- Muốn giảm RAM mạnh nhất: đổi `mode: v3nano` (khoảng 0,45 GB thay vì 1,25 GB,
  đồng thời nhanh hơn trên CPU; đổi lại chất lượng thấp hơn, yếu tiếng Anh hơn).
- Giới hạn CPU: đặt `threads: 1` để mỗi lần tổng hợp chỉ dùng 1 nhân (chậm hơn
  khoảng 1,5–2 lần nhưng để CPU rảnh cho việc khác), hoặc `threads: 2`. Khi rảnh
  add-on không chạy tổng hợp nên CPU gần như bằng 0.
- Clip clone dài 3–5 giây và bỏ tick **Khử ồn** (nếu clip sạch) giúp clone nhanh
  hơn (~2,3 giây so với ~6,8 giây trên máy test) và giảm RAM đỉnh.

### Tốc độ đọc

- Đặt option `speed` (0.5–2.0, mặc định `1.0`) rồi **Restart** add-on để đổi tốc
  độ cho mọi lệnh TTS từ Home Assistant. Wyoming/HA không gửi tham số tốc độ
  theo từng request nên option này là mức dùng chung.
- Thanh trượt **Tốc độ đọc** trong trang ingress chỉ dùng để nghe thử; request
  thử gửi kèm `speed` nhưng không lưu vào options.
- `v3turbo`: sau khi sinh xong một câu, audio được co giãn thời gian bằng WSOLA
  (giữ nguyên cao độ giọng). Khi `speed` khác 1.0, câu đó sinh xong mới phát nên
  mất lợi thế stream từng khung; `speed: 1.0` giữ nguyên hành vi stream.
- `v3nano`: dùng trực tiếp tham số `speed` của model (đổi thời lượng sinh), vẫn
  stream theo từng câu.

**Khởi động nhanh, không cần mạng khi đã có cache:** add-on ưu tiên đọc file model
trong `/data/hf` trước (`local_files_only=True`), chỉ gọi Hugging Face khi thiếu
file. Lần đầu tải model (hoặc graph clone còn thiếu) vẫn tải online như bình
thường; các lần khởi động lại sau đó không gửi request HEAD kiểm tra metadata nên
không còn chờ 3–30 giây như trước và không bị treo khi DNS lỗi.
`download_on_start: false` tránh phải chờ lúc khởi động.

- v3 Turbo stream từng khung nên phát được tiếng sớm trong khi vẫn đang sinh câu
  dài. Trên 2 vCPU ảo, RTF xấp xỉ 1 nghĩa là gần real-time.
- v3 Nano nhanh hơn nhưng `infer_stream` chỉ trả về từng câu hoàn chỉnh.

## Xử lý sự cố

- **Wyoming báo không kết nối được:** xem log add-on, tìm dòng
  `Wyoming TTS listening on 0.0.0.0:10400`. Kiểm tra host là **Tên máy chủ** ở
  tab **Thông tin** của add-on (ví dụ `011a0c26-vieneu-tts`), không dùng
  `local-vieneu_tts`; hoặc dùng IP của Home Assistant, port `10400`. Server trả
  lời `Describe` ngay khi model còn đang tải; request tổng hợp sẽ chờ đến khi
  model sẵn sàng.
- **Model không tải được:** thường do mạng tới Hugging Face. Xem log, kiểm tra
  mạng của Home Assistant rồi restart add-on hoặc bấm **Đọc thử** để thử lại.
- **Tiếng bị méo/rè:** kiểm tra `precision`; đổi về `fp32` nếu đang dùng `int8`
  trên CPU không có VNNI.
- **Chọn giọng không có trong mode:** add-on ghi cảnh báo và dùng giọng mặc định
  của mode đó.
- **Đã đổi giọng mặc định trong add-on nhưng HA vẫn đọc giọng cũ:** HA Assist
  pipeline đang lưu `tts_voice` cũ, automation còn `options.voice` cũ, hoặc HA
  đang trả audio từ cache TTS. Làm theo mục “Đổi giọng mặc định trong Home
  Assistant” ở trên (nhất là chạy `tts.clear_cache`).
- **Không thu được micro:** trình duyệt chỉ cấp micro cho trang HTTPS (hoặc
  localhost) và cần quyền micro; kiểm tra đang mở HA bằng HTTPS và cho phép quyền
  micro cho trang, hoặc dùng ô chọn file clip mẫu.
- **Tạo giọng báo lỗi mạng/DNS:** add-on cần `huggingface.co` một lần để tải
  graph nhân bản giọng (tự động khi khởi động nếu `preload_clone: true`). Nếu
  lúc đó DNS/mạng lỗi, UI cảnh báo; kiểm tra DNS của Home Assistant rồi bấm
  **Tạo giọng** lại (hoặc restart add-on). Add-on đã reset trạng thái clone của
  v3 Nano để lần sau chạy lại từ đầu.

## Bảo mật và quyền

- `config.yaml` không bật `hassio_api`, `homeassistant_api`, `host_network` hay
  `privileged`.
- Cache model (`/data/hf`) và thư mục tạm (`/data/tmp`) được loại khỏi backup
  Home Assistant để backup không phình thêm 0,6–1 GB; giọng clone trong
  `/data/custom_voices_<mode>.json` vẫn được backup.
- Watchdog gọi `/health` cổng 8099 để Supervisor tự restart nếu add-on treo.
- Trang ingress nằm sau lớp xác thực của Home Assistant.
- Cổng Wyoming 10400 không có xác thực, giống Piper; chỉ dùng trong mạng nội bộ,
  đừng forward ra Internet.
- Văn bản và clip xử lý cục bộ. Add-on tắt telemetry Hugging Face
  (`HF_HUB_DISABLE_TELEMETRY=1`). Lần chạy đầu vẫn cần gửi request HTTP tới
  `huggingface.co` để tải file model.
- VieNeu-TTS upstream dùng giấy phép Apache-2.0:
  <https://github.com/pnnbao97/VieNeu-TTS>.
