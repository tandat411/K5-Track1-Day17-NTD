# Kịch bản Test Chung — Nhóm NTD (Case 5: Ghi chú — Gom việc từ ghi chú)

> **Mục tiêu:** So sánh hành vi thực tế của người dùng trên **3 phương án prototype (Option A / B / C)** cùng giải quyết JTBD của nhóm NTD, ghi nhận dữ liệu theo nguyên tắc **Fact-First**.

---

## 1. JTBD & Quy ước trước khi test

- **JTBD đã xác định:**
  > Khi **tôi đang bận rộn, bị ngắt quãng và có nhiều công việc phát sinh**, tôi muốn **ghi nhận thật nhanh mà vẫn tổng hợp, tìm lại và được nhắc nhở rõ ràng đúng lúc**, để có thể **hoàn thành các đầu việc đúng hạn mà không lo bỏ sót hay tốn công lục tìm lại**.
- **Quy ước 3 phương án:** Gán 3 prototype của nhóm thành **Option A**, **Option B** *(StickySync v7)*, **Option C**. Nên đảo thứ tự trình bày A–B–C giữa các tester để tránh thiên vị thứ tự.
- **Nguyên tắc Fact-First:** Chỉ ghi **hành vi thực tế tester nhìn / bấm / nói**, không ghi suy đoán. Tuyệt đối không chỉ nút hay giải thích trước khi tester tự thử.

---

## 2. Mở đầu & Xin phép (1 phút)

> *"Hôm nay tụi mình cho bạn trải nghiệm **3 bản mẫu khác nhau (A, B, C)** cùng giải quyết việc ghi chú nhanh và nhắc việc. Mình đang test bản mẫu chứ không test bạn — chỗ nào rối, khó tìm hay khó chịu cứ nói to suy nghĩ ra nhé. Cho mình xin phép ghi âm / quay màn hình để nhóm tổng hợp lại nhé?"*

---

## 3. Các nhiệm vụ thực tế (chạy cùng 3 Task trên từng Option A → B → C · ~3 phút/bản)

*(Chỉ đọc tình huống, không gọi tên nút/tính năng trên màn hình. Chỉ gợi ý nhẹ nếu tester khựng > 30 giây.)*

| Nhiệm vụ | Tình huống giao cho tester | Tiêu điểm trên Phiếu cần quan sát |
| :--- | :--- | :--- |
| **Task 1 — Ghi nhanh khi đang vội & sửa nếu chưa ưng ý** | *"Giả sử bạn đang bận trên lớp, hãy ghi thật nhanh việc: **`nop bc nhom cho gv trc 17h t6`** (gõ tắt, nói hoặc đính ảnh đều được). Sau khi lưu xong, bạn kiểm tra xem máy hiểu có đúng ý mình chưa — nếu chưa ưng thì thử sửa lại hoặc xem bản gốc."* | - **First Action:** Nhìn/bấm vào đâu đầu tiên?<br>- **Evidence Checking:** Có kiểm tra đối chiếu viết tắt / nguồn trích xuất không hay bỏ qua?<br>- **Control & Recovery:** Khi muốn sửa chữ hoặc quay về bản gốc, tester bấm nút nào? |
| **Task 2 — Tìm lại thông tin & ảnh lưu lâu ngày** | *"Bây giờ bạn cần tìm lại **mật khẩu email** lưu từ trước và kiểm tra xem **ảnh slide bài giảng** có deadline gì cần nộp không."* | - **Hesitation:** Tester dừng lại/lúng túng ở bước nào (tìm kiếm, lọc nguồn, hay scan OCR)?<br>- **Evidence Checking:** Có đọc nhãn nguồn (`Obsidian`, `Zalo`, `Thư viện ảnh`) hoặc nội dung sau scan không? |
| **Task 3 — Chỉnh lịch nhắc để không bị miss** | *"Với việc quan trọng (**Báo cáo tuần 6**), giả sử giờ nhắc máy gợi ý chưa hợp với bạn và bạn sợ nhắc 1 lần vẫn bị quên. Hãy tự chỉnh, thêm hoặc tắt bớt lịch nhắc theo ý bạn."* | - **Hesitation:** Có hiểu ký hiệu nhắc hẹn (`+1`, `Tự bắt` vs `Tự chọn`) không?<br>- **Control & Recovery:** Tester tự thêm/tắt/xóa lần nhắc bằng cách nào? Nếu thấy thông báo đẩy hiện lên thì bấm gì? |

---

## 4. So sánh 3 phương án A / B / C & Debrief (3 phút)

1. **Selected Option:** *"Nếu tuần tới chỉ được chọn đúng **1 trong 3 phương án A, B, C** để dùng thật hàng ngày, bạn chọn phương án nào?"*
2. **Trade-offs:** *"Khi chọn phương án đó, bạn thấy bản đó **kém hơn hoặc bất tiện hơn 2 bản kia ở điểm nào** mà bạn vẫn chấp nhận hy sinh?"*
3. **Counter-evidence (tìm điểm vỡ mộng):** *"Có tính năng nào trên các bản mẫu mà tụi mình làm rất kỹ nhưng thực tế **bạn thấy thừa, không tin tưởng, hoặc sẽ tắt đi không dùng** không?"*

---

## 5. Mẫu Phiếu quan sát hành vi (Fact-First)

- **Họ tên người phỏng vấn:** ……………………………………………. · **Tester / Bối cảnh:** …………………………………………….
- **Thứ tự trải nghiệm:** Option … → Option … → Option …

| Tiêu điểm quan sát hành vi | Ghi chép chi tiết hành vi thực tế (Fact-First) |
| :--- | :--- |
| **First Action (Hành động đầu tiên):** Tester bấm vào đâu, nhìn vào đâu đầu tiên? | |
| **Hesitation (Điểm do dự, dừng lại hoặc hiểu sai):** Chỗ nào khiến tester lúng túng hoặc hiểu lầm? | |
| **Evidence Checking (Minh chứng được đọc hay bỏ qua):** Tester có kiểm tra nguồn trích dẫn / cảnh báo không? | |
| **Control & Recovery (Cách sửa sai hoặc lấy lại quyền kiểm soát):** Tester dùng nút nào để khắc phục khi thấy kết quả chưa ưng ý? | |
| **Selected Option (Phương án được tester lựa chọn):** | Option `[ A / B / C ]` |
| **Trade-offs (Lý do chọn và sự đánh đổi chấp nhận):** Tester sẵn sàng hy sinh điều gì để chọn phương án này? | |
| **Counter-evidence (Dữ kiện đi ngược lại kỳ vọng ban đầu của nhóm):** Có phát hiện nào bất ngờ làm nhóm 'vỡ mộng'? | |
