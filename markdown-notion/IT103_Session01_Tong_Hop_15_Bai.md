# Tổng hợp 15 Bài tập về nhà — Session 01: Tổng quan UI/UX và AI Ideation


---

> Bộ tài liệu chuẩn hóa đầy đủ 15 bài tập (`IT103_Session01_Ex01` → `IT103_Session01_Ex15`), tuân thủ nghiêm ngặt quy tắc nghiệp vụ, chuẩn ký tự Microcopy, chuẩn 4 ký hiệu User Flow và quy chuẩn Wireframe Low-Fidelity.


---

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


---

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


---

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


---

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


---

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


---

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


---

# [Tên Lớp]_IT103_Session01_Ex07 — Thiết kế tính năng Đặt lại đơn cũ

- **Mã bài:** `6aebd4746f2da94ee27f3d7e` | **Độ khó:** `MEDIUM`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex07`
- **Bố cục:** 2 khung `Bài làm` (User Flow + Wireframe) và `Ghi chú` (Phép tính)

---

## Khung `Ghi chú` — Bước 1: Tính tiền chi tiết

1. **Xử lý trạng thái & giá từng món hôm nay:**
   - **Trà đá (1 ly, giá cũ 5.000đ):** Quán tạm hết hàng → tự động gỡ khỏi giỏ (`0đ`) kèm thông báo đầu màn hình.
   - **Cơm gà (2 phần):** Tăng từ `45.000đ` lên `48.000đ/phần` → `2 × 48.000đ = 96.000đ`.
   - **Nước cam (1 ly):** Giá không đổi → `1 × 20.000đ = 20.000đ`.
   - **Tổng tiền món thực tế:** `96.000đ + 20.000đ = 116.000đ`.
2. **Phí giao hàng & Điều kiện ưu đãi:**
   - Đặt lúc `14:00` (ngoài giờ cao điểm) → Phụ phí cao điểm = `0đ`; Phí giao hàng tiêu chuẩn = `22.000đ`.
   - Tiền món `116.000đ ≥ 100.000đ` → **Đủ điều kiện được giảm `15.000đ` phí giao hàng**.
3. **Tổng thanh toán cuối cùng:**
   `116.000đ (Tiền món) + 22.000đ (Phí giao hàng) - 15.000đ (Giảm phí giao hàng) = 123.000đ`.

---

## Khung `Bài làm`

### Bước 2: User Flow ngắn (Đúng 6 ô, 1 hình thoi)

```mermaid
flowchart TD
    N1(["1. Bấm 'Đặt lại đơn' (Lịch sử đơn)"]) --> N2{"2. Món còn hàng?"}
    N2 -- "Hết" --> N3["3. Loại món hết khỏi giỏ & Hiện thông báo"]
    N2 -- "Còn" --> N4["4. Giữ món & Cập nhật giá mới"]
    N3 --> N5["5. Màn hình Xem lại giỏ"]
    N4 --> N5
    N5 --> N6(["6. Xác nhận Đặt đơn (123.000đ)"])
```

### Bước 3: Đặc tả Wireframe màn hình `Xem lại giỏ` (Đen - Trắng - Xám)

- **Thông báo đầu giỏ (Heuristic #1 & #10):** `[!] Trà đá (5.000đ) đã tạm hết hàng hôm nay và được gỡ khỏi giỏ của bạn.`
- **Danh sách món:**
  - `[IMG]` **Cơm gà xối mỡ (x2):** Giá cũ gạch ngang ~~`45.000đ`~~ → Giá mới **`48.000đ/phần`** *(Ghi chú: Giá tăng +3.000đ/phần)* — Thành tiền: `96.000đ`
  - `[IMG]` **Nước cam tươi (x1):** `20.000đ/ly` *(Giá không đổi)* — Thành tiền: `20.000đ`
- **Chi tiết thanh toán:**
  - Tiền món: `116.000đ`
  - Phí giao hàng: `22.000đ`
  - Giảm phí giao hàng (Đơn từ 100.000đ): `-15.000đ`
  - **Tổng thanh toán:** **`123.000đ`**
- **Nút đáy màn hình (`≥ 48 × 48 dp`):** `Đặt đơn - 123.000đ` (`18` ký tự).


---

# [Tên Lớp]_IT103_Session01_Ex08 — Thiết kế khối nhắc ưu đãi giảm phí ship

- **Mã bài:** `6aebd4746f2da94ee27f3da0` | **Độ khó:** `MEDIUM`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex08`
- **Bố cục:** Khung `Phép tính chi phí` và Khung `Wireframe Giỏ B và Giỏ D`

---

## Khung `Phép tính chi phí` — Bước 1: Tính số tiền còn thiếu cho 4 giỏ

