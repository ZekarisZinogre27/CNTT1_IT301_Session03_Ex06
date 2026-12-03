# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng
-largest([]) trả về None vì tháng chưa có giao dịch thì không có "số tiền lớn nhất" nào cả. Điều kiện not transactions đã bắt được list rỗng; phần len(transactions) == 0 thêm vào chỉ lặp lại ý đó.

## 2. Cây lời gọi

| List | Số lời gọi |
|---|---|
| [1, 2, 3] | 7 |
| [3, 2, 1] | 3 |

## 3. Số lời gọi đo được với list tăng dần

| Độ dài | Số lời gọi |
|---|---|
| 10 | 1023 |
| 15 | 32767 |
| 20 | 1048575 |

-Vì sao list giảm dần nhanh: phần tử đầu luôn lớn nhất nên điều kiện transactions[0] > largest() luôn đúng và hàm return ngay, không bao giờ chạy tới lời gọi thứ hai. Mỗi tầng chỉ gọi đúng 1 lần nên số lời gọi bằng n

## 4. Phần ghép mới; số lời gọi; Big-O

-Phần ghép mới: gọi đệ quy một lần, lưu kết quả vào biến rồi so sánh.
-Mỗi tầng chỉ có 1 lời gọi con, độ sâu giảm 1 mỗi tầng nên tổng số lời gọi là n với mọi thứ tự dữ liệu, không còn phụ thuộc tăng hay giảm dần. Số lời gọi: O(n), thay vì O(2ⁿ) ở trường hợp xấu nhất của bản gốc.

## 5. Chi phí sao chép lát cắt

-Mỗi lần transactions[1:] tạo một list mới gồm n−1 phần tử, tức sao chép O(n). Tổng qua các tầng: (n−1) + (n−2) + … + 1 ≈ n²/2, nên thời gian thực tế là O(n²) dù số lời gọi chỉ là O(n). Các lát cắt này còn nằm trong bộ nhớ cùng lúc, nên bộ nhớ cũng O(n²). Với 500 giao dịch thì vẫn rất nhanh, nhưng với list lớn hơn thì nên truyền chỉ số (largest(transactions, i)) để tránh sao chép. Ngoài ra độ sâu đệ quy n bị giới hạn bởi giới hạn đệ quy của Python.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [] | None | None |
| 75000 | 75000 | 75000 |
| 150000, 2500000, 49000, 1000000, 320000 | 2500000 | 2500000 |
| [1, 2, 3] (tăng dần) | 3 | 3 |
| [3, 2, 1] (giảm dần) | 3 | 3 |
| [5, 5, 5] (bằng nhau) | 5 | 5 |
| 30 giao dịch (tăng dần) | 300000 | 300000 |
| 500 giao dịch (giảm dần) | 5000000 | 5000000 |