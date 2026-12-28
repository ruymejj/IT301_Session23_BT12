# Phân tích và thiết kế: báo cáo doanh thu theo tuần và so với kỳ trước

Ký hiệu: n là số ngày trong sổ, q là số kỳ. `revenue[k]` là doanh thu (triệu đồng) của ngày `k + 1`.

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `build_prefix` | `revenue`: list[int] | list[int] dài n + 1, `prefix[0] = 0` | Sổ rỗng: `[0]` |
| `period_total` | `prefix`: list[int]; `first_day`, `last_day`: int | int: tổng từ ngày `first_day` đến hết ngày `last_day` | Ngày kết thúc trước ngày bắt đầu, ngày nhỏ hơn 1, ngày vượt quá n, sổ rỗng: `ValueError("khoảng ngày không hợp lệ")` |
| `week_totals` | `prefix`: list[int] | list[int], mỗi phần tử là tổng một tuần | Tuần cuối thiếu ngày: chỉ cộng các ngày còn lại. Sổ rỗng: `[]` |
| `growth` | `prefix`: list[int]; `first_day`, `last_day`: int | tuple `(kỳ này, kỳ trước, chênh lệch)` gồm ba int | Kỳ trước không nằm trọn trong sổ: `(kỳ này, None, None)`. Khoảng sai: `ValueError` |
| `period_line` | `prefix`: list[int]; `first_day`, `last_day`: int | str: `Ngày a đến b: X triệu, kỳ trước Y, chênh +Z` | Thiếu kỳ trước: `Ngày a đến b: X triệu, chưa đủ dữ liệu kỳ trước`. Khoảng sai: `Ngày a đến b: khoảng ngày không hợp lệ` |
| `report` | `revenue`: list[int]; `periods`: list[tuple[int, int]] | list[str] dài q + 1: dòng tổng tuần, sau đó mỗi kỳ một dòng | Sổ rỗng: dòng đầu `Chưa có doanh thu`. Kỳ sai chỉ ảnh hưởng dòng của nó |

## 2. Đổi ngày trên lịch sang phép trừ trên prefix

| Cần tính | Đoạn revenue[lo:hi] | Phép trừ | Điều kiện |
|---|---|---|---|
| kỳ first_day đến last_day | `revenue[first_day - 1 : last_day]` | `prefix[last_day] - prefix[first_day - 1]` | `1 <= first_day <= last_day <= n` |
| tuần thứ w | `revenue[7*(w - 1) : min(7*w, n)]` | `prefix[min(7*w, n)] - prefix[7*(w - 1)]` | `w >= 1` và `7*(w - 1) < n` |
| kỳ liền trước | `revenue[first_day - 1 - length : first_day - 1]` | `prefix[first_day - 1] - prefix[first_day - 1 - length]` | `first_day - length >= 1` |

Trong đó `length = last_day - first_day + 1`.

**Điều kiện để kỳ trước nằm trọn trong sổ:** kỳ trước là ngày `first_day - length` đến ngày `first_day - 1`. Ngày cuối của nó luôn nhỏ hơn `first_day` nên không vượt quá n, vì vậy chỉ cần kiểm tra ngày đầu: `first_day - length >= 1`. Phải kiểm tra trước khi truy cập mảng, vì Python chấp nhận chỉ số âm và sẽ trả về số sai mà không báo lỗi.

## 3. Mảng cộng dồn của 16 ngày và ba kỳ chạy tay

| Ngày | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Doanh thu | | 42 | 38 | 51 | 60 | 75 | 80 | 47 | 39 | 55 | 63 | 70 | 88 | 91 | 52 | 44 | 58 |
| `prefix` | 0 | 42 | 80 | 131 | 191 | 266 | 346 | 393 | 432 | 487 | 550 | 620 | 708 | 799 | 851 | 895 | 953 |

**Ngày 8 đến 14** (length = 7)

