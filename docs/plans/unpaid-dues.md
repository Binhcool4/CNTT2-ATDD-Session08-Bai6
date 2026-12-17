# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang hoạt động chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Thêm `src/dues.js` chứa hàm thuần `unpaidLines(entries, members, month)` tính và định dạng các dòng cần in. `src/app.js` đọc đối số dòng lệnh, kiểm tra thiếu/sai dạng tháng bằng `parseMonth`, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in kết quả và đặt mã thoát. Không ghi hay sửa `data/`.

**Tech Stack:** Node.js, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`).
- Dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn, không viết hàm mới cho tháng, tiền, tên.
- `src/app.js` chỉ nối lệnh, đọc đối số, in và đặt mã thoát; tính toán nằm trong `src/dues.js`.
- Lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/`; không cài thêm gói npm.
- Xong mỗi task thì dừng để Nam đọc diff, không tự ý ghi nhận thay đổi vào lịch sử git.
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Viết `src/dues.js` và test đơn vị cho `unpaidLines`

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]` (`src/dues.js`).

- [ ] **Step 1: Tạo `src/dues.js` với hàm `unpaidLines(entries, members, month)`**

Lọc khoản trong tháng bằng `entriesOfMonth(entries, month)`, chỉ lấy khoản nộp (`amount > 0`), bỏ qua khoản chi (`amount < 0`). Nếu tháng chưa có khoản nộp nào (`deposits.length === 0`), trả về `['Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.']`. Ngược lại, duyệt các thành viên `active === true` theo đúng thứ tự trong `members`, cộng dồn khoản nộp khớp tên bằng `samePerson`; nếu tổng nộp `< MONTHLY_DUES`, thêm vào danh sách thiếu (`MONTHLY_DUES - paid`). Nếu không ai thiếu, trả về `['Tháng <MM/YYYY>: mọi người đã nộp đủ.']`. Ngược lại, trả về dòng tiêu đề `Tháng <MM/YYYY>: <số người> người chưa nộp đủ (mức <vnd(MONTHLY_DUES)>)` và từng dòng `- <tên>: còn thiếu <vnd(số thiếu)>`.

- [ ] **Step 2: Tạo `test/dues.test.js` kiểm tra `unpaidLines`**

Viết test bằng `node:test` và `node:assert/strict` cho `unpaidLines` trên dữ liệu thật (`loadEntries()`, `loadMembers()`): tháng `2026-11` (cộng dồn `"bình "` + `"Bình"`, bỏ qua khoản chi của Linh, bỏ qua An `active: false`), tháng `2026-10` (mọi người đủ), tháng `2026-12` (chưa có khoản nộp nào).

- [ ] **Step 3: Chạy test và dừng để Nam đọc diff**

Run: `npm test`
Expected: 6 test cũ và toàn bộ test mới trong `test/dues.test.js` đều qua (0 fail), mã thoát 0.

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` cho các tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`), `loadEntries`, `loadMembers` (`src/ledger.js`), `unpaidLines` (`src/dues.js`).
- Produces: nhánh `command === 'unpaid'` trong `main(args)` của `src/app.js` (in từng dòng kết quả ra stdout, mã thoát 0).

- [ ] **Step 1: Sửa `src/app.js` thêm nhánh `command === 'unpaid'`**

Khi `command === 'unpaid'`, đọc `month = parseMonth(monthText)`, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log` và trả về `0`. Cập nhật thông báo lệnh không có thành `total, unpaid`.

- [ ] **Step 2: Kiểm các trường hợp tháng hợp lệ theo spec và dừng để Nam đọc diff**

Run: `node src/app.js unpaid 2026-11`
Expected:
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
Mã thoát 0.

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.` (mã thoát 0).

Run: `node src/app.js unpaid 2026-12`
Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` (mã thoát 0).

---

### Task 3: Xử lý lỗi thiếu tháng, sai dạng tháng và kiểm tra hồi quy phần cũ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`).
- Produces: kiểm tra `monthText === undefined` và `!month` cho nhánh `unpaid` trong `main(args)` của `src/app.js` (in lỗi ra stderr qua `console.error`, mã thoát 1).

- [ ] **Step 1: Bổ sung kiểm tra đầu vào trong nhánh `unpaid` của `src/app.js`**

Nếu `monthText === undefined`, in `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả về `1`. Nếu `!parseMonth(monthText)`, in `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả về `1`.

- [ ] **Step 2: Kiểm các trường hợp lỗi và phần cũ theo spec, dừng để Nam đọc diff**

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>` (in ra stderr, mã thoát 1).

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` (in ra stderr, mã thoát 1).

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` (mã thoát 0).

Run: `npm test`
Expected: toàn bộ test qua hết (0 fail), mã thoát 0.

Run: `git status --short`
Expected: chỉ có `src/dues.js`, `test/dues.test.js`, `src/app.js` thay đổi; `data/` không đổi, mã thoát 0.
