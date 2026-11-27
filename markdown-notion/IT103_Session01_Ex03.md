# [Tên Lớp]_IT103_Session01_Ex03 — Viết lại chữ trong giỏ hàng cho vừa giới hạn ký tự

- **Mã bài:** `6aebd39a6f2da94ee27e567e` | **Độ khó:** `EASY`
- **Tên tài liệu / Bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex03`

### Tóm tắt số liệu nghiệp vụ
- **Tiền món:** `45.000đ (Cơm gà) + 27.000đ (Chả giò) = 72.000đ`
- **Số tiền món còn thiếu để giảm 15.000đ ship:** `100.000đ - 72.000đ = 28.000đ`
- **Tổng thanh toán hiện tại (14:30 ngoài giờ cao điểm):** `72.000đ + 16.000đ = 88.000đ`

---

## Bảng tổng hợp Bước 1 (Chẩn đoán lỗi) & Bước 2 (Viết lại Microcopy chuẩn ký tự)

| Vị trí | Chữ hiển thị cũ | Bước 1: Chẩn đoán nhanh nguyên nhân lỗi | Bước 2: Câu chữ viết mới | Số ký tự thực tế |
| :--- | :--- | :--- | :--- | :---: |
| **1. Nút bấm chính (CTA)** | `Gửi dữ liệu` | Dùng từ ngữ kỹ thuật hệ thống khô khan, không nêu rõ hành động đặt đơn và tổng số tiền thanh toán (vi phạm Heuristic #2). | `Đặt đơn - 88.000đ` | **17 / 20 ký tự** |
| **2. Nhắc ưu đãi phí ship** | `Bạn chọn chưa đủ món nên không được giảm phí giao hàng!` | Giọng văn tiêu cực đổ lỗi cho khách hàng và không chỉ rõ số tiền cần mua thêm là `28.000đ` để hưởng ưu đãi. | `Mua thêm 28.000đ để được giảm 15.000đ phí giao hàng!` | **52 / 60 ký tự** |
| **3. Báo ví không đủ tiền** | `Lỗi 402: Payment_Declined. Giao dịch bị từ chối.` | Dùng mã lỗi kỹ thuật vô nghĩa (`402`, `Payment_Declined`), thiếu nguyên nhân cụ thể và không đưa ra lối thoát khắc phục (vi phạm Heuristic #9). | `Số dư ví không đủ. Hãy nạp thêm hoặc chọn cách trả khác.` | **56 / 60 ký tự** |
