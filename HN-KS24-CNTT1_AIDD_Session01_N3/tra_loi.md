# Trả lời bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | **Giữ** | Đúng phạm vi công việc được giao: đổi tên trường ngày hạn từ `due` sang `dueDate` trong danh sách công việc `T1`, `T2`, `T3` mà không sửa thêm nội dung ngoài yêu cầu. | `git status --short`, `git diff src/tasks.js`, `git add src/tasks.js`, `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | **Giữ** | Đúng phạm vi công việc được giao: cập nhật truy cập thuộc tính từ `t.due < today` thành `t.dueDate < today` trong hàm `overdue` để đồng bộ với tên trường mới trong `src/tasks.js` và giúp 4/4 bài test chạy đúng. | `git status --short`, `git diff src/filters.js`, `git add src/filters.js`, `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `package.json` | **Bỏ** | Ngoài phạm vi được giao: agent tự ý thêm trường `"version": "1.0.1"` vào cấu hình dự án trong khi chị Linh chỉ nhận đúng phần đổi tên trường `due` thành `dueDate`; cần khôi phục về bản ở commit `HEAD` trước đó. | `git status --short`, `git diff package.json`, `git restore package.json` |
| `src/app.js` | **Bỏ** | Ngoài phạm vi được giao: agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` vào cuối tệp; cần khôi phục về nguyên trạng của commit `HEAD` trước đó. | `git status --short`, `git diff src/app.js`, `git restore src/app.js` |
| `src/tasks.backup.js` | **Bỏ** | Ngoài phạm vi được giao: tệp sao lưu tạm do agent tự tạo thêm, chưa được Git theo dõi (`??` trong `git status --short`). Do `git restore` chỉ khôi phục tệp đã được Git theo dõi nên cần xóa trực tiếp tệp thừa này khỏi cây thư mục làm việc. | `git status --short`, `rm src/tasks.backup.js` (hoặc `Remove-Item src/tasks.backup.js` trên PowerShell) |
| `data/tasks.json` (trong `data/`) | **Giữ** *(giữ nguyên trên đĩa, nằm ngoài Git)* | Đây là dữ liệu thật của nhóm nằm trong thư mục `data/` đã được `.gitignore` bỏ qua (`!! data/`). Không đưa vào commit và tuyệt đối không xóa vì tệp không nằm trong lịch sử Git nên nếu mất Git sẽ không khôi phục được. | `git status --short --ignored`, `git check-ignore -v data/tasks.json` (kiểm tra quy tắc bỏ qua `.gitignore:1:data/` và giữ nguyên tệp) |

---

## 2. Giải thích trình tự thực hiện và kiểm chứng

1. **Khảo sát ban đầu:**
   - Chạy `git status --short --ignored` thấy 4 tệp đã theo dõi bị sửa (`M`: `package.json`, `src/app.js`, `src/filters.js`, `src/tasks.js`), 1 tệp mới chưa theo dõi (`?? src/tasks.backup.js`), và 1 thư mục bị bỏ qua (`!! data/`).
   - Chạy `git check-ignore -v data/tasks.json` xác nhận dòng 1 của `.gitignore` (`data/`) đang bảo vệ dữ liệu thật ngoài Git.
   - Chạy `git diff` đọc từng dòng thay đổi để tách riêng phần đúng yêu cầu (`src/tasks.js`, `src/filters.js`) với phần sửa thừa (`package.json`, `src/app.js`).

2. **Loại bỏ phần thừa, giữ phần đúng phạm vi:**
   - Dùng `git restore package.json src/app.js` để đưa hai tệp bị sửa thừa về đúng nội dung commit trước.
   - Xóa riêng tệp chưa theo dõi `src/tasks.backup.js` (tránh đụng chạm tới `data/tasks.json`).
   - Đưa đúng 2 tệp hợp lệ vào vùng chuẩn bị bằng `git add src/filters.js src/tasks.js` và tạo commit bằng `git commit -m "Đổi tên trường ngày hạn thành dueDate"`.

3. **Kết quả kiểm chứng cuối cùng trên `todo-n3`:**
   - `git show --stat HEAD`: chỉ gồm đúng 2 tệp `src/filters.js` (`2 +-`) và `src/tasks.js` (`6 +++---`).
   - `git status --short --ignored`: chỉ hiện duy nhất `!! data/` (cây làm việc sạch, `data/tasks.json` còn nguyên vẹn).
   - `npm test`: đạt `# tests 4`, `# pass 4`, `# fail 0`.
