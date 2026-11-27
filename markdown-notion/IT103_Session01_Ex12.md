# [Tên Lớp]_IT103_Session01_Ex12 — Chọn cách hiển thị thông báo mã giảm giá lỗi

- **Mã bài:** `6aebd4ec6f2da94ee27f9e07` | **Độ khó:** `GOOD`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex12`
- **Bố cục:** 2 phần `Ghi chú & Biện luận` và `Wireframe & Microcopy`

---

## Phần 1: `Ghi chú & Biện luận`

### Bước 1: Trả lời 3 câu hỏi phân tích UX

1. **Câu 1 (Số tiền cần mua thêm cho mã `GIAM20`):**
   `120.000đ (Điều kiện tối thiểu) - 85.000đ (Tiền món hiện tại) = 35.000đ`. Khách hàng cần mua thêm **`35.000đ`** tiền món.
2. **Câu 2 (Tổng số thao tác sửa lại khi thử liên tiếp 3 mã lỗi):**
   - **Cách A (Modal Popup — 2 thao tác/lần):** `3 × 2 = 6 thao tác`.
   - **Cách B (Inline Validation — 1 thao tác/lần):** `3 × 1 = 3 thao tác`.
3. **Câu 3 (Nút đi tiếp khi mã `TRUA50` hết lượt dùng — Heuristic #9):**
   - Nút **`Đặt đơn không mã`** (`16/20` ký tự): Cho phép khách bỏ qua bước nhập voucher và quay về màn hình thanh toán để đặt món ngay không giảm giá *(kèm tùy chọn nút `Chọn mã khác` mở danh sách voucher còn hiệu lực)*.

### Bước 2: Lựa chọn phương án tối ưu và biện luận (3 câu)

1. Phương án tối ưu nhất là **Cách B (Inline Validation — hiển thị thông báo lỗi trực tiếp ngay dưới ô nhập mã)**.
2. Khi thử liên tiếp 3 mã bị lỗi, Cách B chỉ tốn **3 thao tác** thay vì **6 thao tác** như Cách A nhờ loại bỏ hộp thoại che màn hình và giữ nguyên tiêu điểm bàn phím tại ô nhập.
3. So với Cách C (Toast tự biến mất sau 3 giây khiến người dùng chưa kịp đọc điều kiện thiếu `35.000đ`), Cách B giữ thông báo cố định kèm nút hành động đi tiếp giúp khách hiểu rõ nguyên nhân và khắc phục ngay lập tức.

---

## Phần 2: `Wireframe & Microcopy`

### 3 câu thông báo lỗi chuẩn Heuristic #9 (`≤ 60` ký tự, không mã lỗi kỹ thuật)

| Mã giảm giá | Câu thông báo lỗi mới | Số ký tự thực tế |
| :--- | :--- | :---: |
| **`Freeship15`** | `Mã Freeship15 đã hết hạn. Vui lòng chọn mã ưu đãi khác.` | **55 / 60 ký tự** |
| **`GIAM20`** | `Thiếu 35.000đ cho mã GIAM20. Hãy mua thêm hoặc đổi mã.` | **54 / 60 ký tự** |
| **`TRUA50`** | `Mã TRUA50 đã hết lượt hôm nay. Hãy thử mã khác hoặc bỏ qua.` | **59 / 60 ký tự** |

### Đặc tả Wireframe Low-Fi (Đen - Trắng - Xám) cho mã `GIAM20` theo Cách B
- Ô nhập mã đang focus (`GIAM20|`, kèm nút xóa nhanh `[×]`) + Nút `Áp dụng` (`102 × 48 dp`).
- Ngay sát bên dưới ô nhập: Khung Inline Validation hiển thị `Thiếu 35.000đ cho mã GIAM20. Hãy mua thêm hoặc đổi mã.`.
- Hai nút hành động đi tiếp (`≥ 48 × 48 dp`): **`Mua thêm món`** (`12/20` ký tự) và **`Đặt đơn không mã`** (`16/20` ký tự).
- Bàn phím ảo bên dưới vẫn mở sẵn để khách sửa mã chỉ với 1 chạm.
