# Lab Ngày 17 — Nhóm NTD

> **Kho lưu trữ bài thực hành Ngày 17 (K5 - Track 1)**  
> Danh sách chi tiết thành viên và thông tin nhóm xem tại [TEAM.md](TEAM.md).

---

## 1. Case đã chọn

- **Case lựa chọn:** **Case 5 — Ghi chú: Gom việc từ ghi chú**
- **Solution directive (nguyên văn):**
  > Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: (1) tìm những câu có dạng việc cần làm; (2) đoán hạn chót nếu ghi chú có nhắc ngày giờ; (3) gom thành danh sách việc cần làm, xếp theo hạn; (4) đặt nhắc việc cho từng mục.
- **Đối tượng phù hợp để phỏng vấn:** Người dùng cá nhân (sinh viên, người đi làm) trong **7 ngày gần đây** đã ghi nhanh một việc cần làm (bằng chữ, ảnh chụp, giấy note hoặc tin nhắn tự gửi) rồi sau đó phải tìm hoặc rà soát lại.
- **Thành viên nhóm NTD** *(chi tiết tại [TEAM.md](TEAM.md))*:

| STT | Họ tên | Mã học viên (MSSV) |
| --: | :--- | :--- |
| 1 | Mai Lâm Tấn Đạt | `2A202603645` |
| 2 | Phạm Thị Hồng Ngọc | `2A202603602` |
| 3 | Nguyễn Trần Tú Trân | `2A202603603` |

---

## 2. Problem Hypothesis Brief (Kết quả Chặng 1)

> **Bản gốc chi tiết:** [data/chang1_tong_hop_nhom.md](data/chang1_tong_hop_nhom.md)  
> **Lưu ý:** Mọi nội dung dưới đây đều là **giả thuyết (hypothesis)** được tổng hợp từ điểm chung của 3 bản phân tích độc lập trong nhóm, chưa phải sự thật hiển nhiên (fact) về người dùng.  
> **Chuỗi suy luận:** `Solution → Change → Actor → Situation & Job → Pain → Evidence`

### 2.1. Solution — Gỡ solution khỏi hình thức cụ thể

| Thành phần | Mô tả trong directive | Bản chất (Hình thức hay Nhu cầu?) |
| :--- | :--- | :--- |
| **Trigger** | Mỗi tối, tự chạy | Thời điểm và cơ chế triển khai (chưa chắc phù hợp với mọi người dùng) |
| **Input** | Ghi chú chữ, ảnh chụp, tin nhắn thoại trong ngày | Các hình thức ghi nhận nhanh khi đang bận |
| **AI action** | Nhận ra việc cần làm và đoán hạn | Công nghệ xử lý, không phải bản thân nhu cầu của người dùng |
| **Output** | Danh sách việc có hạn, kèm nhắc việc | Hình thức hiển thị kết quả và tên tính năng cụ thể |
| **User control** | Người dùng sửa, xoá hoặc bỏ nhắc từng mục | Cơ chế giữ quyền kiểm soát cho người dùng khi hệ thống đoán sai |

- **Capability trung tính:**
  > Giúp chuyển hóa các thông tin/việc cần làm được ghi nhanh, rời rạc và phi cấu trúc trong ngày (dù ở dạng chữ, hình ảnh hay giọng nói) thành các đầu việc rõ ràng theo mốc thời gian và được nhắc đúng lúc — để công việc **không bị thất lạc hay bỏ sót** mà người dùng không phải tự nhớ, tự lục tìm hay tự chép sang nơi khác.
- **Nhận định chung của nhóm:** Cách triển khai *"AI tự quét mỗi tối trong app ghi chú"* chỉ là một phương án cụ thể, không phải cách duy nhất để tạo ra capability này.

### 2.2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

```text
Ghi nhanh việc phát sinh  ──▶  Hệ thống gom thành danh sách có hạn & đặt nhắc (Output)
  ──▶  Người dùng mở rà soát, bật & phản hồi thông báo nhắc việc (Hành vi thay đổi)
  ──▶  Hoàn thành đúng hạn, giảm quên/sót việc mà không tốn công lục tìm (Outcome)
```

