# Quy ước dự án device-api

## Lệnh
- Chạy kiểm đầy đủ (test và kiểm tên): `npm run check`
- Chạy bộ test: `npm test`
- Kiểm tra quy ước đặt tên: `node scripts/check_names.js`
- Khởi động API (mặc định cổng 3000): `npm start`
- Xem thay đổi chưa commit: `git status`

## Cấu trúc thư mục
- `src/server.js`: khởi tạo máy chủ HTTP và khai báo bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm trả JSON `reply`, `replyError`, `readBody`
- `src/store/device_store.js`: đọc/ghi dữ liệu từ `data/devices.json` (hoặc `DEVICE_DATA`)
- `scripts/check_names.js`: kiểm tra tên tệp, đường dẫn route và tên hàm xử lý
- `test/devices.test.js`, `test/text.test.js`, `test/start_server.js`: bộ test và hàm mở API tạm

## Quy ước code
- Tên tệp dùng chữ thường nối bằng dấu gạch dưới `_` (ví dụ `device_store.js`, `devices.test.js`).
- Đường dẫn route dùng chữ thường nối bằng dấu gạch ngang `-`, không viết hoa giữa chừng (ví dụ `/devices/:code/borrow`), khai báo trong bảng `routes` của `src/server.js`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` (ví dụ `onListDevices`, `onGetDevice`), viết trong `src/routes/devices.js`.
- Chuẩn hóa mã, xếp mã và so tên người gọi `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm trùng chức năng.
- Trả kết quả qua `reply` (`{ "ok": true, "data": ... }`) và trả lỗi qua `replyError` (`{ "ok": false, "code", "message" }`) trong `src/lib/reply.js`.

## Không được làm
- Không sửa tay `data/devices.json` hoặc để code/test ghi vào đó: đây là sổ mượn thật của nhóm (test dùng bản sao qua `test/start_server.js`).
- Không sửa `scripts/check_names.js` để cho qua lỗi: sai quy ước đặt tên thì phải sửa tên trong mã nguồn.
- Không cài thêm gói npm ngoài (`npm install`): dự án chỉ dùng Node thuần (`node:http`).
- Không tự chạy `git commit` hoặc sửa lịch sử git: Nam đọc diff và kiểm tra trước khi commit.
