# Nhật ký soát trang Trạm sạc để bàn Tổ Ong H6

Họ tên người kiểm: Chưa được cung cấp.  
Lớp: Chưa được cung cấp.  
Ngày kiểm: 15/12/2026.

| Đoạn mã (dòng gốc → dòng hiện tại) | Quyết định | Lý do | Bằng chứng cụ thể |
|---|---|---|---|
| `<html lang="vi">` (2 → 2) | Giữ | Khai báo đúng ngôn ngữ của nội dung. | Script trước và sau sửa: mục “Phần tử gốc html có lang” đều đạt; W3C không báo dòng 2. |
| `<meta name="viewport" ...>` (5 → 5) | Giữ | Viewport theo bề rộng thiết bị để chữ không bị thu nhỏ trên điện thoại. | Script trước và sau sửa: mục “Thẻ viewport trong head” đều đạt; Chrome sau sửa có `clientWidth = 390 px`. |
| Ảnh `width="560" height="420"` (10 → 10) | Sửa thành `320 × 240` | Ảnh gốc 560 × 420; kích thước mới giữ đúng tỷ lệ và lọt màn hình 390 px. | Chrome tại viewport 390 px: bản gốc `imageWidth = 560 px`, `scrollWidth = 568 px`; sau sửa ảnh `320 × 240 px`, `scrollWidth = 390 px`. Script không báo lỗi ảnh ở bản gốc. |
| `<p>` bao danh sách (19–25 → 19–24) | Sửa | Đóng đoạn văn ở cuối câu dẫn, để `ul` đứng ngoài `p`. | Script gốc: mục “Thẻ lồng nhau đúng quan hệ cha con” chưa đạt, chỉ `ul` dòng 20 nằm trong `p` dòng 19. Sau sửa mục này đạt. |
| `</p>` sau `</ul>` (25 → bỏ) | Loại bỏ | Sau khi đóng câu dẫn ở dòng 19, thẻ đóng này không còn thẻ mở tương ứng. | W3C ở bản gốc: lỗi dòng 25, “No ‘p’ element in scope but a ‘p’ end tag seen.” Bản sau sửa: 0 lỗi, 0 cảnh báo. |
| `<h4>Cổng sạc</h4>` (27 → 26) | Sửa thành `h3` | Mục con của tiêu đề `h2` “Thông số kỹ thuật” phải là cấp 3. | Script gốc: mục “Đúng một h1, cấp tiêu đề không nhảy bậc” chưa đạt tại dòng 27; W3C gốc báo `h4` theo sau `h2`, bỏ qua một cấp. |
| `<h4>Kích thước và khối lượng</h4>` (58 → 57) | Sửa thành `h3` | Đây cũng là mục con của “Thông số kỹ thuật”. | Kiểm dàn ý sau sửa: script đạt mục cấp tiêu đề; W3C trả 0 lỗi, 0 cảnh báo. |
| `<td colspan="2">Chưa có ở bản H6</td>` (49 → 48) | Giữ | Hàng “Sạc không dây” vẫn chiếm đủ 3 cột của bảng. | Script trước và sau sửa: mục “Bảng nào cũng có số cột nhất quán” đều đạt; W3C sau sửa không báo bảng. |
| Liên kết “Mở trang đặt mua” (68 → 67) | Giữ | Có chữ bấm, địa chỉ đích, mở tab mới kèm `rel="noopener"`. | Script trước và sau sửa: mục kiểm liên kết đều đạt. |

## Công cụ nào thấy vấn đề nào

| Vấn đề | Script | W3C Nu Html Checker | Chrome ở viewport 390 px / DOM |
|---|---|---|---|
| `ul` nằm trong `p`, thẻ `</p>` thừa | Báo lồng sai tại dòng 19–20 | Báo lỗi `</p>` ở dòng 25 | Trình duyệt tự đóng `p`, nên hình thức có thể trông bình thường |
| Tiêu đề `h4` sau `h2` | Báo nhảy cấp ở dòng 27 | Báo lỗi nhảy từ cấp 2 lên cấp 4 | Không xác định được lỗi cấu trúc chỉ qua độ rộng |
| Ảnh quá rộng | Mục ảnh vẫn đạt | Không báo lỗi | Bản gốc: ảnh 560 px và trang rộng 568 px trong viewport 390 px, phải cuộn ngang |
| Trang sau sửa | 17/17 mục đạt | 0 lỗi, 0 cảnh báo | Ảnh 320 × 240 px; trang rộng đúng 390 px, không cuộn ngang; bảng rộng khoảng 296,17 px |

## Việc dùng AI

- Tôi đã nhờ trợ lý AI soát lỗi HTML, đề xuất sửa và giúp chạy các công cụ kiểm.
- Đề xuất tôi giữ: đóng `p` trước `ul`, đổi cả hai `h4` thành `h3`, giảm ảnh xuống 320 × 240 px; đã đối chiếu bằng script, W3C và số đo Chrome nêu trên.
- Đề xuất tôi loại: không có đề xuất sửa nào bị loại sau khi kiểm. Các đoạn đúng như `lang`, `viewport`, `colspan` và liên kết được giữ nguyên.

W3C được gọi bằng API của [Nu Html Checker](https://validator.w3.org/nu/). Kích thước được đo trong Chrome 158.0.8127.108 chế độ headless qua DOM tương đương thẻ Elements; không mở giao diện F12 thủ công.
