# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Với `counts = [40, 55, 70, 120, 90, 60, 30, 85]` (`n = 8`, chỉ số từ `0` đến `7`) và `k = 3`:

- Khởi tạo trước vòng lặp (B2): `total = sum(counts[:3]) = 40 + 55 + 70 = 165`, `result = [165]` (TB `55.0`).

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---|---|---|
| (khởi tạo) | — | 165 (TB 55.0) | 165 — cửa sổ `[40, 55, 70]` (giờ 0, 1, 2) |
| 3 | 120 | 285 (TB 95.0) | 245 (TB 81.7) — cửa sổ `[55, 70, 120]` (giờ 1, 2, 3) |
| 4 | 90 | 375 (TB 125.0) | 280 (TB 93.3) — cửa sổ `[70, 120, 90]` (giờ 2, 3, 4) |
| 5 | 60 | 435 (TB 145.0) | 270 (TB 90.0) — cửa sổ `[120, 90, 60]` (giờ 3, 4, 5) |
| 6 | 30 | 465 (TB 155.0) | 180 (TB 60.0) — cửa sổ `[90, 60, 30]` (giờ 4, 5, 6) |
| 7 | 85 | 550 (TB 183.3) | 175 (TB 58.3) — cửa sổ `[60, 30, 85]` (giờ 5, 6, 7) |

Mã cũ trả về `[165, 285, 375, 435, 465, 550]`, khi chia cho `3` cho ra `TB 3 giờ: 55.0 95.0 125.0 145.0 155.0 183.3`, chỉ đúng ở giá trị đầu tiên (`165 / 3 = 55.0`).

## 2. Lỗi làm tổng chỉ tăng

- **Dòng gây lỗi:** dòng 6 trong `luot_tim_kiem.py` bản gốc: `total += counts[i]`. Dòng này chỉ cộng phần tử mới vào cửa sổ (`counts[i]`) mà không trừ đi phần tử vừa ra khỏi cửa sổ (`counts[i - k]`). Vì số lượt tìm kiếm không âm, `total` trở thành tổng cộng dồn của toàn bộ các giờ từ `0` đến `i`, nên chỉ tăng dần (và có thể lớn hơn cả `k * max(counts)`).
- **Bước giải thuật bị vi phạm:** trái với **bước B3** của giải thuật ("còn giờ kế tiếp thì cộng giờ mới **và trừ giờ vừa ra khỏi cửa sổ**"). Dòng đúng phải là `total += counts[i] - counts[i - k]`.
- **Giờ đáng lẽ phải trừ ở vòng `i = 3`:** với `k = 3`, phần tử vừa rời cửa sổ là `counts[i - k] = counts[3 - 3] = counts[0] = 40` (giờ chỉ số `0`, tức giờ thứ 1 nếu đánh số từ 1). Khi đó `total = 165 + 120 - 40 = 245` thay vì `285`.

## 3. Vì sao k = 8 vẫn đúng

- Khi `k = 8` và `len(counts) = 8`:
  - Bước khởi tạo tính `total = sum(counts[:8]) = 550`, `result = [550]` (`550 / 8 = 68.75`, làm tròn một chữ số thập phân là `68.8`).
  - Vòng lặp `for i in range(8, 8):` có khoảng rỗng nên **không chạy lần nào**.
  - Vì dòng lỗi nằm bên trong vòng lặp, lỗi không hề được thực thi nên kết quả vẫn trùng khớp với đáp án đúng.
- **Bài học về chọn dữ liệu thử:** kiểm thử chỉ với trường hợp biên `k = n` (một cửa sổ duy nhất) không bao phủ được nhánh trượt cửa sổ. Cần chọn bộ dữ liệu thử đi qua đầy đủ các nhánh của hàm:
  - Trường hợp thường `1 < k < n` (vòng lặp chạy nhiều lần, có tăng và có giảm) và `k = 1`.
  - Các trường hợp biên: `k = n`, `k = n + 1`, dãy rỗng `counts = []`.
  - Đầu vào sai: `k = 0`, `k < 0`.
  - Đối chiếu chéo với cách tính trực tiếp `sum(counts[i:i + k])` trên nhiều dãy ngẫu nhiên nhỏ.

