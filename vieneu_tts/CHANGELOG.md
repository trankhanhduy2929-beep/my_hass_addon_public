# Changelog

## 0.1.7 - 2027-01-01

- Sửa hướng dẫn kết nối Wyoming trong trang ingress, README và mục xử lý sự cố:
  dùng **Tên máy chủ** hiển thị ở tab **Thông tin** của add-on (dạng
  `<mã>-vieneu-tts`, ví dụ `011a0c26-vieneu-tts`) hoặc IP của Home Assistant,
  port `10400`. Bỏ hướng dẫn `local-vieneu_tts` vì Supervisor không cấp hostname
  đó cho add-on cài từ repository GitHub.
## 0.1.6 - 2026-12-17

- **Khởi động nhanh, không phụ thuộc mạng khi đã có cache**: bọc
  `huggingface_hub.hf_hub_download` để ưu tiên đọc cache trong `/data/hf`
  (`local_files_only=True`) trước, chỉ gọi mạng khi file chưa có. Các lần khởi
  động lại không còn hàng chục request HEAD tới Hugging Face (trước đây tốn
  3–30 giây tuỳ mạng, DNS lỗi là chờ lâu); lần đầu tải model hoặc graph clone
  còn thiếu vẫn tải online bình thường.
- **Thu clip mẫu trực tiếp trong trang ingress**: nút **Bắt đầu thu / Dừng thu**
  dùng micro trình duyệt (WebAudio), tối đa 8 giây, tự chuyển thành WAV mono
  16-bit, nghe lại trước khi tạo giọng. Không cần chuẩn bị file trước. Cần mở
  Home Assistant qua HTTPS (hoặc localhost) để trình duyệt cho phép dùng micro;
  vẫn giữ cách tải file WAV/MP3/FLAC/OGG như cũ.
- README bổ sung hướng dẫn thu micro và cơ chế cache khi khởi động.
## 0.1.5 - 2026-12-17

- Thêm hàng nút **Chèn cảm xúc** trong trang ingress: `[cười]`, `[thở dài]`,
  `[hắng giọng]`, `[ừm]`, `[shh]`; bấm để chèn đúng vị trí con trỏ trong ô văn
  bản.
- Hỗ trợ thêm `[ừm]` (còn nhận `[um]`) và `[shh]` (nhận `[sh]`, `[shhh]`):
  model v3 Turbo chỉ có token cảm xúc cho `[cười]`, `[thở dài]`, `[hắng giọng]`,
  nên add-on đổi `[ừm]` → đọc tiếng “ừm” và `[shh]` → đọc tiếng “suỵt” trước khi
  phonemize (tránh bị đọc thành “s-h-h”).
- README bổ sung mục tag cảm xúc và lưu ý đâu là token cảm xúc thật của model,
  đâu là âm thanh đọc thay thế.
- Thêm option `speed` (0.5–2.0, mặc định 1.0) chỉnh tốc độ đọc: v3 Nano dùng
  tham số `speed` gốc của SDK; v3 Turbo áp dụng time-stretch WSOLA giữ nguyên
  cao độ sau khi sinh (khi `speed` khác 1.0, câu được sinh xong rồi mới phát).
- Trang ingress có thanh trượt **Tốc độ đọc** để nghe thử; Home Assistant dùng
  option `speed` của add-on.
## 0.1.4 - 2026-12-17

- Khớp tên giọng mặc định/giọng yêu cầu không phân biệt hoa-thường, khoảng trắng
  thừa và chuẩn hoá Unicode NFC (ví dụ `Hamy` khớp giọng clone `hamy`), tránh việc
  option `voice` không khớp tên giọng clone rồi âm thầm quay về giọng cũ.
- Trang ingress hiển thị giọng mặc định đang áp dụng (`mặc định: <tên>`) trong
  dòng trạng thái để kiểm tra nhanh, và ghi chú cách đổi giọng trong HA Assist
  pipeline / xoá cache TTS HA.
- README thêm mục hướng dẫn đổi giọng mặc định trong Home Assistant (pipeline
  `tts_voice`, `options.voice` trong `tts.speak` và action `tts.clear_cache`).
## 0.1.3 - 2026-12-17

- Thêm `backup_exclude` cho `hf/*` và `tmp/*`: backup Home Assistant không còn
  kéo theo cache model 0,6–1 GB; file giọng clone `custom_voices_<mode>.json`
  vẫn được backup.
