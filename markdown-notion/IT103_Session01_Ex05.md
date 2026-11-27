# [Tên Lớp]_IT103_Session01_Ex05 — Sửa sơ đồ đổi địa chỉ giao hàng

- **Mã bài:** `6aebd40b6f2da94ee27f0f1e` | **Độ khó:** `EASY`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex05`
- **Bố cục:** 2 phần `User Flow` và `Ghi chú`

---

## Khung `Ghi chú`

### Bước 1: 3 điểm hạn chế của sơ đồ cũ

1. **Không kiểm tra trạng thái đơn hàng từ sớm (Vi phạm Heuristic #5):** Cho phép bấm `Đổi địa chỉ` ngay cả khi tài xế đã lấy món đi giao, trái quy tắc chỉ cho đổi ở bước `Chờ quán xác nhận` hoặc `Quán đang chuẩn bị`.
2. **Thiếu nút Hủy / Quay lại (Vi phạm Heuristic #3):** Ở màn hình `Nhập địa chỉ mới` không có nhánh thoát cho khách đổi ý giữ nguyên địa chỉ cũ.
3. **Nhánh báo lỗi bị cụt và thông báo chung chung (Vi phạm Heuristic #9):** Khi khoảng cách vượt `5 km`, chỉ hiện `"Địa chỉ không hợp lệ"` rồi dừng hẳn ở màn hình cụt, không nêu rõ giới hạn 5 km và không cho quay lại sửa địa chỉ.

### Bước 3: Thông báo lỗi thân thiện khi địa chỉ mới cách 7,2 km (`≤ 80` ký tự)

- **Câu thông báo:** `Địa chỉ cách quán 7,2 km, vượt bán kính 5 km. Vui lòng chọn địa chỉ khác.`
- **Số ký tự đã đếm:** **73 / 80 ký tự** *(tính cả khoảng trắng và dấu câu)*.

---

## Phần `User Flow` hoàn chỉnh (4 ký hiệu chuẩn)

```mermaid
flowchart TD
    Start(["Xem chi tiết đơn hàng"]) --> D1{"Tài xế đã lấy hàng chưa?"}
    D1 -- "Rồi" --> R_Lock["Khóa nút Đổi địa chỉ & Gợi ý liên hệ tài xế/tổng đài"]
    R_Lock --> End_Support(["Giữ địa chỉ & Liên hệ hỗ trợ"])
    D1 -- "Chưa" --> R_Input["Màn hình Nhập địa chỉ mới"]
    R_Input -- "Bấm Hủy thao tác" --> End_Keep(["Giữ nguyên địa chỉ cũ"])
    R_Input -- "Xác nhận địa chỉ" --> D2{"Khoảng cách ≤ 5 km?"}
    D2 -- "Không (> 5 km)" --> R_Err["Báo vượt bán kính 5 km & mời chọn lại"]
    R_Err -- "Nhập lại" --> R_Input
    D2 -- "Có (≤ 5 km)" --> R_Update["Cập nhật địa chỉ giao hàng"]
    R_Update --> End_OK(["Cập nhật thành công"])
```
