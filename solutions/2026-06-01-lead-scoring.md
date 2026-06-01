# Automated Lead Scoring with n8n
# تسجيل نقاط العملاء المحتملين تلقائياً باستخدام n8n

**Date:** 2026-06-01
**Category:** Lead Intelligence | ذكاء العملاء المحتملين
**Difficulty:** Intermediate–Advanced | متوسط–متقدم

---

## The Problem | المشكلة

### English
Sales reps treat every lead equally — a C-level executive at a 500-person SaaS company gets the same urgency as a student submitting a contact form. Without an objective scoring system, reps spend 80% of their time on leads that will never convert, while genuinely high-intent prospects go cold because no one reached out fast enough.

Manual qualification is inconsistent: one rep defines "good lead" differently from another, and there's no feedback loop to improve the process over time.

### العربية
يتعامل مندوبو المبيعات مع جميع العملاء المحتملين بشكل متساوٍ — فيحظى مدير تنفيذي في شركة SaaS بـ500 موظف بنفس الأولوية التي يحظى بها طالب يملأ نموذج تواصل. بدون نظام تسجيل نقاط موضوعي، يقضي المندوبون 80% من وقتهم على عملاء لن يتحولوا أبداً، بينما تبرد العملاء المحتملون ذوو النية الحقيقية لأن أحداً لم يتواصل معهم بسرعة كافية.

التأهيل اليدوي غير متسق: كل مندوب يعرّف "العميل الجيد" بشكل مختلف، ولا توجد حلقة تغذية راجعة لتحسين العملية بمرور الوقت.

---

## The Solution | الحل

### English
Build an n8n workflow that **automatically scores every incoming lead from 0 to 100** within seconds of their arrival, then routes each tier to a different automated action:

| Score | Tier | Action |
|---|---|---|
| 80–100 | 🔥 HOT | Immediate Slack alert to AE + urgent CRM task + send booking link |
| 50–79 | 🟡 WARM | Add to email nurture sequence + standard 24h follow-up task |
| 20–49 | 🔵 COLD | Subscribe to newsletter + 30-day drip campaign |
| 0–19 | ❌ DISCARD | Mark disqualified in CRM, suppress from rep queues |

### العربية
قم ببناء سير عمل n8n يقوم **تلقائياً بتسجيل نقاط كل عميل محتمل من 0 إلى 100** في غضون ثوانٍ من وصوله، ثم يوجه كل فئة إلى إجراء آلي مختلف:

| النقاط | الفئة | الإجراء |
|---|---|---|
| 80–100 | 🔥 ساخن | تنبيه فوري على Slack للمندوب + مهمة عاجلة في CRM + إرسال رابط الحجز |
| 50–79 | 🟡 دافئ | إضافة لتسلسل رعاية البريد الإلكتروني + مهمة متابعة خلال 24 ساعة |
| 20–49 | 🔵 بارد | الاشتراك في النشرة الإخبارية + حملة قطرة 30 يوماً |
| 0–19 | ❌ رفض | وضع علامة "غير مؤهل" في CRM، إخفاء من قوائم المندوبين |

---

## Scoring Model | نموذج التسجيل

### English
The total score is the **sum of five dimensions**, each capped at a maximum:

| Dimension | Max Points | Signals Used |
|---|---|---|
| Company Size | 25 | Employee count from enrichment |
| Industry Fit | 20 | Industry matches your ICP |
| Job Title / Seniority | 20 | Director+ vs. individual contributor |
| Behavioral Engagement | 25 | Email opens, link clicks, page visits |
| Lead Source Quality | 10 | Paid intent vs. organic vs. cold |

### العربية
النقاط الإجمالية هي **مجموع خمسة أبعاد**، لكل منها حد أقصى:

