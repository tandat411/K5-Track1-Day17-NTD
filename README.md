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
| Phạm Thị Hồng Ngọc (`2A202603602`)<br>[Ghi chép](interview/2A202603602-notes.md) · [Ghi âm](interview/2A202603602-recording.m4a) | Sinh viên (ẩn danh) | Phân tách ghi chú theo thiết bị và mức độ: cần nhanh thì ghi trên app Ghi chú điện thoại (như lịch học, có nhắc nhở); việc quan trọng hơn ghi trên Obsidian trên máy tính và phải tự mở ra xem. | Từng bị bỏ sót (*miss*) công việc dù đã ghi chú vì thi thoảng máy không hiện thông báo hoặc quên bật thông báo; ghi chú trên Obsidian (máy tính) không tự nhắc mà phải tự nhớ mở ra xem. |
| Nguyễn Trần Tú Trân (`2A202603603`)<br>[Ghi chép](interview/2A202603603-notes.md) · [Ghi âm](interview/2A202603603-recording.m4a) | Vũ Gia Linh (lớp H201) | Chỉ dùng app Ghi chú mặc định trên iPhone (không dùng laptop), mở xem lại ngay trong ngày. Khi không đọc ra chữ viết tắt thì cố suy luận lại theo hoàn cảnh lúc ghi. | Thường ghi tắt bộc phát (*"nghĩ tới đâu ghi tới đó"*) nên nhiều lần mở lại không hiểu chính mình đã viết gì, tốn công cố nhớ lại hoặc không dịch ra được. |

### 4.2. Các Insight chính kèm bằng chứng nguyên văn

1. **Với việc cần xử lý ngay trong ngày, người dùng đều chủ động mở lại ghi chú trên điện thoại chứ không bỏ quên như giả định ban đầu:** Cả hai người được hỏi đều chỉ dùng app Ghi chú mặc định trên điện thoại và tự nhớ mở ra xem trong cùng ngày khi cần làm việc đó.
   - *Bằng chứng nguyên văn (Linh — `2A202603603` phỏng vấn):* *"Thường thì nếu như mà mình ghi chú á thì hồi mình sẽ xem lại ngay tại vì đang cần cái việc đó nên là mình sẽ xem lại nói chung là trong ngày đó."*
   - *Bằng chứng nguyên văn (Đạt — `2A202603645` phỏng vấn):* *"Mình đến đấy mình chỉ xem những cái nốt này mình cần mua những cái gì, thì nó sẽ dễ hơn là mình chỉ tự nhẩm trong đầu."*
2. **Dù có mở lại ghi chú trong ngày, người dùng vẫn gặp rào cản vì thói quen ghi tắt vội vàng làm mất ngữ cảnh lúc đọc lại:** Tốc độ ghi nhanh theo dòng suy nghĩ khiến nội dung quá ngắn gọn/viết tắt, lúc mở ra không còn hiểu ý định ban đầu của chính mình.
   - *Bằng chứng nguyên văn (Linh — `2A202603603` phỏng vấn):* *"Có rất nhiều luôn. Tại mình ví dụ như ghi chú thì mình thường hay ghi tắt á. Nghĩ tới đâu thì ghi tới đó nên là lâu lâu mà mở ra thấy không biết là mình viết gì luôn."*
3. **Rắc rối "không nhớ đã lưu ở đâu" hoặc "bỏ sót việc" xuất hiện rõ khi ghi chú phân tán đa thiết bị (điện thoại – máy tính) và lệ thuộc vào thông báo nhắc nhở:** Khi lưu thông tin qua nhiều kênh/thiết bị, người dùng vừa dễ mất dấu nơi lưu lâu ngày (Đạt), vừa dễ bỏ sót việc nếu máy tính không tự nhắc hoặc điện thoại không hiện/quên bật thông báo (phỏng vấn của Ngọc).
   - *Bằng chứng nguyên văn (Đạt — `2A202603645` phỏng vấn):* *"không biết là mình lưu ở đâu, mình nốt nào, nốt bên điện thoại, máy tính hay là mình gửi cho ai, tin nhắn cho ai đấy... nếu mà hơi lâu quá thì không chắc được là mình đã ghi đâu."*
   - *Bằng chứng nguyên văn (Sinh viên ẩn danh — `2A202603602` phỏng vấn):* *"Trên điện thoại thì có nhắc nhở mình. Còn trên máy tính thì mình vẫn phải mở ra để xem."* · *"Cũng có tại vì thi thoảng máy mình nó cũng không thông báo với cả hoặc là mình quên không bật thông báo chẳng hạn. Mình sẽ bị miss."*

### 4.3. Đối chiếu với giả thuyết ban đầu

