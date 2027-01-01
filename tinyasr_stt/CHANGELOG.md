# Changelog

## 0.1.0

- Add-on Home Assistant đầu tiên cho TinyASR tiếng Việt: Wyoming STT server (cổng 10300), trang ingress thử ghi âm/WAV (cổng 8099).
- Model `vi` + Silero VAD + `tinypar` tải từ Hugging Face, cache trong `/data/models`, áp dụng quy tắc phiên bản của TinyASR và dùng được offline sau lần tải đầu.
- Hỗ trợ `hotwords` và gợi ý `transcript_names`/`transcript_terms` từ Home Assistant.
- Image đa kiến trúc `amd64`, `aarch64`.
