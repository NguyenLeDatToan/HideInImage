# 🖼️🔐 Công cụ Giấu tin trong Ảnh (LSB Steganography GUI)

Một ứng dụng GUI (Tkinter) giúp bạn giấu/khôi phục tệp (ảnh, zip, …) trong ảnh bìa PNG/BMP bằng kỹ thuật LSB. Hỗ trợ mật khẩu, xử lý hàng loạt, tự động nhận diện phần mở rộng, tự động phóng to ảnh bìa khi dung lượng không đủ, và chế độ rải bit (scatter) để ẩn kỹ hơn.

—

## 📚 Mục lục
- Giới thiệu nhanh
- Tính năng chính
- Phụ thuộc & Cài đặt
- Cách chạy ứng dụng
- Hướng dẫn sử dụng (Embed/Extract/Batch)
- Hoạt động nội bộ (kỹ thuật)
- Bảo mật & Giới hạn
- Ví dụ nhanh (Demo)
- Câu hỏi thường gặp (FAQ)
- Mẹo dùng an toàn
- Khắc phục sự cố
- Ghi chú phát triển
- Lịch sử thay đổi (Changelog)

—

## ✨ Tính năng chính
- **Nhúng/Trích xuất** tệp bất kỳ vào/ra ảnh (lossless: PNG/BMP).
- **Mật khẩu tùy chọn**: XOR keystream từ SHA‑256 + PBKDF2 (cơ bản, không phải mã hóa mạnh).
- **Header có phiên bản** (V1/V2/V3) + checksum SHA‑256 phát hiện sai mật khẩu/hỏng dữ liệu.
- **Lưu phần mở rộng gốc** (V2+) → tự gợi ý/đổi đúng đuôi tệp khi trích xuất.
- **Xử lý hàng loạt** cho nhúng và trích xuất, có thống kê lỗi.
- **Tự động phóng to ảnh bìa** (NEAREST) nếu chưa đủ dung lượng chứa.
- **Rải bit (scatter)**: phân bố bit payload theo thứ tự giả ngẫu nhiên dựa vào salt để giảm dấu vết thống kê.

> Lưu ý: JPEG không khuyến khích vì nén mất mát có thể làm hỏng dữ liệu.

—

## 🧩 Phụ thuộc
- Python 3.x
- Pillow (PIL)

Cài đặt nhanh:
```bash
pip install pillow
```

—

## 🚀 Cách chạy ứng dụng
1. Mở Terminal/CMD tại thư mục chứa file chạy.
2. Chạy lệnh:
   ```bash
   python steganography_gui.py
   ```
   (Mở file chạy ứng dụng GUI; nếu file nằm trong tiểu mục, hãy mở terminal ngay tại nơi chứa file đó rồi chạy lệnh trên.)

—

## 🧰 Hướng dẫn CLI
Ứng dụng hỗ trợ chạy qua dòng lệnh (CLI). Nếu chạy kèm tham số, chương trình sẽ thực thi CLI thay vì mở GUI.

### Cú pháp chung
```bash
python steganography_gui.py <command> [options]
```

### Lệnh khả dụng
- **embed** — Nhúng tệp vào ảnh
  - Tuỳ chọn:
    - `--cover <path>`: Ảnh bìa PNG/BMP (bắt buộc)
    - `--secret <path>`: Tệp cần giấu (bắt buộc)
    - `--out <path>`: Ảnh đầu ra (.png) (bắt buộc)
    - `--password <str>`: Mật khẩu (tuỳ chọn)
    - `--scatter`: Bật rải bit để ẩn kỹ hơn (tuỳ chọn)

- **extract** — Trích xuất tệp từ ảnh
  - Tuỳ chọn:
    - `--stego <path>`: Ảnh đã nhúng (bắt buộc)
    - `--out <path>`: Đường dẫn lưu file trích xuất (bắt buộc)
    - `--password <str>`: Mật khẩu nếu ảnh được nhúng có mật khẩu (tuỳ chọn)

- **batch-embed** — Nhúng hàng loạt (một ảnh bìa cho nhiều tệp)
  - Tuỳ chọn:
    - `--cover <path>`: Ảnh bìa PNG/BMP (bắt buộc)
    - `--secrets <paths...>`: Danh sách tệp cần giấu (bắt buộc, truyền nhiều đối số)
    - `--outdir <path>`: Thư mục lưu ảnh đầu ra (bắt buộc)
    - `--password <str>`: Mật khẩu (tuỳ chọn)
    - `--scatter`: Bật rải bit (tuỳ chọn)

- **batch-extract** — Trích xuất hàng loạt
  - Tuỳ chọn:
    - `--stegos <paths...>`: Danh sách ảnh đã nhúng (bắt buộc, truyền nhiều đối số)
    - `--outdir <path>`: Thư mục lưu tệp trích xuất (bắt buộc)
    - `--password <str>`: Mật khẩu nếu có (tuỳ chọn)