| # | Mắt xích thay đổi kỳ vọng | Phân loại | Giả định ngầm / Điểm gãy tiềm ẩn |
| :---: | :--- | :--- | :--- |
| **1** | Hệ thống nhận diện đúng các câu mang tính "việc cần làm" từ ghi chú chữ, ảnh, thoại. | Output (team tạo ra) | AI nhận diện nhầm ghi chú thông thường thành việc, hoặc bỏ sót đầu việc thật. |
| **2** | Hệ thống đoán đúng hạn chót và thiết lập thông báo nhắc đúng thời điểm. | Output (team tạo ra) | Ghi chú không ghi rõ giờ/ngày khiến hạn bị đoán sai; thông báo sai lúc gây phiền nhiễu. |
| **3** | Người dùng tin tưởng kết quả gom việc, chủ động mở danh sách kiểm tra/đánh dấu và chú ý phản hồi thông báo trên thiết bị. | Hành vi (user phải thay đổi) | Người dùng không có thói quen mở app vào buổi tối, tắt thông báo, hoặc không tin nên vẫn phải tự kiểm tra lại ghi chú gốc. |
| **4** | Người dùng xử lý công việc đúng hạn, tiết kiệm công sức tổng hợp và giảm tỷ lệ bỏ sót task. | Outcome (team chỉ ảnh hưởng) | Nếu người dùng không thay đổi hành vi ở mắt xích 3, hoặc trễ việc vì lý do ngoài ghi chú, outcome sẽ không xảy ra. |

### 2.3. Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| **Người dùng cá nhân ghi chú nhanh** *(sinh viên, nhân viên đi làm — Actor chính)* | Ghi vội việc phát sinh bằng chữ, ảnh chụp, giọng nói, giấy note hoặc tin nhắn tự gửi khi đang bận/làm việc; sau đó tự nhớ hoặc lục tìm lại. | Ghi chú phân tán, phi cấu trúc, lẫn với nội dung khác; tốn thời gian rà soát; dễ quên mở lại dẫn đến bỏ sót việc hoặc trễ deadline. | Không phải tự nhớ hay lục tìm thủ công; có danh sách việc rõ ràng kèm nhắc nhở đúng hạn. |
| **Người liên quan đến công việc** *(đồng nghiệp, thành viên nhóm, quản lý, giảng viên)* | Giao việc, phối hợp hoặc chờ kết quả công việc được đề cập trong ghi chú của người dùng chính. | Công việc chung bị trễ hạn, gián đoạn tiến độ, phải tốn công nhắc lại nhiều lần. | Nhận kết quả/phản hồi đúng hẹn, tiến độ phối hợp trôi chảy hơn. |
| **Nền tảng / Nhà phát triển ứng dụng ghi chú** | Cung cấp nơi lưu trữ ghi chú và vận hành cơ chế quét, gom việc, gửi thông báo. | Ghi chú tồn đọng thành "kho rác" khiến người dùng chuyển sang ứng dụng quản lý task khác; hoặc AI trích xuất sai gây khó chịu. | Tăng mức độ gắn bó (retention) và tần suất mở ứng dụng hàng ngày của người dùng. |

- **Actor nhóm chọn để điều tra trước:** **Người dùng cá nhân ghi chú nhanh** (cụ thể là sinh viên / nhân viên đi làm trong 7 ngày gần đây có ghi lại việc cần làm rồi phải tìm hoặc rà soát lại).
- **Lý do chọn:** Đây là nhóm trực tiếp thực hiện hành vi ghi chú, trực tiếp chịu nỗi đau (tốn công tìm lại / quên việc / trễ deadline), đồng thời là người buộc phải thay đổi hành vi để tạo ra outcome. Các actor còn lại chỉ chịu tác động hoặc hưởng lợi gián tiếp. Ngoài ra, nhóm đối tượng này dễ tiếp cận ngay để phỏng vấn câu chuyện thực tế mới diễn ra.

### 2.4. Situation & Job — User đang cố làm gì trong tình huống nào?

| Bước | Nội dung |
| :--- | :--- |
| **Tình huống bắt đầu** | Đang bận rộn hoặc bị công việc khác chen ngang/ngắt quãng (đang học, họp, làm việc trên máy tính, di chuyển) thì nảy ra hoặc được giao đầu việc mới. |
| **Việc muốn hoàn thành** | Ghi giữ lại thật nhanh để không quên ngay lúc đó, và sau đó theo dõi để hoàn thành công việc đúng hạn. |
| **Cách làm hiện tại** | Ghi vội bằng công cụ tiện tay nhất (app ghi chú điện thoại/máy tính, chụp ảnh màn hình, tin nhắn tự gửi, viết giấy note, đặt báo thức), rồi về sau tự nhớ và rà soát lại. |
| **Điểm bắt đầu vướng mắc** | Đến lúc cần làm hoặc kiểm tra lại thì ghi chú nằm rải rác nhiều nơi/định dạng, thiếu cấu trúc thời gian, lẫn với ghi chú khác hoặc quên không mở lại nơi đã ghi. |

- **Mô tả Situation & Job:**
  > Khi **đang bận hoặc bị ngắt quãng bởi nhiều việc phát sinh**, **người dùng cá nhân** đang cố **ghi giữ lại nhanh các đầu việc cần làm để sau đó thực hiện đúng hạn mà không bị bỏ sót** bằng cách **ghi vội vào ứng dụng ghi chú, chụp ảnh, nhắn tin tự gửi hoặc viết ra giấy note, rồi về sau tự nhớ và lục tìm lại**.
