# Lab Ngày 17 — Nhóm NTD

> **Kho lưu trữ bài thực hành Ngày 17 (K5 - Track 1)**  
> Danh sách chi tiết thành viên và thông tin nhóm xem tại [TEAM.md](TEAM.md).

---

## 1. Case đã chọn

- **Case lựa chọn:** **Case 5 — Ghi chú: Gom việc từ ghi chú**
- **Solution directive (nguyên văn):**
  > Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: (1) tìm những câu có dạng việc cần làm; (2) đoán hạn chót nếu ghi chú có nhắc ngày giờ; (3) gom thành danh sách việc cần làm, xếp theo hạn; (4) đặt nhắc việc cho từng mục.
- **Đối tượng phù hợp để phỏng vấn:** Người dùng cá nhân (sinh viên, người đi làm) trong **7 ngày gần đây** đã ghi nhanh một việc cần làm (bằng chữ, ảnh chụp, giấy note hoặc tin nhắn tự gửi) rồi sau đó phải tìm hoặc rà soát lại.
- **Thành viên nhóm NTD** *(chi tiết tại [TEAM.md](TEAM.md))*

---

## 2. Problem Hypothesis Brief

> *(Bản phân tích chi tiết 6 bước của Chặng 1 xem tại [data/chang1_tong_hop_nhom.md](data/chang1_tong_hop_nhom.md))*

- **Đối tượng & Tình huống:** Sinh viên hoặc người đi làm, khi đang bận hay bị ngắt quãng (đang học, họp, làm việc), thường ghi vội các việc phát sinh vào bất cứ đâu tiện tay nhất (app ghi chú, chụp ảnh màn hình, giấy note, tin nhắn tự gửi).
- **Giả thuyết vấn đề (Problem Hypothesis):** Dù đã ghi nhanh để khỏi quên lúc đó, họ vẫn gặp khó khăn trong việc tìm lại và theo dõi để hoàn thành công việc — dẫn đến mất thời gian lục tìm, bỏ sót việc hoặc trễ hạn.
- **Hai nguyên nhân giả định cần kiểm chứng:**
  1. **Giả thuyết A — Khó tìm lại vì lộn xộn:** Người dùng *có* mở lại tìm, nhưng ghi chú nằm rải rác nhiều nơi, lẫn với các nội dung khác và thiếu mốc thời gian rõ ràng nên tốn công lọc lại.
  2. **Giả thuyết B — Ghi xong quên mở lại:** Người dùng ghi chỉ để "tạm yên tâm lúc đang bận", nhưng không có thói quen mở lại ghi chú để xem và thiếu lời nhắc chủ động, nên bỏ quên cho đến khi sát/quá hạn hoặc có người nhắc.
- **Khi nào giả thuyết đúng / sai (kiểm chứng qua phỏng vấn):**
  - **Ủng hộ giả thuyết:** Kể được tình huống thực tế gần đây ghi vội rồi mất công lục tìm hoặc quên mất việc; phải tự xoay xở thủ công (đặt báo thức, tự nhắn tin, dán note, chép lại sang nơi khác).
  - **Bác bỏ / cần sửa giả thuyết:** Tìm lại rất nhanh không thấy phiền, chưa từng trễ/quên việc vì ghi chú, hoặc thực tế đã quản lý việc ổn định ở công cụ khác (Lịch, app To-do, khung chat).
- **Tạm gác giải pháp (Solution Parking Lot):** Nhóm tạm cất các ý tưởng giải pháp (cả hướng dùng AI gom việc tự động lẫn hướng không dùng AI như gắn nhãn nhanh, widget nhắc mở lại, chuyển sang Lịch/Chat) sang một bên để bước vào phỏng vấn không định kiến.

---

## 3. Conversation Guide

> *(Bản đầy đủ kèm bảng Big 3 và kịch bản xử lý tình huống xem tại [data/chang2_tong_hop_nhom.md](data/chang2_tong_hop_nhom.md))*

