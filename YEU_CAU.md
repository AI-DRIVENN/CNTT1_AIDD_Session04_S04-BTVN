# Yêu cầu cho lệnh `undone`

Họ tên: Trương Công Quý
Lớp: CNTT1

## Khung yêu cầu

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa việc đó về trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chạy chính là `todo.js` ở thư mục gốc, hiện đang có ba lệnh `add`, `list`, `done` theo `HOP_DONG.md`. Dữ liệu lưu trong tệp `todos.json` nằm cùng thư mục với `todo.js`. Mỗi việc khi in bằng `list` có dạng `#<số> [ ] <tên việc>` hoặc `#<số> [x] <tên việc>`.

Ràng buộc: Chỉ sửa `todo.js`, không tạo thêm tệp và không sửa tệp khác. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Không đổi tên hay đổi cấu trúc lưu trữ của `todos.json`. Giữ nguyên hành vi của ba lệnh cũ `add`, `list`, `done`. Lệnh lỗi phải in đúng một dòng lý do ra stderr, thoát với mã 1 và giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Khi việc #1 "Đặt phòng họp" đã xong (`[x]`): chạy `node todo.js undone 1` thoát mã 0, in `Đã mở lại #1: Đặt phòng họp`, và `node todo.js list` sau đó in `#1 [ ] Đặt phòng họp`.
- Khi có hai việc #1 "A" và #2 "B" đều đã xong: chạy `node todo.js undone 2` chỉ mở lại #2, `node todo.js list` in đúng hai dòng `#1 [x] A` và `#2 [ ] B`.
- Khi thiếu số hoặc nhập không phải số: chạy `node todo.js undone` và `node todo.js undone abc` đều in một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên `todos.json`.
- Khi số không có trong danh sách: chạy `node todo.js undone 99` in một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên `todos.json`.
- Khi việc chưa xong (ví dụ #2 đang là `[ ]`): chạy `node todo.js undone 2` in một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên: `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`, `node todo.js done 1` in `Đã xong #1: Đặt phòng họp`, `node todo.js list` in `#1 [x] Đặt phòng họp`.
```
