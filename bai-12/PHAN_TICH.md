# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(complexity)` |str  |Chuỗi chuẩn trong SUPPORTED | |
| `estimate_steps(complexity, n)` |complexity (str), n (int) |số bước ước lượng (int) |n <= 0 -> None |
| `growth_ratio(complexity, n1, n2)` |complexity (str), n1 (int), n2 (int) |tỉ số số bước(n2) / số bước(n1) làm tròn 1 chữ số thập phân |n1 <= 0 hoặc n2 <= 0: None |
| `fits_window(complexity, n, steps_per_second, seconds)` |complexity (str), n (int), steps_per_second (int), seconds (int). | | |

## 2. Các bước chuẩn hóa

| Cách viết | Sau bước 1 | Sau bước 2 | ... | Kết quả |
|---|---|---|---|---|
| " o(log N) " |"o(logN)" |"O(logN)" |"O(log n)" |
| "O( n log n )" |"O(nlogn)" |"O(nlogn)"|"O(n log n)" |
| "O(n²)" |"O(n²)" |"O(n²)" |"O(n^2)" |

## 3. Mã giả của estimate_steps; vì sao dùng halvings
def estimate_steps(complexity, n):
    norm = normalize(complexity)
    if norm is None or n <= 0:
        return None

    if norm == "O(1)":
        steps = 1
    elif norm == "O(log n)":
        steps = halvings(n)
    elif norm == "O(n)":
        steps = n
    elif norm == "O(n log n)":
        steps = n * halvings(n)
    elif norm == "O(n^2)":
        steps = n * n

    # Đảm bảo số bước ít nhất là 1 (xử lý bẫy n = 1)
    return max(1, steps)
## 4. growth_ratio của O(n) và O(log n)
Với O(n): Số bước bằng đúng n, nên tỉ lệ tăng luôn bằng n2 / n1. Dữ liệu tăng bao nhiêu lần thì số bước tăng đúng bấy nhiêu lần
Với O(log n): Mỗi khi dữ liệu nhân lên nhiều lần, số lần chia đôi chỉ tăng thêm vài bướcVì vậy số bước của n2 và n1 chênh nhau rất ít, làm cho tỉ số steps(n2) / steps(n1) luôn xấp xỉ gần 1
## 5. Độ phức tạp

| Hàm | Thời gian | Lý do |
|---|---|---|
| `halvings` |O(log n) |Mỗi vòng lặp chia đôi giá trị n cho đến khi còn 1 |
| `estimate_steps` |O(log n) |Các lớp O(1), O(n), O(n^2) chỉ mất O(1) vì tính trực tiếp bằng phép nhân|
