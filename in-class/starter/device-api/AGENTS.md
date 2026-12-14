# Quy ước dự án device-api

## Lệnh

- Chạy API cục bộ: `npm start` (mở http://localhost:3000/devices)
- Chạy bộ test tự động: `npm test`
- Chạy kiểm đầy đủ (test và kiểm quy ước đặt tên): `npm run check`
- Chạy riêng script kiểm tên: `node scripts/check_names.js`

## Cấu trúc thư mục

- `src/server.js`: khởi tạo máy chủ `node:http` (`createServer`) và bảng định tuyến `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc và ghi dữ liệu JSON (`readDevices`, `writeDevices`, ưu tiên biến môi trường `DEVICE_DATA`)
- `src/lib/text.js`: hàm dùng chung xử lý mã và tên (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả phản hồi và đọc thân JSON (`reply`, `replyError`, `readBody`)
- `data/devices.json`: dữ liệu sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước tên tệp, đường dẫn route và tên hàm xử lý
- `test/start_server.js`: hàm `startServer` chép `data/devices.json` ra thư mục tạm và mở API ở cổng trống cho test
- `test/devices.test.js`, `test/text.test.js`: các tệp test của API và hàm dùng chung

## Quy ước code

- Tên tệp JS trong `src/` và `test/` viết chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `start_server.js`, tệp test dạng `devices.test.js` (không dùng camelCase hay dấu gạch ngang).
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang `-`, tham số dùng `:code` chữ thường, ví dụ `/devices/:code/borrow`, `/devices/in-use` (không viết hoa giữa chừng); trong `routes` của `src/server.js`, đặt đường dẫn cố định trước đường dẫn có `:code`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` theo sau là việc viết hoa chữ đầu (ví dụ `onListDevices`, `onGetDevice`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Khi chuẩn hóa mã, xếp mã (LT-2 trước LT-10) hoặc so tên người phải gọi hàm sẵn trong `src/lib/text.js` (`normalizeCode`, `compareCode`, `sameName`), không tự viết hàm mới trùng chức năng.
- Mọi route trả kết quả thành công qua `reply` (dạng `{ "ok": true, "data": ... }`), trả lỗi qua `replyError` (dạng `{ "ok": false, "code", "message" }`) và đọc thân yêu cầu qua `readBody` ở `src/lib/reply.js`.
- Test mới phải gọi `startServer` từ `test/start_server.js` để chạy trên bản sao tạm; luôn chạy `npm run check` sau khi sửa mã.

## Không được làm

- Không sửa tay `data/devices.json` và không để mã hay lệnh thử (như gửi `POST`) ghi vào tệp này: đây là sổ mượn thật của nhóm (test phải chạy trên bản sao tạm qua `test/start_server.js`).
- Không sửa `scripts/check_names.js` để bỏ qua lỗi: đây là luật chung của nhóm, sai quy ước đặt tên thì phải sửa lại mã nguồn.
- Không cài thêm gói npm ngoài (không chạy `npm install`): dự án dùng Node thuần (`node:http`), không dùng thư viện bên thứ ba.
- Không tự `git commit` thay Nam: Nam cần tự đọc diff và duyệt thay đổi trước khi commit.
- Không viết lại hàm xử lý mã hay trả JSON trực tiếp ngoài `src/lib/reply.js`: phải dùng lại `src/lib/text.js` và `src/lib/reply.js` để tránh trùng chức năng và lệch khuôn phản hồi.
