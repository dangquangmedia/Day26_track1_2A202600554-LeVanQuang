# 03. Market Positioning Memo

## Câu hỏi memo

**Idea của tôi có fundable trong bối cảnh gọi vốn hiện tại không, và tôi cần bằng chứng gì để chứng minh điều đó?**

## Memo

Idea **AI tóm tắt bài giảng thông minh** có thể fundable, nhưng hiện tại nên định vị ở mức **pre-seed / accelerator**, chưa nên gọi như một deal Seed lớn hoặc Series A. Lý do là thị trường gọi vốn hiện tại chọn lọc hơn: early-stage khó hơn, số deal ít hơn, check size co lại và investor đòi hỏi founder phải chứng minh rõ market need, differentiation, unit economics và KPI tới vòng tiếp theo. Với bối cảnh đó, một sản phẩm chỉ pitch là “AI tóm tắt bài giảng” sẽ dễ rơi vào bẫy **Unclear differentiation — we’re using AI!!!**. Để fundable, sản phẩm cần được định vị lại thành **AI-native learning package service**, tức là bán kết quả học tập hoàn chỉnh thay vì bán một công cụ summarize đơn lẻ.

Luận điểm đầu tư nên là: người học, sinh viên, trung tâm đào tạo và doanh nghiệp có quá nhiều bài giảng dạng video/audio/text nhưng thiếu thời gian biến chúng thành tài liệu ôn tập có cấu trúc. Sản phẩm giải quyết pain point này bằng workflow: upload bài giảng → transcript → summary → outline → notes → quiz → flashcard → kế hoạch ôn tập. Như vậy, sản phẩm không cạnh tranh trực diện với tính năng summarize của ChatGPT/Gemini/Claude, mà cạnh tranh bằng **workflow giáo dục, output có thể dùng ngay, dữ liệu bài giảng tiếng Việt, đánh giá chất lượng tóm tắt/quiz và tích hợp vào thói quen học tập**.

### 1. Fundability assessment

**Có fundable ở pre-seed nếu chứng minh được 3 nhóm bằng chứng:**

1. **Provable market need:** người học thật sự có nhu cầu xử lý bài giảng dài thành notes/quiz/flashcard, không chỉ thử cho vui. Bằng chứng cần có: số file upload, số bài giảng xử lý/tháng, tỷ lệ user quay lại sau 7 ngày/30 ngày, feedback trước/sau khi dùng.
2. **Differentiated product:** không phải chatbot summarize, mà là learning workflow. Bằng chứng cần có: output so sánh với prompt summarize thường, rubric đánh giá chất lượng notes/quiz, khả năng cá nhân hóa theo môn học/mục tiêu ôn tập.
3. **Compelling financials:** chi phí AI không được vượt quá doanh thu. Cần có gross margin, cost per processed hour, conversion free-to-paid và CAC sơ bộ.

### 2. Unit economics sơ bộ

Đây là estimate cho mô hình B2C student subscription, cần thay bằng số thật sau pilot.

| Chỉ số | Estimate |
|---|---:|
| Giá gói cá nhân | 79.000 VND/user/tháng |
| Giới hạn sử dụng giả định | 5 giờ audio/video hoặc text tương đương/tháng |
| Chi phí AI transcription + LLM + storage | 25.000 VND/user/tháng |
| Contribution margin | 54.000 VND/user/tháng |
| Gross margin ước tính | ~68% |

Công thức:

> Contribution margin = Doanh thu trên 1 khách hàng − Chi phí phục vụ 1 khách hàng  
> = 79.000 − 25.000 = 54.000 VND/user/tháng

Với B2B pilot cho trung tâm đào tạo/trường học, có thể test gói:

| Chỉ số | Estimate |
|---|---:|
| Giá gói B2B pilot | 2.500.000 VND/tổ chức/tháng |
| Chi phí xử lý AI + storage + support | 700.000 VND/tổ chức/tháng |
| Contribution margin | 1.800.000 VND/tổ chức/tháng |
| Gross margin ước tính | ~72% |

