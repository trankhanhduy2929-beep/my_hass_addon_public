# Changelog

## 0.2.1

- Sửa hướng dẫn kết nối Wyoming và lỗi thường gặp: dùng tên máy chủ hiển thị ở mục **Tên máy chủ** trong tab **Thông tin** của add-on (dạng `<mã>-tinyasr-stt`, ví dụ `011a0c26-tinyasr-stt`) hoặc IP của Home Assistant; bỏ hướng dẫn `local-tinyasr_stt` vì Supervisor không cấp hostname này.

## 0.2.0

- Đổi cổng Wyoming từ `10300` sang `10500` (config add-on, server, trang ingress, tài liệu).
- Thêm **Ghi trực tiếp** trên trang ingress: thu micro, gửi PCM 16 kHz qua WebSocket `/api/live`, hiển thị chữ đang nhận dạng ngay khi nói (phần đã chốt đậm, phần tạm màu nhạt) và chốt kết quả khi bấm **Dừng ghi** hoặc chạm giới hạn 120 giây. Dùng `Session` streaming của TinyASR qua wrapper Rust.
- Vẫn giữ cách chọn tệp WAV để test.

## 0.1.0

- Add-on Home Assistant đầu tiên cho TinyASR tiếng Việt: Wyoming STT server (cổng 10300), trang ingress thử ghi âm/WAV (cổng 8099).
- Model `vi` + Silero VAD + `tinypar` tải từ Hugging Face, cache trong `/data/models`, áp dụng quy tắc phiên bản của TinyASR và dùng được offline sau lần tải đầu.
- Hỗ trợ `hotwords` và gợi ý `transcript_names`/`transcript_terms` từ Home Assistant.
- Image đa kiến trúc `amd64`, `aarch64`.
