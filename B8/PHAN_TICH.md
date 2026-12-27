# Phân tích và thiết kế: hàng chờ hoàn hàng Lazada

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem hàng chờ theo ưu tiên** | Không cần nhập thêm | Danh sách đã xếp ưu tiên (VIP trước → chờ lâu trước → giá trị lớn trước → mã nhỏ trước); không sửa `queue` | Hàng chờ rỗng: `Không còn yêu cầu nào` |
| **2. Thêm yêu cầu** | `code`, `vip_text`, `days_text`, `value_text` (`str`) | `Đã thêm <MÃ>` (thêm vào cuối `queue`) | Sai mã: `Lỗi: Mã yêu cầu phải có dạng RT và 4 chữ số`; trùng mã: `Lỗi: Mã yêu cầu đã có: <MÃ>`; VIP khác `c`/`k`: `Lỗi: Khách VIP phải nhập c hoặc k`; ngày ngoài `0..60`: `Lỗi: Số ngày chờ phải từ 0 đến 60`; giá trị ngoài `1..100000`: `Lỗi: Giá trị đơn phải từ 1 đến 100000 (nghìn đồng)` |
| **3. Xử lý k yêu cầu** | `k_text` (`str`) | In `Đã xử lý:`, danh sách `k` yêu cầu ưu tiên cao nhất, rồi `Còn <m> yêu cầu`; các yêu cầu còn lại trong `queue` giữ nguyên thứ tự gửi | Hàng chờ rỗng: `Lỗi: Không còn yêu cầu nào`; `k` không nguyên hoặc ngoài `1..len(queue)`: `Lỗi: Số yêu cầu phải từ 1 đến <n>` |
| **4. Chọn giải pháp** | `which` (`str`: `"1"` hoặc `"2"`) | `Đang dùng giải pháp <1 hoặc 2>` (giữ nguyên dữ liệu hàng chờ) | Khác `"1"`, `"2"`: `Lỗi: Giải pháp phải là 1 hoặc 2` |
| **5. Đo so sánh hai giải pháp** | Không cần nhập thêm (`sizes = (5000, 10000, 20000)`) | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms)` | Không có bẫy nhập liệu |
| **6. Thoát** | Không cần nhập thêm | `Tạm biệt!` và kết thúc vòng lặp | Nhập menu khác `1..6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

---

## 2. Luồng chương trình

1. Khởi tạo `queue = make_queue()`, `which = "1"`, `rank_fn = choose("1")` (`rank_v1`).
2. Lặp `while True`:
   - In menu chính (`show_menu()`) và đọc `choice = input("Chọn chức năng (1-6): ").strip()`.
   - Trong khối `try ... except ValueError as err`:
     - `choice == "1"`: gọi `rank_fn(queue)` và `show_rows(...)`.
     - `choice == "2"`: đọc 4 trường dữ liệu, gọi `add_request(...)` và in `Đã thêm <MÃ>`.
     - `choice == "3"`: đọc `k_text`, gọi `process(queue, k_text, rank_fn)`, in `Đã xử lý:`, `show_rows(done)` và `Còn <len(queue)> yêu cầu`.
     - `choice == "4"`: in menu phụ, đọc `new_which`, cập nhật `rank_fn = choose(new_which)`, in `Đang dùng giải pháp <which>`.
     - `choice == "5"`: gọi `benchmark()` và in bảng kết quả.
     - `choice == "6"`: in `Tạm biệt!` và `break`.
     - Khác `1..6`: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.
   - Nếu có `ValueError`, in `Lỗi: <err>` và quay lại menu (chương trình không dừng).

---

## 3. Hai giải pháp: ý tưởng, hình, mã giả

