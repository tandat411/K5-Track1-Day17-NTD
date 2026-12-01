# K5-Track1-Day17-NTD · Lab ngày 17

> **Tên nhóm:** NTD · **Danh sách thành viên:** Xem tại [`TEAM.md`](./TEAM.md) *(Nguyễn Trần Tú Trân, Mai Lâm Tấn Đạt, Ngọc)*
>
> **Hạn nộp:** 23:59 ngày 1/12 · **Tài liệu chi tiết từng chặng:** Xem các file `01-*.md` đến `06-*.md` trong repo.

---

## 1. Case đã chọn

- **Lựa chọn:** **Case 5 — Ghi chú: Gom việc từ ghi chú**
- **Danh sách thành viên:** Xem chi tiết họ tên và mã học viên tại [`TEAM.md`](./TEAM.md).
- **Mô tả Solution Directive gốc:**
  Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: (1) tìm những câu có dạng việc cần làm, (2) đoán hạn chót nếu ghi chú có nhắc ngày giờ, (3) gom thành danh sách việc cần làm, xếp theo hạn, và (4) đặt nhắc việc cho từng mục.

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | Mỗi tối, tự chạy |
| **Input** | Ghi chú chữ, ảnh chụp, tin nhắn thoại trong ngày |
| **AI action** | Nhận ra việc cần làm và đoán hạn |
| **Output** | Danh sách việc có hạn, kèm nhắc việc |
| **User control** | Người dùng sửa, xoá hoặc bỏ nhắc từng mục |

- **Người phù hợp để phỏng vấn:** Trong **7 ngày gần đây** đã ghi lại một việc cần làm (bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi) rồi sau đó phải tìm lại.

---

## 2. Problem Hypothesis Brief (Kết quả Chặng 1)

### 2.1. Capability trung tính & Chuỗi thay đổi (Change)
- **Capability trung tính:** Chuyển hóa các thông tin lưu nhanh trong ngày (chữ, ảnh, giọng nói) thành các đầu việc có cấu trúc, gắn thời hạn và được nhắc đúng lúc — mà người dùng không cần tự phân loại hay sắp xếp thủ công ngay lúc ghi.
- **Chuỗi thay đổi kỳ vọng:**
  1. *Output:* Cuối ngày, ghi chú thô rời rạc tự động gom thành danh sách việc có hạn và lịch nhắc.
  2. *Thay đổi hành vi:* Người dùng ngừng tự lội lại từng ghi chú/ảnh/tin nhắn để chép tay sang to-do list; chỉ rà soát nhanh (sửa/xoá nếu cần) và làm theo nhắc việc.
  3. *Outcome:* Giữ thói quen "ghi vội mọi lúc" mà không mất công dọn dẹp, giảm tỷ lệ sót việc hoặc trễ deadline.

### 2.2. Actor được chọn để điều tra trước
- **Actor chính:** Sinh viên / nhân viên đi làm thường xuyên ghi nhanh task/note trên các app giao diện máy tính (hoặc giấy note viết tay) trong lúc học và làm việc.
- **Lý do chọn:** Trực tiếp ghi trên quá nhiều app rời rạc gây phiền, dễ gặp tình trạng không mở lại file note/bỏ quên, hoặc không đọc nổi giấy note viết tay xấu và bị trộn lẫn việc cá nhân với việc chung; đồng thời có mặt sẵn trong lớp cho Chặng 3 & Ngày 19.

### 2.3. Situation & JTBD Hypothesis
- **Situation & Job:** Khi đang học tập hoặc làm việc trên máy tính (hay trong lúc họp) và cần ghi nhanh nhiều đầu việc phát sinh, sinh viên / nhân viên đi làm đang cố lưu giữ kịp thời thông tin bằng cách gõ vội vào nhiều app trên giao diện máy tính hoặc viết tay nhanh ra giấy note.
- **JTBD Hypothesis:** Khi tôi phải ghi nhận nhanh nhiều đầu việc rải rác trên máy tính hoặc giấy viết tay giữa lúc đang làm việc, tôi muốn các ghi chú đó được gom lại mạch lạc, phân loại rõ ràng giữa việc cá nhân với việc chung và được nhắc nhở đúng lúc, để có thể không phải mở từng app lục lại đống chữ lẫn lộn (hay cố dịch giấy note viết xấu) mà vẫn không bỏ quên đầu việc nào.

