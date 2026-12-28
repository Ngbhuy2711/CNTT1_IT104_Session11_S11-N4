Giả sử `1rem = 16px`, `main` có `padding-left/right: 1rem` (tổng trừ `32px`), `.tour-list` có `gap: 1rem` (`16px`) và `box-sizing: border-box` (với `flex-grow: 1`, các thẻ chia đều phần còn lại sau khi trừ `gap`):

### (1) Bề rộng thực tế của `.tour-card` theo từng mốc

| Viewport | Chiều rộng vùng chứa (trừ `32px` padding `main`) | Số thẻ / dòng (theo cấu hình hiện tại) | Tổng `gap` ngang | Bề rộng mỗi thẻ | Đối chiếu |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **390 px** | `358 px` | **1** (`flex-basis: 100%`) | `0 px` | **`358 px`** | Khớp `358 px` |
| **768 px** | `736 px` | **2** (`min-width: 768px`, `45%`) | `16 px` (1 khe) | **`360 px`** | Khớp `360 px` |
| **1024 px** | `992 px` | **4** (`min-width: 1024px`, `22%`) | `48 px` (3 khe) | **`236 px`** | — |
| **1280 px** | `1248 px` | **4** (`min-width: 1024px`, `22%`) | `48 px` (3 khe) | **`300 px`** | — |

*Công thức:* `(Chiều rộng vùng chứa - (số thẻ - 1) × 16px) / số thẻ`.

---

### (2) Đặt `flex-basis: 50%` ở khối `768px` thì mỗi dòng mấy thẻ?

* **Kết quả:** **1 thẻ / dòng** (thẻ thứ 2 bị đẩy xuống dòng).
* **Vì sao:** Ở `768px`, vùng chứa khả dụng là `736px`. Mỗi thẻ có `flex-basis: 50%` = `368px`. Hai thẻ cộng lại đã là `736px`, cộng thêm `column-gap: 16px` ở giữa thành **`752px > 736px`**. Vì có `flex-wrap: wrap`, trình duyệt không nhét đủ 2 thẻ trên 1 hàng nên bẻ xuống 1 thẻ/hàng (và nhờ `flex-grow: 1`, mỗi thẻ giãn ra chiếm trọn `736px`).

### Đối chiếu nhanh với mốc chuẩn
* `390 px` (`358 px`) và `768 px` (`360 px`) khớp đúng với cấu hình `gap: 16px` + `flex-grow: 1
