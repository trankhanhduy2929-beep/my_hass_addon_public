# Changelog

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
