# Nhật ký dùng AI

| Lần | Lời giao | Kết quả | Cách kiểm |
|---|---|---|---|
| 1 | Đối chiếu spec và ứng dụng, phân loại lệch và viết plan trước khi sửa. | Bảng `docs/review.md`, plan `docs/plans/weekly-booking.md`. | Đọc spec và mã API, giao diện; xác định hủy toàn chuỗi là ưu tiên cao. |
| 2 | Sửa theo plan, giữ buổi trước, xử lý trùng và giữ liên kết khi đổi giờ. | Sửa API và giao diện. | Chạy API trên DB tạm: 13 tuần 400, trùng tuần 2 409, bỏ tuần trùng tạo 2 buổi, đổi giờ giữ seriesId, hủy từ tuần 2 còn tuần 1. |

## Quyết định
Đổi giờ một buổi giữ liên kết chuỗi; spec chưa quy định ngày quá khứ nên chưa tự đặt hạn chế. Các nhận định trước sửa dựa trên đọc mã, không giả nhận đã bấm kiểm giao diện trước sửa.

Build Vite thành công; đã mở ba màn và lưu ảnh trong `evidence/`. Chạy lại kiểm tra API: `node evidence/verify.cjs ex11 .` khi cổng 5191 đang rảnh. Các ảnh ghi giao diện sau sửa, không chứng minh thao tác trước sửa.
