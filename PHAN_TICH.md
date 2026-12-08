# Phân tích và thiết kế: định dạng số tiền trên biên lai

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `format_money` | `amount` (`int`): số tiền nguyên (có thể bằng 0, dương hoặc âm) | Chuỗi (`str`) có dấu `.` ngăn cách từng nhóm 3 chữ số từ phải sang, ví dụ `1234567` $\to$ `"1.234.567"`, `45000` $\to$ `"45.000"` | - **Bẫy 1 (dưới 1.000):** `0` $\to$ `"0"`, `7` $\to$ `"7"`, `950` $\to$ `"950"`<br>- **Bẫy 2 (nhóm có số 0 đầu):** `1005` $\to$ `"1.005"`, `1000005` $\to$ `"1.000.005"`<br>- **Bẫy 3 (số âm):** `-1500000` $\to$ `"-1.500.000"`, `-999` $\to$ `"-999"`<br>- **Bẫy 4 (số rất lớn):** `2500000000` $\to$ `"2.500.000.000"` |
| `receipt_line` | `name` (`str`): tên người nhận;<br>`amount` (`int`): số tiền nguyên | Chuỗi (`str`) dạng `Chuyển tiền cho <tên đã chuẩn hóa>: <số tiền>đ`, ví dụ `"  Nguyễn   Văn An ", 1005000` $\to$ `"Chuyển tiền cho Nguyễn Văn An: 1.005.000đ"` | - **Bẫy 5 (tên chỉ gồm khoảng trắng / rỗng):** `"   ", 20000` $\to$ `"Chuyển tiền cho Không rõ người nhận: 20.000đ"` |

## 2. Ba câu hỏi kiểm tra cho format_money

Xét phần đệ quy cốt lõi trên số nguyên không âm (sau khi đã tách dấu `-` nếu `amount < 0`):

1. **Trường hợp cơ sở là gì?**
   Khi `0 <= amount < 1000`, trả về `str(amount)` (số có tối đa 3 chữ số nên không cần dấu chấm ngăn cách).
2. **Phần ghép từ kết quả nhỏ hơn ra sao?**
   Với `amount >= 1000`, gọi đệ quy `head_text = format_money(amount // 1000)` để định dạng phần đầu, tính 3 chữ số cuối `tail_num = amount % 1000` và đệm thêm `"00"` (nếu `< 10`) hoặc `"0"` (nếu `< 100`) để luôn đủ 3 chữ số, rồi ghép thành `head_text + "." + tail_text`.
3. **Mỗi lần gọi có tiến về cơ sở không?**
   Có. Với mọi `amount >= 1000`, phép chia nguyên `amount // 1000` làm giảm giá trị đi ít nhất 1000 lần (cắt bớt đúng 3 chữ số bên phải), nên sau hữu hạn bước chắc chắn rơi vào khoảng `1 <= amount < 1000` (trường hợp cơ sở).

## 3. Chạy tay format_money(1005000)

| Lời gọi | amount | Phần đầu | Ba chữ số cuối | Trả về |
|---|---|---|---|---|
| 1 | `1005000` | `1005` (`1005000 // 1000`) | `"000"` (`1005000 % 1000 = 0`, đệm `"00"`) | `"1.005.000"` |
| 2 | `1005` | `1` (`1005 // 1000`) | `"005"` (`1005 % 1000 = 5`, đệm `"00"`) | `"1.005"` |
| 3 | `1` | *(cơ sở `< 1000`)* | — | `"1"` |

**Bước làm cách viết nhanh ra `1.5.0`:**
Nếu người lập trình quên đệm đủ 3 chữ số cho `amount % 1000` mà chuyển thẳng `str(amount % 1000)`:
- Ở lời gọi 2 (`amount = 1005`), `str(1005 % 1000)` ra `"5"` thay vì `"005"`, khiến chuỗi ghép thành `"1.5"`.
- Ở lời gọi 1 (`amount = 1005000`), `str(1005000 % 1000)` ra `"0"` thay vì `"000"`, khiến chuỗi trả về cuối cùng bị sai thành `"1.5.0"`.

## 4. Xử lý số âm ở đâu

Nên xử lý số âm **trước khi đệ quy** (`if amount < 0: return "-" + format_money(-amount)`).

**Lý do:**
1. Nếu để vào phần ghép, toán tử `//` và `%` trong Python với số âm làm tròn về $-\infty$ (ví dụ `-1005 // 1000 == -2` và `-1005 % 1000 == 995`), dẫn tới kết quả sai hoàn toàn.
2. Nếu tách dấu `-` ngay trước khi đệ quy, toàn bộ lời gọi đệ quy phía sau chỉ làm việc với số nguyên không âm `-amount`, bảo đảm dấu `-` chỉ xuất hiện duy nhất một lần ở đầu chuỗi và không bao giờ bị chèn dấu chấm ngay sau dấu `-`.

