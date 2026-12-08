# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | Chưa có | Manual | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Lọc đúng trạng thái, không đổi mảng gốc, đạt 3/3 test phần A. |
| 2 | B | 49e9ea8 | Auto | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Thống kê đúng việc quá hạn theo ngày địa phương, đạt 2/2 test phần B. |
| 3 | C | 28db289 | Auto | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Kiểm tra đúng tiêu đề và ID, không đổi dữ liệu gốc, đạt 3/3 test phần C. |

> **Ghi chú:** Do phần A được triển khai trước khi `git init` và không tìm thấy bản starter gốc để khôi phục commit đầu tiên, Git được khởi tạo từ trạng thái sau phần A.

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

```text
Hãy hoàn thiện hàm filterByStatus(tasks, status) trong file src/filters.js.

Yêu cầu:
- all: lấy tất cả công việc.
- active: lấy công việc chưa hoàn thành.
- done: lấy công việc đã hoàn thành.
- Chỉ tính hoàn thành khi done === true.
- Status cần bỏ khoảng trắng hai đầu và không phân biệt hoa thường.
- Nếu status không hợp lệ, null, là số hoặc không được truyền thì lấy tất cả.
- Trả về mảng mới, giữ nguyên thứ tự và không thay đổi dữ liệu gốc.
Chỉ sửa file src/filters.js, không sửa test, không cài thêm thư viện. Code đơn giản, dễ hiểu.

Sau khi làm xong, chạy npm test và báo cáo kết quả.
```

### Lượt 2

```text
Hãy hoàn thiện hàm `countOverdueByAssignee(tasks, now)` trong file `src/report.js`.

Yêu cầu:
- Thống kê số công việc quá hạn của từng người phụ trách.
- Chỉ tính công việc chưa hoàn thành và có hạn trước ngày hiện tại của now theo giờ địa phương.
- Công việc có hạn đúng ngày hôm nay chưa tính là quá hạn.
- Chỉ coi công việc hoàn thành khi `done === true`.
- Bỏ qua công việc không có due, due rỗng hoặc null.
- Tên người phụ trách cần bỏ khoảng trắng hai đầu. Nếu không có tên hoặc tên rỗng thì ghi `Chưa giao`.
- Nếu now không hợp lệ thì báo lỗi `Thời điểm không hợp lệ`.
- Xử lý đúng ở các múi giờ khác nhau.
- Không có việc quá hạn thì trả về object rỗng.
- Không thay đổi dữ liệu gốc.

Chỉ sửa file `src/report.js`, không sửa các file khác và không cài thêm thư viện.

Sau khi hoàn thành, chạy npm test và kiểm tra thêm trường hợp chuyển ngày ở các múi giờ khác nhau.
```

### Lượt 3

```text
Hãy hoàn thiện hàm `renameTask(list, id, newTitle)` trong file `src/tasks.js`.

Yêu cầu:
- Tìm công việc theo id và cập nhật tiêu đề mới.
- Tiêu đề cần bỏ khoảng trắng hai đầu.
- Trả về danh sách mới, giữ nguyên các thông tin khác và không thay đổi dữ liệu gốc.
- Nếu tiêu đề không phải chuỗi hoặc rỗng sau khi trim thì báo lỗi `Tiêu đề phải là chuỗi khác rỗng`.
- Nếu tiêu đề dài hơn 60 ký tự sau khi trim thì báo lỗi `Tiêu đề tối đa 60 ký tự`.
- Nếu không tìm thấy id thì báo lỗi `Không có việc` kèm theo id, ví dụ `Không có việc T9`.

Chỉ sửa hàm renameTask trong `src/tasks.js`, không thay đổi dữ liệu mẫu, không sửa test và không cài thêm thư viện.

Sau khi hoàn thành, chạy npm test và kiểm tra thêm các trường hợp tiêu đề rỗng, tiêu đề 60 và 61 ký tự, id không tồn tại.
```
