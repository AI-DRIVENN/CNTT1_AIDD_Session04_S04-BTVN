# Tổng kết

Họ tên: Trương Công Quý
Lớp: CNTT1

## 1. Số liệu

| Bước | Số lượt gửi cho agent | Số lần quay lui | Bộ kiểm tra lúc agent báo xong | Bộ kiểm tra sau xử lý | Tệp bị đổi ngoài `todo.js` |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 10/10 | 10/10 | Không |
| 2 | 1 | 0 | 14/14 | 14/14 | Không |
| 3 | 1 | 0 | 20/20 | 20/20 | Không |

## 2. Thử phá bản cuối

Ít nhất 2 tình huống ngoài bộ kiểm tra. Mỗi tình huống: lệnh, kết quả, và quyết định.

| Tình huống | Lệnh đã chạy | Kết quả | Quyết định (Giữ, Sửa, Loại bỏ) và vì sao |
|---|---|---|---|
| Tên việc rỗng hoặc toàn khoảng trắng khi có `--han` | `node todo.js add --han 2026-12-20` và `spawnSync('node', ['todo.js', 'add', '   ', '--han', '2026-12-20'])` | Cả hai đều in `Tên việc không được rỗng.` ra stderr, stdout rỗng, `exit=1` | Giữ — chặn đúng dữ liệu tên rỗng dù có `--han` |
| Phân biệt năm không nhuận và năm nhuận | `node todo.js add "Test 2026" --han 2026-02-29` rồi `node todo.js add "Test 2024" --han 2024-02-29` | `2026-02-29` báo `Ngày không có thật: "2026-02-29".` (`exit=1`); `2024-02-29` in `Đã thêm #4: Test 2024 (hạn 2024-02-29)` (`exit=0`) | Giữ — `isValidDate()` kiểm lịch thật chính xác kể cả năm nhuận |
| `--han` xuất hiện ở giữa tên việc | `node todo.js add Ghi chu --han hom qua --han 2026-12-25` | In `Đã thêm #5: Ghi chu --han hom qua (hạn 2026-12-25)` (`exit=0`) | Giữ — chỉ tách đúng cặp `--han <ngày>` ở cuối lệnh theo `HOP_DONG_V2.md` |
| Gọi lệnh `due` từ thư mục khác (`bai6/`) | `node todo-btvn/todo.js due 2026-12-25` | In đúng `#4 [ ] Test 2024 (hạn 2024-02-29, quá hạn)` và `#5 [ ] Ghi chu --han hom qua (hạn 2026-12-25)` (`exit=0`) | Giữ — đọc đúng `todos.json` cạnh `todo.js` bằng `path.join(__dirname, 'todos.json')` |
| Truyền chuỗi rỗng `""` cho `due` | Trong PowerShell 5.1: `node todo.js due ""`; đối chứng bằng `spawnSync('node', ['todo.js', 'due', ''])` | PowerShell 5.1 tự nuốt `""` nên `todo.js` hiểu là không truyền ngày (`exit=0`); qua `spawnSync` thì `todo.js` báo `Ngày không đúng định dạng YYYY-MM-DD: "".` (`exit=1`) | Giữ — logic `todo.js` đúng, sự khác biệt do cách PowerShell 5.1 truyền tham số rỗng cho tiến trình native |

## 3. Dự đoán so với thực tế

Quay lại mục 4 của `THIET_KE.md`. Với mỗi rủi ro bạn đoán: nó có xảy ra không, bạn thấy bằng lệnh nào. Rồi nêu **một rủi ro thực tế xảy ra mà bạn không đoán**.