| البُعد | الحد الأقصى | الإشارات المستخدمة |
|---|---|---|
| حجم الشركة | 25 | عدد الموظفين من بيانات الإثراء |
| ملاءمة الصناعة | 20 | هل الصناعة تطابق ملف عميلك المثالي (ICP)؟ |
| المسمى الوظيفي / المستوى | 20 | مدير وما فوق مقابل المساهم الفردي |
| التفاعل السلوكي | 25 | فتح البريد، النقر على الروابط، زيارة الصفحات |
| جودة المصدر | 10 | نية مدفوعة مقابل عضوية مقابل باردة |

---

## Workflow Architecture | هيكل سير العمل

```
[Trigger: New Lead]
       ↓
[Fetch Enrichment Data]
       ↓
[Normalize Fields]
       ↓
[Code: Score Calculator]   ← 5-dimension scoring algorithm
       ↓
[Switch: Score Tier]
   ↙    ↓     ↓     ↘
[HOT] [WARM] [COLD] [DISCARD]
   ↘    ↓     ↓     ↗
     [Merge All Branches]
            ↓
     [Update CRM Score]
            ↓
     [Log to Google Sheets]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger

**English:** This workflow can be triggered several ways — choose the one that fits your stack:

| Trigger | When to Use |
|---|---|
| **Webhook** (POST) | Generic web form, custom app |
| **HubSpot Trigger** → `contact.creation` | HubSpot CRM |
| **Pipedrive Trigger** → `person.added` | Pipedrive CRM |
| **Schedule** + CRM search | Re-score existing leads weekly |
| **HTTP Request** (polling) | Any CRM with REST API |

**العربية:** يمكن تشغيل سير العمل بعدة طرق. للحصول على التسجيل في الوقت الفعلي، استخدم **Webhook** أو محفز CRM مباشر. لإعادة تسجيل نقاط العملاء الموجودين أسبوعياً، استخدم **Schedule Trigger** مع عقدة HTTP Request لجلب جهات الاتصال الحديثة من CRM.

---

### Node 2 — Fetch Enrichment Data (HTTP Request)

**English:** Call an enrichment API to get firmographic data. Example with Clearbit:

- Node: **HTTP Request**
- Method: `GET`
- URL: `https://person.clearbit.com/v2/combined/find?email={{ $json.email }}`
- Authentication: Header Auth → `Authorization: Bearer YOUR_CLEARBIT_KEY`
- Enable `continueOnFail: true` (scoring still runs even if enrichment fails)

**Alternative APIs:**
- **Apollo.io** — `POST https://api.apollo.io/v1/people/match` (better for B2B)
- **Hunter.io** — company data from email domain
- **Lusha** — phone + company enrichment

**العربية:** استدعِ واجهة برمجية للإثراء للحصول على البيانات الوصفية للشركة. استخدم Clearbit أو Apollo.io مع بريد العميل المحتمل. تأكد من تفعيل `continueOnFail` حتى لا يتوقف سير العمل إذا لم يتعرف على الإيميل.

---

### Node 3 — Normalize Fields (Set Node)

**English:** Flatten and normalize data from both the trigger and enrichment into consistent fields:

```json
{
  "email":           "{{ $json.email }}",
  "full_name":       "{{ $json.name ?? ($json.firstName + ' ' + $json.lastName) }}",
  "company":         "{{ $json.company ?? $json.clearbit?.company?.name ?? '' }}",
  "job_title":       "{{ $json.job_title ?? $json.title ?? $json.clearbit?.person?.title ?? '' }}",
  "employee_count":  "{{ $json.clearbit?.company?.metrics?.employees ?? 0 }}",
  "industry":        "{{ $json.clearbit?.company?.category?.industry ?? $json.industry ?? 'Unknown' }}",
  "country":         "{{ $json.clearbit?.geo?.country ?? $json.country ?? 'Unknown' }}",
  "lead_source":     "{{ $json.utm_source ?? $json.source ?? 'Direct' }}",
  "page_views":      "{{ $json.page_views ?? 0 }}",
  "email_opens":     "{{ $json.email_opens ?? 0 }}",
  "link_clicks":     "{{ $json.link_clicks ?? 0 }}"
}
```

