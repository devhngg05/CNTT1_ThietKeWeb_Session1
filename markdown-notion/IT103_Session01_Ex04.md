# [Tên Lớp]_IT103_Session01_Ex04 — Rà soát wireframe màn hình theo dõi đơn

- **Mã bài:** `6aebd40b6f2da94ee27f0f19` | **Độ khó:** `EASY`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex04`
- **Bố cục:** 2 phần `Bài làm` (Wireframe Low-Fidelity) và `Ghi chú` (Danh sách lỗi & Phân tích UI/UX)

---

## Phần `Ghi chú`

### Bước 1: Liệt kê 4 lỗi thiết kế trong bản wireframe cũ

1. **Thanh tiêu đề (`Order Tracking`, thiếu nút `Back`, tô màu cam đậm):**
   - Thiếu nút Quay lại (`Back`) khiến người dùng không thể tự thoát về trang chủ → **Vi phạm Heuristic #3 (Quyền tự do và kiểm soát của người dùng)**.
   - Dùng tiếng Anh (`Order Tracking`) → **Vi phạm Heuristic #2**; tô màu cam đậm lòe loẹt vi phạm **quy chuẩn Wireframe Low-Fidelity** (chỉ dùng bảng màu đen - trắng - xám).
2. **Khối tiến trình đơn hàng (chỉ ghi `Processing...`):**
   - Dòng chữ tĩnh tiếng Anh không cho biết đơn đang ở chặng thứ mấy trong 4 chặng và còn bao lâu giao tới → **Vi phạm Heuristic #1 (Hiển thị trạng thái hệ thống)**.
3. **Khối thông tin tài xế (`Lorem Ipsum`, nút Gọi/Nhắn tin `32 × 32 dp`):**
   - Dùng tên giả `Lorem Ipsum` vi phạm quy chuẩn sử dụng nội dung tiếng Việt thực tế; kích thước nút `32 × 32 dp` vi phạm **quy chuẩn vùng chạm di động tối thiểu (`48 × 48 dp` trên Android / `44 × 44 pt` trên iOS)**.
4. **Đáy màn hình (Nút `Hủy đơn` bấm được tự do và đặt sát `Liên hệ hỗ trợ`):**
   - Đơn đã ở chặng 2 (`Quán đang chuẩn bị món`) nhưng vẫn mở nút `Hủy đơn` và đặt sát nút `Liên hệ hỗ trợ` dễ gây bấm nhầm → **Vi phạm Heuristic #5 (Phòng ngừa lỗi)** và sai quy tắc nghiệp vụ hủy đơn.

### Bước 3: Phân biệt UI và UX

- **Kết luận:** Thuộc phạm vi **UX**.
- **Giải thích (1 câu):** Việc khóa nút `Hủy đơn` khi quán đã chế biến và đặt tách biệt khỏi nút `Liên hệ hỗ trợ` là giải pháp kiểm soát logic nghiệp vụ và phòng ngừa thao tác bấm nhầm nghiêm trọng của người dùng, nên thuộc phạm vi UX.

---

## Phần `Bài làm` — Đặc tả Wireframe Low-Fidelity chuẩn (Đen - Trắng - Xám)

- **Thanh tiêu đề:** Nút `←` (`48 × 48 dp`) + Tiêu đề tiếng Việt `Theo dõi đơn hàng`.
- **Khung bản đồ:** Khung chữ nhật gạch chéo `[IMG] Bản đồ lộ trình giao hàng`.
- **Thanh tiến trình 4 chặng rõ ràng:**
  1. `[✓]` Chờ quán xác nhận *(Đã xong)*
  2. **`[●]` Quán đang chuẩn bị món *(Hiện tại — Còn 18 phút)***
  3. `[○]` Tài xế đang đến quán
  4. `[○]` Đang giao hàng
- **Khối tài xế:** Khung ảnh `[IMG]` + `Trần Minh Hoàng • 59X3-682.41` + Nút `Gọi` (`54 × 50 dp ≥ 48 × 48 dp`) và `Chat` (`54 × 50 dp ≥ 48 × 48 dp`).
- ** Khu vực hành động cuối màn hình (tách xa 24 dp):**
  - Nút chính: **`Liên hệ hỗ trợ`** (`340 × 48 dp`)
  - Khoảng cách an toàn `24 dp`
  - Nút bị khóa (mờ xám, viền nét đứt): **`Hủy đơn (Đã khóa)`** (`340 × 48 dp`) kèm chú thích *"Quán đang nấu món, không thể tự hủy"*.
