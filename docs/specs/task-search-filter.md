# Spec: tìm kiếm và lọc danh sách việc (`GET /tasks`)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động của nhóm (Hà và chị Linh), mình muốn tìm kiếm theo tên việc và lọc danh sách việc theo người phụ trách, trạng thái hoàn thành và khoảng hạn trên `GET /tasks`, để nhanh chóng tìm đúng việc cần xem và rà việc từng người trong buổi họp nhóm sáng thứ Hai.

## Tiêu chí chấp nhận
Chạy ở thư mục `todo-api`, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự hoặc mã lỗi.
1. Tìm theo một phần tên có dấu: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
2. Tìm không phân biệt chữ hoa, chữ thường: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, việc #1, #5.
3. Tìm khi gõ không dấu (gồm chữ `đ`): `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
4. Tìm khi gõ không dấu từ khóa khác: `node scripts/try-request.js GET "/tasks?q=bao cao"` → HTTP 200, việc #3.
5. Tìm khi có khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "` → HTTP 200, việc #1, #5.
6. Tham số tìm rỗng (người dùng xóa hết ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ 6 việc (#1, #2, #3, #4, #5, #6).
7. Không có kết quả khớp: `node scripts/try-request.js GET "/tasks?q=khong ton tai"` → HTTP 200, `[]` (mảng rỗng).
8. Lọc theo người phụ trách (`assignee_id`): `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, việc #2, #3.
9. Lọc theo khoảng hạn `due_from` và `due_to` (tính cả hai mốc, loại việc #4 chưa đặt hạn): `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5.
10. Lọc chỉ có `due_from` (loại việc chưa đặt hạn): `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, việc #3, #6.
11. Lọc chỉ có `due_to` (loại việc chưa đặt hạn): `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, việc #1, #2.
12. Kết hợp nhiều bộ lọc (`q`, `done`, `assignee_id`, phép AND): `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"` → HTTP 200, việc #5.
13. Kết hợp `assignee_id` và khoảng hạn (họp sáng thứ Hai): `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, việc #3.
14. Kết hợp bộ lọc nhưng không có việc nào thỏa tất cả (việc #4 của thành viên #1 chưa có hạn): `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-01&due_to=2026-12-31"` → HTTP 200, `[]` (mảng rỗng).
15. Đầu vào sai `assignee_id` không phải số nguyên dương: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
16. Đầu vào sai ngày không có thật ở `due_from`: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY`.
17. Đầu vào sai khoảng ngày ngược (`due_from > due_to`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY`.
18. Đầu vào sai tham số lạ (không hỗ trợ): `node scripts/try-request.js GET "/tasks?search=demo"` → HTTP 400, mã lỗi `INVALID_QUERY`.
19. Giữ phần cũ chạy đúng: `npm run check` → `Kiểm tên: 0 lỗi.`, 6/6 test cũ qua hết; `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY`.

## Ngoài phạm vi
- Tìm kiếm theo tên người phụ trách (chị Linh: để lần sau).
- Sắp xếp danh sách việc (chị Linh: giữ nguyên thứ tự như hiện nay).
- Chia trang / pagination (chị Linh: lần này chưa cần).
- Thay đổi cấu trúc JSON trả về của `GET /tasks` (Hà: giữ nguyên mảng việc).
- Giao diện ô tìm kiếm và nút lọc trên ứng dụng di động (việc của Hà).

## Ràng buộc (từ AGENTS.md)
- Tham số query và trường JSON viết `snake_case`: `q`, `done`, `assignee_id`, `due_from`, `due_to`.
- Dùng lại các hàm có sẵn: `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`), `sendJson`, `sendError` (`src/utils/http.js`).
- Lỗi trả bằng `sendError` với mã lỗi có sẵn `INVALID_QUERY` (HTTP 400).
- Cập nhật dòng `GET /tasks` trong `docs/api.md` khi triển khai.
- Không sửa `data/`, test có sẵn, `scripts/`, `tools/`, `package.json`; không cài gói npm; không tự commit.
