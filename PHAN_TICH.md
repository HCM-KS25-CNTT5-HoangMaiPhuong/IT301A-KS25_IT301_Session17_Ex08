# Phân tích lỗi kiểm tra xếp hạng FUTA

## Chạy tay mã cũ

Bảng A: k=0, FT101 (05:30,250) và FT103 (09:15,250). Điều kiện 250 >= 250 đúng nên trả sai tại vị trí 1 ngay, không xét các cặp sau.
Tuyến một chuyến: k=0, lấy ranking[0] hợp lệ nhưng ranking[1] gây IndexError, chưa tới phép so sánh.
Bảng B trả ngay k=0 vì hai giá bằng nhau; B bị phát hiện vì lý do sai.
Bảng C: k=0, 250 >= 290 sai; k=1, 290 >= 275 đúng nên trả vị trí 2. B/C đều trả trước lần truy cập cuối nên chưa lộ lỗi chỉ số.

## Hai lỗi và sửa

1. `>=` trên giá cấm cả hai giá bằng nhau, trái quy tắc bằng giá thì xét giờ. Chỉ đổi thành `>` vẫn bỏ lọt cặp sai giờ. Nếu chỉ sửa dấu, bảng B còn chạy tới chỉ số cuối và gây IndexError, không trả thông báo lỗi nghiệp vụ đúng.
2. `range(len(ranking))` chạy n lần nhưng chỉ có n-1 cặp kề. Lần cuối truy cập phần tử n không tồn tại; sửa thành `range(len(ranking)-1)`.

Điều kiện đúng bằng tuple: `(a[1], a[0]) > (b[1], b[0])`.
Bằng if lồng nhau tương đương:

```python
wrong = False
if a[1] > b[1]:
    wrong = True
elif a[1] == b[1]:
    if a[0] > b[0]:
        wrong = True
```

Trên B, tuple (250,'09:15') lớn hơn (250,'05:30'); với if, giá bằng nên xét giờ và '09:15' > '05:30'. Cả hai phát hiện cặp đầu và trả `Sai ở vị trí 1: FT103 đứng trước FT101`.
Giờ theo HH:MM cố định độ rộng nên so chuỗi đúng thứ tự giờ. Mã chỉ dùng trong thông báo, không đưa vào tiêu chí vì đặc tả cho phép hai chuyến cùng giá và giờ đứng bất kỳ.

## Phạm vi ảnh hưởng

| Loại bảng | Lỗi điều kiện giá | Lỗi chỉ số |
|---|---|---|
| Đúng, có giá bằng | Có thể báo sai | Bị che nếu đã trả sớm |
| Đúng, giá tăng nghiêm ngặt | Không sai vì điều kiện | IndexError ở cuối |
| Sai giờ cùng giá | Báo sai vì giá bằng, thiếu xét giờ | Bị che khi trả sớm |
| Sai giá | Phát hiện đúng cặp giảm giá nếu không bị cặp bằng trước che | Bị che khi trả sớm |
| Rỗng | Không so sánh, trả đúng | Không lặp nên không lỗi |
| Một chuyến | Chưa kịp so | IndexError ngay |

## Giải thuật sau sửa

Duyệt k từ 0 đến n-2; so khóa (giá, giờ) của cặp k và k+1. Cặp vi phạm đầu tiên trả thông báo với vị trí k+1. Hết vòng trả `Đúng thứ tự`. Không sửa hay sắp lại bảng.

Nhiều nhất max(0,n-1) phép so cặp; thời gian O(n), bộ nhớ phụ O(1). Khi sai đầu bảng có thể trả O(1).
Xếp lại rồi so tốn O(n log n) trong trường hợp xấu, O(n) bộ nhớ list mới. Nó không trực tiếp cho thông báo cặp vi phạm đầu tiên; nếu xếp thêm theo mã còn có thể coi thứ tự đồng khóa hợp lệ là sai.

## Bộ dữ liệu và kết quả thực

| Bảng | Mong đợi | Chạy thật |
|---|---|---|
| [] | Đúng thứ tự | Đúng thứ tự |
| [('08:00',250,'B'),('08:00',250,'A')] | Đúng thứ tự | Đúng thứ tự |
| [('08:00',250,'A'),('09:00',270,'B'),('10:00',260,'C')] | Sai ở vị trí 2: B đứng trước C | Sai ở vị trí 2: B đứng trước C |
| [('09:00',250,'A'),('08:00',250,'B')] | Sai ở vị trí 1: A đứng trước B | Sai ở vị trí 1: A đứng trước B |

Python 3.13.7: bộ pytest gốc 5/5 đạt; chương trình chạy thử in đúng bốn dòng yêu cầu.