**العربية:** استخدم عقدة **Set** لتوحيد الحقول. البيانات تأتي من مصدرين مختلفين (نموذج الاشتراك + Clearbit)، وتوحيدها في حقول ثابتة يجعل خوارزمية التسجيل بسيطة وموثوقة.

---

### Node 4 — Score Calculator (Code Node)

**English:** This is the core of the workflow. Add a **Code** node with the following JavaScript scoring algorithm:

```javascript
const lead = items[0].json;

// ─── Dimension 1: Company Size (max 25 pts) ────────────────────────────────
let sizeScore = 0;
const employees = Number(lead.employee_count) || 0;
if      (employees >= 1000) sizeScore = 25;
else if (employees >= 500)  sizeScore = 20;
else if (employees >= 200)  sizeScore = 15;
else if (employees >= 50)   sizeScore = 10;
else if (employees >= 10)   sizeScore = 5;
else                        sizeScore = 2;

// ─── Dimension 2: Industry Fit (max 20 pts) ────────────────────────────────
const TIER_1_INDUSTRIES = ['software', 'saas', 'technology', 'fintech', 'ecommerce'];
const TIER_2_INDUSTRIES = ['healthcare', 'education', 'manufacturing', 'logistics'];
const industry = (lead.industry || '').toLowerCase();
let industryScore = 0;
if (TIER_1_INDUSTRIES.some(i => industry.includes(i)))      industryScore = 20;
else if (TIER_2_INDUSTRIES.some(i => industry.includes(i))) industryScore = 12;
else if (industry !== 'unknown' && industry !== '')         industryScore = 6;

// ─── Dimension 3: Job Title / Seniority (max 20 pts) ──────────────────────
const EXEC_TITLES    = ['ceo', 'cto', 'cfo', 'coo', 'founder', 'owner', 'president'];
const SENIOR_TITLES  = ['vp ', 'vice president', 'director', 'head of', 'chief'];
const MID_TITLES     = ['manager', 'lead', 'senior', 'principal'];
const title = (lead.job_title || '').toLowerCase();
let titleScore = 0;
if (EXEC_TITLES.some(t => title.includes(t)))   titleScore = 20;
else if (SENIOR_TITLES.some(t => title.includes(t))) titleScore = 15;
else if (MID_TITLES.some(t => title.includes(t)))    titleScore = 8;
else if (title !== '')                               titleScore = 4;

// ─── Dimension 4: Behavioral Engagement (max 25 pts) ──────────────────────
const pageViews  = Math.min(Number(lead.page_views)  || 0, 10);
const emailOpens = Math.min(Number(lead.email_opens) || 0, 5);
const linkClicks = Math.min(Number(lead.link_clicks) || 0, 3);
const behaviorScore =
  Math.round((pageViews / 10) * 10) +   // 0–10 pts from page views
  Math.round((emailOpens / 5) * 10) +   // 0–10 pts from email opens
  Math.round((linkClicks / 3) * 5);     // 0–5 pts from link clicks

// ─── Dimension 5: Lead Source Quality (max 10 pts) ────────────────────────
const source = (lead.lead_source || '').toLowerCase();
let sourceScore = 0;
if      (['demo', 'pricing', 'contact-sales'].some(s => source.includes(s))) sourceScore = 10;
else if (['google', 'linkedin', 'bing'].some(s => source.includes(s)))       sourceScore = 8;
else if (['referral', 'partner'].some(s => source.includes(s)))              sourceScore = 7;
else if (['organic', 'seo', 'blog'].some(s => source.includes(s)))          sourceScore = 5;
else if (['facebook', 'instagram'].some(s => source.includes(s)))           sourceScore = 4;
else if (['cold', 'outbound'].some(s => source.includes(s)))                sourceScore = 2;
else                                                                         sourceScore = 3;

// ─── Total Score & Tier ────────────────────────────────────────────────────
const totalScore = sizeScore + industryScore + titleScore + behaviorScore + sourceScore;

let tier, tierLabel;
if      (totalScore >= 80) { tier = 'HOT';     tierLabel = '🔥 Hot Lead'; }
else if (totalScore >= 50) { tier = 'WARM';    tierLabel = '🟡 Warm Lead'; }
else if (totalScore >= 20) { tier = 'COLD';    tierLabel = '🔵 Cold Lead'; }
else                       { tier = 'DISCARD'; tierLabel = '❌ Disqualified'; }

return [{
  json: {
    ...lead,
    score: {
      total:    totalScore,
      tier,
      tierLabel,
      breakdown: {
        company_size: sizeScore,
        industry_fit: industryScore,
        job_title:    titleScore,
        behavior:     behaviorScore,
        lead_source:  sourceScore
      }
    }
  }
}];
```

