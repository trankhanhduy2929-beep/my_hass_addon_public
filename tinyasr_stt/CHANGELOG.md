# Changelog

## 0.3.0

- **Gợi ý nhận dạng từ Home Assistant**: thêm `app/hass_context.py`, quyền `homeassistant_api: true`, option `hass_context` (mặc định bật). Add-on đọc tên khu vực và friendly name của entity qua `http://supervisor/core/api`, cache tối đa 160 tên, tự làm mới mỗi 10 phút (lỗi thử lại sau 60 giây), bỏ domain nhiều số liệu và ưu tiên domain điều khiển được. Danh sách gợi ý gộp theo thứ tự: tên/thuật ngữ Assist gửi kèm → `hotwords` → tên từ Home Assistant, giới hạn 64 cụm từ ưu tiên đúng theo context graph của TinyASR.
- **Cài model thủ công (offline)**: upload `vi.tzf`/`.gz`, `silero_vad.onnx`/`.gz`, `tinypar.tpar`/`.gz` trên trang ingress (`POST /api/models/upload`, tối đa 80 MiB). Add-on nạp thử bằng TinyASR để kiểm tra trước khi thay file, lưu cờ `manual` trong manifest để ưu tiên hơn Hugging Face, và có nút **Dùng lại model Hugging Face** (`POST /api/models/reset`).
- **Kiểm tra toàn vẹn và tiến độ tải**: manifest lưu `sha256` từng file, kiểm tra lại khi dùng cache; trạng thái tải (%, MiB, giải nén) hiển thị trên trang ingress.
- **Trang thử nâng cấp**: giao diện sáng/tối (theo hệ thống hoặc nút chuyển, lưu localStorage), mốc thời gian từng từ, nghe lại bản ghi (WAV dựng từ PCM đã gửi), tải transcript `.txt`, lịch sử 5 lần thử gần nhất, hiển thị nguồn model và số tên ngữ cảnh Home Assistant.
- Thêm test cho `HassContext`, merge phrases ưu tiên/giới hạn 64, cài model thủ công và kiểm tra SHA-256.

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
