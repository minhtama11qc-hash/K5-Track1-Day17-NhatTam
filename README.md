# K5-Track1-Day17-NhatTam

Lab ngày 17 · Product Discovery: tìm và xác nhận pain point.
Danh sách thành viên: xem [TEAM.md](TEAM.md).

> Mọi nội dung dưới đây là **hypothesis**, chưa phải fact về user. Ba cuộc phỏng vấn trong lab chưa đủ để kết luận đã validated.

---

## 1. Case đã chọn

- **Case:** Case 1 — AI Tutor: Chấm nhanh bài nộp
- **Solution directive (nguyên văn):** Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm "Nộp bài", AI Tutor dùng bài làm, đề bài và rubric của giảng viên để chấm sơ bộ theo từng tiêu chí, đánh dấu chỗ chưa đạt, gợi ý cách sửa, rồi cho học viên chọn sửa và nộp lại hoặc giữ bản đã nộp để TA chấm.
- **Diễn đạt lại thành capability trung tính:** Giúp học viên biết bài của mình đã đáp ứng yêu cầu của đề đến đâu và còn thiếu gì, **trước khi** kết quả được chốt, để họ còn kịp sửa.

| Thành phần | Solution đã mô tả |
|---|---|
| Trigger | Học viên bấm "Nộp bài" |
| Input | Bài làm, đề bài và rubric của giảng viên |
| AI action | Chấm sơ bộ và chỉ ra chỗ chưa đạt |
| Output | Điểm sơ bộ theo từng tiêu chí, chỗ cần sửa và gợi ý sửa |
| User control | Học viên chọn sửa và nộp lại, hoặc giữ bản đã nộp để TA chấm |

Người phù hợp để phỏng vấn: học viên vừa nộp một bài tập mà không chắc mình làm đúng yêu cầu.

---

## 2. Problem Hypothesis Brief (kết quả Chặng 1)

> Chuỗi: Solution → Change → Actor → Situation & Job → Pain → Evidence. Mọi nội dung dưới đây là **hypothesis**, chưa phải fact về user.

### 2.1. Solution — gỡ solution khỏi hình thức cụ thể

**Solution directive (nguyên văn):** Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm "Nộp bài", AI Tutor dùng bài làm, đề bài và rubric của giảng viên để: (1) chấm sơ bộ theo từng tiêu chí của rubric; (2) đánh dấu những chỗ chưa đạt ngay trong bài; (3) gợi ý cách sửa cho từng chỗ; (4) cho học viên chọn sửa rồi nộp lại, hoặc giữ bản đã nộp để TA chấm.

**Phần đang mô tả giao diện / feature / công nghệ:** "AI Tutor", "cột bên cạnh", nút "Nộp bài", "chấm sơ bộ", "đánh dấu ngay trong bài".

**Capability trung tính:** Giúp học viên biết bài của mình đã đáp ứng yêu cầu của đề đến đâu và còn thiếu gì, **trước khi** kết quả được chốt, để họ còn kịp sửa.

**Giả định ngầm của directive:** phản hồi phải đến đúng lúc bấm nộp, phải do AI tạo ra, và phải ở dạng điểm theo rubric. Cả ba đều chưa chắc là cách duy nhất.

### 2.2. Change — chuỗi thay đổi được kỳ vọng

Solution → học viên thấy chỗ chưa đạt so với yêu cầu trước khi TA chấm → học viên chọn sửa và nộp lại → bài nộp chính thức đáp ứng yêu cầu tốt hơn → **Outcome:** học viên ít mất điểm vì hiểu sai đề và hiểu yêu cầu rõ hơn.

Các thay đổi được kỳ vọng:
1. **Biết:** học viên hiểu được bài mình đang thiếu gì so với yêu cầu (hiện tại chỉ biết khi có điểm).
2. **Làm:** học viên chủ động sửa trước khi chốt, thay vì giữ nguyên bản đã nộp.
3. **Trạng thái:** ít bài nộp sai hoặc thiếu yêu cầu; TA ít phải lặp lại cùng một nhận xét.

- **Output team tạo ra:** điểm sơ bộ, chỗ đánh dấu, gợi ý sửa.
- **Outcome team chỉ ảnh hưởng được:** học viên có sửa không, sửa có hiểu không, điểm cuối có tốt hơn không.
- **Nếu user không đổi hành vi** (giữ bản cũ, hoặc chỉ sửa máy móc theo gợi ý để "qua rubric"), solution vẫn tạo output nhưng không tạo outcome học tập.

