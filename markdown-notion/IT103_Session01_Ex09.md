# [Tên Lớp]_IT103_Session01_Ex09 — Thiết kế màn hình đánh giá quán sau khi giao hàng

- **Mã bài:** `6aebd4746f2da94ee27f3da5` | **Độ khó:** `MEDIUM`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex09`
- **Bố cục:** 3 phần: `Bảng phân tích tình huống`, `Sơ đồ User Flow`, `Khung Wireframe`

---

## Bước 1: Bảng phân tích 4 tình huống kiểm thử

| Tình huống | Kết quả | Giải thích ngắn gọn (1 câu / tình huống) |
| :--- | :---: | :--- |
| **Tình huống A** *(5 sao, không lý do, không nhận xét)* | **Gửi được** | Khách chấm 5 sao (mức 4–5 sao không bắt buộc chọn lý do) và ô nhận xét văn bản là trường tùy chọn không bắt buộc. |
| **Tình huống B** *(2 sao, chưa chọn lý do)* | **Không gửi được** | Theo quy tắc chấm từ 1 đến 3 sao, khách hàng bắt buộc phải chọn ít nhất 1 lý do cụ thể trước khi gửi đánh giá. |
| **Tình huống C** *(3 sao, đã chọn `'Món nguội'`, nhận xét 215 ký tự)* | **Không gửi được** | Dù đã đáp ứng điều kiện chọn lý do cho mức 3 sao nhưng nội dung nhận xét dài 215 ký tự, **vượt quá giới hạn 15 ký tự** (`215 - 200 = 15` ký tự). |
| **Tình huống D** *(Mở lại đơn sau 49 giờ)* | **Không gửi được** | Thời điểm mở đánh giá là 49 giờ sau khi giao, đã vượt quá thời hạn 48 giờ cho phép gửi đánh giá. |

---

## Bước 2: Sơ đồ User Flow ngắn (Đúng 8 ô, 2 hình thoi, không nhánh cụt)

```mermaid
flowchart TD
    N1(["1. Mở đánh giá đơn hàng"]) --> N2{"2. Đã quá 48 giờ?"}
    N2 -- "Có (> 48h)" --> N3["3. Báo hết thời hạn 48 giờ"]
    N3 --> N7(["7. Về Trang chủ"])
    N2 -- "Không (≤ 48h)" --> N4["4. Chọn sao, lý do & nhận xét (≤ 200 ký tự)"]
    N4 -- "Bấm Bỏ qua" --> N7
    N4 -- "Bấm Gửi đánh giá" --> N5{"5. Từ 1 đến 3 sao mà chưa chọn lý do?"}
    N5 -- "Có (Thiếu lý do)" --> N6["6. Nhắc chọn ít nhất 1 lý do"]
    N6 -- "Chọn bổ sung" --> N4
    N5 -- "Không (Hợp lệ)" --> N8(["8. Gửi đánh giá thành công"])
```

---

## Bước 3: Wireframe màn hình `Đánh giá quán ăn` & Microcopy

- **Thành phần giao diện (Đen - Trắng - Xám):**
  - Hàng 5 ngôi sao lớn (mỗi sao vùng chạm `48 × 48 dp`).
  - Cụm chip lý do hiện ra khi chọn `1 – 3 sao`: `Món nguội`, `Giao chậm`, `Thiếu món`, `Đóng gói chưa tốt`, `Lý do khác`.
  - Ô nhận xét tùy chọn kèm bộ đếm ký tự trực quan **`0/200`**.
  - Hai nút đáy màn hình đạt chuẩn `≥ 48 × 48 dp`: **`Bỏ qua`** (`6` ký tự) và **`Gửi đánh giá`** (`12` ký tự).
- **Câu nhắc chọn lý do (`≤ 60` ký tự):**
  `Vui lòng chọn ít nhất 1 lý do để quán cải thiện nhé!` → **52 / 60 ký tự**
