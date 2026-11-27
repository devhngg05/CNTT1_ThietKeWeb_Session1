# [Tên Lớp]_IT103_Session01_Ex08 — Thiết kế khối nhắc ưu đãi giảm phí ship

- **Mã bài:** `6aebd4746f2da94ee27f3da0` | **Độ khó:** `MEDIUM`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex08`
- **Bố cục:** Khung `Phép tính chi phí` và Khung `Wireframe Giỏ B và Giỏ D`

---

## Khung `Phép tính chi phí` — Bước 1: Tính số tiền còn thiếu cho 4 giỏ

| Trạng thái | Tiền món hiện tại | Phép trừ kiểm tra ngưỡng `100.000đ` | Số tiền còn thiếu | Tỷ lệ thanh tiến độ |
| :--- | ---: | :--- | ---: | :---: |
| **Giỏ A** | `60.000đ` | `100.000đ - 60.000đ = 40.000đ` | **`40.000đ`** | `60%` |
| **Giỏ B** | `99.000đ` | `100.000đ - 99.000đ = 1.000đ` | **`1.000đ`** | `99%` |
| **Giỏ C** | `100.000đ` | `100.000đ - 100.000đ = 0đ` | **`0đ`** *(Đã đủ ưu đãi)* | `100%` |
| **Giỏ D** | `110.000đ → 90.000đ` | `100.000đ - 90.000đ = 10.000đ` | **`10.000đ`** | `90%` |

---

## Khung `Wireframe Giỏ B và Giỏ D` — Bước 2 (Đen - Trắng - Xám)

### 1. Khối tiến độ ưu đãi ở **Giỏ B** (`99.000đ` — sát ngưỡng)
- **Thanh tiến độ (Progress Bar):** Đổ đầy **`99%`** (`99.000đ / 100.000đ`).
- **Câu nhắc khích lệ (`≤ 60` ký tự):**
  `Mua thêm 1.000đ để được giảm ngay 15.000đ phí giao hàng!` → **56 / 60 ký tự**
- **Nút hành động phụ (`≥ 48 × 48 dp`):** `+ Thêm món nhỏ` (`14` ký tự).

### 2. Khối cảnh báo & khôi phục ở **Giỏ D** (`110.000đ → 90.000đ` sau khi xóa món `20.000đ`)
- **Thanh tiến độ (Progress Bar):** Tụt về **`90%`** (`90.000đ / 100.000đ`).
- **Câu báo mất ưu đãi (`≤ 60` ký tự):**
  `Đã mất ưu đãi giảm 15.000đ ship! Thiếu 10.000đ tiền món.` → **56 / 60 ký tự**
- **Nút khôi phục tức thì trong 5 giây (Heuristic #3 — `≤ 20` ký tự, vùng chạm `122 × 48 dp ≥ 48 × 48 dp`):**
  `Hoàn tác (5s)` → **13 / 20 ký tự**
