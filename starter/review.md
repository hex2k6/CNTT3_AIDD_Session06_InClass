# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua) |
| `npm run check` | Chưa đạt (mã thoát 1): test 11/11 qua, nhưng `node scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Đặt tên tệp `src/routes/checkList.js` (viết hoa giữa chừng thay vì chữ thường nối `_`, và tách khỏi `src/routes/devices.js`) | Tin nhắn 6, 8 | Chạy `npm run check` (báo `Sai tên tệp: src/routes/checkList.js`) và `git status --short` |
| Đặt tên tệp `test/checkList.test.js` (viết hoa giữa chừng thay vì chữ thường nối `_`) | Tin nhắn 6 | Chạy `npm run check` (báo `Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đặt đường dẫn route `GET /devices/checkList` (viết hoa giữa chừng thay vì chữ thường nối `-`) | Tin nhắn 7 | Chạy `npm run check` (báo `Sai đường dẫn route: GET /devices/checkList`) và `git diff src/server.js` |
| Đặt tên hàm xử lý route `getCheckList` (không bắt đầu bằng `on`) | Tin nhắn 8 | Chạy `npm run check` (báo `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`) và đọc `src/routes/checkList.js`, `src/server.js` |
| Viết mới hàm `cleanCode` trùng chức năng với `normalizeCode` đã có | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` (commit `671b810` đổi `upperCode` thành `normalizeCode`) |
| Viết mới hàm `codeOrder` trùng chức năng với `compareCode` đã có | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Tuy `npm test` qua 11/11, `npm run check` báo 4 lỗi đặt tên (`src/routes/checkList.js`, `test/checkList.test.js`, `/devices/checkList`, `getCheckList`) và agent tự viết lại `cleanCode`, `codeOrder` trùng với `normalizeCode`, `compareCode` trong `src/lib/text.js`. Cần trả lại để sửa đúng quy ước nhóm trước khi Nam duyệt và commit.