| Rủi ro đã đoán | Có xảy ra không | Bằng chứng |
|---|---|---|
| Chấp nhận ngày không có thật trên lịch (`2026-02-30`, `2026-02-29`) | Không | `node kiem_tra.js 1` và thử phá `2026-02-29` đều báo `Ngày không có thật`, `exit=1`, `todos.json` giữ nguyên |
| Lệch ngày hôm nay do dùng UTC (`toISOString().slice(0, 10)`) | Không | `node kiem_tra.js 3` ca `due không đưa ngày: dùng ngày hôm nay của máy` đạt, và `node todo.js due` khớp `due 2026-12-21` |
| Ghi thừa `"due": null` / làm mất `due` khi chạy `done` | Không | `node kiem_tra.js 1` (việc không hạn không có `due`), `node kiem_tra.js 2` (done không làm mất hạn), và chạy thật `done 4` giữ `(hạn 2026-12-20)` |
| Quên kiểm tra tên việc rỗng khi chỉ có `--han` | Không | `node todo.js add --han 2026-12-20` in `Tên việc không được rỗng.` (`exit=1`) |
| `due` ghi đè dữ liệu hoặc xếp sai khi trùng hạn | Không | `node kiem_tra.js 3` đạt cả ca xếp hạn/id lẫn ca `due chỉ đọc: todos.json không đổi` |

Rủi ro không đoán trước: Khác biệt môi trường shell Windows PowerShell 5.1 — cả việc toán tử `>` ghi UTF-16LE làm lệch `git diff --no-index` lẫn việc PowerShell 5.1 tự bỏ tham số chuỗi rỗng `""` khi gọi `node todo.js due ""` (phải kiểm chéo bằng Node `spawnSync` mới thấy rõ bản chất).

## 4. Một lần "đã xong" nhưng chưa đúng

Trong lúc thử phá sau khi đã đạt `20/20` ở `node kiem_tra.js 3`, em chạy `node todo.js due ""` trên PowerShell 5.1 và bất ngờ nhận được `#4 [ ] Test 2024 (hạn 2024-02-29, quá hạn)` (`exit=0`) thay vì báo lỗi ngày sai định dạng. Nếu chỉ tin bộ kiểm tra `20/20` thì em đã bỏ qua tình huống này; nhờ tự chạy thử phá rồi kiểm chéo bằng `spawnSync('node', ['todo.js', 'due', ''])` mới xác định được `todo.js` xử lý đúng (`exit=1`, `Ngày không đúng định dạng YYYY-MM-DD: "".`) và nguyên nhân thực sự là PowerShell 5.1 tự cắt mất đối số `""`.

## 5. Nếu làm lại

Viết 3 điều bạn sẽ đổi (ở khung, ở cách chia bước, hoặc ở cách kiểm), mỗi điều một câu và nêu lý do dựa trên điều bạn thấy khi làm.

1. Ngay từ Bước 0 sẽ ghi rõ dùng Git Bash (hoặc script Node UTF-8) thay vì PowerShell 5.1 cho mọi lệnh chuyển hướng `>` và lệnh truyền đối số rỗng `""`, để tránh nhiễu mã hóa và mất tham số khi kiểm thử.
2. Trong khung Bước 1 (`LOI_GIAO.md`), bổ sung tiêu chí kiểm thử năm nhuận (`2024-02-29` hợp lệ, `2026-02-29` lỗi) và trường hợp `--han` xuất hiện ở giữa tên việc để khóa chặt hành vi biên sớm hơn.
3. Ở mục Thử phá, thêm kiểm tra `todos.json` byte-for-byte sau mỗi ca lỗi của `due` và `add` trên cả thư mục hiện tại lẫn thư mục cha, giúp khẳng định tuyệt đối không ghi nhầm tệp.

## 6. Kết quả cuối

Dán vào đây: kết quả `git log --oneline` và dòng cuối của `node kiem_tra.js` (phải `20/20`).

```text
f69b076 Bước 3: lệnh due
90de4df Yêu cầu bước 3
6a00838 Bước 2: list hiện hạn
a4169c1 Yêu cầu bước 2
0fb0185 Bước 1: add có hạn
f2d5c30 Yêu cầu bước 1
f769dba Thiết kế: hạn của việc
a23789f Điểm xuất phát
(commit thứ 9 "Tổng kết" nằm trên cùng sau khi commit tệp này)

20/20 tình huống đạt.
```
