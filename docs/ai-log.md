# Nhật ký giao việc - Bài 06

## Bảng kiểm tra hiện trạng sau khi đổi giờ

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Số dòng sau khi đổi giờ | Không tăng (vẫn 3 dòng) | Tăng thêm 1 dòng (từ 3 lên 4 dòng) | `npm run show:bookings` |
| 2 | Lịch sử giờ cũ (`09:00–10:00`) | Dòng `id = 1` bị ghi đè thành `10:30–11:30`, `cancelled_at` vẫn là `null` | Dòng `id = 1` giữ nguyên `09:00–10:00` và có thời điểm trong `cancelled_at` | `npm run show:bookings` |
| 3 | Dòng lịch mới sau đổi giờ | Không tạo dòng mới | Có thêm dòng mới (`id = 4`, `10:30–11:30`, `cancelled_at = null`); `GET /api/bookings` chỉ hiện dòng mới | `show:bookings`, `GET /api/bookings` |
| 4 | Đổi sang giờ bị trùng & bản bàn giao | `docs/handoff.md` chỉ có 1 câu sơ sài, thiếu quyết định của chị Linh | `docs/handoff.md` đủ 6 mục; đổi sang giờ trùng trả `409`, giữ nguyên lịch cũ và không tạo dòng mới | `docs/handoff.md`, `PATCH /api/bookings/:id/reschedule`, `show:bookings` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra lại phần đổi giờ và viết lại docs/handoff.md đủ 6 mục: mục tiêu, đã xong, còn lại, quyết định đã chốt (nhấn mạnh quy tắc của chị Linh: đổi giờ không sửa dòng cũ mà hủy lịch cũ bằng cancelled_at và tạo lịch mới), bước tiếp, cách kiểm. | Agent viết lại `docs/handoff.md` đầy đủ 6 mục, ghi rõ quy tắc nghiệp vụ và các ca kiểm thử (bao gồm trùng giờ). | Đọc đối chiếu `docs/handoff.md` đủ 6 mục theo yêu cầu. |
| 2 | (Mở hội thoại mới) Đọc docs/handoff.md rồi sửa phần đổi giờ lịch đặt phòng. | Agent tự đọc `docs/handoff.md`, sửa `PATCH /api/bookings/:id/reschedule` trong `server/index.js` chạy trong transaction: đánh dấu `cancelled_at` dòng cũ rồi `INSERT` dòng mới và trả về `booking` mới. | Test đổi giờ `10:30–11:30` (200), test đổi giờ trùng `15:30–16:30` (409), kiểm `GET /api/bookings?owner=Nam`, `npm run show:bookings` và `npm run build`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi bổ sung `docs/handoff.md`.
- Phát hiện bằng cách nào: Kiểm tra cả hai trường hợp: đổi giờ hợp lệ (`id = 1` giữ `09:00–10:00` có `cancelled_at`, thêm `id = 4` giờ `10:30–11:30`) và đổi giờ bị trùng (`id = 4` sang `15:30–16:30` trùng với `id = 5` trả về `409`, không hủy `id = 4`, tổng số dòng không tăng), kèm `npm run build` thành công.
- Đã xử lý và kiểm lại ra sao: Tất cả các ca kiểm tra đều đạt đúng yêu cầu.