### Giải pháp 1 (`rank_v1` — Merge sort tự viết dùng `comes_first`)
- **Ý tưởng**: Chia đôi danh sách đệ quy rồi trộn lại bằng hàm so sánh `comes_first(x, y)` (so lần lượt bằng `if`: VIP `True` trước → `days` lớn trước → `value` lớn trước → `code` nhỏ trước), không dùng `sort()`/`sorted()`.
- **Hình kết quả trên hàng chờ mẫu**:
  ```plaintext
  1. RT1006 | VIP    | chờ 4 ngày | 300k
  2. RT1002 | VIP    | chờ 2 ngày | 1200k
  3. RT1004 | VIP    | chờ 2 ngày | 1200k   (cùng VIP, 2 ngày, 1200k -> RT1002 < RT1004)
  4. RT1005 | thường | chờ 7 ngày | 150k
  5. RT1003 | thường | chờ 5 ngày | 980k
  6. RT1001 | thường | chờ 5 ngày | 450k    (cùng thường, 5 ngày -> 980k > 450k)
  ```
- **Mã giả `rank_v1(queue)`**:
  ```text
  Nếu len(queue) <= 1: trả về list(queue)
  mid = len(queue) // 2
  left = rank_v1(queue[:mid])
  right = rank_v1(queue[mid:])
  Trộn left và right: nếu comes_first(left[i], right[j]) thì lấy left[i], ngược lại lấy right[j]
  Nối phần còn dư -> trả về merged
  ```

### Giải pháp 2 (`rank_v2` — `sorted()` một lần với khóa tuple)
- **Ý tưởng**: Chuyển mỗi yêu cầu `(code, vip, days, value)` thành khóa tuple `(not vip, -days, -value, code)` rồi gọi `sorted(queue, key=...)` một lần duy nhất (không cần `reverse`). Vì `False < True` nên `not vip` đưa VIP lên trước, `-days` và `-value` xếp giảm dần, `code` xếp tăng dần.
- **Mã giả `rank_v2(queue)`**:
  ```text
  Trả về sorted(queue, key = lambda r: (not r.vip, -r.days, -r.value, r.code))
  ```

---

## 4. So sánh 5 tiêu chí và số đo

| Tiêu chí | Giải pháp 1 (`rank_v1` — Merge sort tự viết) | Giải pháp 2 (`rank_v2` — `sorted` khóa tuple) |
|---|---|---|
| **1. Độ phức tạp thời gian** | $O(n \log n)$ | $O(n \log n)$ (Timsort cài bằng C) |
| **2. Bộ nhớ phụ** | $O(n)$ | $O(n)$ |
| **3. Kết quả đo (`n = 20.000`)** | `172.7 ms` | `28.4 ms` (nhanh hơn ~6 lần) |
| **4. Độ dễ đọc & bảo trì** | Dài hơn (viết cả chia-trộn và `comes_first`), nhưng kiểm soát được từng phép so sánh | Rất ngắn gọn (1 dòng `sorted` với khóa tuple), dễ đọc và bảo trì |
| **5. Phù hợp bối cảnh** | Đạt yêu cầu (`< 3s` cho 20.000 yêu cầu), phù hợp khi cần tự cài hoặc tùy biến logic so sánh phức tạp | Rất phù hợp cho sản phẩm thực tế Python nhờ tốc độ cao và code sạch |

### Số đo thực tế (`benchmark((5000, 10000, 20000))`)

| n | giải pháp 1 (ms) | giải pháp 2 (ms) |
|---|---|---|
| 5000 | 28.1 | 4.2 |
| 10000 | 63.9 | 11.1 |
| 20000 | 172.7 | 28.4 |

Phiên bản Python, máy đo: Python 3.14.5 (64-bit) trên Windows.

---

## 5. Lựa chọn

Chọn **Giải pháp 2 (`rank_v2`)** cho hệ thống thực tế vì cùng độ phức tạp $O(n \log n)$ và cho kết quả giống hệt `rank_v1`, nhưng nhanh hơn khoảng **6 lần** (`28.4 ms` so với `172.7 ms` ở `20.000` yêu cầu) nhờ Timsort viết bằng C và mã nguồn ngắn gọn, dễ bảo trì hơn.
