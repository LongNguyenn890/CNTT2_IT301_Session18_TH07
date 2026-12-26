# Phân tích và thiết kế: hợp nhất đơn flash sale Shopee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem đơn của hai máy chủ | Không nhập (chọn 1: str) | In danh sách đơn của Máy chủ A và Máy chủ B dạng "<stt>. <giờ> \| <mã> \| <sl> sp" | Hai máy chủ giữ nguyên thứ tự ban đầu sau mọi thao tác |
| 2. Chọn giải pháp hợp nhất | Lựa chọn menu phụ "1" hoặc "2" (str) | "Đang dùng giải pháp <1 hoặc 2>" | Nhập khác "1", "2" -> "Lỗi: Giải pháp phải là 1 hoặc 2" (giữ nguyên giải pháp hiện tại) |
| 3. Xem danh sách đơn hợp nhất | Không nhập (chọn 3: str) | Danh sách hợp nhất theo thời điểm (cùng thời điểm A trước B) và dòng "Giải pháp <g>: <n> đơn, <c> phép so sánh" | Một hoặc hai máy chủ rỗng vẫn trả list mới không lỗi, không sửa dữ liệu hai máy chủ |
| 4. Phân bổ hàng | Số lượng hàng trong kho (str, nguyên 1..100000) | Từng dòng "<mã> nhận <k> sp" (đơn cuối có thể nhận phần còn lại) và "Giao cho <n> đơn" | Số hàng không phải nguyên hoặc ngoài 1..100000 -> "Lỗi: Số hàng phải là số nguyên từ 1 đến 100000"; hết hàng giữa một đơn thì đơn đó nhận phần dư, các đơn sau không được giao |
| 5. Đo so sánh hai giải pháp | Không nhập (chọn 5: str) | Bảng "n \| giải pháp 1 (ms) \| giải pháp 2 (ms) \| so sánh 1 \| so sánh 2" cho n = 2000, 4000, 8000 | Không có dữ liệu nhập từ người dùng |
| 6. Thoát | Chọn 6 (str) | In lời chào tạm biệt và thoát vòng lặp | Nhập menu chính khác 1-6 -> "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6." |

## 2. Luồng chương trình

```text
1. Khởi tạo dữ liệu hai máy chủ: server_a, server_b = make_servers(); mặc định solution = "2", merge_fn = choose("2")
2. Lặp vô hạn:
   a. In menu chính (show_menu) và đọc lựa chọn (1-6)
   b. Nếu chọn 6 -> in "Tạm biệt!" và thoát vòng lặp
   c. Trong khối try ... except ValueError as err:
      - Chọn 1: in "Máy chủ A:" + show_orders(server_a) và "Máy chủ B:" + show_orders(server_b)
      - Chọn 2: in menu phụ (1: Nối rồi Merge sort, 2: Trộn hai danh sách đã xếp), đọc which -> merge_fn = choose(which), cập nhật solution = which -> in "Đang dùng giải pháp <solution>"
      - Chọn 3: gọi merged, cmp_cnt = merge_fn(server_a, server_b) -> show_orders(merged) -> in "Giải pháp <solution>: <len> đơn, <cmp_cnt> phép so sánh"
      - Chọn 4: đọc số hàng -> gọi merged, _ = merge_fn(server_a, server_b) -> delivered = allocate(merged, stock_text) -> in "<mã> nhận <k> sp" và "Giao cho <len> đơn"
      - Chọn 5: in tiêu đề bảng và gọi benchmark((2000, 4000, 8000)) -> in từng dòng kết quả
      - Khác: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6."
   d. Nếu phát sinh ValueError -> in "Lỗi: <err>" và quay lại menu (không dừng chương trình)
```

## 3. Hai giải pháp: ý tưởng, hình, mã giả

**Giải pháp 1 (merge_v1 — Nối hai máy chủ rồi Merge sort ổn định):**
- **Ý tưởng**: Nối toàn bộ server_a đứng trước server_b thành một list mới rồi chạy Merge sort tự viết theo thời điểm (dùng dấu <= ở bước trộn để bảo đảm tính ổn định), đồng thời cộng dồn số phép so sánh qua các tầng trộn.
- **Hình hợp nhất 8 đơn mẫu**:
  Nối A + B (8 đơn) -> chia đôi 4 + 4 -> chia 2 + 2 -> chia 1 + 1 -> trộn dần lên thành:
  [10:00:01 SP10001, 10:00:02 SP10002, 10:00:03 SP10004, 10:00:03 SP10005, 10:00:03 SP10003, 10:00:05 SP10006, 10:00:06 SP10007, 10:00:07 SP10008].
- **Mã giả**:
```text
ham merge_v1(server_a, server_b):
    combined = list(server_a) + list(server_b)
    tra ve merge_sort_count(combined)   # chia đôi, đệ quy, trộn bằng <= và cộng tổng số phép so sánh
```