- **Tiêu chí chọn người phỏng vấn:** Người trong **7 ngày gần đây** đã ghi nhanh ít nhất một việc cần làm khi đang bận (bằng app ghi chú, ảnh chụp, giấy note hoặc tin nhắn tự gửi) rồi sau đó phải tìm hoặc xem lại.
- **Câu hỏi sàng lọc (Recruitment check):** *"Trong khoảng 7 ngày vừa rồi, có lần nào bạn đang bận việc khác mà phải ghi vội một việc cần làm ra đâu đó — như app ghi chú, chụp ảnh lại, tự nhắn tin cho mình hay viết giấy note — rồi sau đó cần tìm hoặc mở ra xem lại không?"*
- **Mở đầu & Xin phép:** Nêu rõ mục đích tìm hiểu thói quen ghi nhớ công việc thực tế, xin phép ghi âm phục vụ bài học, không nhắc tới AI hay bất kỳ ý tưởng tính năng nào.
- **Câu mở chuyện (Story opener):** *"Kể mình nghe về lần gần nhất trong tuần vừa rồi mà bạn đang bận hoặc dở tay việc khác nhưng phải ghi vội một việc cần làm lại — lúc đó bạn đang làm gì và mọi chuyện diễn ra như thế nào?"*
- **Ba câu hỏi chính (nối với 3 điều cần học):**
  1. **Hành trình ghi vội đến lúc xử lý (tìm điểm vướng thật sự):** *"Sau khi bạn ghi nhanh việc đó lại xong, đến lúc cần làm thì bạn đã nhớ ra hoặc tìm lại nó bằng cách nào? Kể giúp mình từng bước từ lúc ghi cho tới lúc xử lý xong việc đó nhé."*
  2. **Hậu quả thực tế & cách tự xoay xở:** *"Gần đây có lần nào bạn đã ghi lại rồi nhưng vẫn bị quên bẵng, trễ việc hoặc lúc cần lại không nhớ mình đã lưu ở đâu không? Lần đó kéo theo chuyện gì, và từ sau lần đó bạn đã làm cách nào để hạn chế bị lại?"*
  3. **Công cụ thực sự dùng rà soát việc & phản ứng với nhắc nhở *(câu hỏi kiểm chứng ngược)*:** *"Hôm qua hoặc lần gần nhất bạn kiểm tra xem mình còn việc gì cần giải quyết trong ngày, bạn đã mở những đâu ra xem? Còn những chỗ ghi nhanh kia thì thường khi nào bạn mới mở lại, và lần gần nhất có thông báo nhắc việc báo lên màn hình thì bạn đã làm gì với nó?"*
- **Câu hỏi đào sâu (Probes):** *"Lúc đó chuyện gì xảy ra tiếp theo?"* · *"Bạn đã làm gì?"* · *"Vì sao bạn chọn cách đó?"* · *"Phần nào khó nhất?"* · *"Bạn đã thử cách nào khác chưa?"* · *"Việc đó kéo theo hậu quả gì?"* · *"Lần gần nhất trước đó là khi nào?"*

---

## 4. Insight Summary

### 4.1. Bảng gom kết quả phỏng vấn

| Thành viên phỏng vấn | Người được hỏi | Hành vi & Cách xoay xở thực tế | Khó khăn & Hậu quả ghi nhận |
| :--- | :--- | :--- | :--- |
| Mai Lâm Tấn Đạt (`2A202603645`)<br>[Ghi chép](interview/2A202603645-notes.md) · [Ghi âm](interview/2A202603645-recording.m4a) | Đạt | Dùng app Ghi chú điện thoại soạn đồ cần mua rồi chụp màn hình gửi bạn bè; chụp ảnh slide khi giảng nhanh; lưu mật khẩu vào note hoặc tin nhắn. | Việc ngắn hạn trong ngày tự nhớ mở ra xem, không quên. Nội dung lưu lâu ngày (mật khẩu email) thì quên đã lưu ở đâu (điện thoại, máy tính hay tin nhắn), mất thời gian tạo lại mật khẩu. |
| Phạm Thị Hồng Ngọc (`2A202603602`) | | | |
| Nguyễn Trần Tú Trân (`2A202603603`)<br>[Ghi chép](interview/2A202603603-notes.md) · [Ghi âm](interview/2A202603603-recording.m4a) | Vũ Gia Linh (lớp H201) | Chỉ dùng app Ghi chú mặc định trên iPhone (không dùng laptop), mở xem lại ngay trong ngày. Khi không đọc ra chữ viết tắt thì cố suy luận lại theo hoàn cảnh lúc ghi. | Thường ghi tắt bộc phát (*"nghĩ tới đâu ghi tới đó"*) nên nhiều lần mở lại không hiểu chính mình đã viết gì, tốn công cố nhớ lại hoặc không dịch ra được. |

