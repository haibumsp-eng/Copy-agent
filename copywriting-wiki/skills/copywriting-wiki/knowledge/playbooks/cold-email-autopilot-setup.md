---
title: Cold Email Autopilot Setup
type: playbook
tags: [cold-email, automation, outreach, tools]
created: 2026-07-22
updated: 2026-07-22
sources:
  - "[[module-11-cold-email-autopilot]]"
---

# Cold Email Autopilot Setup

Quy trình kỹ thuật để tự động hoá cold email ở quy mô lớn (nguồn: [[module-11-cold-email-autopilot]]). Đây là bản chi tiết hoá cột **Autopilot** trong bảng so sánh Sniper/Shotgun/Autopilot đã có ở [[cold-email-outreach-playbook]] — dùng khi đã scale xong, không phải bước đầu tiên.

## Khi nào dùng Autopilot (nhắc lại từ nguyên tắc chung)

**Bắt đầu Manual (Sniper), chuyển dần sang Automated (Autopilot) khi đã scale:**

- Tháng 1-3: Manual — học điều gì hiệu quả, tinh chỉnh message, có tiền nhanh.
- Tháng 4+: Thêm Automated — lấy đúng script đã chứng minh hiệu quả ở bước Manual, setup tự động hoá, chạy song song với Manual (không thay thế hoàn toàn).

Lý do: Automated một mình cho reply rate thấp hơn nhiều (3-10% so với 30-50% của Manual) vì personalization thấp, nhưng bù lại volume không giới hạn (500-2000 email/ngày so với 10-20/ngày). Kết hợp cả 2 cho ROI tốt nhất theo thời gian.

## Quy trình 5 bước

### Bước 1: Setup email tool

| Tool | Giá | Đặc điểm | Phù hợp |
|---|---|---|---|
| **Apollo.io** | $49-99/tháng | Có sẵn database prospect + email automation + landing page | Khuyến nghị cho người mới bắt đầu autopilot (all-in-one) |
| HubSpot | $50-120/tháng | Email sequence + CRM, reporting tốt | B2B chuyên nghiệp |
| Outreach | $200+/tháng | Automation nâng cao, AI, collaboration team | Agency |
| Lemlist | $99+/tháng | Personalization at scale, video email | Chiến dịch sáng tạo |
| GMass | $30+/tháng | Chạy qua Gmail, rẻ | Solo, ngân sách thấp |

Setup checklist: chọn tool → tạo account → kết nối email → verify sending domain → test gửi thử (không gửi cho người thật). Thời gian: 2-3 giờ.

### Bước 2: Nghiên cứu target audience

Xác định rõ trước khi tìm list: loại công ty, industry/niche, quy mô công ty (1-10/10-50/50-200/200+, thường bỏ qua 200+), địa điểm, chức danh cần target (Founder/Marketing Manager/CEO...), đặc điểm công ty (mới thành lập sau 2015, đang tăng trưởng, mới gọi vốn...). Ghi lại thành 1 "target profile" cụ thể để tool tìm đúng prospect. Thời gian: 1-2 giờ.

### Bước 3: Lọc list

Nguồn list: tool tự tìm (Apollo/HubSpot), mua từ Hunter.io/ZoomInfo/RocketReach ($200-500 cho 5K email), hoặc scrape thủ công (LinkedIn, chính xác cao nhưng tốn thời gian, phù hợp list nhỏ).

Lọc bỏ: email sai format, trùng lặp, chưa verify, công ty đã liên hệ rồi, spam trap, công ty quá lớn (thường quá tự động hoá). Dùng tool verify email (Apollo built-in, ZeroBounce, EmailListVerify) để loại bounce trước khi gửi. Ví dụ thực tế: từ 10.000 email raw, sau khi lọc còn khoảng 6.500 (65%) email sạch. Deliverability sau khi lọc kỹ: 85-90% (so với 60-70% nếu không lọc). Thời gian: 3-5 giờ cho list 5-10K.

### Bước 4: Viết template dùng variable

Khác biệt so với Manual: Manual dùng 5 đoạn, ~300 từ, personalize sâu (3-5 chi tiết); Automated dùng 2-3 đoạn, 100-150 từ, personalize nhẹ (1-2 variable).

Cấu trúc:
```
Subject: [Variable] + [hook tò mò]

Hi {{firstName}},

[Hook - lý do bạn email]
[Offer/value statement]
[CTA/câu hỏi]

Best,
[Tên]

P.S. [Hook thêm hoặc cho phép opt-out]
```

