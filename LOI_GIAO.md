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
Mục tiêu: Cập nhật lệnh `list` trong `todo.js` để hiển thị `(hạn <ngày>)` cho các việc có trường `due`, đồng thời giữ nguyên định dạng cho việc không có hạn và dữ liệu cũ.

Bối cảnh: Bước 1 đã hoàn thành và qua 10/10 ca kiểm tra (`node kiem_tra.js 1`): `add` đã hỗ trợ `--han <YYYY-MM-DD>`, kiểm ngày hợp lệ theo lịch thật và lưu trường `due` vào `todos.json` (việc không có `--han` không có `due`). `list` hiện vẫn in định dạng cũ và chưa có lệnh `due`.

Ràng buộc: Chỉ sửa hàm `list` trong `todo.js`, không tạo hay sửa tệp khác, không cài gói npm. Không thay đổi hành vi của `add` và `done` (đặc biệt `done` không được làm mất trường `due`). Dữ liệu cũ không có trường `due` (`mau_du_lieu/todos_cu.json`) phải đọc và in y nguyên như trước.

Tiêu chí hoàn thành:
- Danh sách trộn có hạn và không hạn: khi có #1 `A` hạn `2026-12-20` và #2 `B` không hạn, `node todo.js list` in `#1 [ ] A (hạn 2026-12-20)` và `#2 [ ] B`.
- Việc đã xong vẫn hiện hạn: sau `node todo.js done 1` trên việc có hạn `2026-12-20`, `node todo.js list` in `#1 [x] A (hạn 2026-12-20)` và `todos.json` vẫn giữ `due: "2026-12-20"`.
- Tương thích ngược dữ liệu cũ: chạy `node todo.js list` trên `mau_du_lieu/todos_cu.json` thoát mã 0 và in đúng 3 dòng `#1 [ ] Đặt phòng họp`, `#2 [x] Gửi lịch demo`, `#3 [ ] Soát lại báo cáo tuần`.
- Lệnh cũ không đổi: `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`, `node todo.js done 1` in `Đã xong #1: Đặt phòng họp`.
```

## Bước 3

```text
Mục tiêu: Thêm lệnh `due [<ngày>]` vào `todo.js` để liệt kê các việc chưa xong, có hạn đến hoặc trước `<ngày>` (mặc định là ngày hôm nay theo giờ địa phương máy), sắp xếp theo hạn rồi theo số tăng dần và đánh dấu quá hạn.

Bối cảnh: Bước 1 (`add --han`) và Bước 2 (`list` hiện hạn) đã hoàn thành và qua 14/14 ca kiểm tra (`node kiem_tra.js 2`). `todo.js` đã có hàm `isValidDate(text)` dùng chung để kiểm tra định dạng `YYYY-MM-DD` và ngày có thật trên lịch. Hiện chưa có lệnh `due`.

Ràng buộc: Chỉ sửa `todo.js`, không tạo hay sửa tệp khác, không cài gói npm. Giữ nguyên hành vi của `add`, `list`, `done` và khả năng đọc dữ liệu cũ không có trường `due`. `due` chỉ đọc, tuyệt đối không gọi `save()`. Khi không truyền `<ngày>`, dùng ngày địa phương của máy (không dùng UTC `toISOString()`). Lỗi `<ngày>` sai định dạng hoặc không có thật in một dòng lý do ra stderr, stdout rỗng, thoát mã 1.

Tiêu chí hoàn thành:
- Truy vấn `due <ngày>`: với việc chưa xong có hạn `<= 2026-12-20`, `node todo.js due 2026-12-20` xếp hạn tăng dần, cùng hạn thì số nhỏ trước; việc có hạn `< 2026-12-20` có thêm `, quá hạn` trước dấu đóng ngoặc; loại bỏ việc đã xong và việc không có hạn.
- Không có việc khớp: `node todo.js due 2026-12-01` in `Không có việc đến hạn.` và thoát mã 0.
- Mặc định hôm nay: `node todo.js due` không truyền ngày dùng ngày hôm nay của máy, việc có hạn đúng hôm nay in `#<số> [ ] <tên> (hạn <hôm nay>)` (không có `, quá hạn`).
- Ngày sai: `node todo.js due 2026-13-40` và `node todo.js due abc` đều in một dòng lý do ra stderr, stdout rỗng và thoát mã 1.
- Chỉ đọc dữ liệu: sau khi chạy `node todo.js due 2026-12-31`, nội dung `todos.json` giữ nguyên từng byte.
```
