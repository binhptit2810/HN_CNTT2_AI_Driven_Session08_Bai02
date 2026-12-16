# Tìm kiếm và lọc GET /tasks Implementation Plan

**Spec:** `docs/specs/task-search-filter.md`

> Plan lập từ spec đã duyệt. Làm xong mỗi task thì dừng để Nam đọc diff và tự commit, chưa sang task sau.

**Goal:** Mở rộng `GET /tasks` hỗ trợ tìm kiếm (`q`) và lọc (`done`, `assignee_id`, `due_from`, `due_to`), kết hợp phép AND, báo lỗi 400 `INVALID_QUERY` khi tham số lạ hoặc sai dạng.

**Architecture:** Tách phần chuẩn hóa chuỗi tìm kiếm và kiểm tra/lọc query vào `src/utils/task-filter.js`; `handleListTasks` trong `src/routes/tasks.js` chỉ gọi helper, trả lỗi qua `sendError` hoặc trả mảng việc qua `sendJson`; bổ sung test mới ở `test/task-filter.test.js` và cập nhật bảng API ở `docs/api.md`.

**Tech Stack:** Node 22, CommonJS, `node:http`, `node:test` (không thêm gói npm).

## Global Constraints

- Tham số query và trường JSON viết `snake_case`: `q`, `done`, `assignee_id`, `due_from`, `due_to`.
- Tận dụng `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`), `sendJson`, `sendError` (`src/utils/http.js`).
- Không sửa `data/`, test có sẵn, `scripts/`, `tools/`, `package.json`; không cài gói npm; không tự commit.
- `npm run check` phải đạt `Kiểm tên: 0 lỗi.` và qua hết test sau mỗi task.

---

### Task 1: Chuẩn hóa chuỗi tìm kiếm tiếng Việt và kiểm tra query đầu vào

**Files:**
- Create: `src/utils/task-filter.js`
- Create: `test/task-filter.test.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`).
- Produces:
  - `normalizeSearchText(text) -> string`: chuyển chữ thường, bỏ dấu tiếng Việt (gồm `đ`/`Đ` thành `d`), bỏ khoảng trắng thừa ở đầu, cuối và gộp nhiều khoảng trắng liên tiếp thành một dấu cách.
  - `parseTaskQuery(query) -> { ok: true, filters } | { ok: false, message }`: chỉ chấp nhận 5 khóa `{ q, done, assignee_id, due_from, due_to }`; từ chối tham số lạ; kiểm tra `done` (`parseFlag`), `assignee_id` (`parseId`), `due_from`/`due_to` (`isValidDate`), và `due_from <= due_to`; coi `q=` hoặc chỉ khoảng trắng là không lọc.

- [ ] **Step 1: Viết `normalizeSearchText` và `parseTaskQuery` trong `src/utils/task-filter.js`**
- [ ] **Step 2: Viết test đơn vị cho hai hàm trong `test/task-filter.test.js`** (gồm hoa/thường, không dấu, khoảng trắng thừa, `q=`, tham số lạ, `assignee_id=abc`, `due_from=2026-02-30`, `due_from > due_to`).
- [ ] **Step 3: Kiểm tra**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, 6 test cũ và các test mới trong `test/task-filter.test.js` đều pass (`fail 0`).

Dừng để Nam đọc diff và tự commit.

---

### Task 2: Viết hàm lọc danh sách việc và nối tìm kiếm `q` vào `GET /tasks`

**Files:**
- Modify: `src/utils/task-filter.js`
- Modify: `src/routes/tasks.js`
- Modify: `test/task-filter.test.js`

**Interfaces:**
- Consumes: `normalizeSearchText`, `parseTaskQuery` (Task 1).
- Produces:
  - `filterTasks(tasks, filters) -> Task[]` trong `src/utils/task-filter.js` (lọc AND theo `q`, `done`, `assignee_id`, `due_from`, `due_to`, loại `due_date: null` khi có lọc hạn, giữ nguyên thứ tự).
  - `handleListTasks` trong `src/routes/tasks.js` dùng `parseTaskQuery` + `filterTasks`, trả 400 `INVALID_QUERY` khi `ok === false`.

- [ ] **Step 1: Thêm `filterTasks(tasks, filters)` vào `src/utils/task-filter.js`**
- [ ] **Step 2: Nối `parseTaskQuery` và `filterTasks` trong `handleListTasks` (`src/routes/tasks.js`)**
- [ ] **Step 3: Kiểm tra tìm kiếm theo tên `q` (hoa/thường, không dấu, khoảng trắng thừa, rỗng, không có kết quả)**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao"`
Expected: HTTP 200, việc #3.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc (#1, #2, #3, #4, #5, #6).

Run: `node scripts/try-request.js GET "/tasks?q=khong ton tai"`
Expected: HTTP 200, `[]` (mảng rỗng).

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi test đều pass (`fail 0`).

Dừng để Nam đọc diff và tự commit.

---

### Task 3: Kiểm tra lọc theo người phụ trách, khoảng hạn và kết hợp nhiều bộ lọc

**Files:**
- Modify: `test/task-filter.test.js`

**Interfaces:**
- Consumes: `handleListTasks` (Task 2), `startApp` (`test/test-helpers.js`).
- Produces: bộ test tích hợp HTTP trong `test/task-filter.test.js` cho `assignee_id`, `due_from`, `due_to` và kết hợp nhiều bộ lọc.

- [ ] **Step 1: Bổ sung test HTTP trong `test/task-filter.test.js`** kiểm `assignee_id`, `due_from`/`due_to` (loại việc #4 có `due_date: null`), kết hợp `q` + `done` + `assignee_id`, và trường hợp kết hợp trả về `[]`.
- [ ] **Step 2: Kiểm tra từng bộ lọc và kết hợp bộ lọc trên dữ liệu thật**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, việc #2, #3.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc #2, #3, #5 (loại việc #4 chưa đặt hạn).

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, việc #3, #6.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, việc #1, #2.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"`
Expected: HTTP 200, việc #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"`
Expected: HTTP 200, việc #3.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-01&due_to=2026-12-31"`
Expected: HTTP 200, `[]` (mảng rỗng).

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi test đều pass (`fail 0`).

Dừng để Nam đọc diff và tự commit.

---

### Task 4: Cập nhật `docs/api.md`, kiểm đầu vào sai và hồi quy phần cũ

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `handleListTasks` (Task 2).
- Produces: dòng `GET /tasks` trong `docs/api.md` liệt kê đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi 400 `INVALID_QUERY`.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong `docs/api.md`** ghi rõ 5 tham số query và quy tắc trả 400 `INVALID_QUERY` khi tham số lạ hoặc sai dạng.
- [ ] **Step 2: Kiểm tra các trường hợp báo lỗi 400 `INVALID_QUERY` và phần cũ không đổi**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?search=demo"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi test cũ và mới đều pass (`fail 0`).

Run: `git status --short data/`
Expected: không in gì (dữ liệu thật trong `data/` không bị sửa).

Dừng để Nam đọc diff và tự commit.
