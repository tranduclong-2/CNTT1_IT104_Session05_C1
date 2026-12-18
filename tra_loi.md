# N1. Dọn CSS cho trang nhóm yoga công viên

| Phần tử | Kiểu tính toán bản cũ | Mã HEX đã viết | Kiểu tính toán bản mới |
|---|---|---|---|
| `h1` | `color: rgb(27, 94, 32)` | `#1b5e20` | `color: rgb(27, 94, 32)` |
| `h2` | `color: rgb(39, 104, 71)` | `#276847` | `color: rgb(39, 104, 71)` |
| `strong` | `color: rgb(139, 0, 0)` | `#8b0000` | `color: rgb(139, 0, 0)` |
| Nền `body` | `background-color: rgb(250, 248, 240)` | `#faf8f0` | `background-color: rgb(250, 248, 240)` |
| `footer` | `color: rgb(128, 128, 128)` | `#595959` | `color: rgb(89, 89, 89)` |

Màu chân trang đã chọn: `#595959` trên nền `#faf8f0`, tỷ lệ tương phản tính từ màu thực tế 6,59 : 1 (bản cũ 3,71 : 1), đạt yêu cầu tối thiểu 4,5 : 1.

- Màu chữ body giữ `#333333`; nền câu trích giữ `rgba(27, 94, 32, 0.08)`.
- `python kiem_tra.py`: 31/31 mục đạt.
- Chrome: kiểm tra Computed bằng `getComputedStyle()` trước và sau; tỷ lệ tính từ độ chói tương đối của hai màu.
- Khung 390 px và 1280 px: chiều rộng nội dung không vượt chiều rộng khung, không cuộn ngang.
- W3C: Đạt (theo kết quả kiểm tra do người học xác nhận).
