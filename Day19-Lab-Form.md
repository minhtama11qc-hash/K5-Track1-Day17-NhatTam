# Lab Ngày 19 — Phỏng vấn nguyên mẫu · FORM ĐIỀN 6 CHẶNG

> AI20K K5 · Track 1 · Ngày 19 · Tổng 240 phút trên lớp · Nhóm 3 người · Nộp bằng repo nhóm `K5-Track1-Day19-TênNhóm`
> Hạn nộp: **23:59 ngày 3/12**

**Tên nhóm:** ____________________  **Case nghiên cứu (giữ từ ngày 17):** ____________________

| Thành viên | Mã học viên | Option phụ trách | Tester (người đã phỏng vấn ở ngày 17) |
|---|---|---|---|
| TV1 | | A | |
| TV2 | | B | |
| TV3 | | C | |

### Checklist tài liệu đầu vào từ ngày 17 (mở sẵn trước Chặng 1)
- [ ] Insight Summary ngày 17 (1–3 insight + bằng chứng nguyên văn + kết luận + ẩn số còn lại)
- [ ] Hypothesis Problem đã thống nhất cuối ngày 17
- [ ] 3 bản Practice Notes (ghi chép phỏng vấn thô)
- [ ] Solution Parking Lot (≥ 5 ý tưởng)
- [ ] Conversation Guide ngày 17

---

## CHẶNG 1 — Khoá giả thuyết từ Insight Summary · 15 phút

**1. Đọc lại Insight Summary (5 phút)**
- Insight nào là điểm tựa cho prototype hôm nay? ____________________
- Ẩn số nào nhóm muốn buổi thử prototype trả lời? ____________________

**2. Khoá Hypothesis Problem (10 phút)**

> Khi **[Situation]** ________, **[User]** ________ gặp khó khi **[Job]** ________ bởi vì **[Barrier]** ________, dẫn đến **[Consequence]** ________.

- **Hypothesis Problem nhóm làm tiếp:** ____________________
- **Bằng chứng từ ngày 17 (trích Insight Summary):** ____________________
- **Ẩn số then chốt chưa được chứng minh:** ____________________

**🚪 GATE 1 — Evidence Continuity**
- [ ] Phát biểu đủ 5 thành tố
- [ ] Có ≥ 1 bằng chứng từ Insight Summary ngày 17
- [ ] Có 1 ẩn số cần buổi thử hôm nay trả lời

🚩 Tránh: tự nghĩ vấn đề mới không liên quan ngày 17; coi Insight Summary là bài toán đã chứng minh.

---

## CHẶNG 2 — Chọn 3 Solution Options đối lập · 20 phút

**1. Mở lại Solution Parking Lot** — chỉ bổ sung hướng mới nếu các ý tưởng cũ: cùng một cơ chế; chỉ khác đồ hoạ/màu/câu chữ; thiếu hướng User-Led/No-Inference hoặc Human Escalation; hoặc không tạo được 3 phương án đối lập.

Ý tưởng lấy từ Parking Lot: ____________________

**2. Comparison Contract**

🔒 **70% giữ nguyên (Invariants)**

| Thành phần | Quyết định chung cho cả A/B/C |
|---|---|
| Target User | |
| Situation | |
| Task | |
| Desired Outcome | |
| Content / Data Fixture | |

🔀 **30% khác biệt (Variables)**

| Tiêu chí | Option A | Option B | Option C |
|---|---|---|---|
| Solution Mechanism (cơ chế cốt lõi) | | | |
| User Action (người làm gì) | | | |
| AI Action (AI làm gì) | | | |
| Trigger (người gọi hay AI tự gợi ý) | | | |
| Primary Trade-off (mạnh ở đâu, đổi lấy hạn chế gì) | | | |
| Vị trí trên phổ tự trị (Thấp / Trung bình / Cao) | | | |

> Phổ tự trị tham khảo: **Thấp** — In-line Copilot / User-led · **Trung bình** — Modal Workspace / Co-creation · **Cao** — Autonomous Agent / AI-initiated with review. Không dựng một option quá tệ để "ép" hai option còn lại thắng.

