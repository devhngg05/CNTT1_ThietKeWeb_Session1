# [Tên Lớp]_IT103_Session01_Ex10 — So sánh ba cách hiển thị phụ phí giờ cao điểm

- **Mã bài:** `6aebd4ec6f2da94ee27f9de3` | **Độ khó:** `GOOD`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex10`
- **Bố cục:** 2 phần `Ghi chú & Biện luận` và `Wireframe bảng giá`

---

## Phần 1: `Ghi chú & Biện luận`

### Bước 1: Trả lời 3 câu hỏi tính toán và phân tích UX

1. **Câu 1 — Tổng thanh toán của 3 giỏ hàng kiểm thử:**
   - **Giỏ 1** *(3 tô Bún bò = `150.000đ`, đặt lúc `19:10` cao điểm)*:
     `150.000đ (Tiền món) + 20.000đ (Phí ship gốc) + 10.000đ (Phụ phí cao điểm) - 15.000đ (Giảm giá ship đơn ≥ 100k) = 165.000đ`
   - **Giỏ 2** *(1 tô Bún bò = `50.000đ`, đặt lúc `19:10` cao điểm)*:
     `50.000đ (Tiền món) + 20.000đ (Phí ship gốc) + 10.000đ (Phụ phí cao điểm) - 0đ (Giảm giá ship) = 80.000đ`
   - **Giỏ 3** *(3 tô Bún bò = `150.000đ`, đặt lúc `15:00` ngoài giờ cao điểm)*:
     `150.000đ (Tiền món) + 20.000đ (Phí ship gốc) + 0đ (Phụ phí cao điểm) - 15.000đ (Giảm giá ship đơn ≥ 100k) = 155.000đ`
2. **Câu 2 — Phân tích Cách A trên Giỏ 1:**
   - Dòng `Phí giao hàng` ở Cách A hiển thị **`30.000đ`** *(cộng gộp ngầm `20.000đ` phí gốc + `10.000đ` phụ phí cao điểm; dòng giảm `-15.000đ` vẫn tách riêng)*.
   - Cách gộp này **vi phạm Heuristic #1 (Hiển thị trạng thái hệ thống)** (và #10 khi thiếu giải thích).
   - **Hiểu lầm của khách:** Khách tưởng ứng dụng âm thầm tăng giá ship cơ bản lên 30.000đ để trừ khuyến mãi "ảo" 15.000đ, sinh tâm lý bị gian lận và hủy đơn.
3. **Câu 3 — Cách B với Giỏ 3 (đặt lúc 15:00):**
   - **Không xuất hiện** dòng `Phụ phí giờ cao điểm`.
   - **Lý do:** Thời điểm `15:00` nằm ngoài khung cao điểm (`11:00–13:00` và `18:00–20:00`), phụ phí bằng `0đ` nên ẩn dòng không phát sinh giúp bảng giá sạch gọn, tránh gây nhiễu.

### Bước 2: Lựa chọn phương án tối ưu và biện luận (3 câu)

1. Phương án tối ưu nhất là **Cách B (Tách dòng riêng `Phụ phí giờ cao điểm: 10.000đ` kèm biểu tượng `(?)` giải thích)** vì đáp ứng trọn vẹn nguyên tắc Heuristic #1 về minh bạch trạng thái chi phí.
2. Việc tách riêng phí giao hàng tiêu chuẩn `20.000đ` và phụ phí `10.000đ` giúp khách hàng kiểm chứng ngay phép cộng tổng đơn (`165.000đ` ở Giỏ 1), xóa bỏ nghi ngờ nâng khống cước ngầm như Cách A hay giấu chữ mờ ở chân trang như Cách C.
3. Khi hiểu rõ khoản phụ thu chỉ áp dụng tạm thời trong khung `18:00–20:00` để đảm bảo có tài xế nhận đơn nhanh, khách hàng cảm thấy được tôn trọng, giữ vững niềm tin và giảm tỷ lệ thoát giỏ hàng.

---

## Phần 2: `Wireframe bảng giá` — Giỏ 1 theo Cách B (Đen - Trắng - Xám)

| Dòng hiển thị trên Wireframe | Giá trị |
| :--- | ---: |
| **1. Tiền món (3 tô Bún bò)** | `150.000đ` |
| **2. Phí giao hàng tiêu chuẩn** | `20.000đ` |
| **3. Phụ phí giờ cao điểm `(?)`** *(Khung 18:00 – 20:00)* | `+10.000đ` |
| **4. Giảm phí giao hàng** *(Đơn từ 100.000đ)* | `-15.000đ` |
| **5. Tổng thanh toán** | **`165.000đ`** |

- **Nút đặt hàng đáy màn hình (`≥ 48 × 48 dp`):** `Đặt đơn - 165.000đ` (`18` ký tự).