| Trạng thái | Tiền món hiện tại | Phép trừ kiểm tra ngưỡng `100.000đ` | Số tiền còn thiếu | Tỷ lệ thanh tiến độ |
| :--- | ---: | :--- | ---: | :---: |
| **Giỏ A** | `60.000đ` | `100.000đ - 60.000đ = 40.000đ` | **`40.000đ`** | `60%` |
| **Giỏ B** | `99.000đ` | `100.000đ - 99.000đ = 1.000đ` | **`1.000đ`** | `99%` |
| **Giỏ C** | `100.000đ` | `100.000đ - 100.000đ = 0đ` | **`0đ`** *(Đã đủ ưu đãi)* | `100%` |
| **Giỏ D** | `110.000đ → 90.000đ` | `100.000đ - 90.000đ = 10.000đ` | **`10.000đ`** | `90%` |

---

## Khung `Wireframe Giỏ B và Giỏ D` — Bước 2 (Đen - Trắng - Xám)

### 1. Khối tiến độ ưu đãi ở **Giỏ B** (`99.000đ` — sát ngưỡng)
- **Thanh tiến độ (Progress Bar):** Đổ đầy **`99%`** (`99.000đ / 100.000đ`).
- **Câu nhắc khích lệ (`≤ 60` ký tự):**
  `Mua thêm 1.000đ để được giảm ngay 15.000đ phí giao hàng!` → **56 / 60 ký tự**
- **Nút hành động phụ (`≥ 48 × 48 dp`):** `+ Thêm món nhỏ` (`14` ký tự).

### 2. Khối cảnh báo & khôi phục ở **Giỏ D** (`110.000đ → 90.000đ` sau khi xóa món `20.000đ`)
- **Thanh tiến độ (Progress Bar):** Tụt về **`90%`** (`90.000đ / 100.000đ`).
- **Câu báo mất ưu đãi (`≤ 60` ký tự):**
  `Đã mất ưu đãi giảm 15.000đ ship! Thiếu 10.000đ tiền món.` → **56 / 60 ký tự**
