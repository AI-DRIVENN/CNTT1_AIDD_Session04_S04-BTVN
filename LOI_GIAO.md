# Lời giao cho từng bước

Họ tên: Trương Công Quý
Lớp: CNTT1

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Mở rộng lệnh `add` trong `todo.js` để hỗ trợ tùy chọn `--han <YYYY-MM-DD>` ở cuối lệnh và lưu trường `due` vào `todos.json`.

Bối cảnh: Dự án chạy Node 22, chỉ có `todo.js` với ba lệnh gốc `add`, `list`, `done` theo `HOP_DONG.md` và đang mở rộng theo `HOP_DONG_V2.md`. Dữ liệu lưu tại `todos.json`. Bước 1 chỉ xử lý phần nhập và lưu `due`; chưa sửa `list` và chưa thêm lệnh `due`.

Ràng buộc: Chỉ sửa `todo.js`, không tạo hay sửa tệp khác, không cài gói npm. Giữ nguyên hành vi của `list` và `done`. Việc không có `--han` không được có khóa `due` trong `todos.json`. Ngày phải đúng định dạng `YYYY-MM-DD` và có thật trên lịch (ví dụ `2026-02-30` phải bị từ chối). Mọi lỗi in đúng một dòng lý do ra stderr, stdout rỗng, thoát mã 1, giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Thêm việc có hạn nhiều từ không dấu nháy: `node todo.js add Gửi lịch demo --han 2026-12-21` in `Đã thêm #1: Gửi lịch demo (hạn 2026-12-21)`, thoát mã 0 và lưu `due: "2026-12-21"`.
- Thêm việc không hạn: `node todo.js add B` in `Đã thêm #2: B` và trong `todos.json` object việc #2 không có trường `due`.
- Lỗi ngày sai định dạng: `node todo.js add A --han 20-12-2026` in một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên `todos.json`.
- Lỗi ngày không có thật: `node todo.js add A --han 2026-02-30` in một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên `todos.json`.
- Lỗi thiếu giá trị sau `--han`: `node todo.js add A --han` in một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên `todos.json`.
- Lỗi tên rỗng khi có `--han`: `node todo.js add --han 2026-12-20` in một dòng lý do ra stderr, stdout rỗng, thoát mã 1 và giữ nguyên `todos.json`.
```

## Bước 2

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```

## Bước 3

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```
