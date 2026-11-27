# [Tên Lớp]_IT103_Session01_Ex06 — Rà soát prompt C.R.A.F.T và bản nháp của AI

- **Mã bài:** `6aebd40b6f2da94ee27f0f23` | **Độ khó:** `EASY`
- **Tên tài liệu / Bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex06`
- **Bố cục:** 2 phần `Rà soát phát hiện lỗi` và `Nội dung chuẩn hóa`

---

## Phần 1: `Rà soát phát hiện lỗi`

### 1.1. Rà soát 3 Prompt theo khung C.R.A.F.T

| Prompt | Thành phần đã có | Thành phần C.R.A.F.T bị thiếu hoặc yếu |
| :--- | :--- | :--- |
| **P1** | `Action` (sơ sài) | **Thiếu 4 thành phần:** `Context` (bối cảnh lỗi cụ thể), `Role` (UX Copywriter), `Format` (giới hạn ký tự cụ thể), `Tone` (thân thiện, không đổ lỗi). |
| **P2** | Đủ 5 nhãn C-R-A-F-T | **`Format` bị yếu/mơ hồ:** Chỉ ghi `"Ngắn gọn"` mà không đặt giới hạn cứng **tối đa 20 ký tự** cho nút CTA. |
| **P3** | `Context`, `Action`, `Format`, `Tone` | **Thiếu `Role`** (vai trò UX Writer) và **`Context` thiếu dữ liệu giỏ hiện tại** (chưa nêu rõ tiền món hiện là `64.000đ` tách với phí ship `16.000đ`). |

### 1.2. Rà soát 3 Bản nháp AI trả về

| Bản nháp | Nội dung AI viết | Lỗi phát hiện chi tiết |
| :--- | :--- | :--- |
| **D1** | `Giỏ 64.000đ: Mua thêm 26.000đ để được giảm 15.000đ phí giao hàng` | 1. **Sai toán học:** Ghi mua thêm `26.000đ` là sai — đúng phải là `100.000đ - 64.000đ = 36.000đ`.<br>2. **Tràn ký tự:** Dài `64` ký tự (vượt giới hạn 60 ký tự mất `4` ký tự). |
| **D2** | `Xác nhận đặt món và thanh toán 80.000đ ngay` | **Tràn ký tự:** Dài `43` ký tự, vượt quá giới hạn 20 ký tự của nút CTA tới **`23` ký tự** (`43 - 20 = 23`). |
| **D3** | `Rất tiếc, quán đã đóng cửa vì bạn đặt quá muộn. Lỗi 503.` | **Vi phạm Heuristic #9 & #2:** Đổ lỗi cho người dùng (*"vì bạn đặt quá muộn"*), hiện mã lỗi kỹ thuật vô nghĩa (*"Lỗi 503"*), và thiếu lối ra gợi ý quán tương tự. |

---

## Phần 2: `Nội dung chuẩn hóa`

### 2.1. Viết lại Prompt P1 chuẩn C.R.A.F.T (đủ 5 thành phần)

- **Context:** Khách hàng đặt đồ ăn trên ShopeeFood nhưng quán vừa ngừng nhận đơn sau 21:30.
- **Role:** Chuyên gia UX Copywriter cho ứng dụng đặt đồ ăn tại Việt Nam.
- **Action:** Viết câu thông báo quán đã đóng cửa và gợi ý khách xem các quán tương tự đang mở.
- **Format:** 1 câu tiếng Việt duy nhất, độ dài **tối đa 60 ký tự** (tính cả khoảng trắng và dấu câu), không dùng mã lỗi kỹ thuật.
- **Tone:** Thân thiện, lịch sự, đồng cảm, không đổ lỗi cho khách hàng.

### 2.2. Viết lại 3 nội dung D1, D2, D3 kèm số ký tự thực tế

1. **D1 mới (Nhắc ưu đãi ship — `≤ 60` ký tự):**
   `Mua thêm 36.000đ để được giảm 15.000đ phí giao hàng!` → **52 / 60 ký tự**
2. **D2 mới (Nút CTA — `≤ 20` ký tự):**
   `Đặt đơn - 80.000đ` → **17 / 20 ký tự**
3. **D3 mới (Báo quán đóng cửa — `≤ 60` ký tự):**
   `Quán đã nghỉ bán hôm nay. Xem ngay các quán tương tự nhé!` → **57 / 60 ký tự**
