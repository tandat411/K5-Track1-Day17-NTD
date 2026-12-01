# Lab ngày 17 · 6 case để lựa chọn

> Sáu case dưới đây là sáu tính năng AI được đề xuất cho những sản phẩm mà ai trong lớp cũng đang dùng. Mỗi nhóm chọn **1 case** (hoặc tự đề xuất theo **Làn mở**) và giữ nguyên xuyên suốt tới hết **Lab ngày 19**.
>
> **Lưu ý:** Mô tả bên dưới chỉ cho biết **solution đang được đề xuất** — tuyệt đối **không nêu trước** *customer problem*, *JTBD* hay *expected outcome*. Nhiệm vụ của nhóm là đi ngược lại để tìm hiểu.

---

## Tổng quan nhanh 6 case

| Case | Sản phẩm | Tính năng đề xuất | Người phù hợp để phỏng vấn |
| :---: | :--- | :--- | :--- |
| **1** | AI Tutor | Chấm nhanh bài nộp | Trong **7 ngày gần đây** đã nộp một bài tập mà không chắc mình làm đúng yêu cầu |
| **2** | Đặt vé du lịch | Săn vé tự động | Trong **1 tháng gần đây** đã đặt vé xe, tàu hoặc máy bay cho một chuyến đi |
| **3** | Ví điện tử | Chuyển tiền bằng một câu | Trong **7 ngày gần đây** đã chuyển tiền cho bạn bè/người thân bằng ví điện tử hoặc app ngân hàng |
| **4** | App ngân hàng | Tự để dành | Trong **1 tháng gần đây** đã tự để dành một khoản tiền, hoặc kiểm tra số dư để biết còn tiêu được bao nhiêu |
| **5** | Ghi chú | Gom việc từ ghi chú | Trong **7 ngày gần đây** đã ghi lại một việc cần làm (chữ, ảnh chụp, tin nhắn tự gửi) rồi sau đó phải tìm lại |
| **6** | Meeting notes | Biên bản và chia việc tự động | Trong **7 ngày gần đây** đã họp nhóm (học hoặc làm việc), rồi sau đó phải theo dõi ai làm việc gì |

---

## Chi tiết từng case

### Case 1 — AI Tutor: Chấm nhanh bài nộp

**Mô tả solution:**
Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm **“Nộp bài”**, AI Tutor dùng bài làm, đề bài và rubric của giảng viên để:
1. Chấm sơ bộ theo từng tiêu chí của rubric.
2. Đánh dấu những chỗ chưa đạt ngay trong bài.
3. Gợi ý cách sửa cho từng chỗ.
4. Cho học viên chọn sửa rồi nộp lại, hoặc giữ bản đã nộp để TA chấm.

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | Học viên bấm “Nộp bài” |
| **Input** | Bài làm, đề bài và rubric của giảng viên |
| **AI action** | Chấm sơ bộ và chỉ ra chỗ chưa đạt |
| **Output** | Điểm sơ bộ theo từng tiêu chí, chỗ cần sửa và gợi ý sửa |
| **User control** | Học viên chọn sửa và nộp lại, hoặc giữ bản đã nộp |

- **Người phù hợp để phỏng vấn:** Trong **7 ngày gần đây** đã nộp một bài tập mà không chắc mình làm đúng yêu cầu.

---

### Case 2 — Đặt vé du lịch: Săn vé tự động

**Mô tả solution:**
Trong app đặt vé, người dùng chọn một chặng muốn đi, khoảng ngày có thể đi và mức giá mong muốn. AI theo dõi giá vé của chặng đó để:
1. Dự đoán khi nào giá có thể giảm.
2. Báo cho người dùng khi giá chạm mức đã đặt.
3. Tự giữ chỗ ở mức giá đó trong 15 phút.
4. Nhả chỗ nếu người dùng không thanh toán trong 15 phút.

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | Giá vé của chặng đang theo dõi xuống tới mức người dùng đặt |
| **Input** | Chặng, khoảng ngày, mức giá mong muốn, lịch sử giá |
| **AI action** | Dự đoán giá và tự giữ chỗ |
| **Output** | Thông báo kèm một chỗ đã được giữ |
| **User control** | Người dùng thanh toán để chốt vé, hoặc bỏ qua để nhả chỗ |

- **Người phù hợp để phỏng vấn:** Trong **1 tháng gần đây** đã đặt vé xe, tàu hoặc máy bay cho một chuyến đi.

---

### Case 3 — Ví điện tử: Chuyển tiền bằng một câu

**Mô tả solution:**
Trên ví điện tử có ô **“Nói hoặc gõ”**. Người dùng gõ hoặc nói một câu, ví dụ *“chuyển 200 nghìn cho Lan tiền cơm hôm qua”*. AI dùng câu đó, danh bạ và lịch sử chuyển tiền để:
1. Nhận ra người nhận.
2. Điền số tiền và lời nhắn.
3. Hiện màn xác nhận đã điền sẵn.
4. Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | Người dùng gõ hoặc nói một câu lệnh chuyển tiền |
| **Input** | Câu lệnh, danh bạ, lịch sử chuyển tiền |
| **AI action** | Hiểu câu lệnh, chọn người nhận, điền số tiền |
| **Output** | Lệnh chuyển tiền đã điền sẵn |
| **User control** | Người dùng xem lại và xác nhận trước khi chuyển |