### 2.3. Actor — các nhóm người liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| Học viên | Làm và nộp bài có rubric, thường sát hạn | Không chắc bài đúng yêu cầu; mất điểm vì hiểu sai đề; chờ phản hồi lâu | Biết sớm để sửa, nộp yên tâm hơn |
| TA | Chấm bài theo rubric, trả nhận xét | Chấm nhiều bài lỗi lặp lại; phải giải thích rubric nhiều lần | Ít bài lạc đề, chấm nhanh hơn (nhưng có thể bị chất vấn khi điểm AI khác điểm TA) |
| Giảng viên | Viết đề và rubric | Rubric chưa rõ khiến nhiều học viên hiểu sai | Biết tiêu chí nào hay gây hiểu nhầm |
| Ban tổ chức khoá học | Theo dõi tỷ lệ hoàn thành, chất lượng bài | Học viên nản, bỏ dở | Hưởng lợi gián tiếp |

**Actor nhóm chọn để điều tra trước:** học viên vừa nộp một bài có rubric mà không chắc mình làm đúng yêu cầu.

**Vì sao chọn nhánh này:** đây là người dùng trực tiếp và cũng là người phải đổi hành vi (chọn sửa) thì outcome mới xảy ra. Nhánh TA để sau, vì pain của TA chỉ được giải quyết nếu học viên thật sự sửa bài.

### 2.4. Situation & Job

Tình huống bắt đầu: làm xong bài, sắp tới hạn nộp
→ User muốn: nộp một bài đúng và đủ những gì đề yêu cầu
→ Hiện tại họ làm: tự đọc lại đề và rubric, hỏi bạn cùng nhóm hoặc nhóm chat, có người nhờ ChatGPT xem thử, hoặc cứ nộp rồi chờ TA chấm
→ Điểm bắt đầu vướng mắc: không tự xác định được bài mình đã "đạt" từng tiêu chí hay chưa, và không ai trả lời kịp trước hạn

**Mô tả Situation & Job:** Khi vừa làm xong một bài có rubric và sắp tới hạn nộp, học viên đang cố nộp một bài đáp ứng đúng yêu cầu của đề bằng cách tự đọc lại đề, rubric và hỏi bạn bè.

**JTBD Hypothesis:** Khi tôi vừa làm xong bài và sắp tới hạn nộp, tôi muốn biết bài mình đã đáp ứng đúng những gì đề yêu cầu chưa, để có thể nộp mà yên tâm và không mất điểm vì hiểu sai đề.

### 2.5. Pain — hai cách giải thích cạnh tranh

**Pain Hypothesis A:** Khi vừa làm xong bài và sắp tới hạn nộp, học viên gặp khó khăn trong việc tự đánh giá bài mình đã đạt yêu cầu chưa vì đề và rubric viết chung chung, không có ví dụ thế nào là "đạt", dẫn đến nộp bài thiếu hoặc lệch yêu cầu và chỉ phát hiện ra khi nhận điểm, lúc đã quá muộn để sửa.

**Pain Hypothesis B — cách giải thích cạnh tranh:** Khi sắp tới hạn nộp, học viên gặp khó khăn trong việc hoàn thành một bài đạt yêu cầu vì thiếu thời gian (làm sát hạn, bận việc khác), chứ không phải vì không hiểu yêu cầu, dẫn đến nộp một bản mà chính họ biết là chưa tốt.

> Nếu B đúng, việc báo chỗ chưa đạt ngay khi nộp gần như không giúp gì: học viên đã biết bài mình thiếu gì, cái thiếu là thời gian để sửa.

**Giả thuyết nhóm chọn để điều tra trước:** A

**Lý do chọn:** directive đang đặt cược toàn bộ vào A. Nếu A sai thì solution sai hướng ngay từ gốc, nên cần kiểm tra A trước, đồng thời nghe tín hiệu của B trong cùng buổi phỏng vấn.

### 2.6. Evidence — điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| Situation có thật | Kể được một bài cụ thể gần đây đã nộp mà không chắc đúng yêu cầu | Không nhớ được lần nào cụ thể, chỉ nói chung "thỉnh thoảng" |
| Pain có ý nghĩa | Từng mất điểm hoặc phải làm lại vì hiểu sai đề; kể lại với cảm xúc lo, bực | Chỉ cần qua môn, không quan tâm điểm; nói "sai thì thôi" |
| Workaround tồn tại | Đã đọc lại rubric nhiều lần, hỏi bạn, hỏi TA, nhờ ChatGPT xem thử; tốn công sức | Không làm gì để kiểm tra, cứ nộp |
| Consequence tồn tại | Bị trừ điểm vì thiếu hoặc lệch yêu cầu; phải nộp lại; nhận nhận xét kiểu "chưa đúng yêu cầu" | Hiếm khi bị trừ điểm vì lý do này |
| Pattern có lặp | Xảy ra ở nhiều bài và nhiều người | Chỉ một lần, do một bài đề đặc biệt mơ hồ |
| Phân biệt A và B | Không biết bài mình thiếu gì cho tới khi có điểm | Biết rõ bài mình thiếu gì nhưng không kịp làm (nghiêng về B) |

