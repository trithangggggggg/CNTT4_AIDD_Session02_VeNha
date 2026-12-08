# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Phần A | Chưa có (sai lệch quy trình: triển khai trước khi `git init`) | Agent (thủ công theo từng lệnh) | `src/filters.js` | 14 tests, 7 pass, 7 fail (3/3 test phần A pass) | Giữ | Hoàn thiện `filterByStatus` đúng quy tắc `done === true`, bất biến dữ liệu, pass 3/3 test phần A và kiểm thử biên. Lưu ý: không tìm thấy bản starter gốc nên khởi tạo Git từ trạng thái sau Phần A, không tạo commit khởi đầu giả. |
| 2 | Phần B | 49e9ea8 | Agent (tự động thực thi) | `src/report.js` | 14 tests, 9 pass, 5 fail (2/2 test phần B pass) | Giữ | Hoàn thiện `countOverdueByAssignee` dùng ngày địa phương từ `now`, xử lý `done === true`, chuẩn hóa `assignee` (`Chưa giao`), kiểm tra `now` hợp lệ, pass 2/2 test phần B và kiểm thử biên & múi giờ. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

```text
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/trithangggggggg/CNTT4_AIDD_Session02_VeNha.git
git push -u origin main


Bây giờ hãy thực hiện phần A dựa trên đặc tả bài tập mà tôi đã cung cấp trước đó.

Nhiệm vụ:
- Hoàn thiện hàm `filterByStatus(tasks, status)` trong `src/filters.js`.
- Tuân thủ đầy đủ các quy tắc nghiệp vụ của phần A.
- Xử lý đầy đủ dữ liệu không hợp lệ.
- Không thay đổi dữ liệu đầu vào.
- Viết code đơn giản, dễ đọc, không comment dư thừa.

Ràng buộc:
- Chỉ được sửa `src/filters.js`.
- Không sửa test.
- Không cài thư viện.
- Không sửa nhật ký.
- Không thực hiện Git commit.
- Không triển khai phần B, C, D.

Sau khi hoàn thành:
- Chạy npm test.
- Báo cáo những thay đổi đã thực hiện.
- Giải thích ngắn gọn logic xử lý.
- Báo cáo kết quả kiểm thử thực tế.

Dừng lại sau khi hoàn thành phần A.
```


### Lượt 2

```text
Tôi xác nhận cho phép bạn trực tiếp thực hiện các thao tác Terminal và Git cần thiết mà không cần hỏi lại từng lệnh.

## 1. Xử lý Git và hoàn tất phần A

- Làm việc tại thư mục `starter/todo-sprint`.
- Sao lưu code phần A đã hoàn thành ra ngoài thư mục dự án.
- Tìm mã nguồn starter gốc trong thư mục bài tập hoặc file nén ban đầu.
- Nếu tìm được, khôi phục mã nguồn gốc và chạy npm test.
- Khởi tạo Git với nhánh main.
- Tạo commit khởi đầu từ mã nguồn gốc.
- Khôi phục code phần A đã hoàn thành.
- Chạy npm test, kiểm tra diff và cập nhật nhật ký.
- Ghi trung thực rằng điểm lưu Git được khôi phục sau lần triển khai phần A đầu tiên.
- Commit với tiêu đề `Phần A: Lọc công việc theo trạng thái`.

Nếu không tìm được starter gốc, hãy khởi tạo Git từ trạng thái hiện tại, ghi rõ sai lệch quy trình trong nhật ký và không giả mạo lịch sử commit.

Cấu hình remote repository:

`https://github.com/trithangggggggg/CNTT4_AIDD_Session02_VeNha.git`

## 2. Tiếp tục phần B

Sau khi xử lý xong Git:

- Ghi nhận mã commit hiện tại.
- Triển khai hàm `countOverdueByAssignee(tasks, now)` trong `src/report.js` theo toàn bộ yêu cầu nghiệp vụ đã cung cấp trước đó.
- Chạy npm test.
- Kiểm tra dữ liệu biên, múi giờ và tính bất biến của dữ liệu.
- Kiểm tra git diff và phạm vi thay đổi.
- Báo cáo kết quả và đề xuất quyết định để tôi duyệt.
- Chuẩn bị nội dung nhật ký dựa trên bằng chứng thực tế.

Sau khi tôi duyệt, cập nhật nhật ký và commit:

`Phần B: Thống kê công việc quá hạn theo người phụ trách`

## 3. Quyền hạn

Tôi cho phép bạn:

- Tự chạy các lệnh Terminal.
- Khởi tạo Git.
- Cấu hình remote.
- Chỉnh sửa code trong phạm vi cho phép.
- Chạy kiểm thử.
- Cập nhật nhật ký trung thực.
- Tạo các commit đã được yêu cầu.

Không hỏi lại quyền thực hiện những thao tác trên.

## 4. Ràng buộc

- Không sửa test.
- Không cài thêm thư viện.
- Không sửa package.json.
- Không giả mạo lịch sử Git hoặc nhật ký.
- Không thực hiện phần C hoặc D.
- Chưa push GitHub.

Hãy thực thi trực tiếp các công việc trên, không chỉ đưa ra kế hoạch hoặc danh sách lệnh.
```