# **Phân tích lỗi: gộp lịch nhiều bến**

1\. Chạy tay mã hiện tại với ba bến

| k | Hai list đem trộn         | result sau vòng                              |
| - | --------------------------- | --------------------------------------------- |
| 1 | Miền Đông và Miền Tây | ['05:30', '06:00', '09:15', '13:00', '22:00'] |

Bến An Sương không được trộn vì range bị trừ 1 ở giới hạn cuối.

2\. Các giá trị k theo số bến

- 1 bến: không chạy.
- 2 bến: không chạy.
- 3 bến: k = 1.
- 4 bến: k = 1, 2.

3\. Lỗi làm đổi lịch gốc

Dòng result = schedules[0] làm hai biến cùng trỏ đến một list. Khi thêm 21:00 vào result thì lịch gốc cũng bị thay đổi.

4\. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

Dòng result = schedules[0] gây lỗi IndexError khi schedules rỗng. Sửa thành result = [] để không bị lỗi và tạo list mới.

5\. Các lần gọi merge sau khi sửa

- Lần 1: merge([], mien_dong): 0 phép so sánh.
- Lần 2: merge(result, mien_tay): 4 phép so sánh.
- Lần 3: merge(result, an_suong): 7 phép so sánh.

Tổng cộng 11 phép so sánh.

6\. Số phép so sánh của trộn lần lượt

Công thức: m × (2 + 3 + ... + k) - (k - 1).

- k = 3, m = 50: 248 phép so sánh.
- k = 30, m = 50: 23.171 phép so sánh.

7\. So với nối rồi Merge sort

Nối tất cả list rồi dùng Merge sort có độ phức tạp O(N log N). Cách trộn lần lượt tận dụng được các list đã sắp xếp nên không cần sắp xếp lại từ đầu.

8\. Bộ dữ liệu thử

| Dữ liệu             | Kết quả mong đợi                 | Kết quả sau khi sửa               |
| --------------------- | ------------------------------------ | ------------------------------------ |
| Không bến: []       | []                                   | []                                   |
| Một bến: [['08:00', '20:00']]           | ['08:00', '20:00']                   | ['08:00', '20:00']                   |
| Hai bến: [['05:30', '09:00'], ['06:00', '10:00']]            | ['05:30', '06:00', '09:00', '10:00'] | ['05:30', '06:00', '09:00', '10:00'] |
| Bến rỗng ở giữa: [['05:30', '09:00'], [], ['06:00', '10:00']] | ['05:30', '06:00', '09:00', '10:00'] | ['05:30', '06:00', '09:00', '10:00'] |