### 2.4. Hai Pain Hypothesis cạnh tranh

| Giả thuyết | Nội dung |
| :--- | :--- |
| **Pain Hypothesis A** *(Ma sát đọc lại & phân loại từ danh sách trộn lẫn / chữ viết tay / nhiều app)* | Khi quay lại rà soát công việc từ những gì mình đã ghi nhanh, sinh viên / nhân viên đi làm gặp khó khăn trong việc nắm bắt nhanh mình cần làm gì tiếp theo vì ghi chú bị phân tán ở quá nhiều app trên máy tính không gom lại được, trộn lẫn nhiều đầu việc khác nhau (việc cá nhân và việc chung), hoặc nằm trên giấy note viết tay nguệch ngoạc nhìn không ra nội dung — dẫn đến rất phiền, tốn công đọc dịch/lọc lại và dễ bỏ sót việc. |
| **Pain Hypothesis B** *(Đứt gãy do không mở lại file ghi chú & thiếu nhắc nhở chủ động)* | Khi đã ghi nhanh xong một nội dung/task vào file note hoặc app trên máy tính, sinh viên / nhân viên đi làm gặp khó khăn trong việc nhớ ra để thực hiện đầu việc đó đúng hạn vì họ lưu xong thường không mở lại file ghi chú đó nữa và thiếu nhắc nhở chủ động giữa các app rời rạc — dẫn đến bỏ quên luôn nội dung đã ghi chú, biến việc ghi chép thành vô ích và chỉ nhớ ra khi đã trễ hạn. |

### 2.5. Problem Hypothesis mang sang Chặng 2 & Điều kiện bác bỏ
- **Problem Hypothesis chốt:**
  > Khi đang học hoặc làm việc trên máy tính (hoặc ghi nhanh ra giấy) và phải note vội nhiều đầu việc, sinh viên và nhân viên đi làm gặp khó khăn trong việc theo dõi và hoàn thành đúng các việc đã ghi vì ghi chú bị phân tán qua quá nhiều app trên máy tính không tự tổng hợp, trộn lẫn việc cá nhân với việc chung (hoặc viết tay nguệch ngoạc khó đọc) và thiếu nhắc nhở nên họ thường không mở lại file note, dẫn đến cảm giác phiền khi tìm lại hoặc bỏ quên luôn nội dung đã ghi.
- **Điều kiện làm giả thuyết sai / cần sửa:**
  1. User chỉ dùng **1 app duy nhất** và mở lại hàng ngày nên không bị phân tán hay bỏ quên.
  2. User không dùng giấy note viết tay, hoặc không gặp khó khăn khi đọc lại.
  3. User không muốn có thông báo nhắc nhở vì thấy quá nhiều thông báo trên máy tính/điện thoại còn gây phiền hơn.

### 2.6. Evidence Map & Solution Parking Lot

| Cần kiểm tra | Evidence ủng hộ (Support) | Evidence bác bỏ (Refute) |
| :--- | :--- | :--- |
| **Situation có thật** | Kể được 1 lần trong 7 ngày qua ghi vội nhiều task trên nhiều app máy tính hoặc giấy note viết tay. | Chỉ dùng duy nhất 1 công cụ quản lý task cố định (Notion/Jira/Todoist), không ghi nháp ngoài. |
| **Pain có ý nghĩa** | Thấy phiền khi mở nhiều app PC tìm lại, không dịch nổi giấy note viết xấu, hoặc rối vì việc cá nhân/chung trộn lẫn. | Lướt lại vài file note trên máy tính mất vài giây, chữ rõ và không thấy phiền. |
| **Workaround tồn tại** | Dán giấy note quanh màn hình, mở sẵn nhiều tab/file `.txt` không dám tắt, chụp lại giấy nháp, hoặc đặt báo thức riêng. | Cuối ngày tự dọn sạch ghi chú trong 1–2 phút nhẹ nhàng. |
| **Consequence tồn tại** | Từng không mở lại file note rồi bỏ quên luôn việc, sót giữa việc cá nhân và việc chung, hoặc không đọc được note viết tay. | Ghi xong vẫn nhớ hết hoặc chưa từng quên/trễ việc nào. |
| **Pattern có lặp** | Tình trạng ghi nhiều app rồi quên mở lại hoặc trộn lẫn task lặp lại hàng tuần. | Hi hữu vài tháng một lần. |