## 4. k lớn hơn số giờ

- **Mã hiện tại trả về gì và vì sao:** khi `k = 9` (`n = 8`), `window_sums` không kiểm tra `k > len(counts)`. Phép cắt lát `counts[:9]` trong Python không báo lỗi mà trả về cả 8 phần tử, nên `total = sum(counts[:9]) = 550`, `result = [550]`, và `range(9, 8)` rỗng. Do đó `window_sums` trả về `[550]` thay vì `[]`. Tiếp theo `moving_average` tính `550 / 9 = 61.111...`, khiến `average_line` in `TB 9 giờ: 61.1`.
- **Theo đặc tả phải trả về gì:** khi `k > len(counts)`, `window_sums` phải trả về danh sách rỗng `[]` (khi đó `average_line` trả về `TB 9 giờ: (không đủ dữ liệu)`).
- **Vì sao `[]` hợp lý hơn báo lỗi:** `k = 9` vẫn là kích thước cửa sổ hợp lệ về mặt tham số (người dùng chỉ đang chọn khung giờ lớn hơn lượng dữ liệu hiện có, ví dụ mới thu thập được 8 giờ). Theo công thức, khi `k > n` không tồn tại cửa sổ nào đủ `k` giờ liên tiếp (số cửa sổ = `0`). Trả về `[]` thể hiện đúng nghĩa "không có kết quả" và cho phép giao diện hiển thị nhẹ nhàng `(không đủ dữ liệu)` thay vì ném ngoại lệ làm gián đoạn chương trình.

## 5. k = 0

- **Hàm phát sinh `ZeroDivisionError`:** lỗi phát sinh trong hàm `moving_average(counts, k)` (dòng 13 của bản gốc: `return [total / k for total in window_sums(counts, k)]`) khi thực hiện phép chia `total / 0`. Trước đó `window_sums(counts, 0)` không kiểm tra `k <= 0` nên tính `sum(counts[:0]) = 0`, `result = [0]`, rồi chạy `for i in range(0, 8)` cộng dồn và trả về `[0, 40, 95, 165, 285, 375, 435, 465, 550]`.
- **Vì sao nên báo `ValueError` ngay trong `window_sums`:**
  - Kiểm tra tiền điều kiện ngay tại hàm nguồn (fail-fast): cửa sổ kích thước `0` hoặc âm là vô nghĩa ngay từ bước định nghĩa cửa sổ trong `window_sums`.
  - Mọi nơi gọi trực tiếp `window_sums` (không qua `moving_average`), cũng như `moving_average` và `average_line`, đều nhận được lỗi nghiệp vụ rõ ràng `ValueError("k phải lớn hơn 0")` thay vì lỗi kỹ thuật khó hiểu `ZeroDivisionError` (với `k = 0`) hoặc kết quả sai âm thầm là các số âm vô nghĩa (với `k < 0`).
  - Khối `try ... except ValueError` ở đoạn chạy thử đã được thiết kế để bắt đúng ngoại lệ này và hiển thị `Lỗi: k phải lớn hơn 0`.

## 6. Chạy tay sau khi sửa (k = 3)

Với dòng cập nhật đã sửa `total += counts[i] - counts[i - k]` và `counts = [40, 55, 70, 120, 90, 60, 30, 85]`:

| i | counts[i] | counts[i - 3] | Phép tính | total | Cửa sổ | Trung bình |
|---|---|---|---|---|---|---|
| (khởi tạo) | — | — | `40 + 55 + 70` | 165 | `[40, 55, 70]` (giờ 0, 1, 2) | 55.0 |
| 3 | 120 | 40 | `165 + 120 - 40` | 245 | `[55, 70, 120]` (giờ 1, 2, 3) | 81.7 |
| 4 | 90 | 55 | `245 + 90 - 55` | 280 | `[70, 120, 90]` (giờ 2, 3, 4) | 93.3 |
| 5 | 60 | 70 | `280 + 60 - 70` | 270 | `[120, 90, 60]` (giờ 3, 4, 5) | 90.0 |
| 6 | 30 | 120 | `270 + 30 - 120` | 180 | `[90, 60, 30]` (giờ 4, 5, 6) | 60.0 |
| 7 | 85 | 90 | `180 + 85 - 90` | 175 | `[60, 30, 85]` (giờ 5, 6, 7) | 58.3 |

