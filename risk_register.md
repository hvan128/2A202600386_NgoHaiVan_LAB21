# Risk Register — GradeAI
**Ngô Hải Văn — 2A202600386**
**v1 | 07/05/2026**

---

## Baseline

| Metric | Số |
|---|---|
| Burn rate | ~100M VND/tháng |
| Initial runway | ~23 tháng (2,300M VND) |
| Quy đổi | 100M VND mất = **1 tháng runway** |
| $1 ≈ 25,000 VND | → $5K = 2 tuần runway / $50K = 5 tháng / $500K = toàn bộ runway |

---

## Risk 1 — Vendor: Anthropic Rate Limit trong mùa thi

**Type:** Vendor

**If** Anthropic giữ Tier 1 rate limit (50K tokens/min) khi toàn bộ 150+ giáo viên đồng loạt chấm bài trong đợt thi học kỳ (tháng 12 và tháng 5),
**then** GradeAI trả về lỗi 429 cho hàng loạt giáo viên đúng deadline nộp điểm → GV không chấm được, deadline trường bị lỡ → 40% users churn trong 1 tuần,
**leading to** mất ~40% MRR (ước tính: mất 4M VND/tháng × 6 tháng khó recover) + chi phí support/refund ~ tổng **1.5 tháng runway mất**.

| Dimension | Score | Lý do |
|---|---|---|
| **Likelihood** | **3** | Mùa thi có thể dự đoán được, nhưng rate limit có thể upgrade nếu tôi request sớm |
| **Impact** | **2** | 1-2 tháng runway — nghiêm trọng nhưng không kill ngay |
| **Score (L×I)** | **6** | → Quadrant: **Watch** |

**Mitigation sơ bộ:**
- Apply Tier 2 limit với Anthropic **1 tháng trước mùa thi** (có thể request qua console)
- Implement async queue với retry logic + giáo viên thấy "đang xử lý" thay vì lỗi
- Fallback: queue bài vào off-peak hours (sau 22:00)

---

## Risk 2 — Customer-facing: AI chấm sai → Giáo viên không review → Học sinh khiếu nại ← **KILL ZONE**

**Type:** Customer-facing

**If** Claude Sonnet hallucinate rubric scoring (ví dụ: đọc nhầm thể loại bài văn, cho 2/10 thay vì 8/10 vì confuse nghị luận xã hội với miêu tả), và giáo viên tin tưởng AI accept mà không đọc lại bài gốc (xảy ra khi giáo viên vội — cuối tiết hoặc họp trường),
**then** giáo viên trả điểm sai cho học sinh → học sinh/phụ huynh phát hiện → khiếu nại lên Sở GD&ĐT → báo giáo dục đưa tin *"AI chấm bài sai, học sinh chịu oan"* → viral trong cộng đồng giáo viên VN → toàn bộ trường pilot ban GradeAI,
**leading to** mất 80% user base trong 2 tuần (từ 50 GV xuống ~10 GV) → MRR drop ~8M VND/tháng × 6+ tháng khó recover + legal exposure = **ước tính 5 tháng runway mất** (500M VND).

| Dimension | Score | Lý do |
|---|---|---|
| **Likelihood** | **4** | OCR error rate 15-20% (per roadmap). Giáo viên busy thực tế. Air Canada pattern xảy ra ở VN không khác. |
| **Impact** | **4** | 3-6 tháng runway — near-fatal cho seed startup |
| **Score (L×I)** | **16** | → Quadrant: **🔴 KILL ZONE** |

**Mitigation sơ bộ (founder-implementable trong 1 tuần):**
- UX hardgate: nếu `confidence < 70%` → **không cho confirm điểm** cho đến khi giáo viên click "Đã đọc bài gốc" ($0)
- Thêm dòng disclaimer ở mọi score card: *"Điểm này do AI gợi ý. Quyết định cuối là của thầy/cô."* (30 phút code)
- Weekly audit: Helicone filter `edit_rate > 0.5` → những bài GV sửa > 50% → review prompt gap

---

## Risk 3 — Founder-bandwidth: Founder ốm trong mùa thi học kỳ 1

**Type:** Founder-bandwidth

**If** tôi (Founder = sole developer + product owner + customer support) bị ốm hoặc không available 3-5 ngày liên tiếp trong tháng 12 (đúng đợt thi học kỳ 1 — peak usage),
**then** critical bug trong pipeline OCR hoặc Claude API không có ai fix, 150+ giáo viên không upload được bài hoặc nhận lỗi liên tục → mass refund request + churn trong peak season → không phục hồi được trước học kỳ 2,
**leading to** mất 60% user base trong tháng 12-1 = MRR drop ~6M VND/tháng × 3 tháng recovery = **3 tháng runway mất** (300M VND).

| Dimension | Score | Lý do |
|---|---|---|
| **Likelihood** | **2** | Ít xảy ra nhưng KHÔNG phải 0 — single point of failure thật sự |
| **Impact** | **3** | 3 tháng runway — nghiêm trọng nhưng startup vẫn sống |
| **Score (L×I)** | **6** | → Quadrant: **Watch** |

**Mitigation sơ bộ:**
- Viết runbook "5 lệnh để restart service khi down" — bất kỳ ai cũng làm được (Google Doc, link cố định trong Slack)
- Onboard 1 giáo viên technical (từ pilot cohort) làm "power user support" — họ xử lý câu hỏi thường gặp khi tôi không available
- Notify: email auto-reply nếu tôi không respond trong 4 giờ → forward Zalo support

---

## Risk Matrix — 2×2 (tháng này)

```
              Likelihood
          Low (1-2)       High (3-5)
        ┌──────────────┬───────────────────┐
   High │ R3: Founder  │  🔴 R2: AI wrong  │
   (>3mo)│  ốm (6)      │   score (16)      │
   Imp. ├──────────────┼───────────────────┤
   Low  │              │  R1: Rate limit   │
   (<2mo)│   Accept     │    (6) Watch      │
        └──────────────┴───────────────────┘
```

**Priority action hôm nay:**
- R2 ở **KILL ZONE** → tôi block 4-5 giờ tuần này để add UX hardgate + disclaimer vào code
- R1 & R3 → Watch list, review mỗi thứ Sáu
