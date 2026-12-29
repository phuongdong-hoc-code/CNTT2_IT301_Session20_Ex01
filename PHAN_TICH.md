# Phân tích và thiết kế: tra cứu kho trang sức PNJ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem kho** | Chọn `1` (str) | Từng dòng `<vị trí>. <mã> \| <tên>`, bắt đầu từ 0 | Kho rỗng: không in dòng sản phẩm nào |
| **2. Tra mã sản phẩm** | Chọn `2` (str), `code` (str) | `Tìm thấy <mã> \| <tên> ở vị trí <i> (<k> lần xét)` | Không có mã / kho rỗng: `Không có <mã> (<k> lần xét)` (kho rỗng: `0 lần xét`). Mã sai: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số` |
| **3. Thêm sản phẩm** | Chọn `3` (str), `code` (str), `name` (str) | `Đã thêm <mã> ở vị trí <i>` (giữ đúng thứ tự tăng dần) | Kho rỗng: chèn vị trí 0. Trùng mã: `Lỗi: Mã sản phẩm đã có: <mã>`. Mã sai: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số`. Tên sai (ngoài 1-30 ký tự): `Lỗi: Tên sản phẩm phải có từ 1 đến 30 ký tự` |
| **4. Thoát** | Chọn `4` (str) | `Kho có <n> sản phẩm. Tạm biệt!` | Lựa chọn ngoài `1-4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách `items = make_stock()`.
2. Lặp vô hạn:
   - Gọi `show_menu()`.
   - Đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - Nếu `choice == "1"`: duyệt `enumerate(items)` và in `f"{i}. {code} | {name}"`.
   - Nếu `choice == "2"`: đọc mã, chuẩn hóa bằng `check_code()`, gọi `find_item(items, code)`, in kết quả hoặc bắt `ValueError` in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: đọc mã và tên, gọi `add_item(items, code, name)`, in vị trí chèn hoặc bắt `ValueError` in `Lỗi: <thông báo>`.
   - Nếu `choice == "4"`: in `Kho có {len(items)} sản phẩm. Tạm biệt!` rồi `break`.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

## 3. Tìm kiếm nhị phân: giải thuật, lưu đồ, chạy tay

### Giải thuật `find_item(items, target)` trên đoạn đóng `[lo, hi]`
- **B1:** Khởi tạo `lo = 0`, `hi = len(items) - 1`, `steps = 0`.
- **B2:** Nếu `lo > hi`, trả về `(None, steps)` và kết thúc.
- **B3:** Tính `mid = (lo + hi) // 2`, tăng `steps += 1`.
- **B4:** So sánh `items[mid][0]` với `target`:
  - Nếu `items[mid][0] == target`: trả về `(mid, steps)`.
  - Nếu `items[mid][0] < target`: cập nhật `lo = mid + 1`, quay lại **B2**.
  - Nếu `items[mid][0] > target`: cập nhật `hi = mid - 1`, quay lại **B2**.

### Lưu đồ (dạng văn bản)
`Bắt đầu` → `lo = 0, hi = n - 1, steps = 0` → `[lo <= hi?]`
- **Sai:** trả về `(None, steps)` → `Kết thúc`
- **Đúng:** `mid = (lo + hi) // 2; steps += 1` → `[items[mid][0] == target?]`
  - **Đúng:** trả về `(mid, steps)` → `Kết thúc`
  - **Sai:** `[items[mid][0] < target?]`
    - **Đúng:** `lo = mid + 1` → quay lại `[lo <= hi?]`
    - **Sai:** `hi = mid - 1` → quay lại `[lo <= hi?]`

### Chạy tay trên dữ liệu mẫu (7 phần tử, chỉ số 0..6)
Danh sách: `[PNJ1003, PNJ1008, PNJ1012, PNJ1017, PNJ1021, PNJ1026, PNJ1030]`

1. **Tra `PNJ1003` (mã đầu):**
   - Lần 1: `lo=0, hi=6` → `mid=3` (`PNJ1017` > `PNJ1003`) → `hi = 2`
   - Lần 2: `lo=0, hi=2` → `mid=1` (`PNJ1008` > `PNJ1003`) → `hi = 0`
   - Lần 3: `lo=0, hi=0` → `mid=0` (`PNJ1003` == `PNJ1003`) → **Tìm thấy vị trí 0 (3 lần xét)**

2. **Tra `PNJ1030` (mã cuối):**
   - Lần 1: `lo=0, hi=6` → `mid=3` (`PNJ1017` < `PNJ1030`) → `lo = 4`
   - Lần 2: `lo=4, hi=6` → `mid=5` (`PNJ1026` < `PNJ1030`) → `lo = 6`
   - Lần 3: `lo=6, hi=6` → `mid=6` (`PNJ1030` == `PNJ1030`) → **Tìm thấy vị trí 6 (3 lần xét)**

3. **Tra `PNJ1020` (mã không có ở giữa):**
   - Lần 1: `lo=0, hi=6` → `mid=3` (`PNJ1017` < `PNJ1020`) → `lo = 4`
   - Lần 2: `lo=4, hi=6` → `mid=5` (`PNJ1026` > `PNJ1020`) → `hi = 4`
   - Lần 3: `lo=4, hi=4` → `mid=4` (`PNJ1021` > `PNJ1020`) → `hi = 3`
   - Sau lần 3: `lo=4 > hi=3` dừng vòng lặp → **Không có (3 lần xét)**

## 4. Vì sao `lo <= hi`; vì sao vòng lặp dừng

- **Vì sao phải dùng `lo <= hi`:** Thuật toán tìm trên đoạn đóng `[lo, hi]`. Khi đoạn chỉ còn 1 phần tử (`lo == hi`), phần tử đó vẫn chưa được xét. Nếu dùng `lo < hi`, vòng lặp sẽ dừng sớm khi gặp mã đầu `PNJ1003` (`lo=0, hi=0`) và mã cuối `PNJ1030` (`lo=6, hi=6`), dẫn đến trả về `None` sai.
- **Vì sao vòng lặp luôn dừng:** Sau mỗi lần lặp không tìm thấy, hoặc `lo` tăng lên `mid + 1` (lớn hơn `mid`), hoặc `hi` giảm xuống `mid - 1` (nhỏ hơn `mid`). Độ dài đoạn `[lo, hi]` giảm nghiêm ngặt sau mỗi bước (ít nhất giảm một nửa), do đó chắc chắn đạt `lo > hi` trong hữu hạn bước.

## 5. Số lần xét nhiều nhất và Big-O

- **Số lần xét tối đa với $n$ mã:** $\lfloor \log_2 n \rfloor + 1$. Với $n = 9000$: $\lfloor \log_2 9000 \rfloor + 1 = 13 + 1 = 14$ lần xét.
- **Big-O:**
  - Tra cứu (`find_item`): $O(\log n)$ thời gian, $O(1)$ bộ nhớ.
  - Thêm sản phẩm (`add_item`): tìm vị trí bằng `insert_position` tốn $O(\log n)$, nhưng thao tác chèn `items.insert(pos, ...)` phải dịch chuyển các phần tử phía sau nên tổng độ phức tạp là $O(n)$.