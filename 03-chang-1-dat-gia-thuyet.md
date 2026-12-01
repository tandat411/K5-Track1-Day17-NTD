# Lab ngày 17 · Chặng 1 — Đặt giả thuyết (60 phút)

> **Mục tiêu:** Mở lại toàn bộ logic đang bị nén trong *solution directive* và biến nó thành một giả thuyết đủ cụ thể để evidence thực tế có thể kiểm chứng hoặc làm thay đổi.

```text
Solution  ──▶  Change  ──▶  Actor  ──▶  Situation & Job  ──▶  Pain  ──▶  Evidence
```

> [!NOTE]
> **Nguyên tắc làm việc Chặng 1:**
> - **15 phút đầu:** Mỗi thành viên tự suy luận độc lập, **chưa dùng AI**.
> - **45 phút sau:** Cả nhóm so sánh các nhánh suy luận, giữ lại những cách giải thích khác nhau và cùng đi tiếp.
> - **Mọi nội dung ở chặng này đều là *hypothesis***, chưa phải *fact* về user.
> - **Ghi chú minh bạch:** Bản phân tích bên dưới là bản nháp hỗ trợ cấu trúc để nhóm thảo luận, phản biện và bổ sung góc nhìn thực tế của từng thành viên *(khai báo trong `AI Support Log` của `README.md`)*.

---

## Thông tin thực hiện

| Thành viên | Vai trò / Ghi chú |
| :--- | :--- |
| **Nguyễn Trần Tú Trân** | Thành viên nhóm |
| **Mai Lâm Tấn Đạt** | Thành viên nhóm |
| **Ngọc** *(bổ sung họ tên đầy đủ)* | Thành viên nhóm |

---

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

**Case đã chọn:** **Case 5 — Ghi chú: Gom việc từ ghi chú**

<details>
<summary>Câu hỏi dẫn dắt (Mở ra để tham khảo khi nhóm tranh luận)</summary>

- Câu nào trong directive đang mô tả giao diện, tên feature hoặc công nghệ?
- Nếu bỏ tên nút, màn hình và AI action, khả năng cần tạo ra là gì?
- Nhóm có đang mặc định cách triển khai được giao là cách duy nhất không?
- Capability có thể được mô tả mà không dùng tên feature không?

</details>

| Hạng mục | Nội dung của nhóm |
| :--- | :--- |
| **Solution directive (nguyên văn)** | Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: 1. Tìm những câu có dạng việc cần làm. 2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ. 3. Gom thành danh sách việc cần làm, xếp theo hạn. 4. Đặt nhắc việc cho từng mục.<br>*(Trigger: Mỗi tối, tự chạy · Input: Ghi chú chữ, ảnh chụp, tin nhắn thoại trong ngày · AI action: Nhận ra việc cần làm và đoán hạn · Output: Danh sách việc có hạn, kèm nhắc việc · User control: Sửa, xoá hoặc bỏ nhắc từng mục).* |
| **Capability trung tính** | Khả năng chuyển hóa các mẩu thông tin được lưu nhanh trong ngày (dù ở dạng chữ, hình ảnh hay giọng nói) thành các đầu việc rõ ràng, có thứ tự ưu tiên theo thời hạn và được nhắc lại đúng lúc — mà người dùng không phải tự phân loại hay sắp xếp thủ công ngay tại thời điểm ghi. |

---

## 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

Đừng nhảy thẳng từ *feature* tới *outcome*. Dưới đây là các mắt xích trung gian mà solution đang ngầm giả định sẽ xảy ra:

```text
Solution  ──▶  [ Tự bóc tách đầu việc cuối ngày ]  ──▶  [ User rà soát nhanh & bám theo nhắc việc ]  ──▶  [ Không sót / trễ việc ]
```

<details>
<summary>Câu hỏi dẫn dắt</summary>

- User sẽ biết hoặc làm được điều gì khác?
- Hành vi nào phải thay đổi để outcome xảy ra?
- Trạng thái hoặc kết quả nào được kỳ vọng thay đổi?
- Đâu là **output** team tạo ra, đâu là **outcome** team chỉ có thể ảnh hưởng?
- Nếu user không thay đổi hành vi, solution còn tạo được outcome không?

</details>