- **JTBD Hypothesis:**
  > Khi **tôi đang bận rộn, bị ngắt quãng và có nhiều công việc phát sinh**, tôi muốn **ghi nhận thật nhanh mà vẫn tổng hợp, tìm lại và được nhắc nhở rõ ràng đúng lúc**, để có thể **hoàn thành các đầu việc đúng hạn mà không lo bỏ sót hay tốn công lục tìm lại**.

### 2.5. Pain — Hai cách giải thích cạnh tranh

| Giả thuyết | Nội dung theo mẫu chuẩn | Hàm ý đối với giải pháp |
| :--- | :--- | :--- |
| **Pain Hypothesis A**<br>*(Rào cản tìm lại & thiếu cấu trúc)* | Khi **ghi nhanh các việc phát sinh ở nhiều dạng/nơi khác nhau rồi quay lại rà soát để thực hiện**, **người dùng cá nhân** gặp khó khăn trong việc **tìm lại và tổng hợp rõ các đầu việc cần làm** vì **ghi chú bị lưu phân tán, phi cấu trúc (thiếu mốc hạn chót rõ ràng, nằm lẫn lộn với các ghi chú thông thường)**, dẫn đến **tốn thời gian và công sức đọc lọc/sắp xếp lại thủ công, dễ bỏ sót việc hoặc trễ hạn**. | Việc gom nhóm, bóc tách cấu trúc đầu việc và gắn hạn chót là điểm gỡ nút thắt chính. |
| **Pain Hypothesis B**<br>*(Đứt gãy hành vi mở lại ghi chú)* | Khi **ghi nhanh một việc cần làm để tạm yên tâm ngay lúc đang bận**, **người dùng cá nhân** gặp khó khăn trong việc **nhớ và hoàn thành đầu việc đó đúng hạn** vì **họ không có thói quen chủ động mở lại ghi chú để rà soát (ghi chú chỉ để "ghi cho khỏi quên", hoặc họ theo dõi việc ở công cụ khác và thiếu cơ chế nhắc chủ động)**, dẫn đến **việc đã ghi nhưng bị bỏ quên hoàn toàn, chỉ nhớ ra khi có người nhắc hoặc khi đã sát/quá hạn**. | Chỉ gom thành danh sách thụ động trong app ghi chú là chưa đủ; cần cơ chế nhắc chủ động hoặc đẩy sang công cụ người dùng thực sự mở hàng ngày. |

- **Lựa chọn ưu tiên điều tra:** Kiểm tra **song song cả A và B**.
- **Lý do:** Dùng sự kiện sàng lọc *"trong 7 ngày qua đã ghi việc cần làm rồi phải tìm lại"* để mở đầu câu chuyện cụ thể (kiểm chứng trực tiếp **A**), đồng thời đào sâu vào thói quen mở lại ghi chú, các lần ghi xong vẫn quên và công cụ thay thế (kiểm chứng **B**). Điều này giúp nhóm xác định đúng nguyên nhân gốc rễ trước khi nghĩ đến giải pháp.

### 2.6. Evidence — Điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn (Support) | Evidence làm nhóm nghi ngờ hoặc bác bỏ (Refute) |
| :--- | :--- | :--- |
| **Situation có thật** | Người dùng kể lại được cụ thể 1–2 sự kiện trong **7 ngày gần đây** phải ghi vội việc phát sinh rồi sau đó tìm/rà soát lại với trình tự rõ ràng. | Không nhớ được sự kiện cụ thể nào, chỉ nói chung chung "đôi khi có"; hoặc chỉ dùng cố định 1 công cụ quản lý task chuẩn chỉnh, không ghi nháp rời rạc. |
| **Pain có ý nghĩa** | Tốn thời gian/công sức lục tìm hoặc sắp xếp lại; cảm thấy phiền toái, bực bội, lo lắng hoặc mất tập trung vì ghi chú lộn xộn. | Tìm lại rất nhanh (chỉ mất vài giây), thấy cách ghi chú hiện tại hoàn toàn ổn, không gây phiền hà gì. |
| **Workaround tồn tại** | Đã chủ động dùng các cách tự xoay xở tốn công sức: tự nhắn tin cho chính mình, chụp màn hình, dán giấy note, gắn sao/ghim, đặt báo thức, hoặc chép tay sang lịch/to-do app. | Chưa từng thử bất kỳ biện pháp khắc phục nào, hoặc đã có thói quen dọn ghi chú cuối ngày rất nhẹ nhàng (1–2 phút). |
| **Consequence tồn tại** | Thực sự từng quên đầu việc, trễ deadline, sót thông tin hoặc ảnh hưởng người khác do không tìm lại / không mở lại ghi chú kịp lúc. | Chưa bao giờ quên việc quan trọng hay trễ hạn từ các ghi chú nhanh; hậu quả thực tế không đáng kể. |
| **Pattern có lặp** | Tình trạng xảy ra lặp lại thường xuyên (ít nhất 1–2 lần/tuần hoặc nhiều lần trong tháng) trên nhiều dạng ghi chú. | Chỉ là sự cố hy hữu một lần duy nhất, vài tháng mới gặp. |

