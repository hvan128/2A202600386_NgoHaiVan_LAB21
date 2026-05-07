# AI Safety Rules, Rails & Ritual — GradeAI
**Ngô Hải Văn — 2A202600386**
**v1 | Last updated: 07/05/2026 by Founder**

---

## Risk lớn nhất tôi đang protect

> **AI chấm điểm sai nghiêm trọng → giáo viên accept mà không review kỹ → học sinh/phụ huynh khiếu nại → trường ban tool → viral trên báo giáo dục.**

Đây là Air Canada scenario cho GradeAI: mỗi score AI đưa ra là **implicit contract** với giáo viên, học sinh, và phụ huynh. Một điểm sai 2/10 thay vì 8/10 không phải PR drama — đó là tương lai học sinh bị ảnh hưởng, và là cái chết của startup.

---

## R1 — RULES

### ❌ KHÔNG được làm

- **KHÔNG** paste bài làm của học sinh vào ChatGPT public, Claude.ai public (free tier), hoặc bất kỳ AI public nào không có data privacy agreement
  - *Vì sao:* Bài làm học sinh là GDPR/VN personal data. Public LLM có thể train trên data đó.
- **KHÔNG** deploy prompt mới cho Claude Sonnet mà chưa test ≥ 5 bài mẫu có đáp án chuẩn từ giáo viên
  - *Vì sao:* 1 prompt thay đổi nhỏ có thể shift toàn bộ scoring distribution. Test trước, deploy sau.
- **KHÔNG** tắt hoặc bypass cảnh báo màu vàng (confidence < 70%) trong UI để "gọn" hơn
  - *Vì sao:* Warning đó là phanh duy nhất tôi có khi Claude không chắc. Tắt nó = mất brake.
- **KHÔNG** share dữ liệu chấm bài (điểm, nhận xét, tên học sinh) với bên thứ ba khi chưa có DPA ký

### ✅ Được làm (alternatives)

- **DÙNG** Claude for Work (Anthropic Teams plan, đã setup) — data không train, SOC 2 Type II
  - → Link đăng nhập: [claude.ai với org account GradeAI]
- **DÙNG** Cursor + GitHub Copilot trong IDE cho code (đã setup, key trong 1Password)
  - → Setup guide: [Notion /dev/setup]
- **DÙNG** Helicone dashboard để audit log mọi API call trước khi investigate bất cứ complaint nào
  - → URL: [helicone.io/dashboard — credentials trong 1Password]

### ⚠️ Hậu quả vi phạm

- **Lần 1:** Tôi (Founder) sẽ talk 1-1 trong ngày, ghi note vào Notion log
- **Lần 2:** Let go. Không có lần 3.

### 📞 Câu hỏi?

DM tôi trực tiếp Zalo hoặc Slack #ai-safety. Đừng hỏi "có được làm X không?" — cứ hỏi, tôi trả lời trong 2 giờ.

---

## R2 — RAILS

> *Don't trust humans to remember rules. Build cheap rails.*

**Stack GradeAI (tổng < $50/tháng, 5-người team):**

| Mục tiêu | Tool | Cost | Setup |
|---|---|---|---|
| **Log mọi Claude API call** (verify incident trong 5 phút) | **Helicone** free tier (100K req/month) | **$0** | Wrap Claude client qua Helicone proxy, 10 phút |
| **Chặn API key, DB credentials leak vào git** | **git-secrets** OSS + pre-commit hooks | **$0** | `pip install pre-commit` + config, 30 phút |
| **Enterprise LLM (data không train)** | **Anthropic Teams** (Claude for Work) | **$25/user/tháng** = $25 cho 1 dev | Đã setup |
| **Chặn public LLM trên network** | **NextDNS** free tier + block domain list | **$0** | DNS config, 15 phút |
| **Code review trước mọi prompt change** | **GitHub branch protection** (main protected, 1 reviewer required) | **$0** | Settings → Branch rules |

**Tổng stack: $25/tháng.** Dưới $500. Implement trong 1 ngày.

**Priority order:**
1. (Ngay hôm nay): Helicone + git-secrets — 40 phút setup, $0
2. (Tuần này): GitHub branch protection cho prompt files
3. (Tháng này): NextDNS nếu team expand thêm người

---

## R3 — RITUAL

> *Rules là giấy. Rails là code. Ritual là behavior — thứ duy nhất thay đổi văn hóa.*

### Ritual 1: Friday 30' Risk Review (mỗi tuần, thứ Sáu 17:00)

**30 phút, không skip, dù cả tuần smooth.**

Checklist:
- [ ] Mở Helicone → filter `confidence_score < 0.7` → xem bài nào AI đang không chắc nhiều nhất
- [ ] Xem `teacher_edit_rate` tuần này: nếu giáo viên sửa > 30% nhận xét AI = signal hallucination đang tăng
- [ ] Kiểm tra Anthropic status page: rate limit hit? API latency spike?
- [ ] 1 câu hỏi tôi tự hỏi: *"Tuần này, nếu 1 giáo viên submit nhận xét mà không đọc kỹ — điều gì tệ nhất có thể xảy ra?"*

### Ritual 2: Customer Friday (mỗi tuần, 1 cuộc gọi 10 phút)

**Mỗi thứ Sáu, tôi gọi 1 giáo viên đang dùng GradeAI.**

Câu hỏi cố định tôi hỏi:
> *"Tuần này có bài nào AI nhận xét mà cô/thầy thấy sai hoặc phải sửa nhiều không? Bài đó cụ thể AI sai ở đâu — tiêu chí nào, sai theo kiểu gì?"*

Output: Ghi note vào Notion `/feedback/customer-friday`. Nếu cùng 1 pattern xuất hiện ≥ 2 tuần → escalate thành KILL ZONE risk, fix trước mọi thứ khác.

### Ritual 3: Pre-launch review (mỗi lần deploy prompt mới)

**Trước khi merge prompt change vào main:**
- Test với 5 bài mẫu có đáp án chuẩn của GV pilot
- Check: điểm deviation > 1.5 điểm so với chuẩn = reject, không merge
- 1 người khác (GV volunteer hoặc co-founder) review output trước khi approve PR

---

## Self-check

- [x] Tổng RAILS < $500/tháng? → **$25/tháng** ✓
- [x] RITUAL implement được trong 1 tuần? → **3 rituals, không cần thêm người** ✓
- [x] RULES có vendor name + cost cụ thể? → **Anthropic Teams $25, NextDNS $0, Helicone $0** ✓
- [x] RULES viết bằng giọng founder, không copy corporate template? → **Có** ✓
