# [Tên Lớp]_IT103_Session01_Ex11 — Chọn chỗ chặn đặt hàng khi quán đã đóng cửa

- **Mã bài:** `6aebd4ec6f2da94ee27f9de8` | **Độ khó:** `GOOD`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex11`
- **Bố cục:** 2 phần `Bài làm` và `Ghi chú`

---

## Phần `Ghi chú`

### Bước 1: Trả lời 3 câu hỏi phân tích

1. **Câu 1 (Khách mở trang quán lúc 21:35):**
   - **Cách A (Chặn ở bước 5):** Khách làm xong **bước 5** (bấm Đặt đơn) mới biết quán đóng → mất **4 bước vô ích** *(bước 2 chọn món, bước 3 thêm giỏ, bước 4 mở giỏ, bước 5 bấm đặt đơn)*.
   - **Cách B (Chặn ở bước 3):** Khách làm xong **bước 3** (bấm Thêm vào giỏ) mới biết quán đóng → mất **2 bước vô ích** *(bước 2 chọn món và bước 3 bấm thêm giỏ)*.
   - **Cách C (Nhãn đầu trang + khóa nút Thêm vào giỏ):** Khách biết quán đóng ngay tại **bước 1** (vừa mở trang quán) → mất **0 bước vô ích**.
2. **Câu 2 (Khách bấm Đặt đơn lúc 21:29, hệ thống xử lý xong lúc 21:31):**
   - Đơn hàng **CÓ được nhận**, vì theo quy tắc nghiệp vụ đơn tính theo thời điểm khách **bấm Đặt đơn** (`21:29 ≤ 21:30`).
3. **Câu 3 (Với Cách C, lúc 21:35):**
   - Xem được thực đơn: **Có**.
   - Thêm được món vào giỏ: **Không** *(nút Thêm vào giỏ bị khóa)*.
   - Thấy gợi ý quán tương tự đang mở: **Có**.

### Bước 2: Chọn cách nào, vì sao (Đúng 3 câu)

Tôi chọn **Cách C** (hiển thị nhãn báo quán tạm đóng cửa ngay đầu trang quán, khóa nút Thêm vào giỏ nhưng vẫn cho xem thực đơn kèm gợi ý quán tương tự). Cách này phòng ngừa lỗi ngay từ đầu theo Heuristic #5 mà vẫn tôn trọng nhu cầu tham khảo món ăn của khách và điều hướng họ sang quán đang mở. Bằng chứng ở Bước 1 cho thấy Cách C giúp khách tốn **0 bước vô ích** khi mở quán lúc 21:35, tiết kiệm hoàn toàn thời gian so với việc mất **4 bước vô ích** ở Cách A hay **2 bước vô ích** ở Cách B.

### Bước 4: Thử với ứng dụng của bạn & 2 dòng áp dụng

- **Tình huống thực tế (App đặt vé xem phim CGV):** Khi chọn phim và bấm vào khung giờ chiếu, phải qua bước đăng nhập và tải sơ đồ phòng chiếu (**bước 3**) mới biết suất đó đã hết sạch ghế khu trung tâm (chỉ còn ghế hàng A sát màn hình) → Giống **Cách B**, làm mất **2 bước vô ích**.
- **Mình đã áp dụng ở đâu:**
  1. *Mình đã áp dụng ở đâu:* Gắn nhãn trạng thái `"Hết ghế giữa / Còn 3 ghế đầu"` ngay dưới từng nút giờ chiếu ở bước 1 trên giao diện chọn suất chiếu CGV.
  2. *Mình đã áp dụng ở đâu:* Làm mờ ngay các ô phân loại Size/Màu đã hết hàng trên trang sản phẩm Shopee kèm nút `"Xem mẫu tương tự"` ngay đầu trang.

---

## Phần `Bài làm` — Bước 3: User Flow Cách C & Nhãn báo quán đóng

- **Nhãn báo quán đóng (`≤ 35` ký tự):** `Quán tạm đóng cửa (sau 21:30)` → **29 / 35 ký tự**.

```mermaid
flowchart TD
    Start(["Khách mở trang quán"]) --> D1{"Quán đang mở (≤ 21:30)?"}
    D1 -- "Có" --> R_Order["Chọn món, Thêm vào giỏ & Bấm Đặt đơn"]
    R_Order --> D2{"Thời điểm bấm Đặt đơn ≤ 21:30?"}
    D2 -- "Có" --> End_OK(["Đặt đơn thành công"])
    D2 -- "Không (Quá 21:30)" --> End_Sim(["Xem danh sách quán tương tự đang mở"])
    D1 -- "Không (> 21:30)" --> R_Closed["Hiện nhãn 'Quán tạm đóng cửa (sau 21:30)' & Khóa nút Thêm giỏ"]
    R_Closed --> D3{"Khách chọn hành động nào?"}
    D3 -- "Đặt ngay quán khác" --> End_Sim
    D3 -- "Tham khảo menu" --> R_View["Xem thực đơn (chế độ chỉ xem)"]
    R_View --> End_Save(["Lưu quán / Quay về Trang chủ"])
```
