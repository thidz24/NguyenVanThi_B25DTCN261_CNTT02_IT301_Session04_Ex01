# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Không nhập; đọc list `bills` (list số nguyên) | Mỗi hóa đơn một dòng `<stt>. <tiền>đ`, rồi `Điểm: <p> - Hạng: <hạng>` | Lịch sử rỗng: `Chưa có hóa đơn nào.`. Hóa đơn < 10.000đ cộng 0 điểm, đúng 10.000đ cộng 1 điểm |
| 2. Thêm hóa đơn | Số tiền (chuỗi, đổi sang số nguyên) | `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` | Không phải số nguyên hoặc ngoài 1.000–5.000.000 (vd `abc`, `12.5`, `500`, rỗng): `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000`, lịch sử giữ nguyên |
| 3. Đếm hóa đơn lớn | Ngưỡng (chuỗi, đổi sang số nguyên dương) | `Có <k> hóa đơn từ <ngưỡng> trở lên.` (bằng ngưỡng cũng tính) | Ngưỡng không phải số nguyên dương: `Lỗi: Ngưỡng phải là số nguyên dương`. Lịch sử rỗng: đếm ra 0 |
| 4. Hóa đơn lớn nhất | Không nhập | `Hóa đơn lớn nhất: <tiền>` | Lịch sử rỗng: `Chưa có hóa đơn nào.` (hàm `largest` trả `None`) |
| 5. Thoát | Không nhập | `Cảm ơn quý khách. Hẹn gặp lại!` | — |
| Menu | Lựa chọn (chuỗi) | Thực hiện chức năng tương ứng | Khác 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại |

## 2. Luồng chương trình

```
bills <- bản sao lịch sử mẫu
lặp mãi:
    in menu
    đọc lựa chọn (bỏ khoảng trắng hai đầu)
    nếu "1": nếu bills rỗng in "Chưa có hóa đơn nào."
             ngược lại in từng hóa đơn có số thứ tự, tính p = total_points(bills),
             in "Điểm: p - Hạng: tier(p)"
    nếu "2": đọc số tiền; add_bill(bills, text)
             nếu ValueError: in "Lỗi: ..." (bills không đổi)
             ngược lại in "Đã thêm hóa đơn ... Điểm mới: total_points(bills)."
    nếu "3": đọc ngưỡng; nếu không phải số nguyên dương: in lỗi
             ngược lại in count_big(bills, ngưỡng)
    nếu "4": biggest <- largest(bills); None thì in "Chưa có hóa đơn nào."
             ngược lại in "Hóa đơn lớn nhất: ..."
    nếu "5": in lời chào, kết thúc
    ngược lại: in "Lựa chọn không hợp lệ, ..." rồi hỏi lại
```

Mọi lỗi nhập đều được bắt tại chỗ (`try/except ValueError`, kiểm tra `isdecimal()`), nên chương trình không bao giờ dừng vì dữ liệu sai. Các hàm nghiệp vụ không `input()` / `print()`, chỉ trả giá trị hoặc ném `ValueError`.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points | `bills` rỗng → 0 | `bills[0] // 10000 + total_points(bills[1:])` | Mỗi lần gọi, list ngắn đi đúng 1 phần tử; độ dài là số tự nhiên nên sau tối đa n lần sẽ về rỗng |
| count_big | `bills` rỗng → 0 | Đếm phần còn lại `count_big(bills[1:], threshold)`, cộng 1 nếu `bills[0] >= threshold` | Như trên: độ dài giảm 1 mỗi lần gọi |
| largest | `bills` rỗng → `None`; một phần tử → chính nó | So `bills[0]` với `largest(bills[1:])`, lấy số lớn hơn | Như trên; phần còn lại luôn không rỗng khi `len(bills) >= 2` nên phép so sánh không gặp `None` |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

```
total_points([45000, 120000, 59000])
= 45000 // 10000 + total_points([120000, 59000])
= 4 + (120000 // 10000 + total_points([59000]))
= 4 + (12 + (59000 // 10000 + total_points([])))
= 4 + (12 + (5 + 0))        <- trường hợp cơ sở: total_points([]) = 0
= 4 + (12 + 5)
= 4 + 17
= 21
```

Các lời gọi được "mở" từ trên xuống cho tới khi gặp list rỗng, sau đó kết quả được cộng dồn ngược lên.

## 4. Hội viên có 5.000 hóa đơn

Cả ba hàm sẽ **lỗi `RecursionError`** (đã chạy thử với `total_points([10000] * 5000)`).

Lý do: mỗi hóa đơn tạo thêm một lời gọi hàm chưa kết thúc (phải chờ lời gọi con trả về mới cộng được), nên 5.000 hóa đơn cần khoảng 5.000 khung (frame) trên call stack. Python giới hạn độ sâu đệ quy mặc định khoảng 1.000, vì vậy vượt giới hạn là chương trình ném lỗi. Bài kiểm tra 500 hóa đơn vẫn chạy được vì còn dưới giới hạn.

Ngoài ra, `bills[1:]` sao chép list ở mỗi lần gọi nên tổng chi phí là O(n²) thời gian và bộ nhớ tạm, tốn thêm khi list dài.

Cách khắc phục nếu cần dùng thật: dùng vòng lặp thông thường; hoặc truyền chỉ số thay cho cắt list (hết sao chép nhưng vẫn sâu n tầng); hoặc chia đôi list (độ sâu chỉ khoảng log₂ n ≈ 13 tầng với 5.000 phần tử); tăng `sys.setrecursionlimit` chỉ là giải pháp tạm, vì có thể làm tràn stack thật của tiến trình.
