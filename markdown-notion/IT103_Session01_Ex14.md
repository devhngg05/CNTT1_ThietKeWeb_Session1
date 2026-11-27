# [Tên Lớp]_IT103_Session01_Ex14 — Thiết kế màn hình Kho voucher của tôi

- **Mã bài:** `6aebd5576f2da94ee2801140` | **Độ khó:** `EXCELLENT`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex14`
- **Bố cục:** Khung `Tính toán số liệu` và Khung `Wireframe Kho voucher`

---

## Khung `Tính toán số liệu` — Bước 1 (Giỏ hàng `85.000đ`, đặt lúc `12:10`)

| Mã Voucher | Quyền lợi & Điều kiện | Trạng thái với giỏ `85.000đ` | Phép tính chi tiết |
| :--- | :--- | :--- | :--- |
| **V1** | Giảm `15.000đ` ship (Đơn ≥ `100.000đ`) | Chưa đủ điều kiện | Còn thiếu: `100.000đ - 85.000đ = 15.000đ` tiền món |
| **V2** | Giảm `10%` món, tối đa `20k` (Đơn ≥ `60.000đ`) | **Dùng được ngay** | Mức giảm: `85.000đ × 10% = 8.500đ` *(≤ trần 20.000đ)* |
| **V3** | Giảm `30.000đ` món (Đơn ≥ `150.000đ`) | Chưa đủ điều kiện | Còn thiếu: `150.000đ - 85.000đ = 65.000đ` tiền món |
| **V4** | Giảm `12.000đ` món | Không dùng được | Đã **Hết hạn** từ ngày hôm qua |
| **V5** | Giảm `20.000đ` ship | Không dùng được | Đã **Hết lượt** sử dụng trong hôm nay |

- **Trả lời câu hỏi cộng dồn:** Nếu khách mua thêm cho giỏ đủ `100.000đ` rồi chọn **V1**, phí giao hàng chỉ được giảm tổng cộng **`15.000đ`** (một lần duy nhất), vì V1 có cùng quyền lợi nên **không cộng dồn** với ưu đãi tự động giảm `15.000đ` phí giao của ứng dụng *(lúc đó khách nên chọn V2 để vừa hưởng tự động giảm 15.000đ ship, vừa giảm thêm 10% tiền món)*.

---

## Bước 3: Viết chữ mô tả trạng thái cho thẻ V1 và V2 (`≤ 60` ký tự)

- **Thẻ V1:** `Mua thêm 15.000đ tiền món để mở khóa mã giảm 15.000đ ship.` → **58 / 60 ký tự**
- **Thẻ V2:** `Đủ điều kiện! Áp dụng ngay để giảm 8.500đ cho giỏ hàng.` → **55 / 60 ký tự**

---

## Khung `Wireframe Kho voucher` — Bước 2 (Đen - Trắng - Xám)

1. **Nhóm `Dùng được ngay (1)`:**
   - **Thẻ V2:** Nổi bật viền đậm, hiển thị rõ mức tiết kiệm **`8.500đ`** kèm nút **`Áp dụng`** (`88 × 50 dp ≥ 48 × 48 dp`, bấm 1 chạm áp dụng ngay không cần gõ mã).
2. **Nhóm `Chưa dùng được (4)`:**
   - **Thẻ V1 & V3:** Kèm thanh tiến độ trực quan và số tiền món còn thiếu (`Thiếu 15.000đ` và `Thiếu 65.000đ`).
   - **Thẻ V4 & V5:** Làm mờ xám, viền nét đứt, gắn nhãn rõ lý do **`Hết hạn`** (V4) và **`Hết lượt`** (V5).
