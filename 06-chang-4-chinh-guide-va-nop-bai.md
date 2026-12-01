# Lab ngày 17 · Chặng 4 — Chỉnh guide và nộp bài (15 phút)

> **Mục tiêu:** Nhìn lại cách mình vừa phỏng vấn, sửa **Conversation Guide** và chuẩn bị repo nhóm hoàn chỉnh để có thể review lại sau buổi học.

---

## 1. Họp nhóm sửa Guide & Viết Practice Reflection

### Thảo luận nhóm
Mỗi thành viên chia sẻ với cả nhóm:
1. **Một câu hỏi** đã mở được câu chuyện thật từ user.
2. **Một chỗ mình làm chưa tốt** (dẫn dắt câu trả lời, hỏi quá chung, hoặc bỏ lỡ tín hiệu quan trọng).

Từ các chia sẻ trên, cả nhóm cùng chỉnh sửa lại **Conversation Guide chung** thành phiên bản cuối.

### Practice Reflection (Mỗi thành viên tự hoàn thiện)

| Câu hỏi phản tư | Câu trả lời cá nhân |
| :--- | :--- |
| **1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?** | `...` |
| **2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** | `...` |
| **3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** | `...` |

---

## 2. Cấu trúc Repo nhóm cần nộp

Cả nhóm nộp chung **1 GitHub repository**.

- **Quy tắc đặt tên repo:** `K5-Track1-Day17-TênNhóm` *(viết không dấu, không khoảng cách — ví dụ: `K5-Track1-Day17-SaoMai`)*.

```text
K5-Track1-Day17-TenNhom/
├── TEAM.md
├── README.md
└── interview/
    ├── <MaHocVien1>-notes.md
    ├── <MaHocVien1>-recording.m4a      # hoặc .mp3 / .mp4 / <MaHocVien1>-recording-link.md
    ├── <MaHocVien2>-notes.md
    ├── <MaHocVien2>-recording.m4a
    ├── <MaHocVien3>-notes.md
    └── <MaHocVien3>-recording.m4a
```

> [!NOTE]
> - **File notes:** `interview/MãHọcViên-notes.md` chứa *Interview Record* của đúng lượt người đó làm interviewer (mỗi thành viên 1 file).
> - **File bản ghi:** Nếu bản ghi nằm trên Drive hoặc nền tảng gọi trực tuyến, thay bằng file `interview/MãHọcViên-recording-link.md`. **Link phải mở được cho giảng viên/TA và không để chế độ công khai.**
> - **Transcript:** Không bắt buộc nộp transcript trong bài này; giữ lại bản ghi để có thể bóc transcript và review sau.

### Mẫu file `TEAM.md` (Ví dụ nhóm SaoMai)

```markdown
# Nhóm SaoMai

| Họ tên | Mã học viên |
| :--- | :--- |
| Nguyễn Văn An | 2501234 |
| ... | ... |
| ... | ... |
```

### Nội dung bắt buộc trong `README.md`

1. **Case đã chọn:** 1 trong 6 case có sẵn hoặc use case Làn mở *(danh sách thành viên xem tại `TEAM.md`)*.
2. **Problem Hypothesis Brief:** Kết quả Chặng 1 của nhóm.
3. **Conversation Guide phiên bản cuối:** Bản đã chỉnh sửa sau khi phỏng vấn.
4. **Practice Reflection:** 3 câu trả lời ở Chặng 4 của **từng thành viên** *(ghi rõ họ tên và mã học viên ở đầu phần của mình)*.
5. **AI Support Log:** AI đã giúp gì, ai đã dùng, có điểm nào sai/hời hợt và nhóm đã tự sửa lại thế nào.

---

## 3. Bốn Gate đánh giá

| Gate | Đạt khi ✅ | Dấu hiệu chưa đạt ❌ |
| :--- | :--- | :--- |
| **1. Problem Framing** | Đi đủ chuỗi `Solution → Evidence`; giả thuyết cụ thể và có thể bị bác bỏ. | Pain chứa tên feature; actor hoặc situation chung chung. |
| **2. Interview Design** | Big 3 nối với điều cần học; guide hỏi về quá khứ và không làm lộ solution. | Hỏi *“bạn có muốn/dùng không”*; câu hỏi không gắn với hypothesis. |
| **3. Interview Practice** | Có bản ghi được consent; interviewer follow câu chuyện và đào sâu hành vi. | Đọc bảng hỏi máy móc; nói nhiều; pitch solution. |
| **4. Reflection & Revision** | Chỉ ra lỗi cụ thể và sửa Conversation Guide dựa trên trải nghiệm phỏng vấn. | Reflection chung chung; guide sau phỏng vấn không hề thay đổi. |

---

## 4. Kiểm tra trước khi nộp

- [ ] Repo đúng định dạng tên: `K5-Track1-Day17-TênNhóm`.
- [ ] `TEAM.md` có đủ họ tên và mã học viên của cả nhóm.
- [ ] `README.md` có đầy đủ **5 phần** theo yêu cầu.
- [ ] Mỗi thành viên có 1 file `interview/MãHọcViên-notes.md` của chính lượt mình làm interviewer.
- [ ] File bản ghi (hoặc `*-recording-link.md`) mở được với giảng viên/TA.
- [ ] Người được phỏng vấn đã đồng ý cho ghi lại.
- [ ] Conversation Guide không làm lộ solution và đã được chỉnh sửa sau khi phỏng vấn.

---

## HOÀN TẤT & Nộp bài

> **Bài hoàn tất** khi repo nhóm thể hiện được 3 việc:
> 1. Nhóm đã reverse solution thành giả thuyết như thế nào.
> 2. Từng thành viên đã thực hành problem interview ra sao.
> 3. Conversation Guide đã được sửa những gì trước khi đi fieldwork thật.

- **Cách nộp:** **Mỗi thành viên** đều phải dán link repo nhóm vào mục **Lab Submission** ngay sau bài này *(ví dụ: `https://github.com/ten-github/K5-Track1-Day17-SaoMai`)*.
- **Hạn nộp:** **23:59 ngày 1/12**.