- Thêm `watchdog` trỏ tới `/health` cổng 8099 để Supervisor tự khởi động lại
  add-on nếu tiến trình treo.
- Giảm log ồn: hạ logger `httpx2`, `httpcore2`, `huggingface_hub`, `filelock`
  xuống WARNING; log add-on chỉ còn các dòng cần thiết và cảnh báo lỗi mạng.
## 0.1.2 - 2026-12-17

- **Giảm RAM, đặc biệt sau khi nhân bản giọng**: trước đây các session ONNX chỉ
  dùng lúc clone (speaker encoder, denoiser, codec encoder và 3 graph clone của
  v3 Nano) được giữ lại vĩnh viễn, làm RSS tăng ~400–450 MB với v3 Turbo (từ
  ~1,33 GB lên ~1,77 GB) và ~110 MB với v3 Nano. Nay add-on chỉ tải/kiểm tra
  file graph lúc khởi động (`preload_clone`), tạo session clone có tắt memory
  arena khi cần, rồi giải phóng session + `gc.collect()` + `malloc_trim(0)` sau
  mỗi lần clone. Đo lại trên máy test: v3 Turbo ~1,24–1,29 GB ổn định (không
  còn tăng lên 1,77 GB); v3 Nano ~0,42–0,45 GB ổn định; RAM đỉnh lúc clone chỉ
  tăng tạm thời rồi trả lại.
- Bỏ session denoiser mà SDK nạp sẵn lúc load model (tiết kiệm ~90 MB RAM với
  v3 Turbo); denoiser được tạo lại từ file cache khi clone có bật khử ồn.
- Session clone dùng `enable_cpu_mem_arena=False`, `enable_mem_pattern=False`,
  tắt spinning và giới hạn cùng số luồng với model để giảm RAM/CPU lúc clone.
- UI gợi ý bỏ tick **Khử ồn** với clip sạch để clone nhanh hơn, tốn ít RAM hơn.
## 0.1.1 - 2026-12-17

- **Sửa lỗi “Tạo giọng bị lỗi” khi mất DNS/mạng tới Hugging Face**: trước đây
  `speaker_encoder.onnx` (và các graph clone của v3 Nano) chỉ được tải ở lần
  nhân bản giọng đầu tiên; nếu mạng/DNS lúc đó lỗi, request treo nhiều phút rồi
  thất bại. Nay add-on tải trước và giữ sẵn session nhân bản giọng khi khởi
  động (`preload_clone: true`), nên thao tác tạo giọng không còn cần mạng.
- Thêm option `preload_clone` (mặc định `true`) để tắt tải trước nếu muốn tiết
  kiệm RAM/dung lượng.
- Ghi log bắt đầu/kết thúc mỗi lần tạo giọng; lỗi mạng Hugging Face trả về
  HTTP 503 với thông báo tiếng Việt rõ ràng thay vì treo hoặc lỗi 500 chung.
- UI hiển thị cảnh báo khi chưa tải trước được dữ liệu nhân bản giọng và giới
  hạn thời gian chờ tạo giọng 3 phút.
## 0.1.0 - 2026-12-17

- Bản đầu tiên: add-on **VieNeu Vietnamese TTS** dùng VieNeu-TTS v3 chạy CPU
  bằng ONNX Runtime (không cần GPU/PyTorch).
- Wyoming TTS server cổng `10400` cho tích hợp Wyoming có sẵn của Home Assistant:
  `Describe`, `Synthesize`, stream theo câu `SynthesizeStart`/`SynthesizeChunk`/
  `SynthesizeStop`/`SynthesizeStopped`, trả PCM 16-bit mono 48 kHz (v3 Turbo)
  hoặc 24 kHz (v3 Nano).
- Options: `mode` (`v3turbo`/`v3nano`), `precision` (`fp32`/`int8`), `voice`,
  `threads`, `download_on_start`.
- Ingress UI cổng `8099`: xem trạng thái, đọc thử và tải WAV, nhân bản giọng từ
  clip 3–8 giây (lưu trong `/data/custom_voices_<mode>.json`, còn sau restart,
  xoá được).
- Pin `tokenizers<1` trong image để tránh lỗi `Tokenizer.encode()` của
  tokenizers 1.0 với `vieneu==3.8.7`.
- Reset session clone của v3 Nano khi tải graph ONNX lỗi giữa chừng để lần clone
  sau chạy lại được.
