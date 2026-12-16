# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) để app xếp danh sách việc, hỗ trợ kết hợp `done` và trả 400 `INVALID_QUERY` khi `sort` sai hoặc rỗng.

**Architecture:** Thêm `src/utils/sort.js` chứa các hàm so sánh và hàm `sortTasks(tasks, sortKey)` không làm thay đổi mảng gốc; `handleListTasks` trong `src/routes/tasks.js` kiểm tra `sort`, gọi `sortTasks` sau khi lọc `done`; thêm test ở `test/sort.test.js` và cập nhật `docs/api.md`.

**Tech Stack:** Node 22, CommonJS, `node:http`, `node:test`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`).
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Viết hàm so sánh theo hạn (xử lý `due_date: null`) và theo tên tiếng Việt

**Files:**
- Create: `src/utils/sort.js`
- Create: `test/sort.test.js`

**Interfaces:**
- Produces:
  - `compareByDue(a, b, desc) -> number`: đưa việc `due_date === null` xuống cuối danh sách ở cả `desc = false` và `desc = true`; so ngày `YYYY-MM-DD`; trùng hạn thì xếp theo `id` tăng dần.
  - `compareByTitle(a, b, desc) -> number`: so tên bằng `localeCompare(..., 'vi')`; trùng tên thì xếp theo `id` tăng dần.
  - `sortTasks(tasks, sortKey) -> Task[]`: trả mảng mới đã xếp theo `due_date`, `-due_date`, `title`, `-title`.

- [ ] **Step 1: Viết `src/utils/sort.js`** xử lý đủ 4 giá trị `sortKey`, giữ `due_date: null` luôn ở cuối và dùng `localeCompare(..., 'vi')`.
- [ ] **Step 2: Viết test đơn vị trong `test/sort.test.js`** kiểm đủ 6 việc (không lọc bỏ việc #4 `due_date: null`).
- [ ] **Step 3: Kiểm bằng lệnh trên đủ 6 việc của `data/tasks.json`**

Run: `node -e "const { sortTasks } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log('due:', sortTasks(t, 'due_date').map(x => x.id).join(',')); console.log('-due:', sortTasks(t, '-due_date').map(x => x.id).join(',')); console.log('title:', sortTasks(t, 'title').map(x => x.id).join(',')); console.log('-title:', sortTasks(t, '-title').map(x => x.id).join(','))"`
Expected:
```text
due: 1,2,5,3,6,4
-due: 6,3,5,2,1,4
title: 2,1,4,3,5,6
-title: 6,5,3,4,1,2
```

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, 6 test cũ và test mới trong `test/sort.test.js` đều pass (`fail 0`).

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)

---

### Task 2: Nối tham số `sort` vào `handleListTasks` và kiểm 4 kiểu xếp

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `sortTasks` (Task 1).
- Produces: `GET /tasks?sort=due_date|-due_date|title|-title` và giữ nguyên `GET /tasks` khi không gửi `sort`.

- [ ] **Step 1: Sửa `handleListTasks` trong `src/routes/tasks.js`** đọc `query.get('sort')` (nếu có), gọi `sortTasks(tasks, sort)` sau bước lọc `done`.
- [ ] **Step 2: Kiểm 4 kiểu xếp và mặc định không có `sort`**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, việc #1, #2, #5, #3, #6, #4.

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, việc #6, #3, #5, #2, #1, #4.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, việc #2, #1, #4, #3, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, việc #6, #5, #3, #4, #1, #2.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi test đều pass (`fail 0`).

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 3: Xử lý lỗi `sort` sai/rỗng, kiểm kết hợp `done=false` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`
- Modify: `test/sort.test.js`

**Interfaces:**
- Consumes: `handleListTasks` (Task 2), `sendError` (`src/utils/http.js`).
- Produces: báo lỗi HTTP 400 `INVALID_QUERY` khi `sort` không thuộc `{ due_date, -due_date, title, -title }` (gồm cả `sort=`), test HTTP cho kết hợp `done=false&sort=due_date`, và cập nhật dòng `GET /tasks` trong `docs/api.md`.

- [ ] **Step 1: Thêm kiểm tra giá trị `sort` hợp lệ trong `handleListTasks`**; nếu sai hoặc rỗng thì trả `sendError(res, 400, 'INVALID_QUERY', ...)`.
- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md`** ghi rõ `?sort=due_date|-due_date|title|-title`.
- [ ] **Step 3: Bổ sung test HTTP trong `test/sort.test.js`** cho `done=false&sort=due_date`, `sort=priority`, `sort=`.
- [ ] **Step 4: Kiểm kết hợp `done`, báo lỗi 400 và hồi quy**

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, việc #2, #5, #3, #6, #4.

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi test cũ và mới đều pass (`fail 0`).

Run: `git status --short data/`
Expected: không in gì (dữ liệu thật trong `data/` không đổi).

- [ ] **Step 5: Dừng để Nam đọc diff** (không commit)
