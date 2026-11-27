# [Tên Lớp]_IT103_Session01_Ex02 — Sửa sơ đồ kiểm tra quán và món có nhánh cụt

- **Mã bài:** `6aebd3996f2da94ee27e5677` | **Độ khó:** `EASY`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex02`

---

## Bước 1: Chỉ ra 3 lỗi logic trong sơ đồ cũ

1. **Lỗi 1 — Thiếu mũi tên điều hướng & thành phần rời rạc:** Nhánh `Không` của hình thoi `"Quán đang mở?"` bị bỏ trống không dẫn đi đâu, trong khi ô `"Quán đã đóng cửa"` nằm cô lập không kết nối với luồng.
2. **Lỗi 2 — Lỗi màn hình cụt (Dead End):** Nhánh `Không` của hình thoi `"Món còn hàng?"` kết thúc lửng lơ tại màn hình `"Hết hàng"`, không cung cấp nút quay lại hay gợi ý thay thế (vi phạm Heuristic #3 & #9).
3. **Lỗi 3 — Kiểm tra trạng thái quá muộn (Vi phạm Heuristic #5 - Phòng ngừa lỗi):** Chỉ kiểm tra `"Món còn hàng?"` sau khi khách đã thêm giỏ và bấm `"Đặt đơn"` ở bước cuối cùng, khiến khách mất công chọn món vô ích.

---

## Bước 2: Sơ đồ User Flow hoàn chỉnh (4 ký hiệu chuẩn)

- Đảo cả 2 hình thoi kiểm tra (`Quán đang mở?` và `Món còn hàng?`) lên **trước bước `Thêm vào giỏ hàng`**.
- Mọi nhánh `Không` đều dẫn tới lối thoát giữ chân khách: hình Oval **`Gợi ý quán tương tự`**.

```mermaid
flowchart TD
    Start(["Khách mở trang quán"]) --> D1{"Quán đang mở? (≤ 21:30)"}
    D1 -- "Không" --> R_Closed["Báo quán đã đóng cửa"]
    R_Closed --> End_Alt(["Gợi ý quán tương tự"])
    D1 -- "Có" --> R_Menu["Xem thực đơn & Chọn món"]
    R_Menu --> D2{"Món còn hàng?"}
    D2 -- "Không" --> R_Out["Khóa nút đặt: 'Tạm hết hàng'"]
    R_Out --> End_Alt
    D2 -- "Có" --> R_Cart["Thêm vào giỏ hàng & Bấm Đặt đơn"]
    R_Cart --> End_OK(["Thanh toán thành công"])
```

---

## Bước 3: Kiểm thử luồng với Ca B (Khách vào lúc 20:10, chọn món đã hết)

- **Các ô khách đi qua từ đầu đến điểm kết thúc:**
  1. `[Oval]` `Khách mở trang quán` *(mở lúc 20:10)*
  2. `[Hình thoi]` `Quán đang mở? (≤ 21:30)` → Rẽ nhánh **`Có`** *(20:10 sớm hơn 21:30)*
  3. `[Hình chữ nhật]` `Xem thực đơn & Chọn món` *(chọn món Chả giò)*
  4. `[Hình thoi]` `Món còn hàng?` → Rẽ nhánh **`Không`** *(món đã hết)*
  5. `[Hình chữ nhật]` `Khóa nút đặt: 'Tạm hết hàng'`
  6. `[Oval]` `Gợi ý quán tương tự` *(Điểm kết thúc có lối ra)*
- **Nhãn nút bị khóa trên giao diện:** `Tạm hết hàng` (**12 ký tự** — đạt chuẩn `≤ 20` ký tự).
