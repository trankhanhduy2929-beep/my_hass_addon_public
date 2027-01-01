# TinyASR STT cho Home Assistant

Add-on Home Assistant nhận dạng giọng nói tiếng Việt ngay trên máy chạy Home Assistant bằng [TinyASR](https://github.com/dkaraush/tinyasr): model Zipformer lượng tử hóa INT4, file tiếng Việt `vi.tzf` khoảng 39,3 MiB. Add-on mở một Wyoming STT server ở cổng `10500` để tích hợp **Wyoming** có sẵn của Home Assistant dùng làm engine Speech-to-text cho Assist, kèm trang ingress để **ghi trực tiếp** (chữ hiện dần khi nói) hoặc tải tệp WAV để thử.

- Model tiếng Việt: `vi.tzf` (41.179.177 byte), Silero VAD, `tinypar` để ngắt câu/đoạn. Add-on tải từ Hugging Face `TelegramMessenger/TinyASR` ở lần chạy đầu, sau đó chạy offline.
- Suy luận trên CPU bằng thư viện Rust gốc của TinyASR (không cần GPU, PyTorch hay onnxruntime Python).
- Không cần custom component; chỉ xin quyền `homeassistant_api` để đọc tên entity/khu vực làm gợi ý nhận dạng (có thể tắt bằng option `hass_context`).
- Trang ingress có **Ghi trực tiếp** qua WebSocket: thu micro trong trình duyệt, gửi PCM 16 kHz lên add-on, hiển thị chữ đang nhận dạng ngay khi nói (phần đã chốt và phần tạm), bấm **Dừng ghi** để chốt kết quả; vẫn giữ tải tệp WAV. Kèm nghe lại bản ghi, mốc thời gian từng từ, tải transcript `.txt`, lịch sử 5 lần thử gần nhất và giao diện sáng/tối.
- **Cài model thủ công (offline)** ngay trên trang ingress (gửi `vi.tzf`/`.gz`, `silero_vad.onnx`/`.gz`, `tinypar.tpar`/`.gz`), xem tiến độ tải %, kiểm tra SHA-256 trong manifest và quay lại model Hugging Face bằng một nút.
- Gợi ý nhận dạng tự lấy tên thiết bị/khu vực từ Home Assistant Core (đọc qua Supervisor API, cache 10 phút, tự làm mới) kết hợp `hotwords` và tên/thuật ngữ Assist gửi kèm.
- Kiến trúc image: `amd64`, `aarch64`.
- Kết quả đo trên máy test 2 vCPU (không phải GPU): nạp model 0,31 s; 6,6 s audio tiếng Việt nhận dạng trong 0,86–0,99 s (khoảng 6,7–7,7 lần thời gian thực); RSS tiến trình khoảng 93 MB.

## Yêu cầu

- Home Assistant OS hoặc Supervised (chạy dạng add-on).
- Mạng tới `huggingface.co` ở lần chạy đầu để tải khoảng 41 MiB model (ASR, VAD, tinypar). Các lần sau không cần mạng.
- CPU 2 nhân trở lên; RAM trống khoảng 150 MB.

## Cài đặt

Repo private là nguồn phát triển; CI build image đa kiến trúc `ghcr.io/trankhanhduy2929-beep/tinyasr_stt` và đồng bộ metadata sang repo public sau khi build xong.

1. Trong Home Assistant: **Cài đặt → Add-ons → Add-on Store → ⋮ → Repositories**, thêm URL:

   ```text
   https://github.com/trankhanhduy2929-beep/my_hass_addon_public
   ```

2. Tải lại trang Add-on Store, cài **TinyASR Vietnamese STT**, bấm **Start**, mở tab **Log** và chờ dòng `TinyASR ready: model=vi ...`. Lần đầu add-on tải model; thời gian tùy tốc độ mạng.
3. Vào **Cài đặt → Thiết bị & dịch vụ → Thêm tích hợp → Wyoming**:
   - Host: tên máy chủ ghi ở mục **Tên máy chủ** trong tab **Thông tin** của add-on (dạng `<mã>-tinyasr-stt`, ví dụ `011a0c26-tinyasr-stt`)
   - Port: `10500`

   Không dùng `local-tinyasr_stt`: Supervisor không cấp hostname đó nên Home Assistant không phân giải được. Nếu không dùng được hostname (ví dụ DNS nội bộ khác), dùng IP của Home Assistant; cổng `10500` đã được map ra host.
4. Trong pipeline **Assist**, chọn engine `tinyasr` ở phần **Speech-to-text**.
5. Mở panel **TinyASR STT** (trang ingress) để ghi âm thử hoặc tải tệp WAV và xem kết quả, thời gian xử lý, trạng thái model.

Bạn cũng có thể gọi thẳng Wyoming server từ máy khác trong mạng LAN bằng `tcp://<IP-HA>:10500`.

## Options

| Option | Mặc định | Mô tả |
| --- | --- | --- |
| `language` | `vi` | Mã ngôn ngữ TinyASR. Dùng `vi` cho tiếng Việt; chấp nhận mã có vùng như `vi-VN` (tự khớp model `vi`). Đổi sang ngôn ngữ khác sẽ tải model tương ứng trong `models.json`. |
| `beam_size` | `4` | Độ rộng beam của lượt giải mã full-context, từ 1 đến 8. `4` là mặc định của TinyASR; `1` là tham lam, nhanh nhất. |
| `threads` | `0` | Số luồng CPU cho các bước tính toán nặng. `0` = tự động: số nhân hiệu năng cao (fast cores) nếu kernel công bố, tối đa 8. |
| `preload_model` | `true` | Tải và nạp model ngay khi add-on khởi động. Tắt để tải ở request nhận dạng đầu tiên. |
| `hotwords` | `""` | Tên riêng, tên thiết bị, địa danh cần gợi ý. Mỗi cụm từ một dòng hoặc cách nhau bằng dấu phẩy, tối đa 200 cụm từ, mỗi cụm tối đa 80 ký tự. |
| `hass_context` | `true` | Đọc tên entity và khu vực từ Home Assistant Core để làm gợi ý nhận dạng. Tắt nếu không muốn add-on đọc danh sách tên. |
| `log_level` | `info` | Mức log: `trace`, `debug`, `info`, `warning`, `error`. |

Sau khi đổi option, bấm **Restart** add-on (Supervisor không tự restart khi lưu cấu hình).

## Gợi ý nhận dạng (context biasing)

TinyASR hỗ trợ bias beam search theo danh sách từ/cụm từ (tối đa 64 cụm từ ưu tiên mỗi lần). Add-on gộp ba nguồn theo thứ tự ưu tiên:

1. `transcript_names` / `transcript_terms` mà Home Assistant gửi kèm sự kiện Wyoming `Transcribe`.
2. Option `hotwords` của add-on.
3. Tên khu vực (area) và tên entity (friendly name) đọc từ Home Assistant Core khi `hass_context: true` (mặc định).

Cách lấy tên từ Home Assistant: add-on gọi `GET http://supervisor/core/api/states` (qua quyền `homeassistant_api`, token `SUPERVISOR_TOKEN`) và render template `areas()` để lấy tên khu vực. Add-on bỏ qua các domain nhiều số liệu kỹ thuật (`sensor`, `binary_sensor`, `update`, `weather`, …), ưu tiên domain điều khiển được (`light`, `switch`, `climate`, `media_player`, `scene`, …), loại trùng và cache tối đa 160 tên. Dữ liệu tự làm mới mỗi 10 phút (lỗi thì thử lại sau 60 giây); lỗi mạng/API không làm gián đoạn nhận dạng. Trạng thái và số tên đã lấy hiển thị ở thẻ **Trạng thái model** trên trang ingress.

Ví dụ `hotwords`:

```yaml
hotwords: |-
  Hà Nội
  phòng khách
  công tắc đèn cầu thang
```

## Ghi trực tiếp trên trang ingress

1. Mở panel **TinyASR STT** (ingress) và bấm **Ghi trực tiếp**.
2. Cho phép trình duyệt dùng micro nếu được hỏi. Chữ bắt đầu hiện dần khi bạn nói: phần đã chốt màu đậm, phần đang suy luận màu nhạt kèm con trỏ.
3. Bấm **Dừng ghi** khi nói xong (hoặc để add-on tự dừng ở 120 giây). Add-on hoàn tất câu cuối, trả về transcript đầy đủ kèm thời lượng audio và ngôn ngữ.
4. Nghe lại bản ghi bằng trình phát ngay dưới transcript, mở **Mốc thời gian từng từ** để xem thời điểm từng từ, bấm **Sao chép** hoặc **Tải .txt**.
5. 5 kết quả gần nhất được lưu trong **Lịch sử thử gần đây** (localStorage của trình duyệt); bấm một dòng để xem lại, **Xóa lịch sử** để xoá.
6. Nút góc trên bên phải đổi giao diện sáng/tối; lần đầu trang tự theo cài đặt hệ thống. **Chọn tệp WAV** vẫn dùng để test với tệp có sẵn.

Luồng kỹ thuật: trình duyệt gửi PCM 16-bit 16 kHz mono qua WebSocket `GET /api/live`; server đẩy từng chunk 100 ms vào `Session` streaming của TinyASR (streaming pass + full-context re-decode) và trả các sự kiện `partial`/`final` dạng JSON. Micro trình duyệt chỉ hoạt động trên HTTPS (Home Assistant ingress dùng HTTPS) hoặc `http://localhost`; nếu mở bằng HTTP qua IP LAN, trình duyệt sẽ chặn micro.

## Model: tải, cache và cập nhật

- Thư mục lưu model: `/data/models` (gồm `vi.tzf`, `silero_vad.onnx`, `tinypar.tpar`, `manifest.json`, bản cache `models.json`).
- Danh sách model lấy từ `https://huggingface.co/TelegramMessenger/TinyASR/resolve/main/models.json`, cache 24 giờ. Add-on áp dụng đúng quy tắc phiên bản của TinyASR: với mỗi mã ngôn ngữ, chọn entry có `version` cao nhất nhưng không vượt quá `tinyasr_version()` của thư viện (hiện là 10); cùng `version` thì entry đứng trước thắng.
- File tải về được giải nén ra file tạm rồi `os.replace` để thay thế nguyên tử; model cũ vẫn dùng được cho tới khi model mới sẵn sàng. File không còn được tham chiếu sẽ bị xóa sau khi cập nhật.
- Mỗi file trong manifest lưu `sha256` và `size`. Khi dùng lại file đã cache, add-on kiểm tra SHA-256; nếu lệch sẽ tải lại. Trang ingress hiển thị tiến độ tải % (hoặc MiB nếu máy chủ không gửi `Content-Length`) và giai đoạn giải nén.
- Nếu mạng lỗi nhưng các file trong manifest còn đủ và đúng phiên bản, add-on dùng tiếp model đã cài.
- Nếu `tinyasr_load` báo lỗi với file đã tải, add-on xóa và tải lại một lần.
- Muốn buộc tải lại model: dừng add-on, xóa nội dung `/data/models`, rồi khởi động lại. Hoặc dùng nút **Thử tải lại** trên trang ingress khi model đang ở trạng thái lỗi.

### Cài model thủ công (offline)

Khi Home Assistant không ra được `huggingface.co` (hoặc muốn dùng bản model khác), mở **Cài model thủ công (offline)** trong thẻ **Trạng thái model** trên trang ingress (tự mở khi model ở trạng thái lỗi):

1. Chọn các tệp giữ đúng tên gốc: model nhận dạng `vi.tzf` (hoặc `vi.tzf.gz`, bắt buộc), `silero_vad.onnx` (hoặc `.onnx.gz`, bắt buộc), `tinypar.tpar` (hoặc `.tpar.gz`, tùy chọn). Tệp `.gz` được tự giải nén; tổng dung lượng tối đa 80 MiB.
2. Bấm **Tải lên và dùng**. Add-on lưu tạm, nạp thử bằng thư viện TinyASR để kiểm tra tệp hợp lệ, rồi mới thay file và nạp lại engine; tệp lỗi không ghi đè model đang chạy.
3. Tệp thủ công được đánh dấu `manual` trong manifest và được ưu tiên hơn Hugging Face cho vai trò đó (không cần mạng khi khởi động lại). Ô **Nguồn model** hiển thị `Thủ công`.
4. Bấm **Dùng lại model Hugging Face** để xóa các tệp thủ công và tải lại model theo `models.json` (cần mạng).

- `models/*` nằm trong `backup_exclude` để bản backup của add-on gọn; sau khi restore, add-on tải lại model ở lần chạy đầu.

## Kiến trúc và mã nguồn

```text
tinyasr_stt/
├── config.yaml              # metadata add-on, options/schema
├── Dockerfile               # 2 stage: Rust builder + Python 3.13 slim
├── requirements.txt         # wyoming, aiohttp, numpy, soxr
├── icon.png
├── rootfs/usr/bin/tinyasr_stt
├── translations/{vi,en}.yaml
├── app/
│   ├── server.py            # entrypoint, chạy Wyoming server + HTTP ingress
│   ├── config.py            # parse options, tự chọn số luồng
│   ├── model_store.py       # tải/giải nén/kiểm tra SHA-256, cài thủ công, tiến độ tải
│   ├── hass_context.py      # đọc tên entity/khu vực từ Home Assistant Core
│   ├── native.py            # ctypes gọi libtinyasr_stt.so (nhận dạng file + phiên live)
│   ├── engine_manager.py    # nạp/thay model, chọn ngôn ngữ, phiên live, thống kê
│   ├── wyoming_handler.py   # giao thức Wyoming STT
│   ├── http_api.py          # API ingress + WebSocket /api/live + upload model + trang thử
│   ├── audio_utils.py       # giải mã WAV PCM, resample 16 kHz
│   └── static/              # index.html, style.css, app.js, favicon.svg
├── wrapper/                 # crate Rust cdylib bọc API tinyasr
├── vendor/tinyasr/          # mã nguồn upstream (Apache-2.0), commit ghi trong UPSTREAM_COMMIT
└── tests/test_addon.py          # test resolver, option, WAV, manifest offline
```

- `wrapper/` biên dịch upstream TinyASR thành `libtinyasr_stt.so` với C ABI nhỏ: nạp model từ đĩa, đặt số luồng, liệt kê ngôn ngữ, nhận dạng một buffer PCM float32 16 kHz, và mở phiên streaming (`tinyasr_stt_session_new/push/finish/free`) trả JSON sự kiện. Model được giữ bằng `Arc` dùng chung cho các phiên; wrapper bắt panic ở biên FFI.
- `app/engine_manager.py` chạy nạp model, suy luận và các phiên live trên một worker thread duy nhất, nên nhiều request đồng thời không tranh CPU và RAM.
- Wyoming server dùng thư viện `wyoming` chính thức. Với mỗi câu lệnh, add-on nhận `Transcribe` (ngôn ngữ, tên/thuật ngữ gợi ý), các `AudioChunk` 16 kHz mono 16-bit (tự chuyển đổi nếu client gửi định dạng khác), rồi trả `Transcript` sau `AudioStop`. `Describe` trả `Info` với một ASR program `tinyasr`, một model `vi`, `requires_external_vad=False` vì TinyASR đã có Silero VAD và end-of-turn head.
- Trang ingress gọi các API nội bộ: `GET /health`, `GET /api/status`, `POST /api/transcribe` (multipart trường `audio` hoặc raw body WAV), `POST /api/retry`, `POST /api/models/upload` (multipart các tệp model), `POST /api/models/reset`, và WebSocket `GET /api/live` (nhận PCM16 16 kHz mono, gửi JSON `ready`/`partial`/`final`/`error`). `GET /health` luôn trả 200 khi tiến trình còn sống để watchdog không restart add-on trong lúc đang tải model.
- `app/hass_context.py` đọc `/api/states` và template `areas()` qua `http://supervisor/core/api`, cache tên và làm mới nền; danh sách gợi ý cuối cùng (tối đa 64 cụm từ) được truyền cho `set_context_phrases` của TinyASR ở cả đường nhận dạng file lẫn phiên live.

## Giới hạn

- Mỗi lần nhận dạng dùng đúng một ngôn ngữ. Bản này không bật `tinylid` tự nhận diện ngôn ngữ; mặc định là `vi`.
- Tích hợp Wyoming dùng lượt giải mã full-context cho cả câu (`Transcription`), chính xác hơn streaming, và trả transcript sau `AudioStop`; không có partial transcript trên đường Wyoming. Trang ingress thì có partial thời gian thực qua `Session` streaming.
- Giới hạn 120 giây audio mỗi request Wyoming, mỗi phiên ghi trực tiếp và mỗi lần upload; upload WAV tối đa 16 MiB, upload model thủ công tối đa 80 MiB.
- Trang thử nhận WAV PCM 8/16/24/32-bit, mono hoặc đa kênh; tự resample về 16 kHz mono bằng `soxr` (fallback nội suy tuyến tính nếu thiếu `soxr`). Không nhận WAV float/ADPCM, MP3, M4A.
- Cài model thủ công nhận diện loại tệp theo phần mở rộng/tên gốc (`.tzf`, `.onnx`, `.tpar`, có thể `.gz`); tên tệp phải giữ đúng loại, Add-on không đọc file nén kiểu zip.
- Trang ingress dùng giao diện sáng/tối theo hệ thống hoặc nút chuyển, không phụ thuộc CDN/font ngoài; lịch sử thử lưu trong localStorage của trình duyệt.

## Phát triển và kiểm thử

```bash
# Python: format, lint, unit test (không cần mạng, không cần thư viện native)
python3 -m venv .venv && .venv/bin/pip install ruff pytest numpy soxr
.venv/bin/ruff format tinyasr_stt/app tinyasr_stt/tests
.venv/bin/ruff check tinyasr_stt/app tinyasr_stt/tests
.venv/bin/pytest -q tinyasr_stt/tests

# Build thư viện native
cd tinyasr_stt/wrapper
cargo build --release --locked --offline

# Chạy thử cục bộ (không cần HA)
cd ../app
TINYASR_STT_LIB=../wrapper/target/release/libtinyasr_stt.so python3 server.py \
  --data-dir /tmp/tinyasr-data --wyoming-port 10500 --ingress-port 8099
```

CI build image `ghcr.io/trankhanhduy2929-beep/tinyasr_stt` cho `amd64` và `aarch64` bằng `docker build tinyasr_stt` (context là thư mục add-on).

## Giấy phép và ghi công

- Mã nguồn và model TinyASR: [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr), giấy phép Apache-2.0. Phần vendored nằm ở `tinyasr_stt/vendor/tinyasr/`, commit upstream ghi trong `UPSTREAM_COMMIT`.
- Silero VAD: giấy phép MIT (được nhúng trong quy trình tải model của TinyASR).
- Wrapper và mã Python của add-on: Apache-2.0.
