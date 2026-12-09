# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|1 — Xem lịch sử và điểm| — |in `Điểm: <p> - Hạng: <hạng>`| Lịch sử rỗng, một hóa đơn |
|2 — Thêm hóa đơn| int |in `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.`| Hóa đơn dưới 10.000đ được 0 điểm; đúng 10.000đ được 1 điểm.|
|3 — Đếm hóa đơn lớn| int | in `Có <k> hóa đơn từ <ngưỡng> trở lên`| Số tiền ngoài 1.000–5.000.000 hoặc không phải số nguyên |
|4 — Hóa đơn lớn nhất| — | in `Hóa đơn lớn nhất: <tiền>`| Lịch sử rỗng |
|5 — Thoát| — | In `Cảm ơn quý khách. Hẹn gặp lại!`| — |

## 2. Luồng chương trình

```text
Bắt đầu 
Lặp:
    In menu và đọc lựa chọn
    Nếu lựa chọn 1:
        Nếu lịch sử rỗng, in "Chưa có hóa đơn nào."
        Nếu không, in từng hóa đơn theo thứ tự
        Tính tổng điểm và in điểm cùng hạng thẻ
    Nếu lựa chọn 2:
        Nhập số tiền
        Nếu không phải số nguyên trong khoảng 1.000–5.000.000, in lỗi
        Nếu hợp lệ, thêm hóa đơn vào cuối lịch sử và in điểm mới
    Nếu lựa chọn 3:
        Nhập ngưỡng
        Nếu không phải số nguyên dương, in lỗi
        Nếu hợp lệ, đếm hóa đơn >= ngưỡng và in kết quả
    Nếu lựa chọn 4:
        Nếu lịch sử rỗng, in "Chưa có hóa đơn nào."
        Nếu không, tìm và in hóa đơn lớn nhất
    Nếu lựa chọn 5:
        In lời chào tạm biệt và kết thúc
    Nếu lựa chọn không hợp lệ:
        In thông báo lỗi rồi lặp lại
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points| Danh sách rỗng trả về 0 điểm | Lấy điểm của hóa đơn đầu (bills[0] // 10000) cộng với total_points(bills[1:]) | Mỗi lời gọi bỏ một hóa đơn; danh sách hữu hạn nên cuối cùng rỗng |
| count_big | Danh sách rỗng trả về 0 | Cộng 1 nếu hóa đơn đầu lớn hơn hoặc bằng ngưỡng, nếu không cộng 0, rồi cộng kết quả đếm trên phần còn lại | Mỗi lời gọi bỏ một hóa đơn; danh sách hữu hạn nên cuối cùng rỗng |
| largest | Danh sách rỗng trả về None | Tìm giá trị lớn nhất trong phần còn lại rồi so sánh với hóa đơn đầu; trả về giá trị lớn hơn | Mỗi lời gọi bỏ một hóa đơn; danh sách hữu hạn nên cuối cùng rỗng |

Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:

```text
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])
= 4 + 12 + total_points([59000])
= 4 + 12 + 5 + total_points([])
= 4 + 12 + 5 + 0
= 21
```

## 4. Hội viên có 5.000 hóa đơn

Mỗi hàm đệ quy cần khoảng 5.001 khung gọi trên call stack nếu phải xử lý hết danh sách (5.000 hóa đơn và một lời gọi cơ sở). Giới hạn đệ quy mặc định của Python thường khoảng 1.000 tầng, nên lịch sử dài như vậy có thể gây RecursionError dù kết quả logic đúng. Mỗi hàm cũng cần bộ nhớ call stack O(n), với n là số hóa đơn. Bài tập yêu cầu luyện đệ quy trên list, nhưng hệ thống thực tế cần cân nhắc giới hạn này hoặc dùng cách lặp/chiến lược phù hợp cho dữ liệu lớn.


