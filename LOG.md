# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Đặng Thanh Bình
- Lớp: HN_CNTT2
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `src/routes/tasks.js`, `docs/api.md`, `data/tasks.json`. Hỏi: "Hà và chị Linh cần tìm kiếm và lọc danh sách việc để làm gì trên app?" | Câu mở | "Hà: App sắp có màn hình 'Việc của nhóm' với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong docs/api.md, tên tham số các bạn đặt, nhớ ghi vào bảng đó." | Lời Hà |
| 2 | Hỏi: "Ô tìm kiếm cần tìm theo trường nào (chỉ tên việc hay cả người phụ trách), và có cần hỗ trợ gõ không dấu, không phân biệt hoa thường hay thừa khoảng trắng không? Đề xuất: chỉ tìm theo tên việc, bỏ dấu và không phân biệt hoa thường." | Lựa chọn | "Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ('dang nhap'), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." | Lời chị Linh |
| 3 | Hỏi: "Cần lọc theo những tiêu chí nào, khi bật nhiều bộ lọc thì kết hợp AND hay OR, và việc chưa đặt hạn (`due_date: null`) xử lý sao khi lọc theo hạn? Đề xuất: lọc `assignee_id`, `done`, `due_from`/`due_to`, kết hợp AND, loại việc `due_date: null`." | Lựa chọn | "Hà: Nút lọc gồm theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (API đã có), và theo hạn 'từ ngày ... đến ngày ...'. Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. Chị Linh: Sáng thứ Hai chị họp nhóm, cần xem việc của từng người có hạn trong tuần đó; việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời Hà |
| 4 | Hỏi: "Khi ô tìm gửi giá trị rỗng, không có kết quả, hoặc gửi tham số lạ/sai dạng thì API trả về thế nào? Đề xuất: tham số rỗng coi như không lọc, không có kết quả trả mảng rỗng `[]`, tham số lạ hoặc sai dạng trả 400 `INVALID_QUERY`." | Lựa chọn | "Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng, lúc đó hiện cả danh sách như chưa tìm. Không tìm thấy gì thì trả mảng rỗng. Gửi tham số mà server không hiểu thì báo lỗi 400 `INVALID_QUERY` giúp mình." | Lời Hà |
| 5 | Đưa 2 cách làm: (1) mở rộng query string của `GET /tasks` với `q`, `assignee_id`, `done`, `due_from`, `due_to` (snake_case, giữ nguyên dạng phản hồi); (2) tạo route mới `/tasks/search`. Đề xuất Cách 1. Hỏi chọn cách nào? | Cách làm | "Cách 1. Giữ nguyên dạng phản hồi của GET /tasks và chưa cần sắp xếp hay chia trang (lời chị Linh và Hà)." | Đồng ý đề xuất |
| 6 | Trình bày lại thiết kế (User story, 5 tham số `q`, `assignee_id`, `done`, `due_from`, `due_to`, quy tắc bỏ dấu/khoảng trắng, mã lỗi 400 `INVALID_QUERY`, ngoài phạm vi). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng rồi. Nhớ ghi thêm trường hợp `due_from > due_to` trả 400 `INVALID_QUERY`." | Mình quyết (chặn khoảng ngày ngược ngay ở đầu vào) |
| 7 | Báo đã ghi spec vào `docs/specs/task-search-filter.md`, dừng lại chờ duyệt và chưa lập plan. | Khác | (Chưa trả lời vội; commit nhật ký brainstorm trước rồi sang bước duyệt spec.) | Mình quyết (giữ đúng trình tự commit từng bước) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Mở rộng trực tiếp `GET /tasks` với các tham số query `q`, `assignee_id`, `done`, `due_from`, `due_to` viết `snake_case`, giữ nguyên dạng JSON phản hồi là mảng việc và giữ nguyên thứ tự hiện có (lời Hà, lời chị Linh, đề xuất của agent mình đồng ý).
- Tham số `q` chỉ tìm một phần trong tên việc (`title`), không phân biệt chữ hoa/chữ thường, bỏ dấu tiếng Việt (kể cả `đ`/`Đ`), bỏ khoảng trắng thừa ở đầu, cuối và giữa hai chữ; không tìm theo tên người phụ trách trong đợt này (lời chị Linh, lời Hà).
- Khi gửi `q=` (rỗng hoặc chỉ khoảng trắng) thì bỏ qua bộ lọc tìm kiếm và trả danh sách như chưa tìm; khi không có việc nào khớp thì trả HTTP 200 với mảng rỗng `[]` (lời Hà).
- Bộ lọc gồm `assignee_id` (số nguyên dương), `done` (`true`/`false`), khoảng hạn `due_from` và `due_to` (dạng `YYYY-MM-DD`, tính cả hai mốc); khi bật nhiều bộ lọc cùng lúc thì kết hợp bằng phép AND (lời Hà).
- Việc chưa đặt hạn (`due_date: null`) không khớp khi lọc theo `due_from` hoặc `due_to` (lời chị Linh).
- Tham số không hỗ trợ (tham số lạ) hoặc giá trị sai dạng (`assignee_id` không phải số nguyên dương, ngày không hợp lệ, `due_from > due_to`, `done` khác `true`/`false`) đều trả HTTP 400 với mã lỗi `INVALID_QUERY` (lời Hà, mình quyết).
- Ngoài phạm vi đợt này: tìm theo tên người phụ trách, sắp xếp, chia trang, đổi dạng phản hồi, giao diện trên app (lời chị Linh, lời Hà).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 7/7 mục đạt.
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự kiểm đối chiếu từng tiêu chí với `data/tasks.json` (việc #1 đến #6) và `requester-notes.md`; xác nhận đủ 7/7 loại trường hợp biên (hoa thường, không dấu, khoảng trắng thừa, tham số rỗng, tham số lạ, kết hợp nhiều bộ lọc, không có kết quả), đủ trường hợp 400 `INVALID_QUERY` (`assignee_id` sai, ngày không có thật, `due_from > due_to`, tham số lạ) và tiêu chí giữ phần cũ (`npm run check`).
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt (độ phủ 19/19 tiêu chí của spec).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Plan chia thành 4 task nhỏ đúng thứ tự phụ thuộc (Task 1 tạo `src/utils/task-filter.js` và test đơn vị; Task 2 nối vào `src/routes/tasks.js` và kiểm `q`; Task 3 kiểm lọc `assignee_id`, `due_from`/`due_to` và kết hợp AND; Task 4 cập nhật `docs/api.md`, kiểm đầu vào sai 400 và hồi quy). Mọi task đều có lệnh `Run:` và `Expected:` cụ thể, dừng đọc diff sau mỗi task theo `AGENTS.md`.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 6 | 0 | Không |
| Plan | 1 | 0 | Không |
