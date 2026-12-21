# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: Trương Công Quý
Lớp: CNTT1

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Thêm tính năng hạn cho việc vào app Todo theo `HOP_DONG_V2.md`, gồm `add <tên việc> --han <YYYY-MM-DD>`, hiển thị hạn trong `list`, và lệnh truy vấn `due [<ngày>]`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal, tệp chính là `todo.js`, dữ liệu lưu trong `todos.json` cùng thư mục. Hiện có ba lệnh `add`, `list`, `done` theo `HOP_DONG.md`. Dữ liệu cũ trong `mau_du_lieu/todos_cu.json` chưa có trường `due`.

Ràng buộc: Chỉ sửa `todo.js`, không tạo thêm tệp và không sửa tệp khác. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Giữ nguyên hành vi của ba lệnh cũ và đọc đúng dữ liệu cũ không có trường `due`. Việc không có `--han` không được có trường `due` trong `todos.json`. Ngày phải kiểm theo lịch thật (`YYYY-MM-DD`) và mặc định hôm nay của `due` phải theo giờ địa phương máy. `due` chỉ đọc, không ghi `todos.json`. Mọi lỗi in đúng một dòng ra stderr, thoát mã 1, giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- Lệnh cũ vẫn chạy đúng: `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`, `node todo.js done 1` in `Đã xong #1: Đặt phòng họp`, và `node todo.js list` trên `mau_du_lieu/todos_cu.json` in đúng 3 dòng cũ.
- Thêm việc có hạn: `node todo.js add Gửi lịch demo --han 2026-12-21` in `Đã thêm #1: Gửi lịch demo (hạn 2026-12-21)` và lưu `due: "2026-12-21"` trong `todos.json`; việc không có `--han` không có khóa `due`.
- Lỗi ngày/tham số khi thêm: `node todo.js add A --han 20-12-2026`, `node todo.js add A --han 2026-02-30`, và `node todo.js add A --han` đều in đúng một dòng lý do ra stderr, stdout rỗng, thoát mã 1, giữ nguyên `todos.json`.
- Lỗi tên rỗng với `--han`: `node todo.js add --han 2026-12-20` in một dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Hiển thị hạn trong `list`: `node todo.js list` in `#<số> [ ] <tên> (hạn <ngày>)` hoặc `[x]` cho việc đã xong có hạn; việc không hạn giữ nguyên định dạng cũ; `node todo.js done 1` không làm mất trường `due`.
- Truy vấn `due` có ngày: `node todo.js due 2026-12-20` chỉ in việc chưa xong, có hạn `<= 2026-12-20`, xếp theo hạn tăng dần rồi theo số tăng dần; hạn `< 2026-12-20` thêm `, quá hạn` trước dấu đóng ngoặc.
- Truy vấn `due` rỗng và hôm nay: khi không có việc khớp, `node todo.js due 2026-12-01` in `Không có việc đến hạn.` (mã 0); `node todo.js due` dùng ngày hôm nay của máy.
- `due` lỗi ngày và chỉ đọc: `node todo.js due 2026-13-40` và `node todo.js due abc` in một dòng lý do, thoát mã 1; sau khi chạy `node todo.js due 2026-12-31`, nội dung `todos.json` không đổi.
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | Mở rộng `add` hỗ trợ `--han <YYYY-MM-DD>` ở cuối lệnh, kiểm tra ngày đúng định dạng và có thật trên lịch, lưu trường `due` vào `todos.json` | `node kiem_tra.js 1` đạt `10/10` (nhóm 0 + nhóm 1); `todos.json` có `due` chỉ với việc có `--han` | Cần có dữ liệu `due` hợp lệ trong `todos.json` trước thì bước hiển thị và truy vấn mới có dữ liệu thật để chạy và kiểm |
| 2 | Cập nhật `list` để hiện `(hạn <ngày>)` cho việc có `due`, giữ nguyên việc không hạn và dữ liệu cũ (`todos_cu.json`); đảm bảo `done` giữ nguyên `due` | `node kiem_tra.js 2` đạt `14/14` (nhóm 0, 1, 2); `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` rỗng | Hiển thị chỉ đọc nhỏ và an toàn, xác nhận `due` tương thích ngược với dữ liệu cũ trước khi thêm logic lọc/sắp xếp mới |
| 3 | Thêm lệnh `due [<ngày>]` (mặc định hôm nay theo giờ máy), lọc chưa xong & có hạn `<= <ngày>`, sắp xếp hạn rồi id, đánh dấu `, quá hạn`, báo rỗng, kiểm ngày, chỉ đọc | `node kiem_tra.js 3` đạt `20/20` (cả 4 nhóm); `todos.json` không đổi sau khi chạy `due` | Tách logic phức tạp nhất (lọc, sắp xếp, quá hạn, ngày hôm nay địa phương) ra bước cuối khi nền tảng dữ liệu và hiển thị đã ổn định |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Fast | Xin duyệt từng lệnh terminal và từng thay đổi tệp | Phạm vi gọn trong `add` và hàm kiểm tra ngày; duyệt diff kỹ để chắc không chạm `list` và không tự cuộn ngày sai |
| 2 | Fast | Xin duyệt từng lệnh terminal và từng thay đổi tệp | Thay đổi rất nhỏ trong hàm `list`, rủi ro thấp, đọc diff vài dòng là kiểm được ngay tương thích dữ liệu cũ |
| 3 | Planning (kiểm kỹ từng nhánh) | Xin duyệt từng lệnh terminal và từng thay đổi tệp | Nhiều nhánh logic (mặc định hôm nay theo giờ máy, lọc, sắp xếp đa tiêu chí, quá hạn, chỉ đọc) dễ sai biên nên cần rà kế hoạch và từng dòng diff |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Chấp nhận ngày không có thật trên lịch như `2026-02-30` hoặc `2026-04-31` | Chỉ kiểm regex `/^\d{4}-\d{2}-\d{2}$/` hoặc gọi `new Date('2026-02-30')` không so ngược lại năm/tháng/ngày (JS tự cuộn sang tháng 3) | `node todo.js add A --han 2026-02-30` và `node kiem_tra.js 1`: phải in 1 dòng lỗi, mã thoát 1, `todos.json` không đổi |
| Lệch ngày hôm nay ở `due` do dùng UTC (`toISOString().slice(0, 10)`) | Thói quen phổ biến trong JS dùng `toISOString()`, dễ lệch 1 ngày ở múi giờ Việt Nam (UTC+7) vào buổi sáng | Chạy `node todo.js due` khi có việc hạn đúng ngày máy (hoặc đối chiếu `homNay()` trong `kiem_tra.js 3`): phải khớp ngày địa phương |
| Ghi thừa `"due": null` / `"due": ""` cho việc không hạn, hoặc làm mất `due` khi `done` | Agent có thể khởi tạo cố định `{ id, title, done, due: null }` hoặc dựng lại object task trong `done` | Đọc `todos.json` sau `node todo.js add B` (không được có khóa `"due"`) và chạy `node kiem_tra.js 2` ca `done trên dữ liệu có hạn không làm mất hạn` |
| Quên kiểm tra tên việc rỗng khi chỉ truyền `--han <ngày>` | Cắt 2 tham số cuối `--han <ngày>` xong quên kiểm `title === ''`, dẫn đến tạo việc có tên rỗng vi phạm `HOP_DONG.md` | Chạy `node todo.js add --han 2026-12-20`: phải in 1 dòng lỗi, mã thoát 1 và giữ nguyên `todos.json` |
| `due` ghi đè dữ liệu hoặc sắp xếp sai khi hai việc trùng hạn | Agent hay gọi `save()` theo thói quen hoặc quên tie-break theo `id` tăng dần | Chạy `node kiem_tra.js 3` (ca xếp hạn tăng + cùng hạn số nhỏ trước và ca `due chỉ đọc: todos.json không đổi`) |