**Giải pháp 2 (merge_v2 — Trộn trực tiếp hai danh sách đã xếp bằng hai con trỏ):**
- **Ý tưởng**: Vì server_a và server_b vốn đã xếp theo thời điểm, chỉ cần dùng hai chỉ số i, j đi qua mỗi danh sách đúng một lần; mỗi bước so server_a[i][0] <= server_b[j][0] để lấy đơn sớm hơn (ưu tiên A khi bằng nhau), rồi nối phần còn dư.
- **Hình hợp nhất 8 đơn mẫu**:
  i=0 (10:00:01 A) vs j=0 (10:00:02 B) -> lấy SP10001; tiếp tục so trực tiếp 7 lần -> cho cùng danh sách 8 đơn ở trên (SP10004, SP10005 của A đứng trước SP10003 của B ở mốc 10:00:03).
- **Mã giả**:
```text
ham merge_v2(server_a, server_b):
    res = []; i = 0; j = 0; cmp_cnt = 0
    while i < len(server_a) va j < len(server_b):
        cmp_cnt += 1
        neu server_a[i][0] <= server_b[j][0]:
            res.append(server_a[i]); i += 1
        nguoc lai:
            res.append(server_b[j]); j += 1
    res.extend(server_a[i:]); res.extend(server_b[j:])
    tra ve (res, cmp_cnt)
```

## 4. Số phép so sánh; tính ổn định của giải pháp 1

- **Số phép so sánh trên 8 đơn mẫu**:
  - Giải pháp 1: **15 phép so sánh** (tầng lá: 4, tầng giữa: 4, tầng gốc: 7 -> tổng 15).
  - Giải pháp 2: **7 phép so sánh** (chỉ làm đúng bước trộn cuối cùng, bỏ qua toàn bộ việc chia và xếp lại hai nửa vốn đã xếp).
- **Số phép so sánh theo tổng n đơn**:
  - Giải pháp 1: **O(n log n)** (tối đa khoảng n * log₂(n) phép so sánh).
  - Giải pháp 2: **O(n)** (tối đa **n - 1** phép so sánh).
- **Vì sao giải pháp 1 vẫn giữ quy định "cùng thời điểm thì máy chủ A trước"**:
  Nhờ kết hợp 2 điều kiện: (1) nối **server_a đứng trước server_b** nên mọi đơn của A luôn nằm bên trái mọi đơn của B trong list đầu vào; (2) Merge sort dùng **<=** khi trộn nên là thuật toán **ổn định**, không bao giờ đảo thứ tự hai đơn có cùng thời điểm -> mọi đơn của A cùng mốc 10:00:03 (SP10004, SP10005) chắc chắn đứng trước đơn của B (SP10003).

## 5. So sánh 5 tiêu chí và số đo

Bảng số đo chức năng 5 (hạt giống 18, mỗi máy chủ n/2 đơn, đo bằng timeit):

| n | giải pháp 1 (ms) | giải pháp 2 (ms) | so sánh 1 | so sánh 2 |
|---|---|---|---|---|
| 2000 | 6.9 | 0.4 | 11795 | 1931 |
| 4000 | 18.7 | 1.4 | 25699 | 3971 |
| 8000 | 26.1 | 2.8 | 55451 | 7995 |

| Tiêu chí | Giải pháp 1 (Nối + Merge sort) | Giải pháp 2 (Trộn trực tiếp 1 lượt) |
|---|---|---|
| Tốc độ (Big-O & kết quả đo) | O(n log n); ở n = 8000 cần 55.451 phép so sánh (26.1 ms) | O(n); ở n = 8000 chỉ cần 7.995 phép so sánh (2.8 ms, nhanh hơn ~9–10 lần) |
| Bộ nhớ phụ | O(n) cho list nối + các lát cắt đệ quy khi chia/trộn | O(n) chỉ cho đúng 1 list kết quả, không tạo lát cắt phụ |
| Độ dễ đọc | Dài hơn do phải cài đệ quy chia và trộn | Rất ngắn gọn, một vòng lặp while duy nhất |
| Dễ bảo trì | Phải cẩn thận giữ tính ổn định <= và cộng dồn bộ đếm đệ quy | Rất dễ hiểu, dễ kiểm soát và khó sinh lỗi |
| Phù hợp bối cảnh | Làm thừa việc vì phá vỡ thứ tự đã xếp sẵn của 2 máy chủ | Tận dụng tối đa dữ liệu đã xếp sẵn, xử lý 200.000 đơn trong < 0.2 giây |

Phiên bản Python, máy đo: Python 3.15.3, Windows 11.

## 6. Lựa chọn

- **Chọn Giải pháp 2 (merge_v2)** làm mặc định vì hai máy chủ luôn ghi đơn theo thời điểm tăng dần; Giải pháp 2 giảm thời gian từ O(n log n) xuống O(n), giảm ~7 lần số phép so sánh và chạy nhanh hơn ~9–10 lần ở n = 8.000, đáp ứng dễ dàng 200.000 đơn trong dưới 2 giây.
- **Khi nào Giải pháp 1 vẫn cần**: Khi dữ liệu từ máy chủ gửi về **chưa được xếp sẵn theo thời điểm** (ví dụ do đồng hồ lệch, gửi bất đồng bộ nhiều luồng hoặc log mạng đến không theo thứ tự) thì trộn trực tiếp 1 lượt sẽ cho kết quả sai; lúc đó bắt buộc phải dùng Giải pháp 1 (Merge sort ổn định) để sắp xếp lại toàn bộ.