### Ví dụ lệnh
```bash
# 1) Nhúng đơn lẻ, có scatter và mật khẩu
python steganography_gui.py embed --cover cover.png --secret secret.zip --out cover_stego.png --password 123456 --scatter

# 2) Trích xuất đơn lẻ (sẽ tự gợi ý phần mở rộng nếu header có lưu)
python steganography_gui.py extract --stego cover_stego.png --out recovered.bin --password 123456

# 3) Nhúng hàng loạt nhiều tệp vào cùng một ảnh bìa
python steganography_gui.py batch-embed --cover cover.png --secrets a.txt b.jpg archive.zip --outdir out_embed --scatter

# 4) Trích xuất hàng loạt nhiều ảnh
python steganography_gui.py batch-extract --stegos img1.png img2.png img3.png --outdir out_extract
```

### Ghi chú
- Cần cài Pillow trước khi chạy: `pip install pillow`.
- Nếu không truyền tham số nào, chương trình sẽ mở giao diện GUI.
- Mã thoát (exit code): `0` thành công, `1/2` cho lỗi (ví dụ thiếu phụ thuộc, sai checksum/mật khẩu…).

## 🖱️ Hướng dẫn sử dụng nhanh
### Nhúng (Embed)
- **Ảnh bìa**: chọn ảnh PNG/BMP.
- **File cần giấu**: chọn tệp bất kỳ (ảnh, zip, …).
- **Mật khẩu (tùy chọn)**: nếu đặt, dữ liệu sẽ được mã hóa XOR keystream.
- **Rải bit (ẩn kỹ hơn)**: bật để phân tán bit payload theo thứ tự giả ngẫu nhiên (phiên bản header V3, có cờ CONFIG).
- **Lưu ảnh nhúng**: chọn nơi lưu; ứng dụng lưu dạng PNG.
- Bấm **Nhúng**.

### Trích xuất (Extract)
- **Ảnh đã nhúng**: chọn ảnh đã chứa dữ liệu.
- **Mật khẩu (nếu có)**: nhập đúng mật khẩu đã dùng khi nhúng.
- **Lưu file trích**: chọn nơi lưu tệp kết quả. Ứng dụng sẽ tự gợi ý/điều chỉnh phần mở rộng (nếu header có lưu hoặc nhận diện được ZIP).
- Bấm **Trích xuất**.

### Xử lý hàng loạt (Batch)
- **Nhúng hàng loạt**: 1 ảnh bìa + nhiều tệp cần giấu → tạo nhiều ảnh đầu ra. Có báo cáo số thành công/thất bại và chi tiết lỗi.
- **Trích xuất hàng loạt**: chọn nhiều ảnh đã nhúng → xuất toàn bộ tệp ẩn.

—

## 🧠 Cách hoạt động (Tóm tắt kỹ thuật)
- Sử dụng **3 LSB** (R,G,B) mỗi pixel → ~3 bit/pixel.
- Header gồm: MAGIC, VERSION, FLAGS, SALT(16B), LEN(4B), SHA256(32B), [EXT_LEN (V2+)], [CONFIG (V3+)], rồi đến EXT_BYTES (nếu có) và PAYLOAD.
- **Checksum SHA‑256** tính trên plaintext để phát hiện sai mật khẩu/hỏng dữ liệu.
- **Scatter (V3, CONFIG)**: header + ext ghi tuần tự; payload ghi theo hoán vị giả ngẫu nhiên sinh từ `salt` → trích xuất khôi phục đúng thứ tự.
- **Tự động phóng to** ảnh bìa theo hệ số nguyên tối thiểu (nội suy NEAREST) để đủ dung lượng.

### Đặc tả Header (chi tiết)
- V1: `MAGIC(5) | VERSION(1) | RESERVED(1) | FLAGS(1) | SALT(16) | LEN(4) | SHA256(32)`
- V2: V1 + `EXT_LEN(1)` và tiếp theo là `EXT_BYTES(EXT_LEN)` trước `PAYLOAD`.
- V3: V2 + `CONFIG(1)` (bit0 = SCATTER). Header V3 có kích thước: V2 + 1.

### Dung lượng khả dụng (ước tính)
- Số bit chứa: `W * H * 3` (mỗi kênh màu 1 bit)
- Số byte chứa: `floor(W * H * 3 / 8)`
- Dung lượng còn lại cho payload ≈ Số byte chứa − Kích thước header − EXT_LEN
- Auto‑resize: phóng to ảnh theo hệ số nguyên `k` sao cho: `(W*k) * (H*k) * 3 ≥ tổng bit cần`.

—