**Solution Parking Lot (5 hướng — có hướng không dùng AI):**
1. Tự động gom việc & đoán hạn cuối ngày trong app Ghi chú *(AI — solution directive gốc)*.
2. Chụp ảnh giấy note viết tay nguệch ngoạc + gom text từ nhiều app trên máy tính, tự động bóc chữ và phân loại rõ **Việc cá nhân** vs **Việc chung** kèm nhắc nhở *(AI)*.
3. Widget / Thanh Quick-Capture nổi trên màn hình máy tính (Desktop) cho phép gõ 1 dòng, chọn nhanh nhãn `[Cá nhân]` / `[Chung]` và giờ nhắc *(Không dùng AI)*.
4. Nhắc mở lại file note cũ theo thời gian (*"Bạn có 3 file ghi chú chưa mở lại từ hôm qua"*) kèm link mở thẳng file *(Không dùng AI)*.
5. Tách tự động danh sách việc hỗn độn (Smart Triage): dán ghi chú trộn lẫn nhiều đầu việc → tự tách task, phân loại cá nhân/nhóm và đề xuất lịch nhắc *(AI)*.

---

## 3. Conversation Guide phiên bản cuối

> [!NOTE]
> *Phiên bản dưới đây đã được cập nhật ở **Chặng 4** dựa trên trải nghiệm phỏng vấn thực tế từ bản ghi [`interview/2A202603603-recording.m4a`](./interview/2A202603603-recording.m4a) và báo cáo hội thoại.*

### 3.1. Big 3 điều cần học (Đã tinh chỉnh sau phỏng vấn `2A202603603`)
1. **Bối cảnh & Kênh ghi thật sự (Situation & JTBD):** Khi đang học/làm việc, user thực sự lưu ghi chú ở đâu (điện thoại, máy tính hay giấy viết tay — không mặc định trước) và ghi theo cách nào?
2. **Chuyện gì xảy ra khi mở lại (Pain A vs Pain B & rào cản mới):** Họ có mở lại trong ngày không hay bỏ quên; và khi mở lại thì gặp khó khăn gì (viết tắt tự phát không đọc ra chữ, trộn lẫn nhiều việc, hay phân tán nhiều nơi) — hậu quả thật là gì?
3. **Câu hỏi “đáng sợ” (Workaround & Độ lớn Pain):** Họ đang tự xoay xở thế nào khi không hiểu/quên ghi chú của mình, và vấn đề đó có đủ nghiêm trọng (trễ hạn, sót việc) hay chỉ là bất tiện nhỏ?

### 3.2. Kịch bản phỏng vấn (Phiên bản cuối — sau Chặng 4)
- **Tiêu chí tuyển người:** Trong **7 ngày gần đây**, có ghi lại ít nhất một ghi chú hoặc việc cần làm trong lúc học/làm việc rồi sau đó phải xem lại *(hoặc từng bỏ quên)*.
- **Lời mở đầu:** Nói rõ mục đích tìm hiểu thói quen ghi chép và theo dõi công việc hằng ngày; không kiểm tra, không giới thiệu sản phẩm; xin phép ghi âm nội bộ.
- **Recruitment check & Anchor ngay lập tức:**
  *“Trong việc học hoặc công việc hằng ngày, bạn có hay dùng tới việc ghi lại ghi chú nào không? Bạn thường dùng bằng gì để lưu lại? — Cụ thể trong 7 ngày gần đây, có lần nào bạn vừa ghi lại một ghi chú/việc cần làm kiểu vậy không? Kể mình nghe về lần gần nhất đó.”*
