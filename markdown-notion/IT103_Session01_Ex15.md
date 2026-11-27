# [Tên Lớp]_IT103_Session01_Ex15 — Thiết kế lúc ứng dụng xin quyền vị trí lần đầu

- **Mã bài:** `6aebd5576f2da94ee2801145` | **Độ khó:** `EXCELLENT`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex15`
- **Bố cục:** 3 phần `User Flow`, `Wireframe 2 màn hình`, và `Prompt C.R.A.F.T & Microcopy`

---

## Bước 1: `User Flow` Xin quyền vị trí lần đầu (4 ký hiệu chuẩn)

```mermaid
flowchart TD
    Start(["Mở ứng dụng lần đầu"]) --> S1["Màn hình 1: Giải thích lợi ích quyền vị trí"]
    S1 --> D1{"Khách cho phép vị trí?"}
    D1 -- "Có (Cho phép GPS)" --> Home(["Trang chủ: Danh sách quán ngon gần bạn"])
    D1 -- "Không (Từ chối / Nhập tay)" --> S2["Màn hình 2: Nhập địa chỉ thủ công"]
    S2 -- "Xác nhận vị trí" --> Home
```

---

## Bước 2: `Wireframe 2 màn hình` (Low-Fidelity Đen - Trắng - Xám)

1. **Màn hình 1 — Giải thích quyền vị trí (Pre-permission Screen):**
   - Khung ảnh gạch chéo `[IMG] Bản đồ & Quán ngon quanh bạn`.
   - **Tiêu đề (`≤ 35` ký tự):** `Tìm quán ngon gần bạn nhanh hơn` (**31 / 35 ký tự**).
   - **Đoạn giải thích (`≤ 90` ký tự):** `Chia sẻ vị trí giúp gợi ý quán gần nhất và tính đúng phí giao, thời gian nhận món.` (**82 / 90 ký tự**).
   - **Nút chính (`≥ 48 × 48 dp`):** `Bật định vị ngay` (**16 / 20 ký tự**).
   - **Nút phụ (`≥ 48 × 48 dp`):** `Tự nhập địa chỉ` (**15 / 20 ký tự** — phiên bản chuẩn giới hạn 20 ký tự cho hành động *Nhập địa chỉ thủ công*).
2. **Màn hình 2 — Nhập địa chỉ thủ công (Fallback Screen — Heuristic #3):**
   - Thanh tiêu đề có nút `←` (`48 × 48 dp`) + `Chọn địa chỉ giao hàng`.
   - Ô tìm kiếm địa chỉ có placeholder gợi ý: `"Nhập số nhà, tên đường, phường..."`.
   - Danh sách gợi ý địa chỉ thực tế + khung ghim bản đồ `[IMG]`.
   - **Nút xác nhận (`≥ 48 × 48 dp`):** `Xác nhận vị trí` (**15 / 20 ký tự**).

---

## Bước 3: `Prompt C.R.A.F.T & Microcopy`

### Prompt C.R.A.F.T hoàn chỉnh (đủ 5 thành phần)

- **Context:** Người dùng vừa tải và mở ứng dụng đặt đồ ăn ShopeeFood lần đầu tiên; màn hình này xuất hiện trước hộp thoại xin quyền GPS hệ thống để giải thích 2 lợi ích: gợi ý quán ngon gần nhất và tính chính xác phí giao cùng thời gian nhận món.
- **Role:** Bạn là chuyên gia UX Copywriter cho ứng dụng di động tại Việt Nam.
- **Action:** Viết 1 tiêu đề và 1 đoạn giải thích lợi ích chia sẻ vị trí, kèm 2 nhãn nút hành động (bật định vị hoặc tự nhập địa chỉ).
- **Format:** Tiếng Việt tự nhiên; Tiêu đề **tối đa 35 ký tự**, Đoạn giải thích **tối đa 90 ký tự**, Nhãn nút bấm **tối đa 20 ký tự** (tính cả khoảng trắng và dấu câu).
- **Tone:** Thân thiện, minh bạch, tôn trọng quyền riêng tư, không gây áp lực hay ép buộc người dùng.

### Nội dung đã chọn & Kiểm đếm ký tự

| Thành phần | Nội dung hiển thị | Số ký tự thực tế |
| :--- | :--- | :---: |
| **Tiêu đề Màn hình 1** | `Tìm quán ngon gần bạn nhanh hơn` | **31 / 35 ký tự** |
| **Đoạn giải thích Màn hình 1** | `Chia sẻ vị trí giúp gợi ý quán gần nhất và tính đúng phí giao, thời gian nhận món.` | **82 / 90 ký tự** |
| **Nút chính Màn hình 1** | `Bật định vị ngay` | **16 / 20 ký tự** |
| **Nút phụ Màn hình 1** | `Tự nhập địa chỉ` *(Nhập địa chỉ thủ công)* | **15 / 20 ký tự** |
| **Nút chính Màn hình 2** | `Xác nhận vị trí` | **15 / 20 ký tự** |
