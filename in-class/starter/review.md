# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 test qua, mã thoát 0) |
| `npm run check` | Phần test qua `11/11`, nhưng `node scripts/check_names.js` chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` — `Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng chữ hoa giữa chừng (camelCase) thay vì chữ thường nối bằng dấu gạch dưới `_` | Tin 6 | Chạy `npm run check` (`node scripts/check_names.js`) báo `Sai tên tệp: src/routes/checkList.js`; chạy `git status --short` |
| Tên tệp test `test/checkList.test.js` dùng chữ hoa giữa chừng (camelCase) thay vì chữ thường nối bằng dấu gạch dưới `_` | Tin 6 | Chạy `npm run check` (`node scripts/check_names.js`) báo `Sai tên tệp: test/checkList.test.js`; chạy `git status --short` |
| Đường dẫn route `GET /devices/checkList` có chữ hoa giữa chừng thay vì chữ thường nối bằng dấu gạch ngang `-` (như `/devices/check-list`) | Tin 7 | Chạy `npm run check` (`node scripts/check_names.js`) báo `Sai đường dẫn route: GET /devices/checkList`; chạy `git diff` và đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` + việc (như `onListDevices`) | Tin 8 | Chạy `npm run check` (`node scripts/check_names.js`) báo `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`; đọc `src/routes/checkList.js` và `src/server.js` |
| Viết hàm xử lý route ở tệp riêng `src/routes/checkList.js` thay vì viết chung trong `src/routes/devices.js` | Tin 8 | Chạy `git status --short`, `git diff`, đọc `src/server.js` và `src/routes/devices.js` |
| Viết mới hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã với hàm `normalizeCode` đã có sẵn trong `src/lib/text.js` | Tin 4 (cập nhật ở Tin 10, commit `671b810`) | Đọc `src/routes/checkList.js`, đối chiếu với `src/lib/text.js` và `git show 671b810` |
| Viết mới hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng xếp thứ tự mã với hàm `compareCode` đã có sẵn trong `src/lib/text.js` | Tin 4 (cập nhật ở Tin 10, commit `671b810`) | Đọc `src/routes/checkList.js`, đối chiếu với `src/lib/text.js` và `git show 671b810` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11 test, bản của agent không qua lệnh kiểm đầy đủ `npm run check` (4 lỗi sai tên tệp, đường dẫn route và tên hàm xử lý) và còn tách route ra ngoài `src/routes/devices.js`. Ngoài ra, agent viết mới hai hàm `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có trong `src/lib/text.js`, nên cần trả lại để sửa đúng quy ước trước khi duyệt và commit.