## 🛡️ Bảo mật & Giới hạn
- Mật mã chỉ ở mức cơ bản (XOR keystream). Không tương đương AES. Không dùng cho dữ liệu tuyệt mật.
- Không có gì đảm bảo “vượt mọi antivirus/EDR”. Ảnh hưởng phụ thuộc vào payload, ngữ cảnh và biện pháp phân tích của hệ thống đích.
- JPEG có thể làm hỏng dữ liệu do nén mất mát.
- Dung lượng nhúng phụ thuộc kích thước ảnh; có thể cần phóng to đáng kể cho tệp lớn.

—

## ⚡ Ví dụ nhanh (Demo)
1) Nhúng `secret.zip` vào `cover.png` và bật Scatter:
   - Chọn ảnh bìa: `cover.png`
   - File cần giấu: `secret.zip`
   - (Tùy chọn) Mật khẩu: nhập nếu muốn mã hóa.
   - Tick: “Rải bit (ẩn kỹ hơn)”
   - Lưu ảnh nhúng: đặt tên ví dụ `cover_stego.png`
   - Bấm “Nhúng” → file đầu ra là `cover_stego.png`.

2) Trích xuất từ `cover_stego.png`:
   - Ảnh đã nhúng: `cover_stego.png`
   - (Nếu có) nhập mật khẩu đã dùng khi nhúng.
   - Lưu file trích: chọn tên, ứng dụng sẽ gợi ý phần mở rộng đúng nếu header có lưu.
   - Bấm “Trích xuất”.

—

## ❓ Câu hỏi thường gặp (FAQ)
- **Tại sao ảnh bị phóng to?**
  - Ảnh bìa ban đầu không đủ dung lượng. Ứng dụng tự phóng to theo hệ số nguyên để đảm bảo chứa được dữ liệu.
- **Không nhớ đúng phần mở rộng khi trích xuất?**
  - Với header V2/V3, phần mở rộng gốc được lưu. Với V1, ứng dụng cố nhận diện ZIP. Các định dạng khác có thể cần bạn tự đổi đuôi.
- **Trích xuất báo sai mật khẩu/CRC?**
  - Mật khẩu sai, dữ liệu hỏng, hoặc ảnh đã qua xử lý nén/mạng xã hội làm thay đổi bit.

—

## 🧪 Mẹo dùng an toàn
- Luôn **sao lưu** trước khi thao tác với dữ liệu quan trọng.
- Ưu tiên **PNG/BMP** làm ảnh bìa. Tránh upload nơi có thể nén lại ảnh (mạng xã hội, trình chat nén ảnh…).
- Với payload lớn, cân nhắc bật **Scatter** và dùng ảnh bìa đủ lớn (hoặc chấp nhận ảnh phóng to).
- Có thể đặt giới hạn kích thước ảnh tối đa sau auto‑resize (nếu bạn cần, mình sẽ thêm tùy chọn cấu hình trong UI).

—

## 🛠️ Khắc phục sự cố
- Lỗi thiếu Pillow → cài: `pip install pillow`.
- Ảnh đầu ra răng cưa khi phóng to → đây là chủ đích (NEAREST) để giữ tính ổn định của LSB; nếu cần, hãy chọn ảnh bìa lớn hơn ngay từ đầu.
- Dữ liệu trích ra không đúng đuôi → thử đổi tên phần mở rộng theo loại tệp thực.

—

## 📜 Ghi chú phát triển
- File chính của ứng dụng GUI: `steganography_gui.py`.
- Thuật toán nhúng hiện dùng 1 bit/kenh màu (3 bit/pixel), có thể mở rộng/thay đổi trong tương lai.
- Có thể bổ sung: giới hạn kích thước tối đa khi auto‑resize, thanh tiến trình, log file cho batch, CLI.

—

## ⚖️ Pháp lý & Quyền riêng tư
- Chỉ sử dụng cho mục đích hợp pháp và tôn trọng chính sách nền tảng.
- Không hardcode khóa/mật khẩu vào mã nguồn. Không công khai dữ liệu nhạy cảm.

—

## 🔄 Lịch sử thay đổi (tóm tắt)
- Thêm auto‑resize ảnh bìa.
- Header V3 + cờ CONFIG, hỗ trợ **scatter**.
- Cải thiện trích xuất tự động phần mở rộng.
- Sửa lỗi nhỏ và cải thiện xử lý hàng loạt.

—

Nếu bạn cần bổ sung ảnh chụp màn hình UI, ví dụ minh họa chi tiết từng bước, hoặc một chế độ CLI, hãy cho biết — mình sẽ cập nhật tài liệu/mã ngay. 😊

—

Nếu bạn cần thêm tài liệu chi tiết (ví dụ: đặc tả header đầy đủ, phân tích dung lượng, thử nghiệm), mình có thể bổ sung theo yêu cầu. 😊