**3. Distance Check** (không nhắc màu sắc, bố cục, câu chữ giao diện)
- Option A khác Option B ở chỗ: ____________________
- Option B khác Option C ở chỗ: ____________________
- Option A khác Option C ở chỗ: ____________________

**🚪 GATE 2 — Meaningful Options**
- [ ] Cùng người dùng, cùng nhiệm vụ, cùng đích đến
- [ ] 3 cơ chế / 3 cách phân chia việc và quyền giữa Người – AI khác rõ rệt

🚩 Tránh: một ý tưởng vẽ lại 3 màu, đổi vị trí nút, đổi tiêu đề.

---

## CHẶNG 3 — Human–AI Design Pass · 30 phút

Chỉ rà soát **điểm tương tác then chốt (critical interaction)**: ____________________

**Human–AI Decision Table**

| Trụ cột | Option A | Option B | Option C |
|---|---|---|---|
| **1. Expectation** — người dùng hiểu năng lực & giới hạn của AI bằng cách nào? | | | |
| **2. Role & Agency** — AI Act / Ask / Don't Act ở thời điểm then chốt? Vì sao? | | | |
| Cost of Failure — AI sai thì người dùng mất gì? Lỗi có dễ thấy không? | | | |
| **3. Evidence & Uncertainty** — nguồn trích dẫn và độ bất định hiển thị ra sao? | | | |
| **4. Control & Recovery** — Preview / Edit / Reject / Stop / Undo; quay về làm thủ công thế nào? | | | |

> Act = độ tin cậy cao, sai ít hậu quả · Ask = tác động đáng kể, cần duyệt · Don't Act = sinh mạng, pháp lý, tiền bạc, cảm xúc nhạy cảm.

**Feedback & Data Check (nếu có liên quan)**
- Like/Dislike tác động thế nào (sửa ngay trong phiên / lưu cho phiên sau / chỉ gửi đội kỹ thuật)? ____________________
- Dữ liệu cá nhân nào nạp vào mô hình? Người dùng có nút rút quyền / xoá lịch sử không? ____________________

**🚪 GATE 3 — Human Control**
- [ ] Cả 3 option chỉ rõ ranh giới người làm gì, AI làm gì
- [ ] Mức tự trị cân xứng với hậu quả khi AI sai
- [ ] Luôn có ≥ 1 đường trực quan để kiểm soát, sửa hoặc khôi phục

🚩 Tránh: AI tự thực thi việc quan trọng, không nút dừng, không sửa được, không quay lại được.

---

## CHẶNG 4 — Build 3 micro-prototype test-ready · 80 phút

**Phạm vi 2–3 màn hình:** (1) Common Context → (2) Critical Interaction (điểm phân kỳ duy nhất) → (3) Result / User Decision (Duyệt / Sửa / Hoàn tác / Thoát). Quy tắc **70/30**.

| | Option A | Option B | Option C |
|---|---|---|---|
| Người dựng | | | |
| Công cụ (Figma / Framer / HTML / giấy / Wizard of Oz) | | | |
| Link prototype | | | |

**Build order**

| Mốc | Ai làm | Việc | Xong |
|---|---|---|---|
| 0–10' | Cả nhóm | Chốt màn hình bối cảnh chung, data fixture, nhiệm vụ chung | [ ] |
| 10–55' | Cá nhân | TV1 dựng A · TV2 dựng B · TV3 dựng C (dùng chung linh kiện & dữ liệu) | [ ] |
| 55–65' | Cá nhân | Thêm Edit, Undo, Evidence, cảnh báo độ bất định | [ ] |
| 65–75' | Kiểm tra chéo | TV1 thử B/C · TV2 thử A/C · TV3 thử A/B | [ ] |
| 75–80' | Cả nhóm | Chốt thứ tự luân phiên A/B/C, link công khai, nút reset | [ ] |

