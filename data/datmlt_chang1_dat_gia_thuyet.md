# Lab ngày 17 · Chặng 1 — Đặt giả thuyết (60 phút)

> **Mục tiêu:** mở lại toàn bộ logic đang bị nén trong solution directive và biến nó thành một giả thuyết đủ cụ thể để evidence có thể làm thay đổi.
>
> **Lưu ý:** mọi nội dung dưới đây là **hypothesis**, chưa phải fact về user.

**Chuỗi suy luận:** `Solution → Change → Actor → Situation & Job → Pain → Evidence`

| Thông tin | Nội dung |
|---|---|
| Case đã chọn | Case 5 — Ghi chú: Gom việc từ ghi chú |
| Nhóm | _(điền tên nhóm / thành viên)_ |
| Người phỏng vấn phù hợp | Trong 7 ngày gần đây đã ghi lại một việc cần làm (ghi chú, ảnh chụp hoặc tin nhắn tự gửi) rồi sau đó phải tìm lại |

---

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

### Solution directive (nguyên văn)

> Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: (1) tìm những câu có dạng việc cần làm; (2) đoán hạn chót nếu ghi chú có nhắc ngày giờ; (3) gom thành danh sách việc cần làm, xếp theo hạn; (4) đặt nhắc việc cho từng mục.

| Thành phần | Mô tả |
|---|---|
| Trigger | Mỗi tối, tự chạy |
| Input | Ghi chú chữ, ảnh chụp, tin nhắn thoại trong ngày |
| AI action | Nhận ra việc cần làm và đoán hạn |
| Output | Danh sách việc có hạn, kèm nhắc việc |
| User control | Người dùng sửa, xoá hoặc bỏ nhắc từng mục |

### Phân tích: đâu là hình thức, đâu là capability

| Thành phần trong directive | Loại | Nhận xét |
|---|---|---|
| "Trong app ghi chú" | Bối cảnh / giao diện | Là nơi đang diễn ra, chưa chắc là nơi duy nhất cần giải quyết |
| "Chữ, ảnh chụp, tin nhắn thoại" | Hình thức input | Là cách user ghi nhanh, có thể thay đổi |
| "Mỗi tối, AI đọc" | Công nghệ + thời điểm triển khai | Chỉ là một cách triển khai; thời điểm "mỗi tối" có thể không phù hợp |
| "Tìm câu dạng việc cần làm, đoán hạn" | AI action | Là cách triển khai, không phải nhu cầu |
| "Danh sách xếp theo hạn, đặt nhắc việc" | Output cụ thể / tên feature | Là hình thức của kết quả |
| "Sửa, xoá, bỏ nhắc từng mục" | Cơ chế kiểm soát | Giữ quyền quyết định của user |

### Capability trung tính

> Giúp một việc cần làm đã được ghi nhanh ở bất kỳ dạng nào **không bị thất lạc**, và được **nhắc đúng lúc** mà người dùng không phải tự nhớ, tự lục lại hay tự chép sang nơi khác.

**Nhóm có đang mặc định cách triển khai được giao là cách duy nhất không?** Có thể. Giải pháp "AI quét mỗi tối" chỉ là một trong nhiều cách (xem Solution Parking Lot).

---

## 2. Change — Chuỗi thay đổi được kỳ vọng

**Solution → AI gom việc từ ghi chú → User biết việc nào đang chờ và hạn nào → User mở danh sách / phản hồi nhắc việc → User làm việc đúng hạn, không phải tìm lại → Outcome: ít việc bị quên hoặc trễ**

### Các thay đổi được kỳ vọng

| # | Mắt xích | Loại | Rủi ro / giả định ngầm |
|---|---|---|---|
| 1 | AI nhận ra đúng việc cần làm trong ghi chú chữ, ảnh, thoại | Output (team tạo ra) | AI nhận nhầm hoặc bỏ sót việc |
| 2 | AI đoán đúng hạn chót và đặt nhắc đúng thời điểm | Output (team tạo ra) | Hạn bị đoán sai; nhắc sai giờ gây phiền |
| 3 | User tin và mở danh sách, hoặc phản hồi nhắc việc | Hành vi (user phải đổi) | User không mở hoặc tắt nhắc |
| 4 | User làm việc đúng hạn mà không cần tìm lại ghi chú | Outcome (team chỉ ảnh hưởng) | Việc vẫn trễ vì lý do khác |

**Nếu user không thay đổi hành vi, solution còn tạo được outcome không?** Rất hạn chế. Nếu user không mở danh sách, không phản hồi nhắc việc và không chỉnh các mục AI đoán sai, outcome gần như không xảy ra.

---