- **Sáu tổng:** `[165, 245, 280, 270, 180, 175]`.
- **Trung bình cao nhất:** **`93.3`** (chính xác `280 / 3 ≈ 93.33`), rơi vào ba giờ có chỉ số **`2, 3, 4`** (tức giờ thứ 3, 4, 5 nếu đánh số từ 1), ứng với số lượt `[70, 120, 90]`.

## 7. Số phép tính và độ phức tạp

Với `n = 200.000` giờ và `k = 50.000`, số cửa sổ là `n - k + 1 = 150.001`:

- **Cách tính lại từ đầu (`sum(counts[i:i + k])` cho từng cửa sổ):**
  - Mỗi cửa sổ cộng `k` phần tử (chính xác `k - 1 = 49.999` phép cộng hai số, hoặc `k = 50.000` lượt cộng trong `sum`).
  - Tổng số phép cộng: `150.001 × 49.999 = 7.499.899.999` (khoảng **7,5 tỷ** phép cộng; tính xấp xỉ `150.001 × 50.000 = 7.500.050.000`).
  - Độ phức tạp thời gian: **`O(k · (n - k + 1))`**, viết tổng quát là **`O(n · k)`** (trường hợp xấu nhất khi `k ≈ n/2` là `O(n²)`).
- **Cách cửa sổ trượt:**
  - Khởi tạo B2 (`sum(counts[:k])`): `k - 1 = 49.999` phép cộng.
  - Vòng lặp B3 (`n - k = 150.000` vòng): mỗi vòng gồm `1` phép cộng và `1` phép trừ (`150.000` phép cộng và `150.000` phép trừ).
  - Tổng cộng: **`199.999` phép cộng** (xấp xỉ `n = 200.000`) và **`150.000` phép trừ** → tổng cộng **`349.999` phép cộng/trừ** (khoảng **350.000** phép tính, nhỏ hơn cách tính lại từ đầu hơn **21.000 lần** nếu tính cả cộng lẫn trừ).
  - Độ phức tạp thời gian: **`O(n)`** (tuyến tính theo `n`, không phụ thuộc `k`).

## 8. Bộ dữ liệu thử

Gọi `COUNTS = [40, 55, 70, 120, 90, 60, 30, 85]` (`n = 8`). Kết quả sau khi sửa lấy từ lần chạy thực tế `python luot_tim_kiem.py`, kiểm tra từng hàm bằng `python -c` và `pytest -q` (`6 passed in 0.08s`).

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `k = 1`: `COUNTS, k = 1` | `window_sums`: `[40, 55, 70, 120, 90, 60, 30, 85]`<br>`average_line`: `TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0` | `window_sums`: `[40, 55, 70, 120, 90, 60, 30, 85]`<br>`average_line`: `TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0` |
| `k = n`: `COUNTS, k = 8` | `window_sums`: `[550]`<br>`average_line`: `TB 8 giờ: 68.8` | `window_sums`: `[550]`<br>`average_line`: `TB 8 giờ: 68.8` |
| `k = n + 1`: `COUNTS, k = 9` | `window_sums`: `[]`<br>`average_line`: `TB 9 giờ: (không đủ dữ liệu)` | `window_sums`: `[]`<br>`average_line`: `TB 9 giờ: (không đủ dữ liệu)` |
| Dãy rỗng: `[], k = 3` (và `[], k = 1`) | `window_sums`: `[]`<br>`average_line`: `TB 3 giờ: (không đủ dữ liệu)` (`TB 1 giờ: (không đủ dữ liệu)`) | `window_sums`: `[]`<br>`average_line`: `TB 3 giờ: (không đủ dữ liệu)` (`TB 1 giờ: (không đủ dữ liệu)`) |
| `k = 0`: `COUNTS, k = 0` | `ValueError("k phải lớn hơn 0")`<br>Console: `Lỗi: k phải lớn hơn 0` | `ValueError("k phải lớn hơn 0")`<br>Console: `Lỗi: k phải lớn hơn 0` |