## 5. Số lời gọi với số có d chữ số và so sánh cách làm chuỗi

- **Số lời gọi đệ quy cho số có $d$ chữ số ($d \ge 1$):**
  Mỗi bước cắt bớt 3 chữ số cuối (`// 1000`), nên với số không âm $d$ chữ số cần tổng cộng $\lceil d / 3 \rceil$ lần gọi hàm (tức $\lceil d / 3 \rceil - 1$ bước đệ quy; nếu là số âm thì thêm 1 lần gọi để đổi dấu).
- **Có cần lo `RecursionError` không?**
  **Không.** Giới hạn ngăn xếp đệ quy mặc định của Python là 1000 tầng; để vượt quá giới hạn này số tiền phải có xấp xỉ $3000$ chữ số ($10^{3000}$), hoàn toàn không xảy ra với số tiền thực tế (kể cả hàng nghìn tỷ cũng chỉ 13–16 chữ số, tức tối đa 5–6 lần gọi).
- **So với cách đổi `str(amount)` rồi chèn dấu chấm từ phải sang:**
  - Cách chuyển sang `str(amount)` và chèn dấu chấm từ phải sang **không bắt buộc dùng đệ quy** (dùng vòng lặp hoặc cắt lát chuỗi mỗi 3 ký tự từ cuối lên là đủ).
  - **Ưu điểm:** Không phải tự đệm các chữ số `0` ở đầu từng nhóm vì chữ số `0` đã có sẵn trong `str(amount)`.
  - **Nhược điểm:** Phải chuyển số thành chuỗi trước, xử lý chỉ số từ phải sang và tách riêng dấu `-` khi đếm nhóm 3 ký tự (rất dễ gặp lỗi `"-.500.000"` nếu đếm cả dấu `-` hoặc đảo chuỗi sai thứ tự).

## 6. Bộ dữ liệu thử & Độ phức tạp

### Bảng dữ liệu thử phủ đủ 5 bẫy

| STT | Bẫy kiểm tra | Đầu vào | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|---|
| 1 | Bẫy 1 — Số `0` | `format_money(0)` | `"0"` | `"0"` |
| 2 | Bẫy 1 — Số dưới 1.000 | `format_money(7)` | `"7"` | `"7"` |
| 3 | Bẫy 2 — Nhóm có số 0 đầu | `format_money(1005)` | `"1.005"` | `"1.005"` |
| 4 | Bẫy 2 — Nhiều nhóm `0` đầu | `format_money(1000005)` | `"1.000.005"` | `"1.000.005"` |
| 5 | Bẫy 3 — Số âm dưới 1.000 | `format_money(-999)` | `"-999"` | `"-999"` |
| 6 | Bẫy 3 — Số âm nhiều nhóm | `format_money(-1500000)` | `"-1.500.000"` | `"-1.500.000"` |
| 7 | Bẫy 4 — Số hàng tỷ | `format_money(2500000000)` | `"2.500.000.000"` | `"2.500.000.000"` |
| 8 | Tên thừa dấu cách | `receipt_line("  Nguyễn   Văn An ", 1005000)` | `"Chuyển tiền cho Nguyễn Văn An: 1.005.000đ"` | `"Chuyển tiền cho Nguyễn Văn An: 1.005.000đ"` |
| 9 | Bẫy 5 — Tên trống | `receipt_line("   ", 20000)` | `"Chuyển tiền cho Không rõ người nhận: 20.000đ"` | `"Chuyển tiền cho Không rõ người nhận: 20.000đ"` |

### Độ phức tạp thời gian

- **Theo số chữ số $d$:** số lời gọi đệ quy tỉ lệ tuyến tính với số chữ số là $O(d)$ (chính xác $\lceil d / 3 \rceil$ lần gọi). *(Nếu tính thêm chi phí cấp phát và sao chép chuỗi bất biến ở mỗi tầng ghép thì tổng chi phí thao tác ký tự là $O(d^2)$, song với số tiền thông thường $d$ rất nhỏ nên thời gian thực tế gần như hằng số).*
- **Theo giá trị $n$ của số tiền:** số lần gọi đệ quy là $O(\log n)$ (do mỗi bước chia cho $1000$).
- **Vì sao hai cách ghi đều đúng:** Số chữ số $d$ của số nguyên $n \ge 1$ được xác định bởi $d = \lfloor \log_{10} n \rfloor + 1 = \Theta(\log n)$. Do đó, biểu diễn theo kích thước đầu vào là số chữ số $d$ cho $O(d)$ hoàn toàn tương đương với biểu diễn theo giá trị số $n$ cho $O(\log n)$.
