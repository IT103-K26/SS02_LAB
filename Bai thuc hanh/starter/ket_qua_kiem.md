# Phiếu ghi kết quả kiểm

Họ tên người kiểm: Chưa được cung cấp.
Lớp: Chưa được cung cấp.
Ngày kiểm: 15/12/2026.
Trình duyệt và phiên bản: Google Chrome 158.0.8127.108, chế độ headless; đo kích thước qua DOM tương đương thẻ Elements.

| Việc kiểm | Kết quả đo được |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 43/43 |
| W3C Nu Html Checker: số lỗi, số cảnh báo | 0 lỗi, 0 cảnh báo |
| W3C sau khi bỏ tạm `colspan="2"` ở hàng cuối | 0 lỗi, 1 cảnh báo: hàng có 3 cột, ít hơn 4 cột của hàng đầu |
| Viewport 390 px: có phải cuộn ngang không | Không; `scrollWidth = clientWidth = 390 px` |
| Kích thước ảnh chân dung | 200 × 200 px; ảnh gốc 400 × 400 px |
| Bề rộng bảng ở viewport 390 px | 374 px |
| Viewport 1280 px: có phải cuộn ngang không | Không; `scrollWidth = clientWidth = 1280 px` |

Điều đã sửa sau khi kiểm: giữ `colspan="2"` trong tệp chính sau phép thử bỏ tạm; W3C kiểm lại tệp chính không còn cảnh báo.

Cách kiểm: gửi nội dung HTML tới [W3C Nu Html Checker](https://validator.w3.org/nu/) với đầu ra JSON; mở HTML trong Chrome headless bằng khung đo có viewport 390 px và 1280 px, đọc `getBoundingClientRect()` cùng `scrollWidth` và `clientWidth`. Không mở giao diện F12 thủ công.
