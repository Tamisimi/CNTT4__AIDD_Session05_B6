# Bàn giao: chức năng đổi giờ lịch đặt phòng

## Mục tiêu
Hoàn thiện chức năng đổi giờ đặt phòng tại màn "Lịch của tôi" và API `PATCH /api/bookings/:id/reschedule` sao cho giữ lại toàn bộ lịch sử đặt phòng ban đầu để lễ tân và kế toán đối soát được khi cần.

## Đã xong
- Giao diện đổi giờ ở `src/MyBookings.jsx` (nút "Đổi giờ", form nhập `Từ`/`Đến`, hiển thị lỗi, cập nhật danh sách khi API trả về `result.booking` mới).
- Cột `cancelled_at` đã có trong bảng `bookings` (`server/db.js`).
- Endpoint `PATCH /api/bookings/:id/cancel` và bộ lọc `cancelled_at IS NULL` ở `GET /api/bookings`, `POST /api/bookings`.

## Còn lại
- Endpoint `PATCH /api/bookings/:id/reschedule` trong `server/index.js` hiện đang chạy `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?`, làm ghi đè trực tiếp lên dòng cũ và mất lịch sử giờ cũ (`09:00`).

## Quyết định đã chốt
- **Chốt bởi chị Linh (nghiệp vụ bắt buộc, code cũ chưa thể hiện):** Khi đổi giờ lịch đặt phòng, tuyệt đối không được sửa đè lên dòng dữ liệu cũ. Phải đánh dấu hủy dòng lịch cũ bằng cách ghi thời điểm hiện tại (ISO string) vào `cancelled_at`, đồng thời tạo một dòng lịch mới với `room_id`, `owner`, `title`, `date` giữ nguyên và `start_time`, `end_time` là khung giờ mới.
- **Xử lý trùng giờ:** Trước khi hủy dòng cũ và tạo dòng mới, kiểm tra trùng giờ với các lịch đang hiệu lực khác (`cancelled_at IS NULL AND id != ?`). Nếu bị trùng, trả về HTTP `409` `{error: 'Phòng đã có người đặt trong giờ này'}` và giữ nguyên lịch cũ (không ghi `cancelled_at`, không thêm dòng mới).
- **Dữ liệu trả về cho UI:** API trả về `200` `{ok: true, booking}` với `booking` là bản ghi mới vừa tạo (có `id` mới) để `src/MyBookings.jsx` thay thế đúng thẻ trên giao diện.

## Bước tiếp
1. Sửa nhánh `PATCH /api/bookings/:id/reschedule` trong `server/index.js` thực hiện trong transaction: đánh dấu `cancelled_at` cho dòng cũ rồi `INSERT` dòng mới, sau đó truy vấn bản ghi mới trả về cho client.
2. Kiểm tra lại luồng giao diện ở `src/MyBookings.jsx` để đảm bảo nhận `booking` mới và hiển thị đúng thông báo lỗi `409` khi trùng giờ.

## Cách kiểm
1. Xóa `server/data.db` (nếu cần reset dữ liệu mẫu), khởi động server bằng `npm run server`.
2. Đổi giờ một lịch hợp lệ (không trùng giờ) qua `PATCH /api/bookings/:id/reschedule` hoặc trên UI, rồi chạy `npm run show:bookings`:
   - Tổng số dòng trong `bookings` tăng thêm 1.
   - Dòng cũ vẫn còn nguyên khung giờ cũ và có giá trị `cancelled_at`.
   - Dòng mới xuất hiện với khung giờ mới và `cancelled_at = null`.
   - `GET /api/bookings` chỉ trả về dòng mới, không trả về dòng cũ đã hủy.
3. Thử đổi giờ sang khung giờ trùng với một lịch đang hiệu lực khác cùng phòng, cùng ngày:
   - API trả về `409` với thông báo trùng giờ, UI giữ form mở và hiện lỗi.
   - Chạy `npm run show:bookings` thấy số dòng không tăng, lịch cũ vẫn còn hiệu lực (`cancelled_at = null`).
4. Chạy `npm run build` đảm bảo frontend build không lỗi.