### 2.7. Chốt Problem Hypothesis và park solution

**Problem Hypothesis nhóm mang sang Chặng 2:** Khi vừa làm xong bài và sắp tới hạn nộp, học viên không tự đánh giá được bài mình đã đạt yêu cầu của đề hay chưa vì đề và rubric thiếu cụ thể, nên họ nộp bài thiếu hoặc lệch yêu cầu và chỉ biết khi đã quá muộn để sửa.

**Điều gì phải đúng để giả thuyết đứng vững:**
- Học viên thường xuyên nộp bài trong trạng thái không chắc đúng yêu cầu.
- Nguyên nhân chính là không tự đánh giá được theo yêu cầu, không phải thiếu thời gian.
- Có hậu quả thật (mất điểm, phải làm lại) và học viên đã từng cố tìm cách kiểm tra trước khi nộp.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
- Phần lớn người được phỏng vấn biết rõ bài mình thiếu gì nhưng không đủ thời gian (chuyển sang B).
- Không ai kể được hậu quả cụ thể từ việc hiểu sai đề.
- Học viên đã có cách kiểm tra đủ tốt và hài lòng (hỏi bạn, hỏi TA, dùng ChatGPT).

**Solution Parking Lot:**

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | Chấm sơ bộ theo rubric ngay khi nộp, cho sửa và nộp lại (directive) | AI |
| 2 | "Kiểm tra nháp" trước hạn: gửi bản nháp để nhận phản hồi, không tính là bài nộp | AI |
| 3 | Bài mẫu đạt / chưa đạt kèm chú thích theo từng tiêu chí rubric | Không AI |
| 4 | Checklist tự kiểm tra trước khi bấm nộp, viết từ rubric | Không AI |
| 5 | Peer review chéo trong nhóm theo rubric trước hạn | Không AI |
| 6 | Giờ hỏi đáp TA / kênh hỏi đề trước deadline | Không AI |

---

## 3. Conversation Guide (phiên bản cuối, đã sửa sau phỏng vấn)

### 3.1 Big 3: ba điều quan trọng nhất cần học

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|---|
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |

### 3.2 Tiêu chí tuyển người phỏng vấn

…

### 3.3 Câu mở đầu

(Nói mục đích học hỏi, không nhắc solution, không nói "bọn mình muốn xin feedback về tính năng".)

…

### 3.4 Story opener

"Kể mình nghe về lần gần nhất …?"

### 3.5 Big 3 Questions

| # | Điều cần học | Câu hỏi sẽ dùng |
|---|---|---|
| 1 |  |  |
| 2 |  |  |
| 3 |  |  |

### 3.6 Probe bank (chỉ dùng khi cần đào sâu)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Lần gần nhất trước đó là khi nào?"

### 3.7 Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi quay lại việc họ đang làm hiện tại |
| Câu chung chung hoặc lời hứa tương lai | Anchor | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng hoặc feature request | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" |

### 3.8 Thay đổi so với bản trước phỏng vấn

| Chỗ sửa | Bản cũ | Bản mới | Vì sao sửa (dựa trên lượt phỏng vấn nào) |
|---|---|---|---|
|  |  |  |  |

---

## 4. Practice Reflection

### Phạm Minh Tâm · 2A202604097

1. Câu hỏi nào đã giúp user kể một tình huống cụ thể? …
2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật? …
3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao? …

### Chu Văn Nhật · 2A202603848

1. Câu hỏi nào đã giúp user kể một tình huống cụ thể? Câu 2 ("Trước khi bấm nộp bài bạn có tự kiểm tra lại không?") — giúp bạn ấy kể rõ các bước đã làm trước khi nộp bài.
2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật? Mình chưa hỏi đào sâu thêm khi bạn ấy chia sẻ và cách hỏi còn chưa được lưu loát.
3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao? …

---

## 5. AI Support Log

| Ai dùng | Công cụ AI | AI đã giúp gì | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|---|
| Chu Văn Nhật | Antigravity | Giải thích đề bài Lab 17 dễ hiểu, rút gọn và rà soát câu hỏi phỏng vấn theo The Mom Test, sắp xếp ghi chép phỏng vấn theo đúng bảng Facts/Diễn giải từ băng ghi âm thật | Gợi ý ban đầu có câu hỏi giả định ("Nếu có thêm thời gian...") và bộ câu hỏi dài hơn thời lượng 10–15 phút | Bỏ câu giả định, lọc còn 5 câu cốt lõi, tự đi phỏng vấn và tự nghe lại ghi âm để viết Reflection |

(Không dùng AI để tạo hoặc làm sạch evidence; lời user phải tách khỏi diễn giải của nhóm.)