| Mắt xích | Các thay đổi được kỳ vọng |
| :---: | :--- |
| **1** *(Output / Tiếp nhận ban đầu)* | Cuối ngày, các ghi chú thô rời rạc (text, ảnh chụp, voice) tự động biến thành một danh sách việc cần làm có thời hạn và nhắc lịch sẵn, không bị chìm lẫn với ghi chú thông thường. |
| **2** *(Thay đổi hành vi trung gian)* | Người dùng **ngừng** việc phải tự lội lại từng ghi chú/ảnh chụp/tin nhắn để chép tay sang to-do list hoặc lịch; thay vào đó, họ chỉ mở danh sách gom sẵn để kiểm tra nhanh (sửa/xoá nếu sai) và hành động theo thông báo nhắc việc. |
| **3** *(Outcome kỳ vọng)* | Người dùng duy trì được sự thoải mái khi "ghi vội mọi lúc" mà không mất công dọn dẹp lại, đồng thời giảm tỷ lệ quên việc hoặc trễ deadline. |

> [!WARNING]
> **Điểm gãy tiềm ẩn trong chuỗi Change:** Nếu user *không* có thói quen mở app vào buổi tối, hoặc *không tin* kết quả nhận diện nên vẫn tự mở lại ghi chú gốc để kiểm tra chéo, thì hành vi không đổi và outcome sẽ không xảy ra.

---

## 3. Actor — Xác định các nhóm người có liên quan

<details>
<summary>Câu hỏi dẫn dắt & Ví dụ minh họa</summary>

- Ai trực tiếp sử dụng solution? Ai trực tiếp trải nghiệm pain?
- Ai phải thay đổi hành vi để outcome xảy ra?
- Ai chịu hậu quả nếu problem không được giải quyết? Ai hưởng lợi gián tiếp?
- Người nhận feature có chắc là người sở hữu pain chính không?

</details>

### Bảng phân tích các Actor

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| **Actor 1: Sinh viên / Nhân viên đi làm ghi task nhanh trên máy tính & giấy note** | Trong lúc học hoặc làm việc trên máy tính, phát sinh đầu việc → ghi vội vào nhiều app note trên PC, file nháp, hoặc viết vội ra giấy note bằng tay; trộn chung việc cá nhân và việc chung (nhóm/công ty). | Quá nhiều app rời rạc gây phiền; có khi ghi xong rồi **không mở lại file đã ghi hoặc bỏ quên luôn**; hoặc giấy note viết tay nguệch ngoạc xấu đến mức lúc xem lại nhìn không ra nội dung; list việc bị trộn lẫn nhiều đầu việc khác nhau. | Vẫn ghi nhanh tiện tay trên máy tính hoặc giấy note mà sau đó vẫn có danh sách gom gọn, tách bạch cá nhân/chung và có nhắc nhở để không bỏ quên. |
| **Actor 2: Người dùng ghi phân tán qua nhiều app khác nhau (Mobile + PC)** | Tiện tay mở app nào thì lưu ở đó (app note trên PC, Sticky Notes, Zalo Cloud của tôi, ảnh chụp, giấy nháp). | Nhớ là "có ghi ở đâu đó rồi" nhưng không nhớ nằm ở file nào/app nào, ngại mở từng chỗ tìm lại nên bỏ cuộc hoặc quên luôn. | Giảm cảnh dữ liệu bị phân mảnh qua quá nhiều app; nhưng nếu giải pháp chỉ đọc dữ liệu ở 1 app duy nhất thì vẫn chưa giải quyết triệt để. |
| **Actor 3: Đồng đội / Quản lý / Giảng viên** *(gián tiếp)* | Giao đầu việc chung qua họp nhóm, trên lớp hoặc tin nhắn công việc. | Người nhận ghi vội lẫn lộn với việc cá nhân rồi quên không mở lại file ghi chú, làm trễ tiến độ chung. | Việc chung của nhóm được tách rõ và nhắc đúng hạn, giảm tình trạng trễ việc. |

### Chốt hướng điều tra

