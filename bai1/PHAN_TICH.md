# Phân tích và thiết kế: Highlands Membership CLI

## 1. Input / Output

| Chức năng | Input | Output khi hợp lệ | Trường hợp đặc biệt / dữ liệu sai |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Không nhập thêm; dùng `bills: list[int]` | In từng hóa đơn theo thứ tự cũ → mới, đánh số từ 1; sau đó in `Điểm: <p> - Hạng: <hạng>` | List rỗng: in `Chưa có hóa đơn nào.`, tổng điểm là 0 và hạng Thành viên |
| 2. Thêm hóa đơn | Số tiền, chuỗi được chuyển thành số nguyên | Nếu hợp lệ, thêm vào cuối list và in `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` | Không phải số nguyên hoặc ngoài 1.000–5.000.000: in `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000`; không thay đổi list |
| 3. Đếm hóa đơn lớn | Ngưỡng, phải là số nguyên dương | In `Có <k> hóa đơn từ <ngưỡng> trở lên.` | Không phải số nguyên dương: in `Lỗi: Ngưỡng phải là số nguyên dương`; không thay đổi list |
| 4. Hóa đơn lớn nhất | Không nhập thêm; dùng `bills` | In `Hóa đơn lớn nhất: <tiền>` | List rỗng: in `Chưa có hóa đơn nào.`; hàm `largest` trả `None` |
| 5. Thoát | Lựa chọn menu `5` | In `Cảm ơn quý khách. Hẹn gặp lại!` rồi kết thúc | Lựa chọn menu không phải số 1–5: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại |

Mỗi hóa đơn được quy đổi thành `amount // 10000` điểm. Vì vậy hóa đơn 5.000đ được 0 điểm; 10.000đ được 1 điểm. Hạng được xác định theo tổng điểm: Thành viên dưới 50, Bạc từ 50, Vàng từ 100, Kim cương từ 200.

## 2. Luồng chương trình

1. Khởi tạo `bills` bằng `SAMPLE_BILLS`.
2. In menu gồm 5 lựa chọn.
3. Đọc lựa chọn; nếu không phải số nguyên từ 1 đến 5 thì in thông báo menu không hợp lệ và quay lại menu.
4. Với lựa chọn 1, in lịch sử và tổng điểm/hạng.
5. Với lựa chọn 2, đọc và kiểm tra số tiền. Chỉ khi hợp lệ mới thêm vào cuối list, tính tổng điểm mới và in xác nhận.
6. Với lựa chọn 3, đọc và kiểm tra ngưỡng. Nếu hợp lệ, dùng `count_big` để đếm hóa đơn có giá trị lớn hơn hoặc bằng ngưỡng.
7. Với lựa chọn 4, gọi `largest`; nếu kết quả là `None`, in thông báo lịch sử rỗng.
8. Với lựa chọn 5, in lời chào và thoát.

Các hàm nghiệp vụ trong `tich_diem.py` chỉ nhận tham số và trả kết quả; không gọi `input()` hoặc `print()`.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points(bills)` | List rỗng trả 0 | `bills[0] // 10000 + total_points(bills[1:])` | Mỗi lần gọi bỏ đi một phần tử; độ dài giảm 1 cho đến list rỗng |
| `count_big(bills, threshold)` | List rỗng trả 0 | Cộng 1 nếu phần tử đầu `>= threshold`, rồi gọi với phần còn lại | Mỗi lần gọi xử lý và bỏ một phần tử, cuối cùng list rỗng |
| `largest(bills)` | List rỗng trả `None`; một phần tử trả phần tử đó | Tìm lớn nhất của phần còn lại rồi so với phần tử đầu | Mỗi lần gọi list ngắn hơn; đạt list rỗng hoặc list một phần tử |

### Chuỗi lời gọi `total_points([45000, 120000, 59000])`

```text
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])
= 4 + 12 + total_points([59000])
= 4 + 12 + 5 + total_points([])
= 4 + 12 + 5 + 0
= 21
```

## 4. Hội viên có 5.000 hóa đơn

Các hàm đệ quy này tạo một lời gọi hàm cho mỗi phần tử (và thêm lời gọi cơ sở). Với 5.000 hóa đơn, Python thường vượt giới hạn độ sâu đệ quy mặc định khoảng 1.000 lời gọi và phát sinh `RecursionError`. Đây là hạn chế của đệ quy tuyến tính trong Python; với dữ liệu lớn nên dùng vòng lặp hoặc cách xử lý khác, nhưng bài tập yêu cầu đệ quy nên không tăng giới hạn đệ quy để che vấn đề.