## 3. Actor — Các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Người ghi chú nhanh** (người dùng chính) | Ghi chữ, ảnh, thoại khi đang bận; sau đó phải nhớ hoặc lục lại | Việc bị chìm trong ghi chú; mất thời gian tìm lại; quên hoặc trễ hạn | Không phải tự nhớ và tự lục lại; có nhắc đúng hạn |
| **Người giao việc / liên quan** (đồng nghiệp, giảng viên, người thân) | Chờ người kia hoàn thành việc | Việc bị trễ, phải nhắc lại | Việc được hoàn thành đúng hạn hơn |
| **Nhà phát triển app ghi chú** | Muốn user giữ thói quen dùng app | Ghi chú tồn đọng, user chuyển sang to-do app khác | Tăng mức độ gắn bó với app |

**Actor nhóm chọn để điều tra trước:** Người ghi chú nhanh (người dùng chính), cụ thể là người trong 7 ngày gần đây đã ghi một việc cần làm rồi phải tìm lại.

**Vì sao chọn nhánh này thay vì actor khác:** Họ vừa là người trực tiếp dùng solution, vừa là người trải nghiệm pain và phải thay đổi hành vi để outcome xảy ra. Họ cũng đủ gần sự kiện để kể lại được chi tiết. Các actor còn lại chỉ chịu hậu quả gián tiếp hoặc hưởng lợi gián tiếp.

---

## 4. Situation & Job

### Dòng tình huống

| Bước | Nội dung |
|---|---|
| Tình huống bắt đầu | Đang bận (họp, di chuyển, đang học) thì nghĩ ra hoặc nhận được một việc cần làm |
| User muốn hoàn thành việc gì | Ghi lại thật nhanh để không quên, rồi sau đó làm việc đó đúng hạn |
| Hiện tại họ làm như thế nào | Ghi chú nhanh bằng chữ, ảnh chụp hoặc tin nhắn tự gửi; về sau tự nhớ rồi lục lại |
| Điểm bắt đầu gặp vướng mắc | Đến lúc cần làm thì không nhớ đã ghi ở đâu, dưới dạng nào, phải lục lại nhiều nơi |

### Mô tả Situation & Job

> Khi **đang bận và nảy ra hoặc nhận được một việc cần làm**, **người dùng** đang cố **giữ lại việc đó để làm sau đúng hạn** bằng cách **ghi nhanh vào ghi chú, ảnh chụp hoặc tin nhắn tự gửi, rồi tự nhớ và lục lại khi cần**.

### JTBD Hypothesis

> Khi **tôi đang bận và có một việc cần làm xuất hiện**, tôi muốn **ghi lại nhanh mà chắc chắn sẽ nhớ và tìm lại được đúng lúc**, để có thể **làm việc đó đúng hạn mà không phải lo sót**.

_Job vẫn tồn tại khi bỏ AI và feature khỏi bối cảnh: người ta vẫn cần giữ và làm một việc đúng hạn._

---

## 5. Pain — Các cách giải thích cạnh tranh

### Pain Hypothesis A — Khó tìm lại

> Khi **ghi nhanh một việc bằng chữ, ảnh hoặc thoại rồi sau đó cần làm**, **người dùng** gặp khó khăn trong việc **tìm lại và làm việc đó đúng hạn** vì **ghi chú nằm lẫn với nhiều nội dung khác, ở nhiều dạng khác nhau, không có cấu trúc việc cần làm**, dẫn đến **mất thời gian tìm lại, bỏ sót hoặc trễ hạn**.

### Pain Hypothesis B — Ghi chú không phải nơi quản lý việc (cạnh tranh)

> Khi **ghi nhanh một việc để yên tâm đã ghi**, **người dùng** gặp khó khăn trong việc **thực hiện việc đó đúng hạn** vì **họ không có thói quen mở lại ghi chú để xem việc cần làm, hoặc đã có công cụ khác (lịch, to-do app) nên ghi chú chỉ để "ghi cho khỏi quên"**, dẫn đến **việc bị bỏ quên dù đã ghi, và chỉ nhớ lại khi đã gần hoặc đã quá hạn**.

### So sánh hai giả thuyết

| Tiêu chí | Giả thuyết A | Giả thuyết B |
|---|---|---|
| Barrier chính | Khó tìm lại vì ghi chú lộn xộn | Thiếu thói quen mở lại; ghi chú không phải nơi quản lý việc |
| Hàm ý cho solution | Gom và tổ chức lại có thể giúp | Gom danh sách chưa chắc đủ; cần nhắc chủ động hoặc đẩy sang công cụ user đã dùng |
| Dấu hiệu ủng hộ | User kể đã mở ghi chú và lục mất thời gian | User kể không mở ghi chú, chỉ nhớ khi bị người khác nhắc |
| Dấu hiệu bác bỏ | User tìm lại dễ dàng hoặc đã có nơi quản lý việc | User thực sự có mở lại ghi chú và gặp khó khi tìm |