**Definition of Test-Ready**
- [ ] Self-guided — tester tự thao tác qua A, B, C không cần thuyết minh
- [ ] Cùng xuất phát điểm dữ liệu mẫu
- [ ] Realistic Fixture — không dùng Lorem Ipsum
- [ ] Visible Recovery Point — thấy được nút sửa / huỷ / quay lại
- [ ] Reset Path — đưa prototype về trạng thái ban đầu

**Prototype Annotation (ghi chú ẩn cho người điều phối)**

| | Option A | Option B | Option C |
|---|---|---|---|
| We expect the tester to… | | | |
| Watch for… | | | |
| Do not explain… | | | |

**🚪 GATE 4 — Test-ready**
- [ ] Người lạ tự mở link, tự hoàn thành cùng nhiệm vụ qua A, B, C và quay về màn hình đầu mà không ai giải thích/bấm hộ

🚩 Tránh: tester không biết bắt đầu từ đâu; một option được làm đẹp lấn át hai option kia.

---

## CHẶNG 5 — Chuẩn bị kịch bản thử nghiệm · 15 phút

- **Relevant Context Question** (≤ 2 phút đầu): "Gần đây bạn có từng gặp khó khăn khi ____________________ không?"
- **Outcome Task** (nói đích đến, không chỉ nút): "Trong tình huống này, bạn hãy thử sử dụng từng phương án thiết kế để ____________________"
- **Thứ tự luân phiên A/B/C:** Tester 1: ______ · Tester 2: ______ · Tester 3: ______

**7 hành vi quan sát:** First Action · Hesitation (> 3 giây) · Evidence Read/Ignored · Misunderstanding · Help Needed · Correction/Recovery · Selected Option & Trade-offs

**6 quy tắc điều phối:** chỉ tester chạm chuột/bàn phím · cùng một task cho cả 3 option · không giải thích icon · không lấp khoảng lặng · không hỏi "Bạn có thích không?" · hỏi dội ngược ("Theo bạn, tính năng này nên hoạt động thế nào?")

**3 câu cứu hộ khi bế tắc:**
1. "Bạn cứ thoải mái nói to ra những suy nghĩ đang có trong đầu nhé."
2. "Bạn dự định sẽ làm gì tiếp theo trên màn hình này?"
3. "Theo bạn, hệ thống nên phản hồi thế nào thì bạn thấy yên tâm nhất?"

---

## CHẶNG 6 — Test với 3 người dùng & chốt Next Change · 80 phút (test 60' + tổng hợp 20')

