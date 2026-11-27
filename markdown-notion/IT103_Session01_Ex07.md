# [Tên Lớp]_IT103_Session01_Ex07 — Thiết kế tính năng Đặt lại đơn cũ

- **Mã bài:** `6aebd4746f2da94ee27f3d7e` | **Độ khó:** `MEDIUM`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex07`
- **Bố cục:** 2 khung `Bài làm` (User Flow + Wireframe) và `Ghi chú` (Phép tính)

---

## Khung `Ghi chú` — Bước 1: Tính tiền chi tiết

1. **Xử lý trạng thái & giá từng món hôm nay:**
   - **Trà đá (1 ly, giá cũ 5.000đ):** Quán tạm hết hàng → tự động gỡ khỏi giỏ (`0đ`) kèm thông báo đầu màn hình.
   - **Cơm gà (2 phần):** Tăng từ `45.000đ` lên `48.000đ/phần` → `2 × 48.000đ = 96.000đ`.
   - **Nước cam (1 ly):** Giá không đổi → `1 × 20.000đ = 20.000đ`.
   - **Tổng tiền món thực tế:** `96.000đ + 20.000đ = 116.000đ`.
2. **Phí giao hàng & Điều kiện ưu đãi:**
   - Đặt lúc `14:00` (ngoài giờ cao điểm) → Phụ phí cao điểm = `0đ`; Phí giao hàng tiêu chuẩn = `22.000đ`.
   - Tiền món `116.000đ ≥ 100.000đ` → **Đủ điều kiện được giảm `15.000đ` phí giao hàng**.
3. **Tổng thanh toán cuối cùng:**
   `116.000đ (Tiền món) + 22.000đ (Phí giao hàng) - 15.000đ (Giảm phí giao hàng) = 123.000đ`.

---

## Khung `Bài làm`

### Bước 2: User Flow ngắn (Đúng 6 ô, 1 hình thoi)

```mermaid
flowchart TD
    N1(["1. Bấm 'Đặt lại đơn' (Lịch sử đơn)"]) --> N2{"2. Món còn hàng?"}
    N2 -- "Hết" --> N3["3. Loại món hết khỏi giỏ & Hiện thông báo"]
    N2 -- "Còn" --> N4["4. Giữ món & Cập nhật giá mới"]
    N3 --> N5["5. Màn hình Xem lại giỏ"]
    N4 --> N5
    N5 --> N6(["6. Xác nhận Đặt đơn (123.000đ)"])
```

### Bước 3: Đặc tả Wireframe màn hình `Xem lại giỏ` (Đen - Trắng - Xám)

- **Thông báo đầu giỏ (Heuristic #1 & #10):** `[!] Trà đá (5.000đ) đã tạm hết hàng hôm nay và được gỡ khỏi giỏ của bạn.`
- **Danh sách món:**
  - `[IMG]` **Cơm gà xối mỡ (x2):** Giá cũ gạch ngang ~~`45.000đ`~~ → Giá mới **`48.000đ/phần`** *(Ghi chú: Giá tăng +3.000đ/phần)* — Thành tiền: `96.000đ`
  - `[IMG]` **Nước cam tươi (x1):** `20.000đ/ly` *(Giá không đổi)* — Thành tiền: `20.000đ`
- **Chi tiết thanh toán:**
  - Tiền món: `116.000đ`
  - Phí giao hàng: `22.000đ`
  - Giảm phí giao hàng (Đơn từ 100.000đ): `-15.000đ`
  - **Tổng thanh toán:** **`123.000đ`**
- **Nút đáy màn hình (`≥ 48 × 48 dp`):** `Đặt đơn - 123.000đ` (`18` ký tự).
