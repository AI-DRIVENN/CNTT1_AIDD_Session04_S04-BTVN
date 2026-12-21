# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: ... (điền họ tên của bạn trước khi nộp)
- Lớp: ... (điền lớp của bạn trước khi nộp)
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast (trao đổi trực tiếp qua chat Agent)
- Cài đặt hỏi trước đã bật: Có (xác nhận từng lệnh terminal và thay đổi tệp; tự kiểm tra lại bằng ba nguồn)
- Ngày làm: 2026-12-21

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Kiểm môi trường | `node kiem_moi_truong.js` | Cả 4 dòng `ĐẠT` (`Node 24.11.1`, `Git 2.55.0.windows.2`, `user.name`, `user.email`) |
| Kiểm tra ban đầu | `node kiem_tra.js` | `5/8 tình huống đạt.` (hỏng ca 2, 3, 4 vì chưa có `undone`) |
| Điểm xuất phát | `git init; git add .; git commit -m "Điểm xuất phát"` | `[master (root-commit) cc964d0] Điểm xuất phát` (5 tệp) |
| Kiểm khung yêu cầu | `node ../../bai2/kiem_khung.js YEU_CAU.md 4 6` | Mọi dòng `ĐẠT` (`Hình thức khung ổn.`) |
| Commit khung | `git add YEU_CAU.md; git commit -m "Yêu cầu: lệnh undone"` | `[master a0ea140] Yêu cầu: lệnh undone` (1 tệp) |
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"`, `node todo.js done 1`, rồi ghi `node todo.js list` vào `../ban_luu.txt` (UTF-8) | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: chạy thật | `node todo.js undone 1` rồi `node todo.js list` | `Đã mở lại #1: Đặt phòng họp` (mã thoát 0); `#1 [ ] Đặt phòng họp`, `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: thử lỗi | `node todo.js undone 2`, `node todo.js undone abc`, `node todo.js undone`, `node todo.js undone 99` | Lần lượt: `Việc #2 chưa xong.`, `Số việc không hợp lệ: "abc".`, `Thiếu số việc.`, `Không có việc #99.` (đều 1 dòng, mã thoát 1) |
| Sau khi agent xong: bản sau | `node todo.js done 1` rồi ghi `node todo.js list` vào `../ban_sau.txt` (UTF-8) | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (`diff_exit=0`, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git status --short` và `git diff --stat` | `M todo.js` — `todo.js \| 17 +++++++++++++++--` (`1 file changed, 15 insertions(+), 2 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` trước và sau khi thêm `undone` | Trước khi giao: `5/8` đạt (hỏng ca 2, 3, 4). Sau khi thêm `undone`: `8/8 tình huống đạt.` |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ đúng 1 tệp bị sửa là `todo.js` (`+15/-2` dòng). Không có tệp mới, không đụng `HOP_DONG.md`, `kiem_tra.js`, `YEU_CAU.md`, `.gitignore`; `todos.json` được `.gitignore` bỏ qua |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, 4 trường hợp lỗi (`2`, `abc`, thiếu số, `99`), rồi `node todo.js done 1` và so `../ban_luu.txt` với `../ban_sau.txt` | `undone 1` in `Đã mở lại #1: Đặt phòng họp` (exit 0) và `list` hiện `#1 [ ]`. Cả 4 ca lỗi đều in đúng 1 dòng lý do, exit 1, không làm hỏng dữ liệu. `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không in gì (exit 0) |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` mới trong `todo.js` kiểm tra đủ 4 lỗi (`''`, không phải số, không tồn tại, chưa xong) và in `Đã mở lại #<số>: <tên việc>` | Giữ | Khớp `YEU_CAU.md`, `HOP_DONG.md`, qua 8/8 ca của `kiem_tra.js` |
| Cập nhật dòng hướng dẫn cách dùng ở `if (!commands[command])` thêm `\| undone <số>` | Giữ | Đồng bộ với danh sách lệnh hiện có trong `todo.js`, không ảnh hưởng 3 lệnh cũ |
| So `../ban_luu.txt` và `../ban_sau.txt` bằng `git diff --no-index` (lưu UTF-8 thay vì `>` của PowerShell 5.1) | Giữ | Tránh lỗi mã hóa UTF-16LE mà `CAI_DAT.md` đã cảnh báo; hai bản khớp 100% |
| Agent không tạo hay sửa thêm tệp nào ngoài `todo.js` | Giữ | Đúng ràng buộc "chỉ sửa `todo.js`" trong khung yêu cầu |

## 4. Số liệu

- Số lượt em gửi cho agent: 1 (một lượt giao khung từ `YEU_CAU.md`, đạt ngay 8/8)
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`)

## 5. Kết quả `git log --oneline`

(Trước khi commit kết quả `Thêm lệnh undone`; sau khi commit xong sẽ có thêm commit `Thêm lệnh undone` ở dòng đầu — có thể dán lại nếu cập nhật họ tên/lớp):

```text
a0ea140 Yêu cầu: lệnh undone
cc964d0 Điểm xuất phát
```
