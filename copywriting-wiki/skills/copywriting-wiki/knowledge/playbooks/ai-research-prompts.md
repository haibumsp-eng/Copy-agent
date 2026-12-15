---
title: AI Research Prompts (13-Prompt Sequence + Avatar/Desire/Angle/New-Information Prompts)
type: playbook
tags: [ai, research, prompts, avatar, mass-desire, angle, market-sophistication]
created: 2026-07-16
updated: 2026-08-07
sources:
  - "[[module-02-nghien-cuu]]"
  - "[[marketing-masterclass-avatar-training]]"
  - "[[marketing-masterclass-desire-training]]"
  - "[[marketing-masterclass-prompt-documents]]"
---

# AI Research Prompts (13-Prompt Sequence)

Quy trình research thần tốc bằng AI, dùng ChatGPT hoặc Claude.ai bản trả phí, bật **Deep Research** để có kết quả tốt nhất (nguồn: [[module-02-nghien-cuu]]). Chạy lần lượt từng prompt để thu thập: Ideal Customer Persona (ICP), [[voc|VOC]], thông tin sản phẩm, Unique Mechanism.

## Chuỗi 13 prompt

1. Examine website and product in detail, then write "got it".
2. Find competitors — search web for biggest brands selling similar products.
3. Define ideal customer persona (ICP) — age, gender, income, marital status, habits, values, desires, challenges, brands they like, beliefs.
4. Write ICP's goals and challenges NOT connected to the product.
5. List all objections ICP might have, rank by importance.
6. Find exact language ICP uses describing problems — search web for concrete examples or provide forums/review sites.
7. Write (in ICP's words) biggest pains & worst scenario, then best case scenario.
8. Write exact words/phrases competitors use to market to ICP — headlines, words, phrases, longer paragraphs.
9. List benefits & features of own product, then write UMP (Unique Mechanism of Problem) & UMS (Unique Mechanism of Solution) with multiple examples.
10. Give more UMP & UMS examples — read articles on how UMP & UMS work first, then write examples.
11. Correct UMPs — add effect/impact UMP has on subject, rewrite UMSs to logically fix main problem, write 6 short sentences explaining UMP & UMS.
12. Rewrite short explanations with more sentences (not longer, just more of them).
13. Read articles on 16 human desires & sales letter leads, then write core desire(s) applicable to ICP & how to market to it, write ICP's awareness level & how to market to it.

## Prompt bổ sung (Extra)

- **Extra goals**: family goals, love/relationship goals, financial goals, health goals, lifestyle goals, root problems, why ICP can't achieve goals, solutions they search for.
- **Extra headlines**: dùng template (What _____ know about _____, How do you _____, New discovery shows _____...) để tạo 3 ví dụ headline mỗi template.
- **Extra keywords**: viết keyword gây cộng hưởng/kích hoạt/tạo phản ứng cảm xúc ở ICP.

## Biến thể: Avatar Research Prompt (Marketing Masterclass, 2026-08-06)

Prompt khác, gốc từ course Marketing Masterclass (nguồn: [[marketing-masterclass-avatar-training]]), dùng khi cần
research để build avatar cụ thể theo [[avatar-building-framework]] thay vì ICP chung chung. Kể từ 2026-08-06, đây
là **chuẩn mặc định** khi người dùng yêu cầu ngắn gọn kiểu "nghiên cứu avatar cho [sản phẩm/niche]" — không cần gõ lại
prompt đầy đủ mỗi lần.

Khung prompt:

> "I'm conducting market research to discover high-potential customer avatars for [sản phẩm/niche]. The goal is to
> go beyond broad, generic audiences and focus on specific, scalable groups — large enough to support campaigns
> generating $1M+/month, while also being targeted enough to craft messaging that cuts through market noise and
> sophistication. Analyze documents/insights from: Amazon reviews, Facebook group discussions, Reddit threads,
> YouTube comments, TikTok comments, etc. Be precise and specific — avoid broad, generic categories."

**Nguyên tắc quan trọng nhất (trọng tâm cần nhấn mạnh)**: "Be precise and specific. Avoid broad, generic categories
like 'busy professionals' or 'health enthusiasts'." Thay vào đó, gộp demographic + desire/problem cụ thể thành 1
segment (ví dụ minh hoạ gốc: "working moms in their 30s struggling to find quick, healthy lunch options" thay vì
"busy professionals"; "women over 40 seeking natural ways to reduce wrinkles without Botox" thay vì "health
enthusiasts"). Đây chính là pattern combine category (demographic + desire) để tạo Sub Avatar đã học ở
[[avatar-building-framework]], không phải 1 category đơn lẻ.

Khác biệt với chuỗi 13-prompt ICP cũ ở trên: prompt này gọi thẳng output là "avatar" theo đúng Core 5 Categories,
và gắn rõ ngưỡng scale ($1M+/month, xem Stage 3 trong "How Many Avatars" ở avatar-building-framework) cùng
[[market-sophistication]] ("cuts through market noise and sophistication") ngay trong yêu cầu, thay vì tách riêng
ở prompt 13 như bên ICP.

Về nguồn tìm insight thật (Amazon/Facebook/Reddit/YouTube/TikTok) khi Claude thực hiện thay vì ChatGPT Deep
Research: dùng WebSearch để tìm quote/thảo luận thật tương đương, không sâu bằng 1 chế độ Deep Research chuyên
dụng — nếu cần đào cực sâu, chạy thêm prompt gốc trên ChatGPT/Claude.ai rồi đưa kết quả về để phân tích tiếp.

**Test thực tế 2026-08-06**: đã thử WebFetch trực tiếp trên Reddit (bị chặn cứng, "unable to fetch www.reddit.com")
và 1 trang review Amazon thật (lỗi 503, bot detection) — xác nhận Claude Code **không** lấy được nguyên văn từ 2
nguồn này. Facebook group/TikTok comment gần như chắc chắn cũng không truy cập được (đăng nhập/app-native). Khi
thử chạy prompt tương tự trên Claude app (claude.ai): output Step 1 ra được nhiều insight cụ thể, nhưng Claude app
tự xác nhận đây là **public articles tổng hợp, không phải quote trực tiếp từ 5 nguồn gốc** — nên số liệu cụ thể
(%, con số thành viên cộng đồng...) cần verify lại trước khi dùng trong copy thật cho khách hàng, không mặc định tin.


### Structure step by step (3 bước, sau phần khung prompt ở trên)

- **Step 1 — Lọc VOC**: từ nguồn thô đã thu thập, chỉ giữ câu **liên quan trực tiếp** tới niche cụ thể, **ngắn,
  impactful**, đúng ngôn ngữ mà audience relate được (nguyên tắc VOC, xem [[voc]]). Bỏ hết câu chung chung/lạc đề.
- **Step 2 — Liệt kê avatar ứng viên**: dùng tập câu đã lọc để brainstorm nhiều avatar khác nhau. Bắt buộc **không**
  gợi ý avatar cơ bản/quá quen thuộc (vd "stressed professional", "female hair loss", "beauty enthusiast") — phải
  gộp giai đoạn đời sống/vai trò xã hội cụ thể + vấn đề cụ thể (vd "menopausal women experiencing hair loss",
  "married men struggling with hair loss"). Mục tiêu: avatar đủ cụ thể để research sâu hơn và làm advertorial
  riêng cho từng avatar.
- **Structure for Each Avatar** (output cuối, strict — không thêm chữ trước/sau): `# AVATAR NAME`, **Avatar
  explanation** (nhóm người + problem + desired outcome), **Avatar desire** (deep/specific, không chung chung),
  **Awareness Level** (theo [[awareness-stages]] của Breakthrough Advertising — không phải 1 trong 5 category ở
  đây), **How the problem affects their life** (3 pain point cụ thể, đúng ngôn ngữ khách), **Objections** (3 objection
  tiềm năng — lớp Obstacle/Objection ở [[customer-research]], không phải 1 trong 5 category ở avatar-building-framework).

**Quan trọng — structure này KHÔNG map đủ 5 category**: Emotion, Behavior, và Demographic tường minh đều **vắng
mặt** khỏi structure trên, và không có bước Sub Avatar tường minh (Core→Sub) như trong Avatar Training video. Khi
Claude thực hiện prompt này, output phải theo đúng structure strict ở trên (không thêm phần phân tích 5 category
vào bên trong) — nhưng **luôn kèm thêm 1 đoạn chú thích riêng trong chat** (ngoài structure, không lẫn vào output),
chỉ ra mỗi avatar đang thực chất kéo từ category nào (Desire/Experience/Emotion/Behavior/Demographic) và có phải
Core hay Sub Avatar theo [[avatar-building-framework]], để người dùng kiểm tra chất lượng avatar mà không làm hỏng format
strict yêu cầu.

## Biến thể: Desire Research Worksheet (Marketing Masterclass Part 3, 2026-08-07)

Worksheet thực hành research desire, gốc từ [[marketing-masterclass-desire-training]] (Part 3 — How To Find
Desires), dùng **trước khi** build avatar (xem [[avatar-building-framework]] mục Category 1 — nguyên văn tài liệu:
"Why you need to understand Desire before creating an Avatar?"). Ví dụ minh hoạ gốc: brand collagen.

Template 3 mục (mẫu tên "[Tên Brand]:"):
- **Desires (Wants/Needs)**: liệt kê câu "I want X" — đúng công thức check desire ở Category 1.
- **Customer Language Snippets**: câu nguyên văn thật từ Amazon review, Reddit, YouTube comment (đổi tên từ "Review
  Snippets" ban đầu — mở rộng nguồn ngoài Amazon/Shopify).
- **Ad Ideas**: ý tưởng creative nảy ra trong lúc research, ghi lại ngay không chờ xong hẳn phần desire.

Quy trình: đọc nhiều Amazon review/Reddit thread/YouTube comment thật của niche đó → dán các câu/comment thật vào
AI, hỏi thẳng: "*Hey [ch]at based off of these comments, what would be the desire that people actually have?*" →
lấy kết quả, tự viết lại/tinh chỉnh thành câu "I want X" cụ thể, không chép nguyên văn AI trả lời.

**Kỹ thuật đáng chú ý — surface desire → core instinct → desire sắc hơn**: khi desire viết ra còn mờ nhạt, xác định
xem nó thực chất chi phối bởi instinct nào trong 6 Mass Instinct (xem [[mass-desire-and-headline-strategy]]), rồi
viết lại thành desire sắc hơn theo đúng màu instinct đó. Ví dụ từ worksheet gốc: "I want to work out without joint
pain" → xác định instinct thật là **Status** (không phải Health trực giác ban đầu) → viết lại "I want li[f]t big
weights at the gym".

## Biến thể: Angle Identifier Prompt (Marketing Masterclass, 2026-08-07)

Prompt tạo marketing angle + hook từ Sub Avatar đã build (nguồn: [[marketing-masterclass-prompt-documents]], khái
niệm nền xem [[angle-vs-concept]]). Chuẩn mặc định khi người dùng yêu cầu ngắn gọn "tìm angle cho [sản phẩm/avatar]".

Yêu cầu prompt: với mỗi Sub Avatar, tìm 3 angle tiềm năng bằng cách soi vào attribute đau/cụ thể nhất của avatar
đó, đóng khung thành vấn đề từ góc nhìn họ, chuyển thành "reason to buy" dễ đồng cảm. Với mỗi angle, viết 3 hook/
headline (direct, không indirect). Angle/hook mạnh nhất phải xếp đầu, kèm nhắc rõ: **không cần test riêng từng
angle** — có thể gộp thành 1 concept test "multiple angles" với hook mạnh nhất.

Output theo đúng format "Perfect Output" mẫu: mỗi Sub Avatar → xếp hạng ưu tiên (⭐ mạnh nhất) → mỗi angle gồm
Reason to Buy + Hook + "Inspired by" (pattern hook nào được mượn cấu trúc) → cuối cùng có "Testing Priority" chỉ rõ
nên test cái nào trước.

## Biến thể: New Information Research Prompt (Marketing Masterclass, 2026-08-07)

Prompt research "thông tin mới" để vượt qua market sophistication cao (nguồn: [[marketing-masterclass-prompt-documents]],
chi tiết đầy đủ tại [[market-sophistication]] mục "Cách tìm thông tin mới cho Level 3+"). Chuẩn mặc định khi
yêu cầu ngắn gọn "research thông tin mới cho [sản phẩm]".

Yêu cầu prompt: research 5 nhóm (Recent Scientific Discoveries, Emerging Market Trends, Industry Developments,
Novel Mechanisms or Benefits, Untapped Angles), chỉ lấy thông tin 12-24 tháng gần nhất chưa bị thị trường khai
thác. Output mỗi finding: Source (nguồn+ngày) → Why it's NEW → How to use ethically (giáo dục, không fear-monger)
→ 3 hook mẫu.

Về nguồn tìm thông tin thật (nghiên cứu khoa học, industry report) khi Claude thực hiện: dùng WebSearch — hiệu quả
hơn hẳn so với việc tìm quote VOC từ mạng xã hội (đã test trước đó bị chặn ở Reddit/Amazon), vì nghiên cứu khoa
học/industry report thường công khai, được index tốt, không bị bot-block như Reddit/Amazon.

## Liên quan

- [[customer-research]] — prompt 3-8 sản xuất trực tiếp nguyên liệu cho 6 lớp customer research.
- [[product-research]] — prompt 9-12 sản xuất UMP/UMS, xem thêm phần "UM of Problem vs UM of Solution" ở trang đó.
- [[awareness-stages]] — prompt 13 map thẳng vào 5 giai đoạn awareness.
- [[market-research-methods]] — quy trình thủ công tương ứng, dùng khi không có công cụ Deep Research hoặc cần đối chiếu chéo.
- [[module-02-nghien-cuu]] — nguồn gốc thông tin (chuỗi 13-prompt ICP).
- [[avatar-building-framework]] — Core 5 Categories mà Avatar Research Prompt nhắm tới xây dựng; pattern combine category (demographic+desire) chính là nguyên lý đằng sau "Be precise and specific".
- [[marketing-masterclass-avatar-training]] — nguồn gốc Avatar Research Prompt.
- [[marketing-masterclass-desire-training]] — nguồn gốc Desire Research Worksheet (Part 3).
- [[mass-desire-and-headline-strategy]] — taxonomy 6 Mass Instinct dùng trong kỹ thuật "surface desire → core instinct".
- [[angle-vs-concept]] — khái niệm nền cho Angle Identifier Prompt.
- [[market-sophistication]] — mục "Cách tìm thông tin mới" khớp trực tiếp New Information Research Prompt.
- [[marketing-masterclass-prompt-documents]] — nguồn gốc Angle Identifier + New Information Research Prompt.
- [[market-position-diagnosis]] — quy trình research sophistication 4 bước (Ad Library/Amazon 3-sao/Forum/ads chạy 6+ tháng) trùng 1 phần với các prompt ở đây.
- [[copywriting-techniques-toolkit]] — có 5 AI Prompt riêng (Voice Extraction, Open Loops, Bucket Brigades, Sensory Language, Takeaway/Disqualification), nhưng là prompt sinh-copy dùng avatar file có sẵn, khác mục đích research của các prompt ở trang này.
- [[ad-breakdown-toolkit]] — có 2 AI Prompt riêng (AI Winning Ad Deconstruction, Comparing Manual to AI Analysis), nhưng là prompt phân tích/breakdown 1 ad có sẵn, khác mục đích research của các prompt ở trang này.
