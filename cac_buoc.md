# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi tên trường `owner` thành `assignee` trong `src/tasks.js` và `src/report.js` | `npm test` và `node src/app.js 2026-12-11 \| diff ban_luu.txt -` và `node src/app.js 2026-12-11 Nam` | 4/4 test đạt; báo cáo chung khớp hoàn toàn `ban_luu.txt`; báo cáo riêng Nam không đổi |
| 2 | Thêm thành viên `'Ánh'` vào mảng `team` trong `src/team.js` | `npm test` và `node src/app.js 2026-12-11` và `node src/app.js 2026-12-11 Nam` | 4/4 test đạt; báo cáo chung có dòng `- Ánh: 0` sau `- An: 1`; báo cáo riêng Nam không đổi |
| 3 | Thêm mục `Việc chưa giao:` vào cuối `weeklyReport` trong `src/report.js` cho các việc `!t.done && !t.assignee` | `npm test` và `node src/app.js 2026-12-11` và `node src/app.js 2026-12-11 Nam` | 4/4 test đạt; cuối báo cáo chung có `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`; báo cáo riêng Nam không đổi |

## Chi tiết từng bước

### Bước 1: Đổi tên trường `owner` thành `assignee`
- **Mục tiêu:** Cập nhật tên trường người phụ trách từ `owner` sang `assignee` nhưng giữ nguyên hoàn toàn hành vi và đầu ra của ứng dụng.
- **Tệp dự kiến sửa:** `src/tasks.js`, `src/report.js`
- **Thay đổi cụ thể:**
  - `src/tasks.js`: đổi key `owner:` thành `assignee:` ở cả 7 công việc (`T1`–`T7`).
  - `src/report.js`: đổi các truy cập `t.owner` thành `t.assignee` trong `groupByOwner`, `overdueByOwner`, `weeklyReport`, `line`, `personalReport`.
- **Lệnh kiểm tra:** `npm test`, `node src/app.js 2026-12-11`, `node src/app.js 2026-12-11 Nam`, `git diff`
- **Điều kiện đạt trước khi commit:** `npm test` đạt 4/4; báo cáo chung khớp `ban_luu.txt`; báo cáo riêng Nam giống hệt bản gốc; không sửa `test/`, `package.json`, `ban_luu.txt`.
- **Thông điệp commit:** `Bước 1: đổi owner thành assignee`

### Bước 2: Thêm thành viên Ánh vào nhóm
- **Mục tiêu:** Bổ sung thành viên `Ánh` vào danh sách nhóm để thống kê việc trễ theo người hiển thị thêm `- Ánh: 0`.
- **Tệp dự kiến sửa:** `src/team.js`
- **Thay đổi cụ thể:** Thêm `'Ánh'` vào mảng `team` trong `src/team.js`.
- **Lệnh kiểm tra:** `npm test`, `node src/app.js 2026-12-11`, `node src/app.js 2026-12-11 Nam`, `git diff`
- **Điều kiện đạt trước khi commit:** `npm test` đạt 4/4; báo cáo chung có dòng `- Ánh: 0` (chưa có phần `Việc chưa giao:`); báo cáo riêng Nam giữ nguyên.
- **Thông điệp commit:** `Bước 2: thêm thành viên Ánh`

### Bước 3: Thêm phần việc chưa giao vào báo cáo chung
- **Mục tiêu:** Hiển thị danh sách các việc chưa hoàn thành và chưa có người phụ trách ở cuối báo cáo chung.
- **Tệp dự kiến sửa:** `src/report.js`
- **Thay đổi cụ thể:** Trong `weeklyReport(tasks, now)`, lọc các việc `!t.done && !t.assignee`, định dạng mỗi việc thành `- ${t.title} · ${dm(t.due)}`, và nối sau mục `Việc chưa giao:` ở cuối mảng dòng trả về.
- **Lệnh kiểm tra:** `npm test`, `node src/app.js 2026-12-11`, `node src/app.js 2026-12-11 Nam`, `git diff`
- **Điều kiện đạt trước khi commit:** `npm test` đạt 4/4; báo cáo chung khớp chính xác mẫu đề bài; báo cáo riêng Nam giữ nguyên.
- **Thông điệp commit:** `Bước 3: thêm danh sách việc chưa giao`
