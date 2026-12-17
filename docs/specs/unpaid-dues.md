# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người đang trong nhóm chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu chỉ đọc là `data/ledger.json` và `data/members.json` hiện có. Chỉ tính thành viên `active: true` lúc chạy lệnh, cộng dồn các khoản nộp (số dương) trong tháng theo `samePerson`, bỏ qua khoản chi (số âm), so với `MONTHLY_DUES` (100.000 đ), in theo thứ tự trong `data/members.json`. Mỗi tiêu chí: lệnh → kết quả in ra đúng từng chữ → mã thoát.
1. `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. `node src/app.js unpaid 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. `node src/app.js unpaid` → in lỗi `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
5. `node src/app.js unpaid 2026-13` → in lỗi `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
6. Không ảnh hưởng phần cũ: `npm test` qua hết → mã thoát 0; `node src/app.js total 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0; `data/ledger.json` và `data/members.json` không đổi.

## Ngoài phạm vi
- Tự gửi tin nhắn nhắc.
- Ghi hay sửa `data/ledger.json`, `data/members.json`.
- Chuyển tiền nộp dư sang tháng sau.
- Tính theo ngày vào nhóm hoặc ngày rời nhóm (chỉ xét `active` lúc chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
