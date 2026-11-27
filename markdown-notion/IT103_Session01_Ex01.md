# [Tên Lớp]_IT103_Session01_Ex01 — Rà soát hóa đơn bị gộp phí trong giỏ hàng

- **Mã bài:** `6aebd3996f2da94ee27e5672` | **Độ khó:** `EASY`
- **Tên tài liệu / Bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex01`

---

## Bước 1: Tìm 3 điểm chưa hợp lý trên giao diện giỏ hàng

1. **Điểm 1 — Gộp ngầm phụ phí vào phí giao hàng (Vi phạm Heuristic #1 - Hiển thị trạng thái hệ thống):**
   Dòng `Phí giao hàng: 28.000đ` tự ý cộng gộp ngầm `10.000đ` phụ phí giờ cao điểm vào phí giao hàng tiêu chuẩn `18.000đ` (đồng thời chưa áp dụng khoản giảm `15.000đ` cho đơn có tiền món từ `100.000đ`), khiến trạng thái chi phí thiếu minh bạch.
2. **Điểm 2 — Thiếu biểu tượng và chú thích giải thích phụ phí (Vi phạm Heuristic #10 - Trợ giúp và tài liệu):**
   Không có icon `(?)` hoặc dòng ghi chú giải thích vì sao đặt món lúc `12:20` (khung cao điểm trưa `11:00 – 13:00`) lại phát sinh thêm `10.000đ`.
3. **Điểm 3 — Dùng tiếng Anh kỹ thuật xa lạ (Vi phạm Heuristic #2 - Khớp giữa hệ thống và thế giới thực):**
   Tiêu đề khối hóa đơn ghi `"Transaction Record"` và nút bấm đáy màn hình ghi `"Proceed"` không khớp với ngôn ngữ đời thường quen thuộc của người dùng Việt Nam.

---

## Bước 2: Lập lại bảng hóa đơn minh bạch và Việt hóa nhãn nút bấm

- **Việt hóa tiêu đề khối hóa đơn:** `"Transaction Record"` → **`Chi tiết thanh toán`**
- **Việt hóa nút bấm chính (CTA):** `"Proceed"` → **`Đặt đơn - 123.000đ`** (`18` ký tự, vùng chạm `≥ 48 × 48 dp`)

### Bảng `Chi tiết thanh toán` (Đặt lúc 12:20 trưa)

| Khoản mục hiển thị | Chú thích minh bạch trên giao diện | Giá trị |
| :--- | :--- | ---: |
| **Tiền món (Bún chả x2)** | `55.000đ × 2 phần` | `110.000đ` |
| **Phí giao hàng tiêu chuẩn** | Cước vận chuyển cơ bản | `18.000đ` |
| **Phụ phí giờ cao điểm `(?)`** | Áp dụng khung giờ cao điểm trưa `11:00 – 13:00` | `+10.000đ` |
| **Giảm giá phí giao hàng** | Tự động giảm `15.000đ` cho đơn có tiền món từ `100.000đ` | `-15.000đ` |
| **Tổng thanh toán** | `110.000 + 18.000 + 10.000 - 15.000` | **`123.000đ`** |

---

## Bước 3: Phân loại nhanh UI và UX

- **(a) Đổi màu nút Đặt đơn từ xám sang cam:** thuộc **UI**.
- **(b) Rút ngắn các bước thanh toán từ 4 bước xuống 2 bước:** thuộc **UX**.
- **Giải thích (1 câu):** Đổi màu nút chỉ thay đổi diện mạo thị giác bề mặt của phần tử giao diện (UI), trong khi rút ngắn số bước thanh toán tối ưu hóa luồng thao tác giúp người dùng hoàn tất đơn hàng nhanh và ít tốn công sức hơn (UX).