- **Được ủng hộ (làm rõ thêm nguyên nhân):** **Giả thuyết A** (khó khăn do ghi chú phi cấu trúc / phân tán) được ủng hộ qua các tình huống thực tế: (1) ghi tắt tự phát khiến mở ra không đọc hiểu lại được nội dung (Linh), (2) lưu rải rác qua nhiều kênh khiến lâu ngày không tìm lại được (Đạt), và (3) phân tách ghi chú giữa app điện thoại với Obsidian trên máy tính (phỏng vấn của Ngọc).
- **Có tín hiệu trái chiều (cần kiểm chứng thêm):** **Giả thuyết B** (ghi xong bỏ quên không mở lại / thiếu nhắc chủ động) không xảy ra ở Đạt và Linh với các việc ngắn hạn trong ngày trên điện thoại (họ tự mở lại xem); tuy nhiên ở lượt phỏng vấn của Ngọc, người dùng xác nhận từng bị *miss* việc đã ghi do điện thoại không thông báo hoặc quên bật thông báo, còn ghi chú trên máy tính (Obsidian) phải tự nhớ mở ra xem. Giả định "ai cũng dùng nhiều app trên máy tính" cũng không đúng với mọi người (Linh chỉ dùng iPhone Notes).
- **Chưa rõ:** Mức độ hậu quả thực tế khi không dịch được chữ viết tắt (Linh) hoặc khi bị *miss* việc do không có thông báo (phỏng vấn của Ngọc) nghiêm trọng tới đâu, và với các đầu việc kéo dài nhiều ngày có hạn chót thì người dùng đang theo dõi ở đâu.

### 4.4. Ẩn số còn lại

- Việc không đọc ra chữ viết tắt của chính mình gây hậu quả thực tế đến mức nào (chỉ mất vài phút cố nhớ lại hay từng làm sót/trễ việc thật)?
- Khi phát sinh các công việc có hạn chót kéo dài nhiều ngày (deadline bài tập, việc nhóm giao), người dùng ghi và theo dõi ở đâu?
- Các ảnh chụp nhanh slide bài giảng khi không kịp ghi chép sau đó có thực sự được mở ra xem lại hay bị trôi đi trong thư viện ảnh?

---

## 5. Reflection

### Mai Lâm Tấn Đạt — `2A202603645`

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   - Câu hỏi về lần sử dụng gần nhất để lưu công việc (*"Lần gần nhất bạn sử dụng để lưu lại là lưu cái gì? Khi có công việc cần làm lưu trong đó..."*) cùng câu hỏi đào tiếp (*"Có trường hợp nào dù đã note lại mà vẫn quên không?"*) đã giúp bạn Đạt kể ra hai câu chuyện thực tế: một là ở nhà soạn danh sách đồ cần mua ăn lẩu trên app Ghi chú điện thoại, chụp màn hình gửi bạn bè rồi đến chỗ mua mở ra đối chiếu; hai là từng lưu mật khẩu email nhưng để lâu ngày không nhớ đã lưu ở điện thoại, máy tính hay tin nhắn, phải mất công cài lại mật khẩu mới. Suốt cuộc trò chuyện mình giữ đúng nguyên tắc không nhắc tới AI hay làm lộ hướng giải pháp của Case 5.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   - Đầu bản ghi âm chưa có lời xin phép ghi âm rõ ràng trước khi vào câu hỏi đầu tiên.
   - Ngay sau câu 1 khi bạn được hỏi xác nhận *"có 1–2 lần trong 7 ngày qua"*, mình chưa hỏi đào ngay vào lần cụ thể đó mà lại chuyển sang hỏi thói quen chung (*"thường ghi bằng cách nào"*) và đặt tình huống giả định (*"khi đang bận... thì bạn sẽ làm gì?"*).
   - Một vài chỗ mình còn lỡ gợi hướng hoặc tự kết luận hộ người trả lời, như gợi bối cảnh hội trường rồi tự nói tiếp *"chụp ảnh lại rồi sẽ về xem lại"*, hỏi câu đóng chọn tên ứng dụng (*"Sticky note hay là ghi chú?"*), và gợi sẵn ý ở câu hỏi hậu quả cuối buổi (*"nó chỉ mất thời gian thôi hay là..."*).
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   - Bổ sung lời mở đầu xin phép ghi âm rõ ràng; ngay sau câu sàng lọc 7 ngày thì nối thẳng vào *"kể mình nghe về lần gần nhất đó"* thay vì hỏi chữ *"thường"* hay câu giả định *"sẽ làm gì"*; đổi các câu hỏi đóng sang câu mở trung tính, không mớm sẵn đáp án về hậu quả để người dùng tự kể; đồng thời thêm ý hỏi làm rõ xem nội dung ghi chú là việc cần làm có hạn chót hay thông tin cất giữ lâu ngày.