- Kỳ này: `prefix[14] - prefix[7] = 851 - 393 = 458`
- Kỳ trước là ngày 1 đến 7 (1 >= 1, đủ dữ liệu): `prefix[7] - prefix[0] = 393 - 0 = 393`
- Chênh lệch: `458 - 393 = +65`

**Ngày 15 đến 16** (length = 2)

- Kỳ này: `prefix[16] - prefix[14] = 953 - 851 = 102`
- Kỳ trước là ngày 13 đến 14: `prefix[14] - prefix[12] = 851 - 708 = 143`
- Chênh lệch: `102 - 143 = -41`

**Ngày 3 đến 5** (length = 3)

- Kỳ này: `prefix[5] - prefix[2] = 266 - 80 = 186`
- Kỳ trước bắt đầu ở ngày `3 - 3 = 0 < 1`: chưa đủ dữ liệu kỳ trước

## 4. Bộ dữ liệu thử

"Sổ 16 ngày" là dữ liệu mẫu ở mục 3. Bẫy được đánh số theo mục 3 của đề.

| Đầu vào | Bẫy | Kết quả mong đợi (cộng tay) | Kết quả chạy thật |
|---|---|---|---|
| Sổ 16 ngày, kỳ (2, 2) | 1, 4 | 38 triệu, kỳ trước 42, chênh -4 | `Ngày 2 đến 2: 38 triệu, kỳ trước 42, chênh -4` |
| Sổ 16 ngày, kỳ (5, 3) | 2 | khoảng ngày không hợp lệ | `Ngày 5 đến 3: khoảng ngày không hợp lệ` |
| Sổ 16 ngày, kỳ (0, 4) | 2 | khoảng ngày không hợp lệ | `Ngày 0 đến 4: khoảng ngày không hợp lệ` |
| Sổ 16 ngày, kỳ (10, 17) | 2 | khoảng ngày không hợp lệ | `Ngày 10 đến 17: khoảng ngày không hợp lệ` |
| Sổ 16 ngày, tổng tuần | 3 | 393, 458, 44 + 58 = 102 | `[393, 458, 102]` |
| Sổ rỗng, kỳ (1, 1) | 3, 2 | Chưa có doanh thu; khoảng ngày không hợp lệ | `['Chưa có doanh thu', 'Ngày 1 đến 1: khoảng ngày không hợp lệ']` |
| Sổ 16 ngày, kỳ (3, 5) | 4 | 186 triệu, chưa đủ dữ liệu kỳ trước | `Ngày 3 đến 5: 186 triệu, chưa đủ dữ liệu kỳ trước` |
| Sổ 16 ngày, kỳ (9, 16) | 4 | 521 triệu, kỳ trước 432, chênh +89 | `Ngày 9 đến 16: 521 triệu, kỳ trước 432, chênh +89` |
| 100.000 ngày, 100.000 kỳ ngẫu nhiên | 5 | 100.001 dòng, dưới 2 giây | 100.001 dòng, khoảng 0,05 giây |

## 5. Độ phức tạp

**`report` dùng mảng cộng dồn:**

| Bước | Thời gian |
|---|---|
| Dựng `prefix` (một lần) | O(n) |
| Tổng các tuần | O(n / 7) = O(n) |
| q kỳ, mỗi kỳ tối đa hai phép trừ | O(q) |
| **Tổng** | **O(n + q)** |

Bộ nhớ: O(n) cho `prefix` và O(n + q) cho kết quả.

**So với cách cộng lại từ đầu cho từng kỳ:** mỗi kỳ tốn O(length) cho kỳ này và thêm tối đa O(length) cho kỳ trước, trường hợp xấu nhất length = n, nên tổng là O(n × q) (cộng O(n) cho tổng tuần).

Với n = q = 100.000:

- Mảng cộng dồn: khoảng vài trăm nghìn phép tính.
- Cộng lại từ đầu: xấu nhất khoảng 10^10 phép cộng. Với bộ kỳ ngẫu nhiên ở mục 4 (độ dài trung bình khoảng 25.000 ngày), riêng kỳ này đã cần khoảng 2,5 × 10^9 phép cộng, không thể xong trong 2 giây.
