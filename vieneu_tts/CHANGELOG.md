# Changelog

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
