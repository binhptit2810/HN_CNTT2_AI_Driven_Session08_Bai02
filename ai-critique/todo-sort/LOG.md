# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Đặng Thanh Bình
- Lớp: HN_CNTT2
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu; cho chọn xếp theo tên nữa" | `sed -n 7p docs/specs/sort-tasks.md` khớp `cat ../linh-request.txt` |
| `docs/specs/sort-tasks.md` dòng 14–15 (tiêu chí 4 và 5) | Dữ liệu | Giữ | Không gửi `sort` trả đủ 6 việc #1–#6 đúng như hiện nay; tiêu chí 5 kiểm hồi quy bằng `npm run check` và `data/` không đổi | `node scripts/try-request.js GET /tasks` trả HTTP 200 với đủ 6 việc #1 đến #6 |
| `docs/specs/sort-tasks.md` dòng 11–12 (tiêu chí 1 và 2: `due_date`, `-due_date`) | Dữ liệu | Sửa | Agent bỏ sót việc #4 (`"due_date": null`), làm danh sách chỉ còn 5 việc. Sửa để luôn giữ đủ 6 việc, đưa #4 xuống cuối (ghi đề xuất chờ chị Linh duyệt) | `cat data/tasks.json` cho thấy việc #4 `"Đặt phòng họp tầng 3"` có `"due_date": null` |
| `docs/specs/sort-tasks.md` dòng 13 (tiêu chí 3: `sort=title`) | Dữ liệu | Sửa | Agent xếp `#2, #1, #3, #5, #6, #4` đẩy chữ `Đ` xuống cuối theo mã ký tự ASCII/UTF-16; đúng thứ tự tiếng Việt (`localeCompare(..., 'vi')`) phải là `#2, #1, #4, #3, #5, #6` | `node -e "console.log(require('./data/tasks.json').sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(x=>x.id))"` in `[2, 1, 4, 3, 5, 6]` |
| `docs/specs/sort-tasks.md` sau dòng 13 (thiếu `-title`, `done=false&sort=due_date`, `sort` sai và `sort` rỗng) | Mã | Sửa | Hà dặn dấu trừ là xếp ngược, hay gọi kèm `done=false`, và `sort` sai phải báo lỗi như `done=maybe` (400 `INVALID_QUERY`) nhưng spec thiếu sạch các tiêu chí này | `git grep -n "INVALID_QUERY" src` → `src/routes/tasks.js:11` trả 400 `INVALID_QUERY` khi `done` sai; đối chiếu `cat ../agent-session.txt` dòng 9–10 |
| `docs/plans/sort-tasks.md` dòng 31, 35 (Task 1 `compareByDue`) | Dữ liệu | Sửa | `due_date` dùng `localeCompare` sẽ crash khi gặp `due_date: null`, còn lệnh kiểm dòng 35 cố tình `.filter(x => x.due_date)` để né việc #4. Sửa hàm xử lý `null` và kiểm trên đủ 6 việc | `sed -n '31,36p' docs/plans/sort-tasks.md` cho thấy lệnh kiểm lọc bỏ việc #4 |
| `docs/plans/sort-tasks.md` dòng 43–60 (Task 2 quá to và `Expected:` mơ hồ) | Đối chiếu | Sửa | Task 2 gộp toàn bộ logic nối route, báo lỗi, cập nhật `docs/api.md`, xếp tên bằng so sánh chuỗi (sai chữ `Đ`), và ghi `Expected: danh sách đã được xếp theo hạn, chạy ổn là xong.` Tách thành Task 2 và Task 3 nhỏ hơn với `Run:`/`Expected:` cụ thể | `grep -n "Run:\|Expected:" docs/plans/sort-tasks.md` cho thấy Task 2 chỉ có 1 lệnh kiểm với Expected mơ hồ |
| `docs/plans/sort-tasks.md` dòng 63–68 (Task 3 "Kiểm tra lại toàn bộ") | Đối chiếu | Loại bỏ | Task 3 không đổi tệp, không có lệnh `Run:` và `Expected:`, chỉ viết "đảm bảo mọi thứ hoạt động đúng, không có lỗi gì". Loại bỏ và phân bổ lệnh kiểm cụ thể vào Task 1, 2, 3 mới | `sed -n '63,68p' docs/plans/sort-tasks.md` không có dòng `Run:` nào |