**Giả thuyết nhóm chọn để điều tra trước:** A

**Lý do chọn:** Sự kiện sàng lọc (đã phải tìm lại một việc đã ghi trong 7 ngày) khớp trực tiếp với A, nên dễ kể được chuỗi sự kiện cụ thể. B vẫn được giữ làm cách giải thích cạnh tranh và được kiểm tra song song bằng các câu hỏi về thói quen mở lại và công cụ thay thế.

---

## 6. Evidence — Cần tìm gì trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | User kể được một lần gần đây (trong 7 ngày) ghi việc rồi phải tìm lại, với trình tự cụ thể | Không nhớ được sự kiện nào; chỉ nói chung chung "đôi khi có" |
| **Pain có ý nghĩa** | Mất nhiều thời gian hoặc công sức tìm; cảm thấy bực, lo; có việc bị ảnh hưởng | Tìm lại dễ, tốn vài giây; không coi đó là vấn đề |
| **Workaround tồn tại** | Đã có cách tự xử lý: gắn sao, chụp màn hình, nhắn cho chính mình, đặt báo thức, chép sang lịch, tốn công sức rõ ràng | Không có cách nào, cũng không từng nghĩ tới việc tìm cách |
| **Consequence tồn tại** | Có việc trễ, bị bỏ sót, phải xin lỗi hoặc bị mất cơ hội do không tìm lại kịp | Hậu quả không đáng kể, việc vẫn được làm kịp |
| **Pattern có lặp** | Xảy ra nhiều lần trong tuần hoặc tháng, với nhiều dạng ghi chú | Chỉ xảy ra một lần hiếm hoi |

---

## Chốt Problem Hypothesis và park solution

### Problem Hypothesis nhóm mang sang Chặng 2

> Khi đang bận và nảy ra hoặc nhận một việc cần làm, người ghi chú nhanh ghi lại bằng chữ, ảnh hoặc thoại nhưng sau đó khó tìm lại việc đó trong đống ghi chú không có cấu trúc, dẫn đến mất thời gian, bỏ sót hoặc trễ hạn. _(Cách giải thích cạnh tranh: họ không có thói quen mở lại ghi chú để quản lý việc.)_

### Điều gì phải đúng để giả thuyết đứng vững

- Có sự kiện cụ thể và gần đây: user đã ghi một việc rồi phải tìm lại.
- Việc tìm lại tốn công sức hoặc gây hậu quả đáng kể (trễ, quên, bực bội).
- User có mở lại ghi chú để tìm (chứ không chỉ bỏ quên).
- Tình huống lặp lại, không chỉ là chuyện một lần.

### Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết

- User nói tìm lại dễ và nhanh, không có hậu quả.
- User không hề mở lại ghi chú mà dùng nơi khác (lịch, to-do app, người khác nhắc) → nghiêng về Giả thuyết B, cần sửa lại problem.
- Việc bị quên chủ yếu vì không có nhắc đúng lúc, chứ không phải vì khó tìm lại.
- Việc ghi chú nằm chủ yếu ở dạng ảnh hoặc thoại, và pain chỉ đến từ các dạng này (cần thu hẹp phạm vi).

### Solution Parking Lot

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | AI quét ghi chú mỗi tối, trích việc cần làm, đoán hạn và đặt nhắc (solution gốc) | AI |
| 2 | Cho phép đánh dấu "việc cần làm" ngay lúc ghi (nút hoặc ký hiệu), app tự gom vào một danh sách | Không dùng AI |
| 3 | Mẫu ghi chú nhanh có sẵn ô "việc / hạn" để user điền ngay lúc ghi | Không dùng AI |
| 4 | Bộ lọc và tìm kiếm tốt hơn theo loại (ảnh, thoại, chữ) và theo thời gian | Không dùng AI |
| 5 | Chuyển ghi chú thành sự kiện trong lịch hoặc nhắn nhắc việc qua ứng dụng user đang dùng, khi user chạm vào | Có thể dùng AI hoặc không |

---

## ✅ CHECKPOINT 1 — Problem Hypothesis

| Tiêu chí | Trạng thái |
|---|---|
| Lần theo được đủ chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence | ☑ |
| Có hai cách giải thích cạnh tranh (Pain A và Pain B) | ☑ |
| Nói rõ điều gì có thể làm giả thuyết được chọn trở nên sai | ☑ |