- **Big 3 Questions (Trung tính, không dẫn dắt thiết bị hay giải pháp):**
  1. *“Trong lần gần nhất đó, bạn đã lưu việc đó ở đâu và bằng hình thức nào? Bạn đã ghi cụ thể những gì vào đó (có viết tắt, viết vội hay gộp chung nhiều việc khác nhau không)?”*
  2. *“Sau khi lưu xong thì chuyện gì xảy ra tiếp theo? Bao lâu sau bạn mới mở ra xem lại — và lúc nhìn lại đúng nội dung mình đã ghi đó thì mọi chuyện diễn ra như thế nào?”*
  3. *“Nếu có lúc không đọc ra hoặc bị trôi việc như vậy, hiện tại bạn đang tự xoay xở bằng cách nào? Việc đó kéo theo hậu quả gì cho bạn chưa, hay chỉ là bất tiện nhỏ? Và ngay khoảnh khắc vừa ghi xong lúc đang bận, điều bạn thật sự mong muốn xảy ra tiếp theo là gì?”*
- **Probe bank:** *“Lúc đó chuyện gì xảy ra tiếp theo?”* · *“Vì sao ngay lúc đó bạn chọn cách lưu đó?”* · *“Lúc mở ra xem lại có đoạn nào làm bạn khựng lại hoặc không hiểu mình viết gì không?”* · *“Việc đó kéo theo hậu quả gì cho công việc hôm đó?”* · *“Bạn đã thử cách nào khác chưa?”* · *“Lần gần nhất trước đó là khi nào?”*
- **Kết thúc & Hẹn Ngày 19:** Xin tên và Zalo/email để mời xem thử mẫu thử nghiệm ở Ngày 19 *(tuyệt đối không hỏi “bạn muốn nảy ra ý tưởng gì để giải quyết” ở cuối buổi)*.

### 3.3. Thay đổi đã sửa sau khi phỏng vấn (Chặng 4 — Dựa trên bản ghi `2A202603603`)

| Vị trí sửa trong Guide | Trước khi phỏng vấn | Sau khi phỏng vấn (Bản cuối) | Lý do sửa (Evidence từ bản ghi `2A202603603`) |
| :--- | :--- | :--- | :--- |
| **1. Câu mở & Kiểm tra thiết bị** | Mặc định nhắc tới *"app trên máy tính"* và trong lượt `2A202603603` interviewer hỏi *"Không có ghi chú laptop không?"*. | Bỏ hoàn toàn từ *"máy tính / laptop / app"*; hỏi trung tính *"bạn thường dùng bằng gì để lưu lại?"* rồi neo ngay vào **lần gần nhất trong 7 ngày**. | Trong `2A202603603`, user **chỉ dùng iPhone Notes** và hoàn toàn không dùng laptop; đồng thời câu hỏi thói quen chung khiến câu chuyện thiếu sự kiện cụ thể. |
| **2. Câu hỏi khi mở lại ghi chú (Q2)** | Trong `2A202603603` hỏi đóng/gợi lỗi: *"có đôi lúc đi xem lại bạn không nhớ lúc đó mình ghi gì không?"*. | Đổi thành câu mở trung tính: *"Bao lâu sau bạn mở lại? Lúc nhìn lại nội dung mình đã ghi đó thì mọi chuyện diễn ra thế nào?"*. | Tránh gợi ý trước vấn đề cho user; để họ tự kể hiện tượng **viết tắt tự phát** (*"nghĩ tới đâu ghi tới đó nên mở ra không biết mình viết gì"*). |
| **3. Probe hậu quả (Consequence)** | Chưa nhấn mạnh bắt buộc đào hậu quả cụ thể sau khi user kể workaround. | Thêm probe bắt buộc ngay sau khi user nói *"cố gắng nhớ lại"*: *"Lần gần nhất không đọc ra từ viết tắt đó gây hậu quả gì cho bạn?"*. | Ở `2A202603603`, khi user nói *"cố gắng nhớ lại thôi"*, interviewer chuyển thẳng sang hỏi ý tưởng nên bị **thiếu bằng chứng về hậu quả thật** (trễ hạn hay sót việc). |
| **4. Phần kết thúc buổi phỏng vấn** | Trong `2A202603603` hỏi: *"có muốn nảy ra ý tưởng làm cái gì để giải quyết vấn đề đó không?"* và chưa ghi lại thông tin hẹn Ngày 19 trong audio. | **Cấm hỏi ý tưởng giải pháp**; thay bằng câu chốt **Workaround + Độ lớn Pain + Ghi chú tên/liên lạc cho Ngày 19** *(đã bổ sung Vũ Gia Linh — lớp H201)*. | Câu hỏi gợi ý tưởng khiến user trả lời giả định (*"muốn nhờ ai đoán ý"*), vi phạm *The Mom Test* và không dùng làm evidence được. |