| Hạng mục | Quyết định của nhóm |
| :--- | :--- |
| **Actor nhóm chọn để điều tra trước** | **Actor 1: Sinh viên / Nhân viên đi làm thường xuyên ghi nhanh task/note trên các app giao diện máy tính (hoặc giấy note viết tay) trong lúc học và làm việc.** |
| **Vì sao chọn nhánh này thay vì actor khác?** | 1. Họ là người trực tiếp thao tác trên nhiều app máy tính/giấy note và chịu cảm giác phiền khi phải tìm lại hoặc bỏ quên nội dung đã ghi.<br>2. Đối tượng này có mặt ngay trong lớp để phỏng vấn ở Chặng 3 và thử prototype ở Ngày 19.<br>3. Khi phỏng vấn Actor 1, nhóm kiểm chứng được luôn cả 2 tình huống: họ ghi trên 1 app hay nhiều app trên máy tính, và họ có dùng giấy note viết tay hay không. |

---

## 4. Situation & Job — User đang cố làm gì trong tình huống nào?

```text
Đang học/làm việc trên máy tính (hoặc họp), phát sinh task mới  ──▶  Ghi vội vào app trên PC hoặc giấy note viết tay
    ──▶  Nhiều app rời rạc, trộn lẫn việc cá nhân & việc chung, chữ viết xấu  ──▶  Không mở lại file note / bỏ quên / không đọc ra nội dung
```

<details>
<summary>Câu hỏi dẫn dắt</summary>

- Tình huống bắt đầu khi chuyện gì xảy ra?
- Lúc đó user đang cố hoàn thành việc gì? Vì sao việc đó quan trọng với họ?
- Hiện tại họ đang thực hiện việc đó như thế nào? Họ bắt đầu gặp vướng mắc ở điểm nào?

</details>

### Mô tả Situation & Job
> **Mẫu:** Khi `[tình huống/trigger]`, `[actor]` đang cố `[việc cần hoàn thành]` bằng cách `[cách họ đang làm hiện tại]`.

- **Bài làm của nhóm:**
  Khi **đang học tập hoặc làm việc trên máy tính (hay trong lúc họp) và cần ghi lại nhiều đầu việc phát sinh nhanh chóng**, **sinh viên / nhân viên đi làm** đang cố **lưu giữ kịp thời các thông tin và đầu việc cần xử lý** bằng cách **gõ vội vào một trong nhiều app ghi chú/file trên giao diện máy tính, hoặc viết tay nhanh ra giấy note**.

### JTBD Hypothesis
> **Mẫu:** Khi `[situation]`, tôi muốn `[progress]`, để có thể `[desired outcome]`.

- **Bài làm của nhóm:**
  Khi **tôi phải ghi nhận nhanh nhiều đầu việc rải rác trên máy tính hoặc giấy viết tay giữa lúc đang làm việc**, tôi muốn **các ghi chú đó được gom lại mạch lạc, phân loại rõ ràng giữa việc cá nhân với việc chung và được nhắc nhở đúng lúc**, để có thể **không phải mở từng app lục lại đống chữ lẫn lộn (hay cố dịch giấy note viết xấu) mà vẫn không bỏ quên đầu việc nào**.

---

## 5. Pain — Viết các cách giải thích cạnh tranh

<details>
<summary>Câu hỏi dẫn dắt</summary>

- Barrier cụ thể nào đang cản actor hoàn thành job?
- Actor thiếu thông tin, kỹ năng, thời gian hay sự hỗ trợ?
- Họ có nhận ra mình đang gặp pain không? Nếu không xử lý, hậu quả thực tế là gì?
- Actor có thể sống chung với sự bất tiện này không? Có cách giải thích nào khác cho cùng hành vi?

</details>

### Hai giả thuyết cạnh tranh
> **Mẫu:** Khi `[situation]`, `[actor]` gặp khó khăn trong việc `[job]` vì `[barrier]`, dẫn đến `[consequence]`.

| Giả thuyết | Nội dung cụ thể |
| :--- | :--- |
| **Pain Hypothesis A** *(Ma sát đọc lại & phân loại từ danh sách trộn lẫn / chữ viết tay / nhiều app)* | Khi **quay lại rà soát công việc từ những gì mình đã ghi nhanh**, **sinh viên / nhân viên đi làm** gặp khó khăn trong việc **nắm bắt nhanh mình cần làm gì tiếp theo** vì **ghi chú bị phân tán ở quá nhiều app trên máy tính không gom lại được, trộn lẫn nhiều đầu việc khác nhau (giữa việc cá nhân và việc chung), hoặc nằm trên giấy note viết tay nguệch ngoạc nhìn không ra nội dung**, dẫn đến **rất phiền và tốn công đọc dịch/lọc lại, dễ bỏ sót đầu việc quan trọng**. |
| **Pain Hypothesis B** *(Đứt gãy do không mở lại file ghi chú & thiếu nhắc nhở chủ động)* | Khi **đã ghi nhanh xong một nội dung/task vào file note hoặc app trên máy tính**, **sinh viên / nhân viên đi làm** gặp khó khăn trong việc **nhớ ra để thực hiện đầu việc đó đúng hạn** vì **họ lưu xong thường không mở lại file ghi chú đó nữa và không có cơ chế thông báo nhắc nhở chủ động tách khỏi các app rời rạc**, dẫn đến **bỏ quên luôn nội dung đã ghi chú, biến việc ghi chép thành vô ích và chỉ nhớ ra khi đã trễ hạn**. |

