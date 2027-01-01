# TinyASR Vietnamese STT

Nhận dạng giọng nói tiếng Việt cục bộ bằng TinyASR (INT4 Zipformer, model `vi` khoảng 39,3 MiB), mở Wyoming STT server ở cổng `10500` và trang thử ghi trực tiếp/tệp WAV ở ingress.

## Cài đặt nhanh

1. Bấm **Start** và chờ log báo `TinyASR ready` (lần đầu tải model từ Hugging Face, khoảng 41 MiB).
2. **Cài đặt → Thiết bị & dịch vụ → Thêm tích hợp → Wyoming**: host là tên máy chủ ở mục **Tên máy chủ** trong tab **Thông tin** của add-on (dạng `<mã>-tinyasr-stt`, ví dụ `011a0c26-tinyasr-stt`), hoặc IP của Home Assistant; port `10500`. Không dùng `local-tinyasr_stt`.
3. Trong pipeline **Assist**, chọn engine `tinyasr` cho Speech-to-text.
4. Mở panel **TinyASR STT** để thử **Ghi trực tiếp** (chữ hiện dần khi nói), nghe lại, xem mốc thời gian từng từ, tải `.txt` hoặc chọn tệp WAV. Nút góc trên đổi giao diện sáng/tối; 5 lần thử gần nhất nằm trong **Lịch sử thử gần đây**.

## Options

- `language` (mặc định `vi`): mã ngôn ngữ TinyASR; chấp nhận `vi-VN` và tự khớp model `vi`.
- `beam_size` (mặc định `4`, từ 1 đến 8): beam của lượt giải mã full-context; `1` nhanh nhất.
- `threads` (mặc định `0`): số luồng CPU; `0` tự chọn theo fast cores, tối đa 8.
- `preload_model` (mặc định `true`): tải và nạp model khi khởi động; tắt để nạp ở request đầu.
- `hotwords` (mặc định rỗng): tên riêng/từ khóa gợi ý, mỗi dòng hoặc cách nhau bằng dấu phẩy, tối đa 200 cụm từ.
- `hass_context` (mặc định `true`): đọc tên khu vực và friendly name của entity từ Home Assistant Core (qua quyền `homeassistant_api`) để làm gợi ý nhận dạng; cache 10 phút, tối đa 64 cụm từ ưu tiên mỗi lần. Tắt nếu không muốn add-on đọc tên.
- `log_level` (mặc định `info`).

Đổi option xong cần **Restart** add-on.

## Model và cài offline

- Model lưu ở `/data/models`; `models/*` được loại khỏi backup và tải lại khi cần.
- Manifest lưu SHA-256 từng file; trang ingress hiển thị tiến độ tải % và giai đoạn giải nén.
- Khi không ra được `huggingface.co`: mở **Cài model thủ công (offline)** trong thẻ **Trạng thái model** (tự mở khi lỗi), chọn `vi.tzf`/`vi.tzf.gz` (bắt buộc), `silero_vad.onnx`/`.gz` (bắt buộc), `tinypar.tpar`/`.gz` (tùy chọn) rồi bấm **Tải lên và dùng**. Add-on nạp thử để kiểm tra trước khi thay model; tệp thủ công được ưu tiên hơn Hugging Face. Bấm **Dùng lại model Hugging Face** để quay lại bản tải online.
- Add-on dùng được offline sau lần tải model đầu tiên.

## Ghi chú

- Trang ingress có **Ghi trực tiếp** qua WebSocket: chữ hiện dần khi đang nói; bấm **Dừng ghi** để chốt kết quả. Cần mở Home Assistant qua HTTPS để trình duyệt cho phép dùng micro.
- Tích hợp Wyoming trả transcript sau khi kết thúc câu nói (không có partial).
- Giới hạn 120 giây mỗi lần nhận dạng/ghi trực tiếp; upload WAV tối đa 16 MiB, upload model thủ công tối đa 80 MiB.
- Lỗi thường gặp:
  - `Cannot fetch models.json`: kiểm tra DNS/mạng tới `huggingface.co`, bấm **Thử tải lại** hoặc dùng **Cài model thủ công (offline)**.
  - Wyoming không kết nối: dùng đúng tên máy chủ ở tab **Thông tin** của add-on (không dùng `local-tinyasr_stt`) hoặc IP của Home Assistant, kiểm tra cổng `10500`.
