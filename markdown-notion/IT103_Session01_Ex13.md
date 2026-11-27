# [Tên Lớp]_IT103_Session01_Ex13 — Thiết kế tính năng Đặt chung cho nhóm bạn

- **Mã bài:** `6aebd5576f2da94ee28010f2` | **Độ khó:** `EXCELLENT`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex13`
- **Bố cục:** 2 phần `Bài làm` và `Ghi chú`

---

## Phần `Ghi chú`

### Bước 1: Tính số liệu Ca mẫu (5 bạn đặt lúc 12:30 trưa)

- **Tổng tiền món cả nhóm:** `45.000 + 50.000 + 40.000 + 55.000 + 45.000 = 235.000đ` *(≥ 100.000đ → được giảm `15.000đ` phí giao hàng)*.
- **Khoản chi phí chung:** `20.000đ (Phí ship) + 10.000đ (Phụ phí cao điểm 12:30) - 15.000đ (Ưu đãi giảm ship) = 15.000đ`.
- **Phí chung chia đều cho 5 bạn:** `15.000đ ÷ 5 = 3.000đ / người`.
- **Số tiền mỗi bạn trả:**
  - Bạn 1 (Minh — Chủ nhóm): `45.000đ + 3.000đ = 48.000đ`
  - Bạn 2 (Lan): `50.000đ + 3.000đ = 53.000đ`
  - Bạn 3 (Tuấn): `40.000đ + 3.000đ = 43.000đ`
  - Bạn 4 (Hương): `55.000đ + 3.000đ = 58.000đ`
  - Bạn 5 (Nam): `45.000đ + 3.000đ = 48.000đ`
- **Tổng thanh toán cả nhóm (Chủ nhóm trả toàn đơn):** `235.000đ + 15.000đ = 250.000đ` *(khớp `48k + 53k + 43k + 58k + 48k = 250.000đ`)*.

### Bước 3: Viết chữ với AI (Prompt C.R.A.F.T & 4 vị trí Microcopy)

- **Prompt C.R.A.F.T đủ 5 thành phần:**
  - **Context:** Tính năng "Đặt chung" trên ShopeeFood cho nhóm tối đa 8 người, có bộ đếm ngược 10 phút tự động chốt giỏ, chủ nhóm thanh toán tổng đơn `250.000đ`, thành viên Lan trả `53.000đ`.
  - **Role:** Chuyên gia UX Copywriter cho ứng dụng giao đồ ăn tại Việt Nam.
  - **Action:** Viết nội dung cho 4 vị trí: nút chốt món của thành viên, nút đặt đơn của chủ nhóm, thông báo tự chốt khi hết 10 phút và thông báo lỗi khi nhóm đã đủ 8 người.
  - **Format:** Nhãn nút bấm tối đa 20 ký tự; câu thông báo tối đa 60 ký tự (tính cả khoảng trắng và dấu câu); không chứa mã lỗi kỹ thuật.
  - **Tone:** Gần gũi với sinh viên/nhóm bạn, rõ ràng số tiền, cung cấp lối đi tiếp theo Heuristic #9.
- **4 câu chữ đã chọn & kiểm đếm ký tự:**
  1. **Nút thành viên (`≤ 20`):** `Chốt món - 53.000đ` → **18 / 20 ký tự**
  2. **Nút chủ nhóm (`≤ 20`):** `Đặt đơn - 250.000đ` → **18 / 20 ký tự**
  3. **Thông báo hết 10 phút (`≤ 60`):** `Đã hết 10 phút chọn món, nhóm tự chốt để đặt đơn kịp giờ.` → **57 / 60 ký tự**
  4. **Thông báo đầy 8 người (`≤ 60`, Heuristic #9):** `Nhóm đã đủ 8 bạn. Hãy tạo nhóm mới hoặc đặt đơn riêng nhé!` → **58 / 60 ký tự**

### Bước 4: Thử với ứng dụng của bạn (Tính năng `Chia tiền nhóm` trên ví MoMo)

- **3 chữ viết lại đúng giới hạn:**
  - **Nút bấm (`≤ 20` ký tự):** `Chia đều hóa đơn` → **16 / 20 ký tự**
  - **Thông báo (`≤ 60` ký tự):** `Đã gửi lời nhắc trả 48.000đ tới 4 thành viên trong nhóm!` → **56 / 60 ký tự**
  - **Ô nhập (`≤ 30` ký tự):** `Nhập tổng tiền cần chia...` → **26 / 30 ký tự**
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Áp dụng cách tách dòng tiền món cá nhân + phí vận chuyển chia đều khi chia hóa đơn cơm trưa KTX trên tính năng Chia tiền của ví MoMo.
  2. *Mình đã áp dụng ở đâu:* Áp dụng quy tắc đếm ngược 10 phút tự động chốt đơn khi gom đơn trà sữa chiều trong nhóm chat Zalo cùng phòng.

---

## Phần `Bài làm` — Bước 2: User Flow (3 hình thoi) & 2 Wireframe Low-Fidelity

```mermaid
flowchart TD
    Start(["Chủ nhóm tạo phòng Đặt chung & Gửi link"]) --> D1{"Số thành viên ≤ 8 bạn?"}
    D1 -- "Không (> 8 bạn)" --> R_Full["Báo nhóm đã đủ 8 bạn & gợi ý tạo nhóm mới"]
    R_Full --> End_Sep(["Tạo nhóm mới / Đặt đơn riêng"])
    D1 -- "Có (≤ 8 bạn)" --> R_Pick["Thành viên tự chọn món & Bấm Chốt món"]
    R_Pick --> D2{"Đã hết 10 phút đếm ngược?"}
    D2 -- "Có (Hết 10 phút)" --> R_Auto["Tự động khóa giỏ & Chốt danh sách món"]
    D2 -- "Chưa" --> D3{"Tất cả đã bấm Chốt (hoặc Chủ nhóm chốt sớm)?"}
    D3 -- "Chưa" --> R_Pick
    D3 -- "Rồi" --> R_Split["Tự tính giảm 15k ship & Chia đều phí chung (3.000đ/bạn)"]
    R_Auto --> R_Split
    R_Split --> R_Pay["Chủ nhóm xem bảng Chia tiền & Thanh toán 250.000đ"]
    R_Pay --> End_OK(["Đặt đơn nhóm thành công"])
```

- **Màn hình 1 — Bạn tham gia (`Lan`):** Hiển thị đồng hồ `⏱ 04:18`, món Bún thịt nướng `50.000đ`, tách riêng từng dòng phí chung (`+4.000đ` ship gốc, `+2.000đ` cao điểm, `-3.000đ` giảm ship = `+3.000đ`), tổng Lan trả **`53.000đ`**, nút `Chốt món - 53.000đ` (`≥ 48 × 48 dp`).
- **Màn hình 2 — Chủ nhóm (`Minh`):** Bảng chia tiền rõ từng người (`48k, 53k, 43k, 58k, 48k`), bảng tổng đơn tách riêng 5 dòng (`235.000đ`, `20.000đ`, `+10.000đ`, `-15.000đ`, **`250.000đ`**), nút `Đặt đơn - 250.000đ` (`≥ 48 × 48 dp`).