### Lựa chọn ưu tiên điều tra

| Hạng mục | Quyết định của nhóm |
| :--- | :--- |
| **Giả thuyết chọn điều tra trước** | **B & A song song (ưu tiên kiểm tra B trước ở Story Opener, rồi đào sâu A)** |
| **Lý do chọn** | Theo quan sát ban đầu của nhóm, rất nhiều người **ghi xong là không mở lại file note và bỏ quên luôn** (Giả thuyết B). Nếu điều này đúng, nhắc nhở chủ động quan trọng hơn việc sắp xếp đẹp. Ngược lại, nếu họ *có* mở lại nhưng bị ngộp vì **quá nhiều app trên máy tính, list trộn lẫn cá nhân/chung, hoặc giấy note viết xấu không đọc ra** (Giả thuyết A), thì gom tổng hợp + phân loại + nhận diện ảnh viết tay mới là điểm gỡ nút thắt chính. |

---

## 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

<details>
<summary>Câu hỏi dẫn dắt</summary>

- User có kể được một sự kiện gần đây với trình tự cụ thể không? Trong sự kiện đó, họ thực sự đã làm gì?
- Họ đã dùng workaround nào và bỏ ra bao nhiêu công sức? Tình huống có lặp lại không?
- Hậu quả quan sát được là gì? Họ đã chủ động tìm cách xử lý chưa?
- Điều gì cho thấy pain không đủ quan trọng? Evidence nào sẽ khiến nhóm sửa hoặc bác bỏ hypothesis?

</details>

### Bảng tiêu chí kiểm chứng Evidence

| Cần kiểm tra | Evidence làm nhóm tin hơn (Support) | Evidence làm nhóm nghi ngờ hoặc bác bỏ (Refute) |
| :--- | :--- | :--- |
| **Situation có thật** | User kể được **1 lần trong 7 ngày qua** đang làm việc/học trên máy tính (hoặc dùng giấy note) nên ghi vội nhiều task vào nhiều app/giấy khác nhau. | User chỉ dùng duy nhất 1 công cụ quản lý task cố định (Notion/Jira/Todoist) và không bao giờ ghi nháp ra ngoài hay giấy tay. |
| **Pain có ý nghĩa** | User kể rõ việc mất thời gian mở nhiều app trên PC tìm lại, phải căng mắt đọc lại giấy note viết tay nguệch ngoạc của chính mình, hoặc bực mình vì việc cá nhân và việc chung trộn lẫn. | User thấy việc lướt lại vài file note trên máy tính rất nhanh, chữ viết tay vẫn đọc bình thường hoặc không thấy phiền. |
| **Workaround tồn tại** | User dùng các cách đối phó như: dán giấy note quanh màn hình, mở sẵn nhiều tab/file `.txt` không dám tắt, tự chụp lại giấy nháp, hoặc đặt báo thức/nhắc việc thủ công ở app khác. | User có thói quen cuối ngày tự dọn sạch ghi chú trong 1–2 phút rất nhẹ nhàng. |
| **Consequence tồn tại** | Từng **không mở lại file ghi chú rồi bỏ quên luôn đầu việc**, làm nhầm/sót giữa việc cá nhân và việc chung, hoặc không dịch được note viết tay nên phải hỏi lại bạn/đồng nghiệp. | Ghi xong vẫn nhớ hết trong đầu hoặc chưa từng quên/trễ việc nào vì ghi chú. |
| **Pattern có lặp** | Tình trạng ghi nhiều app rồi quên mở lại hoặc list bị trộn lẫn lặp lại hàng tuần khi chạy nhiều task cùng lúc. | Chỉ xảy ra hi hữu vài tháng một lần. |