**العربية:** عقدة **Code** هي قلب سير العمل. الخوارزمية تحسب النقاط عبر خمسة أبعاد وتجمعها للحصول على نقاط إجمالية من 100. يمكنك تعديل قيم الصناعات والمسميات الوظيفية لتتناسب مع ملف عميلك المثالي (ICP). الكود يستخدم `items[0].json` للوصول إلى بيانات العقدة السابقة ويعيد الكائن الأصلي مع إضافة حقل `score` يحتوي على التفاصيل الكاملة.

---

### Node 5 — Tier Switch (Switch Node)

**English:** Route the lead to different action branches based on its tier. Use a **Switch** node with rules on `$json.score.tier`:

| Output | Rule | Branch |
|---|---|---|
| 0 | `{{ $json.score.tier === 'HOT' }}` | HOT actions |
| 1 | `{{ $json.score.tier === 'WARM' }}` | WARM actions |
| 2 | `{{ $json.score.tier === 'COLD' }}` | COLD actions |
| 3 | default output | DISCARD actions |

**العربية:** أضف عقدة **Switch** بأربعة مخرجات بناءً على `$json.score.tier`. كل مخرج يقود إلى سلسلة إجراءات مختلفة مصممة لكل فئة.

---

### Node 6A — HOT Branch: Urgent Actions

**English:** Three parallel actions for hot leads:

