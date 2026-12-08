# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Phần A | Chưa có (sai lệch quy trình: triển khai trước khi `git init`) | AI-2 | `src/filters.js` | 14 tests, 7 pass, 7 fail (3/3 test phần A pass) | Giữ | Hoàn thiện `filterByStatus` đúng quy tắc `done === true`, bất biến dữ liệu, pass 3/3 test phần A và kiểm thử biên. Lưu ý: không tìm thấy bản starter gốc nên khởi tạo Git từ trạng thái sau Phần A, không tạo commit khởi đầu giả. |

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
