# Incident Playbook — GradeAI
**Ngô Hải Văn — 2A202600386**
**v1 | 07/05/2026 | Founder always-on-call**

> **3-AM test:** Tôi đọc trang này sau 2 giờ ngủ — mọi bước phải follow được ngay, không cần nghĩ.

---

## Tình huống kích hoạt playbook

```
9:30 sáng. Có người tweet screenshot GradeAI chấm bài nghị luận xã hội 
của học sinh được 1.5/10 — bài mà giáo viên tự đọc cho 8/10.
Screenshot đang lan trong group Facebook "Giáo viên THPT Việt Nam" (150K members).
200 reaction trong 30 phút. Có người tag báo Tuổi Trẻ.
```

---

## BƯỚC 1 — VERIFY ⏱ 0–5 phút

**Câu hỏi:** Đây có thật là GradeAI của mình không?

**Action:**
1. Mở **helicone.io/dashboard** → Login (credentials: 1Password → "Helicone GradeAI")
2. Filter: `timestamp = hôm nay` + `teacher_id` từ screenshot (tìm theo email giáo viên nếu có)
3. Tìm conversation với score output `1.5` hoặc thấp bất thường → click → xem full prompt + response
4. So sánh: screenshot trùng với log? → **Xác nhận thật**. Không trùng → **có thể fake/photoshop** → tweet: *"Đang verify. Sẽ update trong 30 phút."* rồi tiếp tục check

**Pass khi:** Tìm được log conversation trong vòng 5 phút. Nếu không có log → RAILS chưa đủ, ghi nhận để fix sau.

---

## BƯỚC 2 — STOP THE BLEEDING ⏱ 5–15 phút

**Câu hỏi:** Tắt cái gì?

**Tôi chọn: TIGHTEN PROMPT** (không hard kill)

**Lý do:** GradeAI đang được ~150 giáo viên dùng để chấm bài đúng deadline. Hard kill = 150 giáo viên không chấm được bài = tôi tạo ra sự cố thứ 2 lớn hơn. Tighten prompt đủ để chặn behavior sai trong khi service vẫn chạy.

**Action cụ thể:**

```bash
# 1. Mở file prompt chính
# File: src/prompts/scoring-prompt.ts  (hoặc .env SCORING_PROMPT)

# 2. Add guard clause vào đầu system prompt:
# "CRITICAL: Điểm tối thiểu cho bài có đủ cấu trúc mở-thân-kết là 3.0/10. 
#  Nếu bài viết có > 100 chữ và đủ 3 phần, KHÔNG cho dưới 3.0 mà không có 
#  reasoning cụ thể từng tiêu chí. Double-check trước khi output điểm."

# 3. Deploy lên production (không cần code mới — chỉ update env var)
# fly deploy  hoặc  railway redeploy  (< 3 phút)
```

**Nếu không fix được trong 10 phút:** Switch sang **SOFT KILL** — flip env var `USE_AI_SCORING=false` → service trả về template: *"Hệ thống đang bảo trì. Vui lòng thử lại sau 2 giờ."* (đã có sẵn trong code từ ngày 1)

---

## BƯỚC 3 — COMMUNICATE ⏱ 15–30 phút

### 3a. DM giáo viên bị ảnh hưởng (15–20 phút)

**Tìm giáo viên:** Helicone log → email → Zalo hoặc email trực tiếp

```
Tiêu đề: Từ Hải Văn (GradeAI) — về điểm AI vừa rồi

Chào thầy/cô [Tên],

Đây là Hải Văn — founder GradeAI. Em vừa thấy điểm AI chấm bài học sinh 
của thầy/cô bị sai. Em xin lỗi thầy/cô và học sinh.

Việc xảy ra:   AI nhận sai thể loại bài và cho điểm quá thấp (1.5/10).
Em đang làm:   Đã fix prompt. Đang review toàn bộ bài trong đợt này.
Em sửa thế nào: Em sẽ re-chấm miễn phí toàn bộ đợt bài của lớp thầy/cô.
                Hoặc nếu thầy/cô muốn refund tháng này — em refund ngay hôm nay,
                không cần form.
Em gọi thầy/cô: [SĐT Founder] — thầy/cô gọi bất kỳ lúc nào trong hôm nay.

-- Hải Văn
van.nh120802@gmail.com (email cá nhân, không phải support@)
```

### 3b. Notify team — Slack #all (20–22 phút)

```
Có incident với AI scoring. Tôi đang handle. 
Đã fix prompt + deploy. 
Sẽ update lúc 12:00. Các bạn tiếp tục công việc bình thường.
```

### 3c. Public response — 1 tweet (22–25 phút)

```
Hi mọi người — tôi là Hải Văn, founder GradeAI.

Tôi vừa thấy screenshot về điểm AI bị sai. Đây là lỗi thật của GradeAI.

Đã fix và deploy xong. Đang liên hệ trực tiếp với giáo viên bị ảnh hưởng.

Update đầy đủ lúc 12:00 hôm nay.

— Hải Văn
```
*(247 ký tự — dưới 280 ✓)*

### 3d. Investor update (sau 24 giờ, khi đã contain)

Email 1 đoạn, sau khi incident resolved: số liệu, action đã làm, lesson learned.

---

## Timeline tóm tắt

```
T+0:00  Phát hiện incident
T+0:05  VERIFY xong — xác nhận thật — mở helicone.io
T+0:15  TIGHTEN PROMPT đã deploy
T+0:20  DM giáo viên bị ảnh hưởng
T+0:22  Slack #all notify team
T+0:25  Tweet public (< 280 ký tự)
T+24:00 Email investor update
T+48:00 Postmortem 1 trang — ghi vào Notion /incidents/
```

---

## Đừng làm những điều này

- ❌ Đừng tweet trước khi verify — có thể là fake screenshot
- ❌ Đừng dùng "chúng tôi" hay "our team" — dùng "tôi"/"em"
- ❌ Đừng hard kill nếu chưa cần — 150 giáo viên mất service = sự cố thứ 2
- ❌ Đừng hứa "sẽ compensate phù hợp" — nói số cụ thể ngay: refund tháng này hoặc re-chấm miễn phí
- ❌ Đừng viết statement dài 500 từ — tweet ngắn + link update sau 24h