### 4.2. Các Insight chính kèm bằng chứng nguyên văn

1. **Với việc cần xử lý ngay trong ngày, người dùng đều chủ động mở lại ghi chú trên điện thoại chứ không bỏ quên như giả định ban đầu:** Cả hai người được hỏi đều chỉ dùng app Ghi chú mặc định trên điện thoại và tự nhớ mở ra xem trong cùng ngày khi cần làm việc đó.
   - *Bằng chứng nguyên văn (Linh — `2A202603603` phỏng vấn):* *"Thường thì nếu như mà mình ghi chú á thì hồi mình sẽ xem lại ngay tại vì đang cần cái việc đó nên là mình sẽ xem lại nói chung là trong ngày đó."*
   - *Bằng chứng nguyên văn (Đạt — `2A202603645` phỏng vấn):* *"Mình đến đấy mình chỉ xem những cái nốt này mình cần mua những cái gì, thì nó sẽ dễ hơn là mình chỉ tự nhẩm trong đầu."*
2. **Dù có mở lại ghi chú trong ngày, người dùng vẫn gặp rào cản vì thói quen ghi tắt vội vàng làm mất ngữ cảnh lúc đọc lại:** Tốc độ ghi nhanh theo dòng suy nghĩ khiến nội dung quá ngắn gọn/viết tắt, lúc mở ra không còn hiểu ý định ban đầu của chính mình.
   - *Bằng chứng nguyên văn (Linh — `2A202603603` phỏng vấn):* *"Có rất nhiều luôn. Tại mình ví dụ như ghi chú thì mình thường hay ghi tắt á. Nghĩ tới đâu thì ghi tới đó nên là lâu lâu mà mở ra thấy không biết là mình viết gì luôn."*
3. **Rắc rối "không nhớ đã lưu ở đâu" xuất hiện rõ ở thông tin cất giữ lâu ngày bị phân tán nhiều nơi, hơn là ở việc cần làm hàng ngày:** Khi lưu thông tin qua điện thoại, máy tính và tin nhắn mà lâu ngày mới dùng tới, người dùng mất dấu nơi lưu và phải tốn công làm lại từ đầu.
   - *Bằng chứng nguyên văn (Đạt — `2A202603645` phỏng vấn):* *"không biết là mình lưu ở đâu, mình nốt nào, nốt bên điện thoại, máy tính hay là mình gửi cho ai, tin nhắn cho ai đấy... nếu mà hơi lâu quá thì không chắc được là mình đã ghi đâu."*

### 4.3. Đối chiếu với giả thuyết ban đầu

- **Được ủng hộ (làm rõ thêm nguyên nhân):** **Giả thuyết A** (khó khăn do ghi chú phi cấu trúc / phân tán) được ủng hộ qua hai tình huống thực tế: (1) ghi tắt tự phát khiến mở ra không đọc hiểu lại được nội dung (Linh), và (2) lưu rải rác qua nhiều kênh khiến lâu ngày không tìm lại được (Đạt).
- **Bị bác bỏ / làm yếu đi:** **Giả thuyết B** (ghi xong bỏ quên không mở lại) không xảy ra ở cả 2 người được hỏi đối với các việc ngắn hạn trong ngày — họ đều chủ động mở lại app Ghi chú trên điện thoại trong ngày mà không cần thông báo nhắc tự động; giả định "dùng nhiều app ghi chú trên máy tính" cũng bị bác bỏ ở trường hợp của Linh (chỉ dùng iPhone Notes).
- **Chưa rõ:** Khi không dịch được chữ viết tắt thì có dẫn tới trễ hạn hay hỏng việc quan trọng không, và với các đầu việc kéo dài nhiều ngày có hạn chót thì người dùng đang quản lý ở đâu *(chờ đối chiếu thêm lượt phỏng vấn còn lại của nhóm)*.

### 4.4. Ẩn số còn lại

- Việc không đọc ra chữ viết tắt của chính mình gây hậu quả thực tế đến mức nào (chỉ mất vài phút cố nhớ lại hay từng làm sót/trễ việc thật)?
- Khi phát sinh các công việc có hạn chót kéo dài nhiều ngày (deadline bài tập, việc nhóm giao), người dùng ghi và theo dõi ở đâu?
- Các ảnh chụp nhanh slide bài giảng khi không kịp ghi chép sau đó có thực sự được mở ra xem lại hay bị trôi đi trong thư viện ảnh?

