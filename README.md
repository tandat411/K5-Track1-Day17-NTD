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
| Mai Lâm Tấn Đạt (`2A202603645`)<br>[Xem ghi chép](interview/2A202603645-notes.md) | Đạt | Dùng app Ghi chú điện thoại soạn đồ cần mua rồi chụp màn hình gửi bạn bè; chụp ảnh slide khi giảng nhanh; lưu mật khẩu vào note hoặc tin nhắn. | Việc ngắn hạn trong ngày tự nhớ mở ra xem, không quên. Nội dung lưu lâu ngày (mật khẩu email) thì quên đã lưu ở đâu (điện thoại, máy tính hay tin nhắn), mất thời gian tạo lại mật khẩu. |
| Phạm Thị Hồng Ngọc (`2A202603602`) | | | |
| Nguyễn Trần Tú Trân (`2A202603603`) | | | |

### 4.2. Các Insight bước đầu kèm bằng chứng nguyên văn

1. **Với việc ngắn hạn diễn ra ngay trong ngày, hành động tự soạn ghi chú đã đủ giúp người dùng nhớ mở lại mà không cần thông báo nhắc nhở:** Khi chuẩn bị cho một việc cụ thể sắp làm (như đi mua đồ ăn tối), người dùng chủ động mở lại note đúng thời điểm đến nơi mua.
   - *Bằng chứng nguyên văn (Đạt):* *"Mình nốt là để mình không quên nữa... mình đã nghĩ đầy đủ sẵn sàng ở nhà rồi. Mình đến đấy mình chỉ xem những cái nốt này mình cần mua những cái gì, thì nó sẽ dễ hơn là mình chỉ tự nhẩm trong đầu."*
2. **Rắc rối "không nhớ đã lưu ở đâu" xảy ra rõ ở thông tin cất giữ lâu ngày bị phân tán nhiều nơi, hơn là ở việc cần làm hàng ngày:** Khi lưu thông tin qua điện thoại, máy tính và tin nhắn mà lâu ngày mới dùng tới, người dùng mất dấu nơi lưu và phải tốn công làm lại từ đầu.
   - *Bằng chứng nguyên văn (Đạt):* *"không biết là mình lưu ở đâu, mình nốt nào, nốt bên điện thoại, máy tính hay là mình gửi cho ai, tin nhắn cho ai đấy... nếu mà hơi lâu quá thì không chắc được là mình đã ghi đâu."*

### 4.3. Đối chiếu với giả thuyết ban đầu

- **Được ủng hộ (một phần):** Tình trạng lưu phân tán qua nhiều kênh (note điện thoại, máy tính, tin nhắn) dẫn đến không tìm lại được và mất thời gian xử lý là có thật (khớp một phần **Giả thuyết A**), nhưng hiện mới xuất hiện ở nhóm thông tin tra cứu lâu ngày (mật khẩu).
- **Bị bác bỏ (một phần):** **Giả thuyết B** (ghi xong quên không mở lại) không xảy ra với các việc ngắn hạn gắn liền hoạt động sắp làm trong ngày — người dùng vẫn tự nhớ mở ra xem mà không cần nhắc tự động.
- **Chưa rõ:** Với các đầu việc học tập hoặc công việc có hạn chót đan xen trong tuần, người dùng thực sự gặp lỗi quên mở ghi chú hay họ đang quản lý ở một công cụ khác *(cần đối chiếu thêm từ 2 lượt phỏng vấn còn lại của nhóm)*.

### 4.4. Ẩn số còn lại

- Khi phát sinh các công việc có hạn chót rõ ràng (deadline bài tập, việc nhóm giao), người dùng ghi và theo dõi ở đâu nếu không để trong app Ghi chú?
- Các ảnh chụp nhanh slide bài giảng khi không kịp ghi chép sau đó có thực sự được mở ra xem lại hay bị trôi đi trong thư viện ảnh?

---

## 5. Reflection

<!-- Mỗi thành viên viết 3 câu ở Chặng 4 -->

### Mai Lâm Tấn Đạt — `2A202603645`

<!-- Để trống -->

### Phạm Thị Hồng Ngọc — `2A202603602`

<!-- Để trống -->

### Nguyễn Trần Tú Trân — `2A202603603`

<!-- Để trống -->

---

## 6. AI Support Log

<!-- Ghi nhận AI đã giúp gì, ai dùng, có điểm nào sai/hời hợt và nhóm đã tự sửa thế nào -->

| Ai dùng | AI đã giúp gì | Điểm sai / hời hợt của AI | Nhóm đã tự sửa thế nào |
| :--- | :--- | :--- | :--- |
| | | | |