**Timeline 1 phiên (20 phút):** 0–2' chào & câu hỏi bối cảnh · 2–14' thử A/B/C (4'/option) · 14–18' phỏng vấn so sánh · 18–20' hoàn thiện Feedback Note

**Opening Script:** "Chào bạn, hôm nay nhóm mình đang thử nghiệm ba phương án thiết kế tương tác Người – AI khác nhau, hoàn toàn không phải kiểm tra năng lực của bạn. Không có câu trả lời đúng hay sai. Bạn cứ thoải mái thao tác và nói to những gì mình đang nghĩ; mình chỉ ngồi quan sát và hạn chế can thiệp để xem giao diện có tự giải thích được không nhé."

**Câu hỏi so sánh:**
1. "Trong tình huống thực tế này, bạn sẽ chọn Option A, B hay C? Vì sao?"
2. "Ở phương án đó, bạn muốn tự làm khâu nào nhất và sẵn lòng giao cho AI khâu nào?"
3. "Điểm nào ở phương án bạn chọn vẫn khiến bạn lấn cấn hoặc chưa thoải mái?"

### Prototype Feedback Note (mỗi thành viên 1 bản → `prototype-feedback-MãHọcViên.md`)

**Họ tên người phỏng vấn:** ____________ · **Tester / Bối cảnh:** ____________ · **Thứ tự đã thử:** ______

| Tiêu điểm | Ghi chép hành vi thực tế (Fact-First) |
|---|---|
| First Action — bấm/nhìn vào đâu đầu tiên? | |
| Hesitation — chỗ nào lúng túng, hiểu lầm? | |
| Evidence Checking — có xem nguồn / cảnh báo không? | |
| Control & Recovery — dùng nút nào để sửa khi chưa ưng? | |
| Selected Option | Option [ A / B / C ] |
| Trade-offs — sẵn sàng hy sinh gì để chọn phương án này? | |
| Counter-evidence — điều gì bất ngờ, đi ngược kỳ vọng của nhóm? | |

**4 tầng nhận thức**
1. **OBSERVED** (nguyên văn / thao tác, không suy đoán): ____________________
2. **INTERPRETED** (nhóm suy đoán nguyên nhân): ____________________
3. **DECIDED — NEXT CHANGE** (sửa gì ở vòng sau): ____________________
4. **STILL UNPROVEN** (chưa đủ dữ liệu sau 1 người thử): ____________________

### Group Feedback Synthesis · 20 phút (→ `group-feedback-synthesis.md`)

| Nội dung | Feedback 1 (Tester TV1) | Feedback 2 (Tester TV2) | Feedback 3 (Tester TV3) | Pattern / Điểm đối lập |
|---|---|---|---|---|
| First Action | | | | |
| Major Breakdown | | | | |
| Control Taken | | | | |
| Selected Option | Option ___ | Option ___ | Option ___ | |
| Key Trade-off | | | | |

- **Đúng MỘT Next Change nhóm chốt cho vòng sau:** ____________________
- **Dữ kiện cụ thể từ 3 phiên dẫn đến quyết định này:** ____________________
- **Still Unproven sau 3 phiên:** ____________________

**🚪 GATE 5 — Learning, Not Praise**
- [ ] 3 Feedback Notes độc lập
- [ ] Chỉ ra quy luật lặp lại hoặc mâu thuẫn giữa 3 người
- [ ] Chốt 1 Next Change cụ thể
- [ ] Nêu 1 ẩn số Still Unproven

🚩 Tránh: chỉ đếm phiếu "3 người chọn B" mà không giải thích hành vi; tuyên bố giải pháp đã thành công, sẵn sàng ra thị trường.

---

## AI Support Log (→ `ai-support-log.md`)

| Ai dùng | Công cụ | Mục đích | AI tạo ra gì | Nhóm đã sửa / bác bỏ gì |
|---|---|---|---|---|
| | | | | |

Được phép: gợi ý cơ chế Người – AI, sinh dữ liệu mẫu, canned AI output / kịch bản Wizard-of-Oz, viết HTML/CSS/JS, rà câu hỏi dẫn dắt.
Cấm: bịa trích dẫn / hành vi / phản hồi tester; "chuốt" dữ liệu thô làm mờ ranh giới sự thật – suy diễn; viết hộ phần đóng góp cá nhân và reflection.

---

## Pre-flight Checklist trước khi nộp

- [ ] Repo đúng tên `K5-Track1-Day19-TênNhóm` (không dấu, không cách)
- [ ] `TEAM.md` đủ họ tên + mã học viên
- [ ] `README.md` đủ 6 mục: (1) Case · (2) Hypothesis Problem · (3) Three Solution Options + link · (4) Đóng góp từng thành viên · (5) Dữ liệu kiểm thử & bài học · (6) AI Support Log
- [ ] `three-option-design-sheet.md` (hoặc link Figma/Doc)
- [ ] `prototype-link.md` — link 3 prototype A/B/C
- [ ] Mỗi thành viên có `prototype-feedback-MãHọcViên.md`
- [ ] `group-feedback-synthesis.md` có Pattern, Next Change, Still Unproven
- [ ] `ai-support-log.md` ghi rõ ai dùng vào việc gì
- [ ] Mọi link mở quyền "Anyone with the link can view"
- [ ] A/B/C dùng chung 70% bối cảnh (đối tượng, tình huống, nhiệm vụ, dữ liệu mẫu)
- [ ] Mỗi thành viên dán link repo vào Lab Submission