- **Người phù hợp để phỏng vấn:** Trong **7 ngày gần đây** đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng.

---

### Case 4 — App ngân hàng: Tự để dành

**Mô tả solution:**
Trong app ngân hàng có chế độ **“Tự để dành”**. Khi chế độ đang bật, cuối mỗi tuần AI dùng các giao dịch, số dư và các khoản sắp phải trả để:
1. Ước tính số tiền người dùng sẽ cần tới cuối tháng.
2. Tính phần dư có thể để dành.
3. Tự chuyển phần dư sang tài khoản tiết kiệm.
4. Gửi thông báo cho biết đã chuyển bao nhiêu.

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | Cuối mỗi tuần, khi chế độ “Tự để dành” đang bật |
| **Input** | Giao dịch, số dư, các khoản sắp phải trả |
| **AI action** | Ước tính chi tiêu và tính phần dư |
| **Output** | Tiền được chuyển sang tài khoản tiết kiệm, kèm thông báo |
| **User control** | Người dùng bật hoặc tắt chế độ, rút tiền tiết kiệm về khi cần |

- **Người phù hợp để phỏng vấn:** Trong **1 tháng gần đây** đã tự để dành một khoản tiền, hoặc đã kiểm tra số dư để biết mình còn tiêu được bao nhiêu.

---

### Case 5 — Ghi chú: Gom việc từ ghi chú

**Mô tả solution:**
Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để:
1. Tìm những câu có dạng việc cần làm.
2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ.
3. Gom thành danh sách việc cần làm, xếp theo hạn.
4. Đặt nhắc việc cho từng mục.

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | Mỗi tối, tự chạy |
| **Input** | Ghi chú chữ, ảnh chụp, tin nhắn thoại trong ngày |
| **AI action** | Nhận ra việc cần làm và đoán hạn |
| **Output** | Danh sách việc có hạn, kèm nhắc việc |
| **User control** | Người dùng sửa, xoá hoặc bỏ nhắc từng mục |

- **Người phù hợp để phỏng vấn:** Trong **7 ngày gần đây** đã ghi lại một việc cần làm (bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi) rồi sau đó phải tìm lại.

---

### Case 6 — Meeting notes: Biên bản và chia việc tự động

**Mô tả solution:**
Khi nhóm họp online, AI vào cuộc họp để ghi âm và chép lời. Khi cuộc họp kết thúc, AI dùng bản chép lời để:
1. Viết biên bản tóm tắt các ý chính và quyết định.
2. Nhận ra ai nhận việc gì, hạn khi nào.
3. Gửi biên bản và danh sách việc vào nhóm chat.
4. Nhắc từng người trước hạn.

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | Cuộc họp kết thúc |
| **Input** | Ghi âm và bản chép lời cuộc họp |
| **AI action** | Tóm tắt, nhận ra việc và người phụ trách |
| **Output** | Biên bản và danh sách việc trong nhóm chat, kèm nhắc việc |
| **User control** | Thành viên sửa biên bản và danh sách việc ngay trong nhóm chat |

- **Người phù hợp để phỏng vấn:** Trong **7 ngày gần đây** đã họp nhóm (học hoặc làm việc), rồi sau đó phải theo dõi ai làm việc gì.

---

## Làn mở — Nhóm tự chọn use case

Nhóm có thể không chọn 6 case trên mà tự đề xuất một tính năng AI cho một sản phẩm khác, nếu đáp ứng đủ **3 điều kiện**:

1. **Người dùng ở ngay trong lớp:** Có ít nhất **3 học viên ngoài nhóm** đang thực sự dùng sản phẩm đó và có hành vi liên quan tới tính năng.
2. **Phỏng vấn được ngay trong buổi:** Những người đó có mặt và nhóm phỏng vấn được họ trong Chặng 3. Sang Ngày 19, người thử prototype cũng lấy từ nhóm người dùng này trong lớp.
3. **Viết đúng mẫu chuẩn như 6 case trên:** Gồm mô tả tính năng, bảng 5 thành phần (`Trigger`, `Input`, `AI action`, `Output`, `User control`) và dòng *“Người phù hợp để phỏng vấn”*. Mô tả chỉ nêu solution, **không nêu trước** *problem*, *JTBD* hay *outcome*.

### Mẫu điền nếu nhóm chọn Làn mở

**Tên case:** `...`

**Mô tả solution:**
`...`

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | `...` |
| **Input** | `...` |
| **AI action** | `...` |
| **Output** | `...` |
| **User control** | `...` |

- **Người phù hợp để phỏng vấn:** `...`