---

### Chốt Problem Hypothesis & Park Solution

| Hạng mục | Nội dung chốt của nhóm |
| :--- | :--- |
| **Problem Hypothesis mang sang Chặng 2** | Khi đang học hoặc làm việc trên máy tính (hoặc ghi nhanh ra giấy) và phải note vội nhiều đầu việc, sinh viên và nhân viên đi làm gặp khó khăn trong việc theo dõi và hoàn thành đúng các việc đã ghi vì ghi chú bị phân tán qua quá nhiều app trên máy tính không tự tổng hợp, trộn lẫn việc cá nhân với việc chung (hoặc viết tay nguệch ngoạc khó đọc) và thiếu nhắc nhở nên họ thường không mở lại file note, dẫn đến cảm giác phiền khi tìm lại hoặc bỏ quên luôn nội dung đã ghi. |
| **Điều gì phải đúng để giả thuyết đứng vững?** | 1. User thực sự ghi task nhanh ở nhiều app trên máy tính hoặc giấy viết tay thay vì nhập thẳng vào 1 tool quản lý duy nhất.<br>2. Họ thực sự gặp tình trạng không mở lại file note / bỏ quên, hoặc mất công đọc lại giấy note xấu & tách việc cá nhân/chung bị trộn lẫn.<br>3. Việc bỏ quên hoặc mất công tìm lại đó gây ra hậu quả thật (trễ việc, sót task, phiền toái). |
| **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết?** | 1. User thực tế chỉ dùng **1 app duy nhất** (ví dụ Notion hoặc Apple Notes) và mở lại hàng ngày nên không hề bị phân tán hay bỏ quên.<br>2. User không còn dùng giấy note viết tay nữa, hoặc chữ viết rõ ràng không gặp khó khăn khi đọc lại.<br>3. User không muốn có thông báo nhắc nhở vì thấy quá nhiều thông báo trên máy tính/điện thoại còn gây phiền hơn. |

### Solution Parking Lot
> Brainstorm **ít nhất 5 hướng giải quyết** khác nhau, trong đó có **ít nhất 1 hướng không sử dụng AI**.

| # | Hướng giải quyết có thể có | Loại giải pháp *(AI / Không dùng AI)* |
| :---: | :--- | :---: |
| **1** | **Tự động gom việc & đoán hạn cuối ngày trong app Ghi chú** *(solution directive gốc của Case 5)* | **AI** |
| **2** | **Chụp ảnh giấy note viết tay nguệch ngoạc + gom text từ nhiều app trên máy tính**, tự động bóc chữ (OCR + AI) và phân loại thành 2 tab rõ ràng: **Việc cá nhân** vs **Việc chung**, kèm nhắc nhở theo hạn | **AI** |
| **3** | **Widget / Thanh Quick-Capture nổi trên màn hình máy tính (Desktop)** cho phép gõ 1 dòng, bấm phím tắt chọn nhãn `[Cá nhân]` / `[Chung]` và chọn nhanh giờ nhắc mà không cần AI | **Không dùng AI** |
| **4** | **Nhắc mở lại file note cũ theo thời gian (Revisit Nudge):** Tự gửi 1 thông báo vào cuối ngày/đầu sáng nhắc người dùng *"Bạn có 3 file ghi chú chưa mở lại từ hôm qua"* kèm link mở thẳng file | **Không dùng AI** |
| **5** | **Tách tự động danh sách việc hỗn độn bằng AI (Smart Triage):** Dán cả đoạn ghi chú trộn lẫn nhiều đầu việc → AI tự tách từng task, phân loại Cá nhân / Nhóm và đề xuất lịch nhắc | **AI** |

---

## CHECKPOINT 1 — Problem Hypothesis

> Nhóm tự rà soát lại trước khi chuyển sang Chặng 2:

- [ ] Lần theo được đầy đủ chuỗi: `Solution → Change → Actor → Situation & Job → Pain → Evidence`.
- [ ] Có **2 cách giải thích cạnh tranh** (Pain Hypothesis A và B).
- [ ] Nói rõ được **điều gì có thể làm giả thuyết được chọn trở nên sai**.
- [ ] Cả 3 thành viên đã thống nhất Problem Hypothesis mang sang Chặng 2.