Variable an toàn (hầu hết tool hỗ trợ): `{{firstName}}`, `{{lastName}}`, `{{companyName}}`, `{{jobTitle}}`, `{{industry}}`. Tránh variable rủi ro (`{{specificDetail}}`, `{{customResearch}}`) vì dễ sai khi không verify từng người — dùng offer chung chung thay vì giả vờ personalize sâu. Checklist: ngắn (100-150 từ), tối đa 1-2 variable, offer chung chung, CTA rõ, có P.S. cho phép opt-out, plain text (không format phức tạp), mobile-friendly. Thời gian: 2-4 giờ.

### Bước 5: Chạy campaign

- **Upload list**: file CSV, tool tự validate và loại email sai.
- **Tạo sequence**: ví dụ 4 email — Email 1 (ngày 1, pitch đầu) → delay 4-5 ngày → Email 2 (follow-up #1, bump + social proof) → delay 4-5 ngày → Email 3 (follow-up #2, góc nhìn khác) → delay 4-5 ngày → Email 4 (follow-up cuối).
- **Cấu hình gửi**: volume 50-100/ngày (ramp up từ từ để tránh bị đánh dấu spam), auto-pause sequence khi có reply, auto-remove hard bounce, auto-remove khi unsubscribe (bắt buộc theo luật CAN-SPAM).
- **Monitor hàng tuần**: open rate (mục tiêu 20-35%), reply rate (mục tiêu 6-10%), bounce rate (mục tiêu <5%), unsubscribe rate (mục tiêu <2%). Nếu open rate thấp → đổi subject line/kiểm tra deliverability. Nếu reply rate thấp → đổi copy/offer/target audience. Nếu bounce cao → lọc list kỹ hơn.
- **Scale**: khi campaign đã chứng minh hiệu quả, chạy lại với list mới cùng tiêu chí để nhân đôi kết quả.

Tổng thời gian setup: 10-15 giờ (1 lần). Ongoing: 1 giờ/tuần monitor.

## Setup domain riêng

**Vì sao cần thiết**: Gmail/email miễn phí bị flag spam nhiều hơn (deliverability chỉ 60-70%, không setup được SPF/DKIM). Domain riêng đạt 85-90% deliverability, chuyên nghiệp hơn, và cho phép authenticate bằng SPF/DKIM.

**Bước 1 — Chọn domain**: ngắn (1-2 từ), branded (tên cá nhân hoặc tên công ty), dùng đuôi `.com`/`.io`/`.co` (tránh `.tk`/`.ml`/`.ga` vì bị coi là domain spam, tránh có gạch ngang/số vì trông rẻ tiền).

**Bước 2 — Mua domain**: Namecheap hoặc GoDaddy, $9-15/năm, 10-15 phút.

**Bước 3 — Setup email với domain**:
- Option A (đơn giản): email forwarding — domain forward về Gmail cá nhân, miễn phí.
- Option B (chuyên nghiệp hơn, khuyến nghị): Google Workspace, $6/tháng/account, đầy đủ tính năng Gmail.

**Bước 4 — Verify với email tool**: kết nối domain email vào Apollo/HubSpot (Settings → Email accounts → Add → authenticate).

**Bước 5 — SPF/DKIM**: 2 bản ghi DNS chứng thực email thật sự đến từ domain của bạn (không phải giả mạo). Tool (Apollo) cung cấp sẵn record để dán vào DNS settings của domain (TXT record), chờ 24 giờ để verify. Tăng deliverability 10-20%.

**Chi phí năm đầu**: domain $10 + email (Google Workspace) $72 + email tool (Apollo) $600 = ~$682/năm (~$57/tháng). Với ước tính bảo thủ 1 deal/tháng ($1.000), ROI ≈ 17.5x.

## Sai lầm thường gặp

- Automate quá sớm, trước khi biết cách viết hiệu quả (nên test bằng Manual trước).
- Dùng tool rẻ + setup sơ sài.
- Chỉ dùng Automated, bỏ hẳn Manual (mất khả năng personalize khi cần cho deal lớn).
- Nghĩ "set and forget" — automated vẫn cần monitor hàng tuần (deliverability giảm dần, list cũ đi, campaign fatigue).
- Dùng Gmail thay vì domain riêng cho autopilot.
- Bỏ qua SPF/DKIM.
- Dùng đuôi domain rẻ tiền (.tk, .ml).

## Liên quan

- [[cold-email-outreach-playbook]] — bảng so sánh Sniper/Shotgun/Autopilot, playbook này là bản chi tiết hoá cột Autopilot.
- [[module-09-cold-email-ban-tia]] — nguồn gốc khái niệm 3 phương pháp.
- [[module-11-cold-email-autopilot]] — nguồn gốc thông tin.
- [[lead-finding-methods]] — các nguồn tìm lead khác (thủ công), bổ sung cho bước lọc list ở đây.