### Phạm Thị Hồng Ngọc — `2A202603602`

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   - Câu hỏi về lần ghi chú gần nhất (*"Lần gần đây nhất mà bạn ghi chú là cho những việc gì và bạn ghi chú bằng công cụ gì?"*) và câu hỏi về cơ chế nhắc nhở (*"ứng dụng mà bạn dùng để ghi chú đấy thì nó có thông báo nhắc nhở bạn luôn không hay là bạn phải tự nhớ để mở ra để xem thực hiện?"*) đã giúp khai thác rõ cách người dùng tách ghi chú theo thiết bị (ghi nhanh lịch học trên app điện thoại, việc quan trọng hơn ghi trên Obsidian ở máy tính) và việc từng bị bỏ sót (*miss*) do máy không báo hoặc quên bật thông báo. Xuyên suốt buổi phỏng vấn giữ đúng nguyên tắc không nhắc đến AI hay làm lộ solution Case 5.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   - Thời lượng phỏng vấn còn ngắn (~1 phút), trong bản ghi chưa có phần giới thiệu/xin phép ghi âm (consent) rõ ràng ngay đầu cuộc trò chuyện và chưa ghi nhận thông tin/bối cảnh cụ thể của người được hỏi.
   - Một số câu hỏi còn ở dạng đóng có/không (*"có thường hay ghi chú... không hay là tự nhớ"*, *"có bị miss các thứ không?"*) thay vì yêu cầu kể lại từng bước của một tình huống cụ thể trong 7 ngày gần nhất.
   - Khi người dùng nhắc tới hai tín hiệu quan trọng là dùng **Obsidian trên máy tính** (phải tự mở ra xem) và từng **bị miss việc**, mình kết thúc hơi sớm mà chưa đặt câu hỏi đào sâu (probe) xem lần bị miss gần nhất là việc gì và gây hậu quả cụ thể ra sao.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   - Chốt lại bước mở đầu luôn giới thiệu rõ mục đích và xin consent ghi âm trước khi vào câu hỏi, neo chặt vào *"một lần gần nhất trong 7 ngày qua"* thay vì hỏi thói quen chung chung, và bổ sung sẵn các câu probe theo sau khi người dùng nói *"bị miss"* hoặc *"phải tự mở ra xem"* để đào sâu hậu quả thật và cách họ xoay xở sau đó.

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
| Mai Lâm Tấn Đạt (`2A202603645`) *(Antigravity)* | Hỗ trợ tổng hợp bài làm nhóm ở Chặng 1 và Chặng 2, sắp xếp lại ghi chép phỏng vấn từ bản thô sang [2A202603645-notes.md](interview/2A202603645-notes.md), và hợp nhất nội dung các thành viên vào [README.md](README.md). | Ở bản nháp đầu cho mục 2 của README và file `2A202603645-notes.md`, AI bê nguyên nhiều bảng biểu dài dòng, dùng từ ngữ khuôn mẫu và tự sinh thêm nhiều mục đánh giá thừa không nằm trong yêu cầu khiến nội dung rối, khó theo dõi. | Trực tiếp rà soát và yêu cầu cắt bỏ các phần dư thừa, viết gọn lại mục 2 bằng ngôn ngữ đời thường dễ hiểu, và rút gọn file ghi chép phỏng vấn chỉ giữ đúng phần hỏi – đáp thực tế cùng bảng Interview Record khớp với file ghi âm gốc. |
| Phạm Thị Hồng Ngọc (`2A202603602`) *(Antigravity)* | Chuyển bản ghi âm `2A202603602-recording.m4a` thành bản bóc băng nguyên văn [2A202603602-transcript.md](interview/2A202603602-transcript.md), rút gọn từ/câu thừa thành [2A202603602-notes.md](interview/2A202603602-notes.md), hỗ trợ tổng hợp bằng chứng vào mục 4–5 của README và thao tác đẩy bài lên nhánh `ngoc`. | AI từng tự động tạo luôn file notes cho thành viên khác (`2A202603645-notes.md`) dù chỉ yêu cầu làm phần của Ngọc; với bản ghi ngắn ~1 phút, AI dễ khái quát hóa mạnh cho Giả thuyết B nếu không kiểm soát. | Yêu cầu bỏ file notes tự tạo cho thành viên khác để giữ đúng phần việc của từng người; tự kiểm tra lại transcript/notes so với ghi âm gốc và điều chỉnh phần đối chiếu giả thuyết về mức thận trọng (ghi nhận tín hiệu trái chiều, chưa kết luận vội). |
