# Bài 6: Nhật ký giao agent dọn src/pricing.js từng bước

- Họ tên: TranQuangDuy
- Lớp: CNTT4
- Mô hình agent hiển thị trong ô trò chuyện của Antigravity (ghi "không thấy" nếu không có, ghi "tự dọn tay" nếu hết lượt): không thấy (không dùng Antigravity; thực hiện qua Copilot SDK trong VS Code).
- Mô hình quyền đang chọn (Request Review, Auto hay Turbo): không áp dụng (không dùng Antigravity).

Mức AI: AI-2 (agent viết mã dọn; em đọc diff, chạy điểm dừng, tự commit).

Mỗi lần giao một bước là một dòng, kể cả bước đỏ phải `git restore`. Cột "Điểm dừng" ghi lệnh em tự chạy (trong dấu backtick) và điều thấy. Cột "Quyết định" ghi Commit hoặc Restore.

| Bước | Việc giao agent | `npm test` sau bước (tests, pass, fail) | Điểm dừng | Quyết định | Mã commit hoặc lệnh restore |
|---|---|---|---|---|---|
| 1 | Đặt tên rõ nghĩa cho `k`, `t`, `m`, `s`; đổi `==` thành `===` | 15 tests, 15 pass, 0 fail | `npm test` xanh 15/15; `git status --short` chỉ báo `M src/pricing.js`; `git diff --stat -- test/` không có output; `git log --oneline -3` còn ba commit nền | Commit | e099c33 |
| 2 | Gom ba khối tính tiền theo kg trong `calculatePrice` vào bảng giá | 15 tests, 15 pass, 0 fail | `npm test` xanh 15/15; `git status --short` chỉ báo `M src/pricing.js`; `git diff --stat -- test/` không có output; `git log --oneline -3` hiện commit bước 1 | Commit | 0602a76 |
| 3 | Cho `invoiceLine` dùng chung bảng giá | 15 tests, 15 pass, 0 fail | `npm test` xanh 15/15; `git status --short` chỉ báo `M src/pricing.js`; `git diff --stat -- test/` không có output; `git log --oneline -3` hiện commit bước 2 | Commit | be60320 |

- Hộp hỏi xin quyền nào đã hiện ra, em chọn gì: không dùng Antigravity nên không có hộp hỏi quyền.
- Agent có sửa `test/`, sửa tệp khác, hay tự commit không? Em kiểm bằng lệnh nào: không sửa `test/` hay tệp khác; commit được tạo theo yêu cầu. Kiểm bằng `git status --short`, `git diff --stat -- test/`, `git log --oneline -3`.