---

## 4. Practice Reflection (Chặng 4)

> [!IMPORTANT]
> Theo luật lab, mỗi thành viên phải **tự nghe lại file ghi âm lượt mình làm interviewer** để kiểm chứng và hoàn thiện phần phản tư của chính mình.

### Nguyễn Trần Tú Trân — Mã học viên: `2A202603603`
> *Bản ghi: [`interview/2A202603603-recording.m4a`](./interview/2A202603603-recording.m4a) · Notes: [`interview/2A202603603-notes.md`](./interview/2A202603603-notes.md) · Người được phỏng vấn: **Vũ Gia Linh (lớp H201)** — (Trân nghe lại audio để kiểm chứng/chỉnh lại theo góc nhìn cá nhân trước khi nộp).*

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   - Câu hỏi mở về công cụ lưu (*“thường là bạn dùng bằng cái loại hình nào?”*), tần suất xem lại (*“sau khi bạn lưu xong thì bao lâu bạn đi mở ra xem lại?”*) và câu hỏi xử lý tiếp theo (*“Rồi thì bạn giải quyết việc đó như thế nào?”*) đã giúp khai thác trọn mạch hành vi thật của Linh: **chỉ dùng app Ghi chú trên iPhone** (không dùng laptop), **xem lại ngay trong ngày**, gặp rào cản **viết tắt tự phát đến mức không đọc lại được** (*“Có rất nhiều luôn... lâu lâu mà mở ra thấy không biết là mình viết gì luôn”*), và workaround phải **dựa vào hoàn cảnh để cố gắng nhớ lại**. *(Giữ trọn nguyên tắc không nhắc AI hay lộ solution Case 5 suốt buổi hỏi).*
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   - **Chưa neo vào “lần gần nhất” trong 7 ngày qua** ngay trong phần ghi âm chính (dùng nhiều *"thường..."*, *"có đôi lúc..."* nên thiếu chi tiết một sự kiện cụ thể).
   - Dùng một số câu đóng/dẫn dắt (*“Không có ghi chú laptop không?”*, *“có đôi lúc là bạn đi xem lại là bạn không nhớ được lúc đó mình ghi cái gì không?”*).
   - **Hỏi gợi ý giải pháp ở cuối** (*“muốn nảy ra ý tưởng muốn làm cái gì đó để mà giải quyết cái vấn đề đó”*) khiến người được phỏng vấn trả lời giả định (*“muốn nhờ ai đoán ý”*), đồng thời dừng sớm nên **chưa đào sâu hậu quả thật (trễ việc, mất bao lâu)** sau bước workaround.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   - Bỏ hoàn toàn giả định thiết bị (*máy tính/laptop/app*), thêm câu **Anchor bắt buộc về “lần gần nhất trong 7 ngày”** ngay sau câu mở, chuyển câu hỏi xem lại (Q2) sang dạng mở trung tính, bổ sung probe đào **Consequence (hậu quả thật)** ngay sau workaround và **bỏ hẳn câu hỏi nảy ý tưởng** ở cuối buổi (chi tiết ở Mục 3.3).

---