B2B có khả năng margin tốt hơn nếu giới hạn usage rõ và bán theo lớp/trung tâm. Tuy nhiên, sales cycle dài hơn và cần chứng minh privacy, chất lượng nội dung, quyền dữ liệu bài giảng.

### 3. Cash needs / runway

Nhu cầu vốn hợp lý cho 12 tháng tới: **US$80K–120K pre-seed / accelerator round**.

Phân bổ đề xuất:

| Hạng mục | Tỷ trọng | Mục đích |
|---|---:|---|
| Product & engineering | 40% | Hoàn thiện upload video/audio/text, transcript, notes, quiz, flashcard, user dashboard |
| AI compute/API/storage | 20% | Xử lý audio/video, LLM generation, vector storage, logging quality |
| Pilot & sales | 20% | Chạy pilot với lớp học, trung tâm, corporate training |
| UX/content/evaluation | 10% | Rubric đánh giá tóm tắt/quiz, template theo môn học, onboarding |
| Legal/admin/privacy | 10% | Điều khoản dữ liệu, privacy policy, hợp đồng pilot, vận hành cơ bản |

Mục tiêu của vòng này không phải scale lớn ngay, mà là chứng minh **repeat usage + willingness to pay + cost structure**.

### 4. KPI cần đạt trước vòng gọi vốn tiếp theo

Trong 6–12 tháng sau pre-seed, cần đạt các KPI sau:

| Nhóm KPI | Mốc cần đạt |
|---|---|
| Usage | 1.000 MAU, 1.000–2.000 bài giảng được xử lý/tháng |
| Retention | D7 retention > 30%, D30 retention > 15% đối với nhóm học viên dùng thật |
| Revenue | 200 paid B2C users hoặc 5–10 B2B pilot trả phí |
| Quality | >80% output được user đánh giá “dùng được sau chỉnh sửa nhẹ” |
| Unit economics | Gross margin >50% sau chi phí AI trực tiếp |
| Conversion | Free-to-paid conversion 3–5% với B2C hoặc 20–30% pilot-to-paid với B2B |
| Differentiation | Có benchmark so sánh output learning package với generic summarization |

### 5. Rủi ro chính và cách xử lý

**Rủi ro 1: bị copy bởi model lớn hoặc LMS lớn.**  
Cách xử lý: tập trung vào workflow học tập end-to-end, template theo môn, evaluation rubric, tích hợp LMS, lịch ôn tập, quiz/flashcard, feedback loop.

**Rủi ro 2: chi phí AI cao làm margin thấp.**  
Cách xử lý: giới hạn usage theo gói, cache transcript, dùng model nhỏ cho task đơn giản, batch processing, đo cost per processed hour.

**Rủi ro 3: user dùng một lần rồi bỏ.**  
Cách xử lý: chuyển từ “tóm tắt 1 lần” sang “learning system”: lưu môn học, theo dõi tiến độ, quiz nhắc lại, flashcard spaced repetition.

**Rủi ro 4: B2B education sales cycle dài.**  
Cách xử lý: bắt đầu bằng pilot nhỏ với trung tâm đào tạo/corporate training, nơi quyết định nhanh hơn trường học công lập.

## Kết luận

Idea này **có fundable**, nhưng phải tránh pitch mơ hồ kiểu “chúng tôi dùng AI để tóm tắt bài giảng”. Cách pitch đúng hơn là:

> Chúng tôi biến bài giảng dài thành learning package có thể học ngay: transcript, summary, notes, quiz, flashcard và kế hoạch ôn tập — giúp người học tiết kiệm thời gian, giúp trung tâm đào tạo tái sử dụng nội dung bài giảng và đo được hiệu quả học tập.

Điều cần chứng minh trước khi gọi vốn: có user thật, retention thật, willingness to pay thật, chi phí AI/user thấp hơn doanh thu/user, và output tốt hơn rõ ràng so với generic AI summarization.
