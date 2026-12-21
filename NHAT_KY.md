# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: Trương Công Quý
- Lớp: CNTT1
- Ngày làm: 2026-12-21

Mỗi bước điền một khối. Cột "Quyết định" chỉ ghi Giữ, Sửa hoặc Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

## Bước 1: add có hạn

- Chế độ và mức hỏi trước đã dùng: Fast, xin duyệt từng lệnh terminal và từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | `10/10 tình huống đạt.`; hỏng (nếu có): không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng đúng 1 tệp: `M todo.js` (`1 file changed, 29 insertions(+), 2 deletions(-)`) |
| Chạy thật | `node todo.js add Gửi lịch demo --han 2026-12-21`, `node todo.js add B`, và 4 ca lỗi (`2026-02-30`, `20-12-2026`, `--han` thiếu ngày, `--han 2026-12-20` thiếu tên) | `#4` in `Đã thêm #4: Gửi lịch demo (hạn 2026-12-21)` và lưu `due: "2026-12-21"`; `#5` in `Đã thêm #5: B` không có khóa `due`; 4 ca lỗi đều in 1 dòng và `exit=1` |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không in gì (`diff_exit=0`, hai bản giống hệt nhau) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `isValidDate` kiểm cả regex `YYYY-MM-DD` lẫn ngày có thật bằng `Date.UTC` rồi so ngược năm/tháng/ngày | Giữ | Chặn được cả sai định dạng lẫn ngày tự cuộn như `2026-02-30` |
| Việc không truyền `--han` không có trường `due`; việc có `--han` mới thêm `due` | Giữ | Đúng `HOP_DONG_V2.md`, không làm bẩn JSON cũ |
| Chưa đụng hàm `list` và chưa thêm lệnh `due` | Giữ | Đúng ranh giới Bước 1; `ban_luu_b1.txt` và `ban_sau_b1.txt` khớp 100% |
| Khi kiểm `add --han 2026-12-20` (tên rỗng) vẫn báo lỗi `Tên việc không được rỗng.` (`exit=1`) | Giữ | Không lọt dữ liệu tên rỗng dù có `--han` |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 10/10 | Sau khi xử lý: 10/10

## Bước 2: list hiện hạn

- Chế độ và mức hỏi trước đã dùng: Fast, xin duyệt từng lệnh terminal và từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | `14/14 tình huống đạt.` (nhóm 0, 1, 2 đều đạt) |
| Diff | `git status --short`, `git diff --stat` | Agent đụng đúng 1 tệp: `M todo.js` (`1 file changed, 2 insertions(+), 1 deletion(-)`) |
| Chạy thật | `node todo.js add Nộp báo cáo --han 2026-12-20`, `node todo.js add Việc thường`, `node todo.js list`, `node todo.js done 4`, `node todo.js list` | `#4 [ ] Nộp báo cáo (hạn 2026-12-20)`, `#5 [ ] Việc thường`; sau `done 4` vẫn giữ `#4 [x] Nộp báo cáo (hạn 2026-12-20)` |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không in gì (`diff_exit=0`, hai bản giống hệt nhau) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ thêm 1 dòng biến `dueText = t.due ? \` (hạn ${t.due})\` : ''` trong `list()` | Giữ | Tối giản, dễ đọc, tương thích ngược hoàn toàn với dữ liệu cũ không có trường `due` |
| `done 4` không làm mất hạn của việc #4 | Giữ | `done` chỉ cập nhật `task.done = true`, giữ nguyên các trường khác của object |
| Không thấy chỗ hỏng nào ở bước 2 | Giữ | `14/14` đạt, diff chỉ `+2/-1` dòng trong `todo.js`, bản lưu dữ liệu cũ khớp 100% |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 14/14 | Sau khi xử lý: 14/14

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: ...

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | ... |
| Diff | ... | ... |
| Chạy thật | ... | ... |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | ... |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| ... | ... | ... |

Số lượt gửi cho agent: ... | Số lần quay lui: ... | Bộ kiểm tra ngay khi agent báo xong: .../... | Sau khi xử lý: .../...