### Mai Lâm Tấn Đạt — Mã học viên: `[Điền mã HV]`
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   `[Tự điền sau khi nghe lại bản ghi lượt mình làm interviewer]`
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   `[Tự điền sau khi nghe lại bản ghi lượt mình làm interviewer]`
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   `[Tự điền sau khi họp nhóm ở Chặng 4]`

---

### Ngọc `[Điền họ tên đầy đủ]` — Mã học viên: `[Điền mã HV]`
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   `[Tự điền sau khi nghe lại bản ghi lượt mình làm interviewer]`
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   `[Tự điền sau khi nghe lại bản ghi lượt mình làm interviewer]`
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   `[Tự điền sau khi họp nhóm ở Chặng 4]`

---

## 5. AI Support Log

> Ghi lại minh bạch quá trình sử dụng AI của nhóm theo quy định bài lab *(không dùng AI để tạo interview data, bịa quote, hay viết Practice Reflection thay người)*.

| Bước / Chặng | Công cụ & Người dùng | AI đã giúp gì? | Điểm AI làm sai / hời hợt & Nhóm đã tự sửa thế nào? |
| :--- | :--- | :--- | :--- |
| **Chuẩn bị tài liệu & Chặng 1** | Antigravity *(cả nhóm sử dụng để cấu trúc tài liệu)* | Định dạng lại 6 file đề bài sang Markdown chuẩn và tạo bản nháp phân tích Chặng 1 cho Case 5 (`Solution → Change → Actor → Situation & Job → Pain → Evidence`). | Bản nháp đầu của AI chỉ tập trung vào ghi chú trên điện thoại/ảnh slide và Zalo, chưa sát bối cảnh thực tế của nhóm. Nhóm đã sửa lại bối cảnh ghi chú trên nhiều app, giấy note khó đọc, trộn việc cá nhân/chung và thói quen bỏ quên không mở lại. *(Tuy nhiên phỏng vấn thực tế `2A202603603` lại cho thấy user dùng iPhone Notes và có mở lại trong ngày — chứng minh giả định ban đầu vẫn cần kiểm chứng tiếp).* |
| **Chặng 2** | Antigravity *(cả nhóm sử dụng)* | Chuyển Evidence Map thành **Big 3 điều cần học** và viết Conversation Guide. | Bản đầu của AI mặc định *"app trên máy tính"* và *"giấy note"* vào câu hỏi. Nhóm đã phản biện và sửa lại toàn bộ câu hỏi sang dạng trung tính không mặc định thiết bị/hình thức. |
| **Chặng 3 & 4** | Antigravity *(hỗ trợ bóc tách dữ liệu có sẵn)* | Trích xuất Facts & Exact Quotes từ `BÁO CÁO CHI TIẾT...md` (bản ghi `2A202603603-recording.m4a`) sang [`interview/2A202603603-notes.md`](./interview/2A202603603-notes.md), chỉ ra các lỗi *The Mom Test* trong hội thoại và đề xuất bảng sửa Conversation Guide (Mục 3.3). | AI **không** tạo dữ liệu phỏng vấn và **không** viết thay *Practice Reflection*. **Nguyễn Trần Tú Trân (`2A202603603`)** tự kiểm tra lại file ghi âm để xác nhận phần Reflection; 2 thành viên còn lại tự phỏng vấn và bổ sung `notes` + `recording`. |

---

## Danh sách file phỏng vấn

- **Nguyễn Trần Tú Trân (`2A202603603`):** [`interview/2A202603603-notes.md`](./interview/2A202603603-notes.md) · Bản ghi: [`interview/2A202603603-recording.m4a`](./interview/2A202603603-recording.m4a) *(Phỏng vấn: Vũ Gia Linh — lớp H201)*
- **Mai Lâm Tấn Đạt (`[Mã HV]`):** `interview/<MaHV>-notes.md` · Bản ghi: `[Bổ sung sau lượt phỏng vấn 2 — dùng mẫu TEMPLATE-MaHocVien-notes.md]`
- **Ngọc (`[Mã HV]`):** `interview/<MaHV>-notes.md` · Bản ghi: `[Bổ sung sau lượt phỏng vấn 3 — dùng mẫu TEMPLATE-MaHocVien-notes.md]`