- **Nút khôi phục tức thì trong 5 giây (Heuristic #3 — `≤ 20` ký tự, vùng chạm `122 × 48 dp ≥ 48 × 48 dp`):**
  `Hoàn tác (5s)` → **13 / 20 ký tự**


---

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


---

# [Tên Lớp]_IT103_Session01_Ex10 — So sánh ba cách hiển thị phụ phí giờ cao điểm

- **Mã bài:** `6aebd4ec6f2da94ee27f9de3` | **Độ khó:** `GOOD`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex10`
- **Bố cục:** 2 phần `Ghi chú & Biện luận` và `Wireframe bảng giá`

---

## Phần 1: `Ghi chú & Biện luận`

### Bước 1: Trả lời 3 câu hỏi tính toán và phân tích UX

1. **Câu 1 — Tổng thanh toán của 3 giỏ hàng kiểm thử:**
   - **Giỏ 1** *(3 tô Bún bò = `150.000đ`, đặt lúc `19:10` cao điểm)*:
     `150.000đ (Tiền món) + 20.000đ (Phí ship gốc) + 10.000đ (Phụ phí cao điểm) - 15.000đ (Giảm giá ship đơn ≥ 100k) = 165.000đ`
   - **Giỏ 2** *(1 tô Bún bò = `50.000đ`, đặt lúc `19:10` cao điểm)*:
     `50.000đ (Tiền món) + 20.000đ (Phí ship gốc) + 10.000đ (Phụ phí cao điểm) - 0đ (Giảm giá ship) = 80.000đ`
   - **Giỏ 3** *(3 tô Bún bò = `150.000đ`, đặt lúc `15:00` ngoài giờ cao điểm)*:
     `150.000đ (Tiền món) + 20.000đ (Phí ship gốc) + 0đ (Phụ phí cao điểm) - 15.000đ (Giảm giá ship đơn ≥ 100k) = 155.000đ`
2. **Câu 2 — Phân tích Cách A trên Giỏ 1:**
   - Dòng `Phí giao hàng` ở Cách A hiển thị **`30.000đ`** *(cộng gộp ngầm `20.000đ` phí gốc + `10.000đ` phụ phí cao điểm; dòng giảm `-15.000đ` vẫn tách riêng)*.
   - Cách gộp này **vi phạm Heuristic #1 (Hiển thị trạng thái hệ thống)** (và #10 khi thiếu giải thích).
   - **Hiểu lầm của khách:** Khách tưởng ứng dụng âm thầm tăng giá ship cơ bản lên 30.000đ để trừ khuyến mãi "ảo" 15.000đ, sinh tâm lý bị gian lận và hủy đơn.
3. **Câu 3 — Cách B với Giỏ 3 (đặt lúc 15:00):**
   - **Không xuất hiện** dòng `Phụ phí giờ cao điểm`.
   - **Lý do:** Thời điểm `15:00` nằm ngoài khung cao điểm (`11:00–13:00` và `18:00–20:00`), phụ phí bằng `0đ` nên ẩn dòng không phát sinh giúp bảng giá sạch gọn, tránh gây nhiễu.

### Bước 2: Lựa chọn phương án tối ưu và biện luận (3 câu)

1. Phương án tối ưu nhất là **Cách B (Tách dòng riêng `Phụ phí giờ cao điểm: 10.000đ` kèm biểu tượng `(?)` giải thích)** vì đáp ứng trọn vẹn nguyên tắc Heuristic #1 về minh bạch trạng thái chi phí.
2. Việc tách riêng phí giao hàng tiêu chuẩn `20.000đ` và phụ phí `10.000đ` giúp khách hàng kiểm chứng ngay phép cộng tổng đơn (`165.000đ` ở Giỏ 1), xóa bỏ nghi ngờ nâng khống cước ngầm như Cách A hay giấu chữ mờ ở chân trang như Cách C.
3. Khi hiểu rõ khoản phụ thu chỉ áp dụng tạm thời trong khung `18:00–20:00` để đảm bảo có tài xế nhận đơn nhanh, khách hàng cảm thấy được tôn trọng, giữ vững niềm tin và giảm tỷ lệ thoát giỏ hàng.

---

## Phần 2: `Wireframe bảng giá` — Giỏ 1 theo Cách B (Đen - Trắng - Xám)

| Dòng hiển thị trên Wireframe | Giá trị |
| :--- | ---: |
| **1. Tiền món (3 tô Bún bò)** | `150.000đ` |
| **2. Phí giao hàng tiêu chuẩn** | `20.000đ` |
| **3. Phụ phí giờ cao điểm `(?)`** *(Khung 18:00 – 20:00)* | `+10.000đ` |
| **4. Giảm phí giao hàng** *(Đơn từ 100.000đ)* | `-15.000đ` |
| **5. Tổng thanh toán** | **`165.000đ`** |

- **Nút đặt hàng đáy màn hình (`≥ 48 × 48 dp`):** `Đặt đơn - 165.000đ` (`18` ký tự).


---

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


---

# [Tên Lớp]_IT103_Session01_Ex12 — Chọn cách hiển thị thông báo mã giảm giá lỗi

- **Mã bài:** `6aebd4ec6f2da94ee27f9e07` | **Độ khó:** `GOOD`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex12`
- **Bố cục:** 2 phần `Ghi chú & Biện luận` và `Wireframe & Microcopy`

---

## Phần 1: `Ghi chú & Biện luận`

### Bước 1: Trả lời 3 câu hỏi phân tích UX

1. **Câu 1 (Số tiền cần mua thêm cho mã `GIAM20`):**
   `120.000đ (Điều kiện tối thiểu) - 85.000đ (Tiền món hiện tại) = 35.000đ`. Khách hàng cần mua thêm **`35.000đ`** tiền món.
2. **Câu 2 (Tổng số thao tác sửa lại khi thử liên tiếp 3 mã lỗi):**
   - **Cách A (Modal Popup — 2 thao tác/lần):** `3 × 2 = 6 thao tác`.
   - **Cách B (Inline Validation — 1 thao tác/lần):** `3 × 1 = 3 thao tác`.
3. **Câu 3 (Nút đi tiếp khi mã `TRUA50` hết lượt dùng — Heuristic #9):**
   - Nút **`Đặt đơn không mã`** (`16/20` ký tự): Cho phép khách bỏ qua bước nhập voucher và quay về màn hình thanh toán để đặt món ngay không giảm giá *(kèm tùy chọn nút `Chọn mã khác` mở danh sách voucher còn hiệu lực)*.

### Bước 2: Lựa chọn phương án tối ưu và biện luận (3 câu)

1. Phương án tối ưu nhất là **Cách B (Inline Validation — hiển thị thông báo lỗi trực tiếp ngay dưới ô nhập mã)**.
2. Khi thử liên tiếp 3 mã bị lỗi, Cách B chỉ tốn **3 thao tác** thay vì **6 thao tác** như Cách A nhờ loại bỏ hộp thoại che màn hình và giữ nguyên tiêu điểm bàn phím tại ô nhập.
3. So với Cách C (Toast tự biến mất sau 3 giây khiến người dùng chưa kịp đọc điều kiện thiếu `35.000đ`), Cách B giữ thông báo cố định kèm nút hành động đi tiếp giúp khách hiểu rõ nguyên nhân và khắc phục ngay lập tức.

---

## Phần 2: `Wireframe & Microcopy`

### 3 câu thông báo lỗi chuẩn Heuristic #9 (`≤ 60` ký tự, không mã lỗi kỹ thuật)

| Mã giảm giá | Câu thông báo lỗi mới | Số ký tự thực tế |
| :--- | :--- | :---: |
| **`Freeship15`** | `Mã Freeship15 đã hết hạn. Vui lòng chọn mã ưu đãi khác.` | **55 / 60 ký tự** |
| **`GIAM20`** | `Thiếu 35.000đ cho mã GIAM20. Hãy mua thêm hoặc đổi mã.` | **54 / 60 ký tự** |
| **`TRUA50`** | `Mã TRUA50 đã hết lượt hôm nay. Hãy thử mã khác hoặc bỏ qua.` | **59 / 60 ký tự** |

### Đặc tả Wireframe Low-Fi (Đen - Trắng - Xám) cho mã `GIAM20` theo Cách B
- Ô nhập mã đang focus (`GIAM20|`, kèm nút xóa nhanh `[×]`) + Nút `Áp dụng` (`102 × 48 dp`).
- Ngay sát bên dưới ô nhập: Khung Inline Validation hiển thị `Thiếu 35.000đ cho mã GIAM20. Hãy mua thêm hoặc đổi mã.`.
- Hai nút hành động đi tiếp (`≥ 48 × 48 dp`): **`Mua thêm món`** (`12/20` ký tự) và **`Đặt đơn không mã`** (`16/20` ký tự).
- Bàn phím ảo bên dưới vẫn mở sẵn để khách sửa mã chỉ với 1 chạm.


---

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


---

# [Tên Lớp]_IT103_Session01_Ex14 — Thiết kế màn hình Kho voucher của tôi

- **Mã bài:** `6aebd5576f2da94ee2801140` | **Độ khó:** `EXCELLENT`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session01_Ex14`
- **Bố cục:** Khung `Tính toán số liệu` và Khung `Wireframe Kho voucher`

---

## Khung `Tính toán số liệu` — Bước 1 (Giỏ hàng `85.000đ`, đặt lúc `12:10`)

| Mã Voucher | Quyền lợi & Điều kiện | Trạng thái với giỏ `85.000đ` | Phép tính chi tiết |
| :--- | :--- | :--- | :--- |
| **V1** | Giảm `15.000đ` ship (Đơn ≥ `100.000đ`) | Chưa đủ điều kiện | Còn thiếu: `100.000đ - 85.000đ = 15.000đ` tiền món |
| **V2** | Giảm `10%` món, tối đa `20k` (Đơn ≥ `60.000đ`) | **Dùng được ngay** | Mức giảm: `85.000đ × 10% = 8.500đ` *(≤ trần 20.000đ)* |
| **V3** | Giảm `30.000đ` món (Đơn ≥ `150.000đ`) | Chưa đủ điều kiện | Còn thiếu: `150.000đ - 85.000đ = 65.000đ` tiền món |
| **V4** | Giảm `12.000đ` món | Không dùng được | Đã **Hết hạn** từ ngày hôm qua |
| **V5** | Giảm `20.000đ` ship | Không dùng được | Đã **Hết lượt** sử dụng trong hôm nay |

- **Trả lời câu hỏi cộng dồn:** Nếu khách mua thêm cho giỏ đủ `100.000đ` rồi chọn **V1**, phí giao hàng chỉ được giảm tổng cộng **`15.000đ`** (một lần duy nhất), vì V1 có cùng quyền lợi nên **không cộng dồn** với ưu đãi tự động giảm `15.000đ` phí giao của ứng dụng *(lúc đó khách nên chọn V2 để vừa hưởng tự động giảm 15.000đ ship, vừa giảm thêm 10% tiền món)*.

---

## Bước 3: Viết chữ mô tả trạng thái cho thẻ V1 và V2 (`≤ 60` ký tự)

- **Thẻ V1:** `Mua thêm 15.000đ tiền món để mở khóa mã giảm 15.000đ ship.` → **58 / 60 ký tự**
- **Thẻ V2:** `Đủ điều kiện! Áp dụng ngay để giảm 8.500đ cho giỏ hàng.` → **55 / 60 ký tự**

---

## Khung `Wireframe Kho voucher` — Bước 2 (Đen - Trắng - Xám)

1. **Nhóm `Dùng được ngay (1)`:**
   - **Thẻ V2:** Nổi bật viền đậm, hiển thị rõ mức tiết kiệm **`8.500đ`** kèm nút **`Áp dụng`** (`88 × 50 dp ≥ 48 × 48 dp`, bấm 1 chạm áp dụng ngay không cần gõ mã).
2. **Nhóm `Chưa dùng được (4)`:**
   - **Thẻ V1 & V3:** Kèm thanh tiến độ trực quan và số tiền món còn thiếu (`Thiếu 15.000đ` và `Thiếu 65.000đ`).
   - **Thẻ V4 & V5:** Làm mờ xám, viền nét đứt, gắn nhãn rõ lý do **`Hết hạn`** (V4) và **`Hết lượt`** (V5).


---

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