---

## 5. Reflection

<!-- Mỗi thành viên viết 3 câu ở Chặng 4 -->

### Mai Lâm Tấn Đạt — `2A202603645`

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   <!-- Để trống -->
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   <!-- Để trống -->
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   <!-- Để trống -->

### Phạm Thị Hồng Ngọc — `2A202603602`

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   <!-- Để trống -->
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   <!-- Để trống -->
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   <!-- Để trống -->

### Nguyễn Trần Tú Trân — `2A202603603`

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   - Câu hỏi mở về công cụ lưu (*"thường là bạn dùng bằng cái loại hình nào?"*), tần suất xem lại (*"sau khi bạn lưu xong thì bao lâu bạn đi mở ra xem lại?"*) và câu hỏi xử lý tiếp theo (*"Rồi thì bạn giải quyết việc đó như thế nào?"*) đã giúp khai thác mạch hành vi thật của Vũ Gia Linh (lớp H201): chỉ dùng app Ghi chú trên iPhone (không dùng laptop), xem lại ngay trong ngày, gặp rào cản viết tắt tự phát đến mức không đọc lại được (*"Có rất nhiều luôn... lâu lâu mà mở ra thấy không biết là mình viết gì luôn"*), và cách xoay xở là dựa vào hoàn cảnh để cố nhớ lại. Xuyên suốt buổi hỏi giữ đúng nguyên tắc không nhắc AI hay làm lộ solution Case 5.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   - Chưa neo vào "lần gần nhất trong 7 ngày qua" ngay trong phần ghi âm chính (còn dùng *"thường..."*, *"có đôi lúc..."* nên thiếu chi tiết của một sự kiện cụ thể).
   - Còn dùng một số câu hỏi đóng hoặc gợi lỗi trước (*"Không có ghi chú laptop không?"*, *"có đôi lúc là bạn đi xem lại là bạn không nhớ được lúc đó mình ghi cái gì không?"*).
   - Hỏi gợi ý giải pháp ở cuối buổi (*"muốn nảy ra ý tưởng muốn làm cái gì đó để mà giải quyết cái vấn đề đó"*) khiến người được hỏi trả lời giả định (*"muốn nhờ ai đoán ý"*), đồng thời kết thúc sớm nên chưa đào sâu hậu quả thật (trễ việc, mất bao lâu) sau bước cố nhớ lại.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   - Bỏ giả định mặc định về thiết bị (*máy tính/laptop*), thêm câu neo bắt buộc về *"lần gần nhất trong 7 ngày"* ngay sau câu mở đầu, đổi câu hỏi lúc xem lại ghi chú sang dạng mở trung tính, bổ sung câu hỏi phụ đào sâu hậu quả thật ngay sau khi người dùng kể cách xoay xở, và bỏ hẳn câu hỏi gợi ý tưởng giải pháp ở cuối buổi.

---

## 6. AI Support Log

| Ai dùng | AI đã giúp gì | Điểm sai / hời hợt của AI | Nhóm đã tự sửa thế nào |
| :--- | :--- | :--- | :--- |
| Nguyễn Trần Tú Trân (`2A202603603`) *(Antigravity)* | Hỗ trợ cấu trúc tài liệu Chặng 1–2, trích xuất ghi chép và câu nguyên văn từ bản bóc băng `2A202603603-recording.m4a` sang [2A202603603-notes.md](interview/2A202603603-notes.md), chỉ ra các câu hỏi dẫn dắt / hỏi ý tưởng trong hội thoại để rút kinh nghiệm Chặng 4. | Bản nháp đầu ở Chặng 1–2 của AI mặc định hẹp vào một số thiết bị/kênh cố định (*"app trên máy tính"*, *"giấy note"* hoặc Zalo) đưa thẳng vào câu hỏi phỏng vấn. | Sửa lại giả thuyết theo thảo luận thực tế của nhóm, đổi câu hỏi trong Conversation Guide sang dạng trung tính không mặc định thiết bị; tự nghe lại file ghi âm để kiểm chứng ghi chép và phần Reflection cá nhân. |
| Mai Lâm Tấn Đạt (`2A202603645`) | | | |
| Phạm Thị Hồng Ngọc (`2A202603602`) | | | |
