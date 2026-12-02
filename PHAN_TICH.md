# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Không có (chỉ chọn menu `1`) | Danh sách hóa đơn đánh số `1. <tiền>`, cuối cùng in `Điểm: <p> - Hạng: <hạng>` | Lịch sử rỗng: `Chưa có hóa đơn nào.` |
| 2. Thêm hóa đơn | Chuỗi số tiền hóa đơn (`str`, chuyển sang `int` từ `1000` đến `5000000`) | `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` | Ngoài `[1000, 5000000]` hoặc không phải số nguyên: `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000` |
| 3. Đếm hóa đơn lớn | Chuỗi ngưỡng (`str`, chuyển sang `int > 0`) | `Có <k> hóa đơn từ <ngưỡng> trở lên.` | Lịch sử rỗng: `k = 0`. Ngưỡng `<= 0` hoặc không phải số nguyên: `Lỗi: Ngưỡng phải là số nguyên dương` |
| 4. Hóa đơn lớn nhất | Không có (chỉ chọn menu `4`) | `Hóa đơn lớn nhất: <tiền>` | Lịch sử rỗng: `Chưa có hóa đơn nào.` |
| 5. Thoát | Không có (chỉ chọn menu `5`) | `Cảm ơn quý khách. Hẹn gặp lại!` | Menu sai (không phải `1`–`5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `bills = make_bills()` (bản sao của `SAMPLE_BILLS`).
2. Lặp vô hạn:
   - In menu chính (`show_menu()`).
   - Đọc lựa chọn `choice` từ bàn phím.
   - Nếu `choice == "1"`: gọi `show_history(bills)`.
   - Nếu `choice == "2"`: đọc số tiền, gọi `add_bill(bills, amount_text)`. Nếu hợp lệ thì in thông báo thành công và điểm mới; nếu ném `ValueError` thì bắt ngoại lệ và in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: gọi `count_menu(bills)`.
   - Nếu `choice == "4"`: gọi `largest(bills)`. Nếu `None` thì in `Chưa có hóa đơn nào.`, ngược lại in `Hóa đơn lớn nhất: <tiền>`.
   - Nếu `choice == "5"`: in `Cảm ơn quý khách. Hẹn gặp lại!` và thoát vòng lặp (`break`).
   - Trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points` | `bills` rỗng (`not bills`) -> trả về `0` | `(bills[0] // 10000) + total_points(bills[1:])` | Mỗi lần gọi đệ quy cắt bỏ 1 phần tử đầu (`bills[1:]`), độ dài list giảm đi 1 nên chắc chắn tiến về list rỗng. |
| `count_big` | `bills` rỗng (`not bills`) -> trả về `0` | `(1 if bills[0] >= threshold else 0) + count_big(bills[1:], threshold)` | Mỗi lần gọi đệ quy cắt bỏ 1 phần tử đầu (`bills[1:]`), độ dài list giảm đi 1 nên chắc chắn tiến về list rỗng. |
| `largest` | `bills` rỗng -> `None`; `len(bills) == 1` -> `bills[0]` | `rest_max = largest(bills[1:])`, trả về `bills[0]` nếu `bills[0] > rest_max` ngược lại `rest_max` | Mỗi lần gọi đệ quy giảm độ dài list đi 1 (`bills[1:]`) nên chắc chắn chạm trường hợp `len(bills) == 1` (hoặc rỗng). |

Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:
```text
total_points([45000, 120000, 59000])
= (45000 // 10000) + total_points([120000, 59000])
= 4 + (120000 // 10000) + total_points([59000])
= 4 + 12 + (59000 // 10000) + total_points([])
= 4 + 12 + 5 + 0
= 21
```

## 4. Hội viên có 5.000 hóa đơn

Khi một hội viên có 5.000 hóa đơn, cả ba hàm đệ quy (`total_points`, `count_big`, `largest`) đều sẽ gặp lỗi **`RecursionError: maximum recursion depth exceeded`**.

**Nguyên nhân:**
- Mỗi lần gọi đệ quy xử lý 1 phần tử và đẩy thêm 1 stack frame mới vào ngăn xếp lời gọi (call stack) trước khi có thể trả về kết quả. Với 5.000 hóa đơn, độ sâu đệ quy cần thiết là ~5.000 tầng.
- Python có giới hạn độ sâu đệ quy mặc định là `1000` (`sys.getrecursionlimit()`), nên chương trình sẽ bị tràn ngăn xếp (vượt quá giới hạn đệ quy) và dừng đột ngột. Ngoài ra, việc cắt lát `bills[1:]` ở mỗi bước cũng tạo ra nhiều bản sao list trung gian gây tốn bộ nhớ.