**6A-1: Slack Alert to Sales Manager**
- Node: **Slack** → `Send Message`
- Channel: `#hot-leads` (or manager's DM)
- Message:
```
🔥 *HOT LEAD ALERT — Score: {{ $json.score.total }}/100*

*Name:* {{ $json.full_name }}
*Title:* {{ $json.job_title }} at {{ $json.company }}
*Email:* {{ $json.email }}
*Score Breakdown:*
  • Company Size:  {{ $json.score.breakdown.company_size }}/25
  • Industry Fit:  {{ $json.score.breakdown.industry_fit }}/20
  • Seniority:     {{ $json.score.breakdown.job_title }}/20
  • Engagement:    {{ $json.score.breakdown.behavior }}/25
  • Lead Source:   {{ $json.score.breakdown.lead_source }}/10

⚡ Respond within 5 minutes — these leads are 21x more likely to convert!
```

**6A-2: Create Urgent CRM Task**
- Node: **HubSpot** → `Task: Create`
- Subject: `🔥 HOT — Call {{ $json.full_name }} NOW`
- Due date: `{{ new Date(Date.now() + 30 * 60 * 1000).toISOString() }}` (30 min from now)
- Priority: `HIGH`
- Notes: `Auto-scored {{ $json.score.total }}/100. Breakdown: {{ JSON.stringify($json.score.breakdown) }}`

**6A-3: Send Booking Link via Email**
- Node: **Gmail** or **SendGrid** → `Send Email`
- To: `{{ $json.email }}`
- Subject: `Quick question, {{ $json.full_name?.split(' ')[0] }}`
- Body: Personalized email with Calendly/Cal.com link for a 15-min discovery call

**العربية:**
- **تنبيه Slack:** أرسل رسالة عاجلة في قناة `#hot-leads` تتضمن تفاصيل النقاط وتفصيل الأبعاد. هذا يجعل فريق المبيعات يرى العملاء الساخنين فوراً.
- **مهمة CRM عاجلة:** أنشئ مهمة مع موعد نهائي بعد 30 دقيقة وأولوية عالية. المندوب سيتلقى إشعاراً فورياً.
- **بريد إلكتروني بالحجز:** أرسل تلقائياً رسالة شخصية مع رابط للحجز — استجابة في أقل من دقيقة من وصول العميل.

---

### Node 6B — WARM Branch: Nurture Actions

**English:**

**6B-1: Add to Email Sequence**
- Node: **HTTP Request** → `POST` to your email tool (ActiveCampaign, Mailchimp, Klaviyo)
- Add contact to list: `warm-leads-nurture`
- Tag: `score-{{ $json.score.total }}`

**6B-2: Create Standard CRM Task**
- Node: **HubSpot** → `Task: Create`
- Subject: `Follow up with {{ $json.full_name }} (Score: {{ $json.score.total }})`
- Due date: 24 hours from now
- Priority: `MEDIUM`

**العربية:** للعملاء الدافئين، أضفهم لتسلسل رعاية البريد الإلكتروني في نظامك وأنشئ مهمة متابعة خلال 24 ساعة. لا حاجة لتنبيه Slack عاجل — دعهم يدخلون الـ pipeline العادي.

---

### Node 6C — COLD Branch: Long-term Nurture

**English:**

- Node: **HTTP Request** → Add to newsletter list (Mailchimp/ConvertKit `cold-leads` segment)
- Node: **HubSpot** → Update contact property: `hs_lead_status = "IN_PROGRESS"`, add tag `cold-nurture-30d`
- No rep task created — save rep time for warm/hot leads

**العربية:** العملاء الباردون يدخلون نشرة إخبارية طويلة الأمد (30–90 يوماً). لا تضيع وقت المندوب عليهم الآن. راقبهم — إذا فتحوا عدة رسائل أو زاروا صفحة التسعير، يمكنك تشغيل سير العمل مرة أخرى لإعادة تسجيل نقاطهم.

---

### Node 6D — DISCARD Branch

**English:**

- Node: **HubSpot** → Update contact: `hs_lead_status = "UNQUALIFIED"`, `lead_score = 0`
- Node: **Google Sheets** → Log the discard reason for review
- No email sent, no task created — keeps the pipeline clean

**Tip:** Don't delete these records. Review them monthly — you may find patterns (e.g., a specific UTM source generating low-quality leads) that help you fix upstream marketing campaigns.

**العربية:** العملاء المرفوضون لا يُحذفون — يُوضع عليهم علامة "غير مؤهل" في CRM ويُسجَّلون في Google Sheets. راجعهم شهرياً لفهم الأنماط: من أين يأتون؟ ما الصناعات؟ هل هناك مصدر معين يُنتج عملاء سيئين؟ هذه البيانات تُحسّن حملاتك التسويقية.

---

### Node 7 — Merge Branches (Merge Node)

**English:** After the 4 branches complete their specific actions, connect all outputs into a **Merge** node (mode: **Append**). Everything downstream only needs to be built once.

**العربية:** اربط مخرجات الفروع الأربعة في عقدة **Merge** بوضع **Append**. هذا يُبسّط بناء الخطوات اللاحقة.

---

### Node 8 — Update CRM with Score (HubSpot / Pipedrive)

**English:** Write the score back to the CRM contact record for visibility:

**HubSpot setup:**
- Node: **HubSpot** → `Contact: Update`
- Contact ID: `{{ $json.hs_object_id }}`
- Custom properties to update:

| Property Name | Value |
|---|---|
| `lead_score` | `{{ $json.score.total }}` |
| `lead_score_tier` | `{{ $json.score.tier }}` |
| `score_breakdown` | `{{ JSON.stringify($json.score.breakdown) }}` |
| `scored_at` | `{{ new Date().toISOString() }}` |

> **Setup:** Create these custom contact properties in HubSpot under *Settings → Properties → Contact Properties → Create Property* (type: Number for score, Single-line text for tier).

**العربية:** اكتب النقاط مرة أخرى في سجل CRM حتى يرى المندوبون النقاط مباشرة في HubSpot/Pipedrive دون الحاجة إلى فتح Google Sheets. أنشئ خصائص مخصصة للنقاط في HubSpot عبر الإعدادات.

---

### Node 9 — Log to Google Sheets

**English:** Keep a master log for reporting, model tuning, and auditing:

- Node: **Google Sheets** → `Append Row`
- Sheet: `Lead Scoring Log`

| Column | Expression |
|---|---|
| Timestamp | `{{ new Date().toISOString() }}` |
| Name | `{{ $json.full_name }}` |
| Company | `{{ $json.company }}` |
| Job Title | `{{ $json.job_title }}` |
| Industry | `{{ $json.industry }}` |
| Employees | `{{ $json.employee_count }}` |
| Lead Source | `{{ $json.lead_source }}` |
| Score Total | `{{ $json.score.total }}` |
| Tier | `{{ $json.score.tier }}` |
| Size Score | `{{ $json.score.breakdown.company_size }}` |
| Industry Score | `{{ $json.score.breakdown.industry_fit }}` |
| Title Score | `{{ $json.score.breakdown.job_title }}` |
| Behavior Score | `{{ $json.score.breakdown.behavior }}` |
| Source Score | `{{ $json.score.breakdown.lead_source }}` |

**العربية:** سجّل كل عملية تسجيل نقاط في Google Sheets. بعد شهر، ستحصل على بيانات تُظهر: أي الأبعاد تتنبأ فعلاً بالتحويل؟ هل العملاء الساخنون يُغلقون بالفعل؟ استخدم هذه البيانات لضبط أوزان النموذج شهرياً.

---

## Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Lead Scoring Automation",
  "nodes": [
    { "name": "Webhook Trigger",        "type": "n8n-nodes-base.webhook" },
    { "name": "Enrich via Apollo",      "type": "n8n-nodes-base.httpRequest" },
    { "name": "Normalize Fields",       "type": "n8n-nodes-base.set" },
    { "name": "Score Calculator",       "type": "n8n-nodes-base.code" },
    { "name": "Tier Switch",            "type": "n8n-nodes-base.switch" },
    { "name": "HOT: Slack Alert",       "type": "n8n-nodes-base.slack" },
    { "name": "HOT: CRM Urgent Task",   "type": "n8n-nodes-base.hubspot" },
    { "name": "HOT: Send Booking Email","type": "n8n-nodes-base.gmail" },
    { "name": "WARM: Email Sequence",   "type": "n8n-nodes-base.httpRequest" },
    { "name": "WARM: CRM Task",         "type": "n8n-nodes-base.hubspot" },
    { "name": "COLD: Newsletter",       "type": "n8n-nodes-base.httpRequest" },
    { "name": "DISCARD: Mark CRM",      "type": "n8n-nodes-base.hubspot" },
    { "name": "Merge Branches",         "type": "n8n-nodes-base.merge" },
    { "name": "Update CRM Score",       "type": "n8n-nodes-base.hubspot" },
    { "name": "Log to Google Sheets",   "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Re-Scoring Existing Leads Weekly | إعادة تسجيل نقاط العملاء الحاليين أسبوعياً

### English
A lead that was COLD six months ago may have visited your pricing page 10 times since then. Add a **second workflow** on a weekly schedule to re-score existing leads:

1. **Schedule Trigger** → every Monday 9am
2. **HubSpot** → `Search Contacts` where `lead_score < 50` AND `last_modified > 7 days ago`
3. **Split in Batches** → process 100 at a time to avoid API rate limits
4. Connect to the same **Score Calculator** Code node (or duplicate it)
5. If new score is significantly higher (e.g., +20 points), trigger the HOT/WARM branch again

### العربية
أضف **سير عمل ثانياً** يعمل كل أسبوع لإعادة تسجيل نقاط العملاء الحاليين. عميل كان بارداً قبل ستة أشهر قد يكون زار صفحة التسعير 10 مرات. جدولة أسبوعية (كل إثنين الساعة 9 صباحاً) تجلب العملاء ذوي النقاط المنخفضة وتعيد حساب نقاطهم بناءً على سلوكهم الأخير.

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English
1. **Start simple, iterate fast:** Deploy with just 3 dimensions (size, title, source). Add behavioral signals once your event tracking is reliable.
2. **Validate against closed deals:** Export your last 100 won deals. Run their firmographic data through the model. If HOT leads don't close at a higher rate, recalibrate the weights.
3. **Never hard-discard immediately:** Keep DISCARD leads in CRM for 90 days. Re-run scoring if they re-engage (new form fill, pricing page visit).
4. **Score decay:** A lead scored 85 in March but hasn't opened a single email since then isn't really "hot" today. Add a decay factor: subtract 5 points for every 30 days of inactivity.
5. **Combine with lead routing:** The lead scoring workflow feeds directly into the lead routing workflow. Score first, then route the HOT leads to your best AEs.
6. **Share the model with marketing:** When marketing sees which lead sources produce HOT leads, they'll double down on those channels. Data-driven alignment between sales and marketing.
7. **Add a "Score Explainer" to CRM:** The `score_breakdown` field in the CRM lets reps see exactly *why* a lead was scored the way it was, building trust in the system.

### العربية
1. **ابدأ بسيطاً وطوّر بسرعة:** ابدأ بثلاثة أبعاد فقط (الحجم، المسمى الوظيفي، المصدر). أضف الإشارات السلوكية بعد التأكد من موثوقية تتبع الأحداث.
2. **تحقق من الصفقات المغلقة:** صدّر آخر 100 صفقة فُزت بها، وشغّل بياناتها في النموذج. إذا لم تُغلق العملاء الساخنون بمعدل أعلى، أعد معايرة الأوزان.
3. **لا ترفض فوراً:** احتفظ بالعملاء المرفوضين في CRM لمدة 90 يوماً. أعد تشغيل التسجيل إذا تفاعلوا من جديد.
4. **تلاشي النقاط:** عميل سُجّل 85 نقطة في مارس لكنه لم يفتح بريداً منذ ذلك الحين ليس "ساخناً" اليوم. أضف عاملاً للتلاشي: اطرح 5 نقاط كل 30 يوماً من الخمول.
5. **ادمج مع توجيه العملاء:** سير عمل تسجيل النقاط يُغذّي مباشرة سير عمل التوجيه. سجّل النقاط أولاً، ثم وجّه العملاء الساخنين لأفضل مندوبيك.
6. **شارك النموذج مع التسويق:** عندما يرى التسويق أي مصادر تُنتج عملاء ساخنين، سيضاعفون استثمارهم في تلك القنوات.
7. **أضف "شارح النقاط" للـ CRM:** حقل `score_breakdown` يتيح للمندوبين رؤية سبب تسجيل العميل بهذه الطريقة بالضبط، مما يبني الثقة في النظام.

---

## Expected Results | النتائج المتوقعة

| Metric | Before Scoring | After Scoring |
|---|---|---|
| Rep time on high-value leads | ~20% | ~70% |
| Lead-to-opportunity conversion | ~8% | ~18–25% |
| Time to first contact (HOT leads) | Hours | < 5 minutes |
| Marketing–Sales alignment | Low | High (shared data) |
| Monthly model improvement cycle | None | Data-driven (Google Sheets) |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Automated Follow-up Sequences** — Email sequences triggered when score drops or rises
- **Deal Stage Notifications** — Slack alerts when a scored lead moves to "Negotiation"
- **Sales Forecast Automation** — Roll up pipeline value by tier weekly and send to leadership
- **Churn Risk Scoring** — Apply the same model to existing customers to predict churn

---

*Built with n8n | Last updated: 2026-06-01*