### 2.7. Chốt Problem Hypothesis và Solution Parking Lot

- **Problem Hypothesis nhóm mang sang Chặng 2:**
  > Khi đang bận hoặc bị ngắt quãng và phải ghi nhanh các công việc phát sinh (bằng chữ, ảnh chụp, giọng nói hoặc giấy note), người dùng cá nhân gặp khó khăn trong việc tìm lại, tổng hợp và theo dõi các đầu việc cần làm vì ghi chú lưu rải rác, thiếu cấu trúc thời gian/hạn chót *(Giả thuyết A)* và/hoặc họ thiếu thói quen chủ động mở lại ghi chú để rà soát *(Giả thuyết B)*, dẫn đến mất thời gian lục tìm, bỏ sót việc quan trọng hoặc trễ deadline.

| Hạng mục | Nội dung thống nhất |
| :--- | :--- |
| **Điều gì phải đúng để giả thuyết đứng vững?** | 1. Người dùng thực sự có thói quen ghi nhanh việc phát sinh ở dạng phi cấu trúc / phân tán thay vì nhập ngay vào một công cụ quản lý task chuẩn.<br>2. Việc tìm lại, tổng hợp ghi chú tốn công sức đáng kể hoặc người dùng thường xuyên quên mở lại nơi đã ghi.<br>3. Vấn đề lặp lại thường xuyên và gây hậu quả thật (trễ hạn, bỏ sót việc, phải tốn sức dùng workaround thủ công). |
| **Điều gì sẽ khiến nhóm sửa hoặc bác bỏ giả thuyết?** | 1. Người dùng đã có công cụ/thói quen quản lý task tập trung hiệu quả và tìm lại ghi chú rất dễ dàng, không tốn thời gian.<br>2. Chưa từng xảy ra hậu quả quên việc hay trễ hạn đáng kể từ việc ghi chú nhanh.<br>3. Người dùng hoàn toàn không mở lại app ghi chú mà quản lý việc ở nơi khác (lịch, chat, người khác nhắc), hoặc cảm thấy thông báo nhắc việc tự động gây phiền nhiễu hơn là hữu ích → cần thu hẹp hoặc đổi hẳn Problem Hypothesis. |

- **Solution Parking Lot:**

| # | Hướng giải quyết có thể có | Phân loại |
| :---: | :--- | :---: |
| **1** | Tự động quét ghi chú mỗi tối bằng AI, trích xuất việc cần làm, đoán hạn chót và đặt nhắc việc *(solution directive gốc)*. | AI |
| **2** | Cho phép đánh dấu / gắn nhãn nhanh "việc cần làm" hoặc điền mẫu ngắn (việc + hạn) ngay lúc tạo ghi chú để ứng dụng tự gom vào một danh sách chung. | Không dùng AI |
| **3** | Bảng tổng hợp theo ngày, bộ lọc theo loại ghi chú hoặc Widget màn hình chính hiển thị nổi các ghi chú chưa hoàn thành / nhắc mở lại ghi chú cũ chưa xem. | Không dùng AI |
| **4** | Chuyển nhanh ghi chú thành sự kiện trên Lịch hoặc gửi bản tổng hợp định kỳ vào khung chat cá nhân — nơi người dùng đã có thói quen mở xem mỗi ngày. | Có thể dùng AI hoặc Không dùng AI |
| **5** | Công cụ bóc tách theo yêu cầu (On-demand): khi cần, người dùng chọn ảnh chụp giấy note hoặc đoạn ghi chú hỗn độn để AI/OCR tách thành danh sách đầu việc ngay lập tức kèm gợi ý nhãn. | AI |

---

## 3. Conversation Guide

<!-- Để trống: Bổ sung bản Conversation Guide nhóm đã dùng để phỏng vấn -->

---

## 4. Insight Summary

### 4.1. Bảng gom Insight

<!-- Để trống: Bổ sung bảng gom insight sau phỏng vấn -->

### 4.2. Các Insight chính (1–3 insight kèm bằng chứng nguyên văn)

<!-- Để trống -->

### 4.3. Đối chiếu với giả thuyết ban đầu (Ủng hộ / Bác bỏ / Chưa rõ)

<!-- Để trống -->

### 4.4. Ẩn số còn lại

<!-- Để trống -->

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
