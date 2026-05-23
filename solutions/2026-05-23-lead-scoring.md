# Automated Lead Scoring with n8n
# تسجيل نقاط العملاء المحتملين تلقائياً باستخدام n8n

**Date:** 2026-05-23  
**Category:** Lead Management | إدارة العملاء المحتملين  
**Difficulty:** Intermediate–Advanced | متوسط إلى متقدم

---

## The Problem | المشكلة

### English
Sales reps waste hours chasing cold leads while genuinely interested, high-fit prospects sit unanswered. Without a scoring system, every lead looks the same. Reps rely on gut feeling to prioritize — and gut feeling is wrong at least 40% of the time. Hot leads go cold; effort is wasted on leads that were never going to close.

### العربية
يضيع مندوبو المبيعات ساعات في مطاردة عملاء محتملين باردين بينما تظل العملاء المحتملون ذوو الاهتمام الحقيقي والملاءمة العالية بدون رد. بدون نظام تسجيل نقاط، يبدو كل عميل محتمل متشابهاً. يعتمد المندوبون على حدسهم لتحديد الأولويات — والحدس يكون خاطئاً بنسبة 40% على الأقل. تصبح العملاء المحتملون الساخنون بارداً، ويُهدر الجهد على عملاء لم يكونوا سيتحولون أبداً.

---

## The Solution | الحل

### English
Build an n8n workflow that **automatically scores every new lead from 0 to 100** the moment they enter your system. The score is computed from two dimensions:

- **Fit Score (0–50):** How well the lead matches your Ideal Customer Profile (ICP) — company size, industry, job title, geography, technology stack.
- **Intent Score (0–50):** How much engagement/buying intent the lead has shown — pages visited, emails opened, content downloaded, demo requested.

After scoring, the workflow:
1. Stamps the score on the CRM record
2. Classifies the lead into a tier (Hot / Warm / Cold)
3. Routes hot leads to senior reps immediately
4. Enrolls cold leads in a long-term nurture sequence
5. Sends a ranked digest to the sales manager every morning

### العربية
قم ببناء سير عمل n8n يقوم **تلقائياً بتسجيل نقاط لكل عميل محتمل جديد من 0 إلى 100** فور دخوله إلى نظامك. يُحسب النقاط من بُعدين:

- **نقاط الملاءمة (0–50):** مدى توافق العميل المحتمل مع ملف العميل المثالي — حجم الشركة، الصناعة، المسمى الوظيفي، الجغرافيا، المنظومة التقنية.
- **نقاط النية (0–50):** مقدار المشاركة/نية الشراء التي أبدى العميل المحتمل — الصفحات التي زارها، رسائل البريد الإلكتروني المفتوحة، المحتوى المُنزَّل، طلب عرض توضيحي.

بعد التسجيل، يقوم سير العمل بـ:
1. ختم النقاط على سجل CRM
2. تصنيف العميل المحتمل إلى مستوى (ساخن / دافئ / بارد)
3. توجيه العملاء المحتملين الساخنين إلى المندوبين الكبار فوراً
4. تسجيل العملاء المحتملين الباردين في سلسلة رعاية طويلة الأمد
5. إرسال ملخص مرتب لمدير المبيعات كل صباح

---

## Workflow Architecture | هيكل سير العمل

```
[Trigger: New Lead] → [Enrich Lead Data] → [Compute Fit Score]
                                                     ↓
                                          [Compute Intent Score]
                                                     ↓
                                          [Calculate Total Score]
                                                     ↓
                                          [Classify Tier: Hot/Warm/Cold]
                                                     ↓
                              ┌───────────────────────────────────┐
                              │  Hot (75–100): Immediate Alert    │
                              │  Warm (40–74): Standard Queue     │
                              │  Cold (0–39):  Nurture Sequence   │
                              └──────────────┬────────────────────┘
                                             ↓
                                   [Update CRM Score Field]
                                             ↓
                                   [Log to Google Sheets]
```

---

## Scoring Model | نموذج التسجيل

### Fit Score Breakdown (50 points max)

| Attribute | Condition | Points |
|---|---|---|
| Company size | 51–200 employees | +15 |
| Company size | 201–1000 employees | +20 |
| Company size | 1000+ employees | +25 |
| Industry | Exact ICP match (e.g. SaaS, Fintech) | +15 |
| Industry | Adjacent match (e.g. Tech, E-commerce) | +8 |
| Job title seniority | C-suite / VP / Director | +10 |
| Job title seniority | Manager | +6 |
| Geography | Primary target market | +5 |
| Technology stack | Uses complementary tools | +5 (via Clearbit) |

### Intent Score Breakdown (50 points max)

| Signal | Condition | Points |
|---|---|---|
| Demo requested | Form submission / calendar link clicked | +25 |
| Pricing page visited | Via HubSpot/Segment event | +15 |
| Content download | Whitepaper, case study, ROI calculator | +10 |
| Email opened | More than 2 opens in last 7 days | +8 |
| Website visits | 3+ visits in last 14 days | +6 |
| LinkedIn ad click | UTM source = linkedin | +5 |
| Webinar attended | Attended > 50% of session | +10 |

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger

**English:** Choose the trigger that best matches when you want scoring to fire:

| Scenario | Trigger Node |
|---|---|
| Score at creation | **HubSpot Trigger** → `contact.creation` |
| Score after form fill | **Webhook** (from Typeform / Gravity Forms) |
| Score on a schedule (batch) | **Schedule Trigger** → every hour |
| Score when activity added | **HubSpot Trigger** → `contact.propertyChange` |

For batch scoring, use the Schedule trigger with a **HubSpot** node (List Contacts, filter `lead_score IS EMPTY`) to pull unsocred leads.

**العربية:** اختر المحفز المناسب لوقت رغبتك في تشغيل التسجيل. للتسجيل الفوري عند إنشاء العميل المحتمل، استخدم **HubSpot Trigger** مع حدث `contact.creation`. للتسجيل الدوري للعملاء المحتملين غير المُسجَّلين، استخدم **Schedule Trigger** كل ساعة مع فلترة العملاء الذين لديهم `lead_score` فارغ.

---

### Node 2 — Enrich Lead Data (HTTP Request)

**English:** Before scoring, enrich the lead with company data you don't yet have. Use Clearbit Enrichment (or Apollo.io as a free alternative):

- Node: **HTTP Request**
- Method: `GET`
- URL: `https://person.clearbit.com/v2/combined/find?email={{ $json.email }}`
- Header: `Authorization: Bearer YOUR_CLEARBIT_KEY`
- `continueOnFail: true` (scoring continues even if enrichment fails)

Map the returned fields to normalized variables:

```javascript
// In a Set node after the HTTP Request:
{
  "employee_count": "{{ $json.company?.metrics?.employees ?? 0 }}",
  "industry":       "{{ $json.company?.category?.industry ?? '' }}",
  "job_title":      "{{ $json.person?.employment?.title ?? $json.jobtitle ?? '' }}",
  "seniority":      "{{ $json.person?.employment?.seniority ?? '' }}",
  "country":        "{{ $json.person?.geo?.country ?? $json.country ?? '' }}",
  "tech_stack":     "{{ JSON.stringify($json.company?.tech ?? []) }}"
}
```

**العربية:** قبل التسجيل، أثرِ بيانات العميل المحتمل ببيانات الشركة. استخدم Clearbit للحصول على عدد موظفي الشركة، الصناعة، المسمى الوظيفي للشخص، مستوى الأقدمية، والمنظومة التقنية للشركة. هذه البيانات ضرورية لحساب نقاط الملاءمة بدقة. ضع `continueOnFail: true` حتى يستمر التسجيل حتى لو فشل الإثراء.

---

### Node 3 — Compute Fit Score (Code Node)

**English:** Use a **Code** node to compute the fit score programmatically:

```javascript
const item = items[0].json;

let fitScore = 0;
const reasons = [];

// --- Company Size ---
const employees = parseInt(item.employee_count) || 0;
if (employees >= 1000)      { fitScore += 25; reasons.push("Size: Enterprise (1000+)"); }
else if (employees >= 201)  { fitScore += 20; reasons.push("Size: Mid-Market (201-1000)"); }
else if (employees >= 51)   { fitScore += 15; reasons.push("Size: SMB (51-200)"); }
else if (employees >= 11)   { fitScore += 5;  reasons.push("Size: Small (11-50)"); }

// --- Industry ---
const industry = (item.industry || '').toLowerCase();
const topIndustries = ['saas', 'software', 'fintech', 'financial services', 'insurance'];
const midIndustries = ['e-commerce', 'retail', 'marketing', 'advertising', 'technology'];

if (topIndustries.some(i => industry.includes(i))) {
  fitScore += 15; reasons.push("Industry: ICP Match");
} else if (midIndustries.some(i => industry.includes(i))) {
  fitScore += 8;  reasons.push("Industry: Adjacent Match");
}

// --- Job Title Seniority ---
const title = (item.job_title || item.seniority || '').toLowerCase();
if (['ceo','cto','coo','cfo','vp','chief','president','founder'].some(t => title.includes(t))) {
  fitScore += 10; reasons.push("Title: C-Suite/VP");
} else if (['director','head of','principal'].some(t => title.includes(t))) {
  fitScore += 8;  reasons.push("Title: Director");
} else if (['manager','lead','senior'].some(t => title.includes(t))) {
  fitScore += 6;  reasons.push("Title: Manager/Senior");
}

// --- Geography ---
const targetCountries = ['US', 'GB', 'SA', 'AE', 'DE', 'FR', 'AU', 'CA'];
if (targetCountries.includes(item.country)) {
  fitScore += 5; reasons.push("Geo: Target Market");
}

// --- Tech Stack (Complementary Tools) ---
const techStack = JSON.parse(item.tech_stack || '[]');
const complementaryTools = ['salesforce', 'hubspot', 'intercom', 'segment', 'marketo'];
if (complementaryTools.some(tool => techStack.some(t => t.toLowerCase().includes(tool)))) {
  fitScore += 5; reasons.push("Tech: Uses Complementary Tool");
}

return [{
  json: {
    ...item,
    fit_score: Math.min(fitScore, 50),
    fit_reasons: reasons.join(' | ')
  }
}];
```

**العربية:** استخدم عقدة **Code** لحساب نقاط الملاءمة برمجياً. الكود يفحص كل بُعد بالترتيب: حجم الشركة، الصناعة، المسمى الوظيفي، الجغرافيا، والمنظومة التقنية. يسجل أيضاً أسباب النقاط في `fit_reasons` لمساعدة المندوبين على فهم سبب تصنيف العميل المحتمل.

---

### Node 4 — Compute Intent Score (Code Node)

**English:** In a second **Code** node, calculate intent from engagement data. Pull this from your CRM properties or marketing platform:

```javascript
const item = items[0].json;

let intentScore = 0;
const signals = [];

// --- Demo Requested (highest intent signal) ---
if (item.demo_requested === 'true' || item.hs_lead_status === 'CONNECTED') {
  intentScore += 25; signals.push("Demo Requested");
}

// --- Pricing Page Visit ---
if (item.hs_analytics_source === 'PAID_SEARCH' || 
    parseInt(item.pricing_page_views || 0) > 0) {
  intentScore += 15; signals.push("Visited Pricing Page");
}

// --- Content Download ---
if (item.content_downloaded === 'true' || 
    parseInt(item.num_downloaded_assets || 0) > 0) {
  intentScore += 10; signals.push("Downloaded Content");
}

// --- Email Engagement ---
const emailOpens = parseInt(item.hs_email_open || 0);
if (emailOpens >= 3)      { intentScore += 8; signals.push("Email: 3+ Opens"); }
else if (emailOpens >= 1) { intentScore += 4; signals.push("Email: Opened"); }

// --- Website Visits ---
const pageViews = parseInt(item.hs_analytics_num_page_views || item.page_views || 0);
if (pageViews >= 5)      { intentScore += 6; signals.push("Site: 5+ Pages"); }
else if (pageViews >= 2) { intentScore += 3; signals.push("Site: Multiple Pages"); }

// --- Webinar Attendance ---
if (item.webinar_attended === 'true') {
  intentScore += 10; signals.push("Webinar Attended");
}

// --- Ad Click ---
const utmSource = (item.utm_source || '').toLowerCase();
if (['linkedin', 'google'].includes(utmSource)) {
  intentScore += 5; signals.push(`Ad Click: ${item.utm_source}`);
}

return [{
  json: {
    ...item,
    intent_score: Math.min(intentScore, 50),
    intent_signals: signals.join(' | ')
  }
}];
```

**العربية:** في عقدة **Code** ثانية، احسب نقاط النية من بيانات المشاركة. أعلى إشارة هي طلب عرض توضيحي (+25 نقطة)، تليها زيارة صفحة التسعير (+15)، تحميل المحتوى (+10)، حضور ويبينار (+10)، فتح رسائل البريد الإلكتروني (+8)، زيارات الموقع المتعددة (+6)، والنقر على إعلانات (+5).

---

### Node 5 — Calculate Total Score & Classify (Set Node)

**English:** Add a **Set** node to sum the scores and classify the tier:

```javascript
// Expression for total_score field:
{{ $json.fit_score + $json.intent_score }}

// Expression for lead_tier field:
{{
  ($json.fit_score + $json.intent_score) >= 75 ? 'Hot 🔥' :
  ($json.fit_score + $json.intent_score) >= 40 ? 'Warm ☀️' :
  'Cold ❄️'
}}

// Expression for score_label field:
{{ $json.fit_score + $json.intent_score }}/100 | {{ $json.lead_tier }}
```

Set these three fields:
- `total_score` — the numeric score (0–100)
- `lead_tier` — Hot / Warm / Cold
- `score_label` — human-readable summary for Slack messages

**العربية:** أضف عقدة **Set** لجمع النقاط وتصنيف المستوى:
- **Hot (75–100):** عميل محتمل ذو أولوية قصوى — ملاءمة عالية ونية واضحة للشراء. تواصل فوراً.
- **Warm (40–74):** عميل محتمل جيد يحتاج مزيداً من التأهيل. أضفه للطابور العادي.
- **Cold (0–39):** ملاءمة أو نية منخفضة. أدخله في سلسلة رعاية طويلة الأمد.

---

### Node 6 — Route by Tier (Switch Node)

**English:** Use a **Switch** node on `total_score` to split the three paths:

- **Output 0 (Hot):** `{{ $json.total_score >= 75 }}`
- **Output 1 (Warm):** `{{ $json.total_score >= 40 && $json.total_score < 75 }}`
- **Output 2 (Cold):** Default (fallback)

**العربية:** عقدة **Switch** تقسم العملاء المحتملين إلى ثلاثة مسارات بناءً على النقاط الإجمالية. كل مسار له منطق عمل مختلف.

---

### Node 7A — Hot Lead Path: Instant Slack Alert

**English:** Hot leads need immediate human attention. Send an urgent Slack DM to the team lead:

- Node: **Slack**
- Channel: `#hot-leads` (create a dedicated channel)
- Message:

```
🔥 *HOT LEAD ALERT — Score: {{ $json.total_score }}/100*

*Name:* {{ $json.lead_name }}
*Title:* {{ $json.job_title }} @ {{ $json.company_name }}
*Email:* {{ $json.lead_email }}
*Company Size:* {{ $json.employee_count }} employees
*Industry:* {{ $json.industry }}

📊 *Fit:* {{ $json.fit_score }}/50 — {{ $json.fit_reasons }}
🎯 *Intent:* {{ $json.intent_score }}/50 — {{ $json.intent_signals }}

⚡ Respond within 5 minutes. This lead is ready to buy.
🔗 <https://app.hubspot.com/contacts/{{ $json.hs_object_id }}|View in HubSpot>
```

**العربية:** العملاء المحتملون الساخنون يحتاجون انتباهاً فورياً. أرسل تنبيهاً عاجلاً على Slack في قناة `#hot-leads` المخصصة. الرسالة تتضمن النقاط التفصيلية حتى يعرف المندوب بالضبط لماذا هذا العميل المحتمل ذو قيمة عالية، مما يساعده على تخصيص رسالة التواصل.

---

### Node 7B — Cold Lead Path: Enroll in Nurture Sequence

**English:** Cold leads shouldn't be ignored — they need nurturing until they warm up. Use a **HubSpot** node to enroll them in a workflow:

- Node: **HubSpot**
- Resource: `Contact`
- Operation: `Add to Workflow`
- Workflow ID: `[Your Cold Lead Nurture Workflow ID]`
- Contact ID: `{{ $json.hs_object_id }}`

Alternatively, if using another email tool, use an **HTTP Request** to the ActiveCampaign or Mailchimp API to add the contact to a sequence.

**العربية:** العملاء المحتملون الباردون لا ينبغي تجاهلهم — يحتاجون رعاية حتى تتحسن درجاتهم. استخدم عقدة **HubSpot** لتسجيلهم في سلسلة رعاية تلقائية من 8 رسائل تمتد على 3 أشهر. أعد تسجيلهم كل شهر لإعادة تقييم درجاتهم، خاصة إذا زادت مشاركتهم.

---

### Node 8 — Update CRM Record (HubSpot Node)

**English:** Write the score back to the CRM contact record so reps see it immediately:

- Node: **HubSpot**
- Resource: `Contact`
- Operation: `Update`
- Contact ID: `{{ $json.hs_object_id }}`

Properties to update:

| CRM Property | Value | Notes |
|---|---|---|
| `lead_score` | `{{ $json.total_score }}` | Create as Number property |
| `fit_score` | `{{ $json.fit_score }}` | Create as Number property |
| `intent_score` | `{{ $json.intent_score }}` | Create as Number property |
| `lead_tier` | `{{ $json.lead_tier }}` | Create as Dropdown: Hot/Warm/Cold |
| `fit_reasons` | `{{ $json.fit_reasons }}` | Create as Multi-line Text |
| `intent_signals` | `{{ $json.intent_signals }}` | Create as Multi-line Text |
| `score_calculated_at` | `{{ new Date().toISOString() }}` | Create as DateTime property |

**العربية:** قم بتحديث سجل جهة الاتصال في CRM بجميع حقول النقاط. أنشئ خصائص مخصصة في HubSpot مسبقاً: `lead_score` (رقم)، `lead_tier` (قائمة منسدلة)، `fit_reasons` و`intent_signals` (نص). بعد ذلك، يمكن لمندوبي المبيعات فرز جهات الاتصال حسب `lead_score` ومعرفة أسباب النقاط مباشرة في صفحة جهة الاتصال.

---

### Node 9 — Log to Google Sheets (Google Sheets Node)

**English:** Maintain a master scoring log for analysis and model improvement:

- Node: **Google Sheets**
- Operation: `Append Row`
- Spreadsheet: `Lead Scoring Log`
- Sheet: `Scores`

Columns to append:

| Column | Expression |
|---|---|
| Scored At | `{{ new Date().toISOString() }}` |
| Lead Name | `{{ $json.lead_name }}` |
| Company | `{{ $json.company_name }}` |
| Email | `{{ $json.lead_email }}` |
| Total Score | `{{ $json.total_score }}` |
| Fit Score | `{{ $json.fit_score }}` |
| Intent Score | `{{ $json.intent_score }}` |
| Tier | `{{ $json.lead_tier }}` |
| Fit Reasons | `{{ $json.fit_reasons }}` |
| Intent Signals | `{{ $json.intent_signals }}` |
| Industry | `{{ $json.industry }}` |
| Employees | `{{ $json.employee_count }}` |
| Country | `{{ $json.country }}` |

**العربية:** حافظ على سجل رئيسي في Google Sheets لتحليل نموذج التسجيل وتحسينه. كل شهر، راجع الصفحة: ما هي نقاط العملاء المحتملين الذين تحولوا؟ هل نقطة 75+ تتنبأ بالتحويل بدقة؟ إذا لم تكن كذلك، اضبط معايير التسجيل.

---

### Node 10 — Morning Digest (Scheduled Workflow)

**English:** Create a **separate** n8n workflow that runs every morning at 8 AM:

1. **Schedule Trigger** → `0 8 * * 1-5` (Mon–Fri, 8 AM)
2. **Google Sheets** → Read rows from last 24 hours
3. **Code** node → Sort by `total_score` descending, group by tier
4. **Slack** node → Post to `#sales-morning-digest`:

```
📊 *Lead Scoring Digest — {{ new Date().toLocaleDateString() }}*

🔥 *Hot Leads ({{ hotCount }}):*
{{ hotLeads.map(l => `• ${l.lead_name} @ ${l.company_name} — ${l.total_score}/100`).join('\n') }}

☀️ *Warm Leads ({{ warmCount }} new today)*
❄️ *Cold Leads sent to nurture: {{ coldCount }}*

Top fit reason today: {{ topFitReason }}
Top intent signal today: {{ topIntentSignal }}
```

**العربية:** أنشئ سير عمل منفصلاً يعمل كل صباح الساعة 8 صباحاً من الإثنين إلى الجمعة. يقرأ نتائج التسجيل من آخر 24 ساعة، يرتبها تنازلياً، ويرسل ملخصاً منسقاً لـ Slack يبدأ يوم المبيعات بوضوح: من يجب الاتصال به أولاً اليوم.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Lead Scoring Automation",
  "nodes": [
    { "name": "HubSpot Trigger",         "type": "n8n-nodes-base.hubspotTrigger",
      "parameters": { "eventsUi": { "eventValues": [{ "name": "contact.creation" }] } } },
    { "name": "Enrich via Clearbit",     "type": "n8n-nodes-base.httpRequest",
      "parameters": { "continueOnFail": true } },
    { "name": "Normalize Fields",        "type": "n8n-nodes-base.set" },
    { "name": "Compute Fit Score",       "type": "n8n-nodes-base.code" },
    { "name": "Compute Intent Score",    "type": "n8n-nodes-base.code" },
    { "name": "Calculate Total & Tier",  "type": "n8n-nodes-base.set" },
    { "name": "Route by Tier",           "type": "n8n-nodes-base.switch" },
    { "name": "Slack: Hot Lead Alert",   "type": "n8n-nodes-base.slack" },
    { "name": "Enroll in Nurture",       "type": "n8n-nodes-base.hubspot" },
    { "name": "Update CRM Score",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Log to Google Sheets",    "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Re-score on Activity:** Don't score only at creation. Trigger re-scoring whenever a contact visits the pricing page, opens 3+ emails, or downloads a resource. Use HubSpot's `contact.propertyChange` trigger filtered on engagement properties.

2. **Decay Old Scores:** A lead that scored 80 six months ago and never engaged again should drop. Add a daily **Schedule** workflow that applies a -5 decay to leads not contacted in 30+ days and reduces intent score by 50% after 60 days of inactivity.

3. **Calibrate Monthly:** Export the Sheets log. Filter for leads that closed as "Won." What was their average score at first contact? If closed-won leads averaged 68 but your "Hot" threshold is 75, lower the threshold. Use data, not guesses.

4. **Negative Signals:** Add a `negative_score` computation. Deduct points for: student email domains (-10), competitors (-20), unsubscribed from email (-5), filled form with clearly fake data (-15). A lead named "test test" from "test@test.com" should not trigger a Hot alert.

5. **Sales Rep Feedback Loop:** Add a HubSpot property `rep_score_feedback` where reps can rate whether the lead score felt accurate (1–5). Build a Sheets report on this to find systematic gaps in your model.

6. **A/B Test Weights:** Run two parallel scoring workflows with different weight distributions for 30 days. Compare which weight set better predicts closed deals. n8n makes this easy — just fork the workflow and add a random split node.

7. **Integrate with Your Lead Router:** This workflow pairs directly with the Lead Routing workflow (2026-04-16). Score first, then route. Add the `total_score` and `lead_tier` fields into the Routing Switch logic so hot MENA leads go to your best MENA rep, not just any MENA rep.

### العربية

1. **إعادة التسجيل عند النشاط:** لا تسجل النقاط فقط عند الإنشاء. شغّل إعادة التسجيل كلما زار جهة الاتصال صفحة التسعير، أو فتح 3+ رسائل بريد إلكتروني، أو حمّل موارد. استخدم محفز `contact.propertyChange` في HubSpot مع فلتر على خصائص المشاركة.

2. **تراجع النقاط القديمة:** عميل محتمل سجّل 80 نقطة قبل ستة أشهر ولم يتفاعل منذ ذلك الحين يجب أن تنخفض نقاطه. أضف سير عمل يومياً يطبق -5 نقاط على العملاء غير المتواصل معهم منذ 30+ يوماً، ويخفض نقاط النية بنسبة 50% بعد 60 يوماً من الخمول.

3. **اضبط النموذج شهرياً:** صدّر سجل Sheets. قم بتصفية العملاء الذين أغلقوا كـ "Won". ما كان متوسط نقاطهم عند أول تواصل؟ إذا كان المتوسط 68 لكن عتبتك لـ "ساخن" هي 75، خفّض العتبة. استخدم البيانات، ليس التخمين.

4. **الإشارات السلبية:** أضف حساب `negative_score`. اطرح نقاطاً لـ: نطاقات البريد الإلكتروني للطلاب (-10)، المنافسين (-20)، إلغاء الاشتراك من البريد الإلكتروني (-5)، ملء النموذج ببيانات مزيفة بوضوح (-15).

5. **حلقة تغذية راجعة للمندوب:** أضف خاصية HubSpot تتيح للمندوبين تقييم دقة نقاط العميل المحتمل (1–5). ابنِ تقريراً على هذا للعثور على ثغرات منهجية في نموذجك.

6. **اختبر A/B لأوزان النقاط:** شغّل سير عملين متوازيين بتوزيعات وزن مختلفة لمدة 30 يوماً. قارن أي مجموعة أوزان تتنبأ بشكل أفضل بالصفقات المغلقة.

7. **ادمج مع موجه العملاء المحتملين:** يتزاوج هذا سير العمل مباشرة مع سير عمل توجيه العملاء المحتملين (2026-04-16). سجّل النقاط أولاً، ثم وجّه. أضف `total_score` و`lead_tier` إلى منطق Switch في التوجيه حتى يذهب العملاء المحتملون الساخنون من منطقة الشرق الأوسط إلى أفضل مندوب لديك في تلك المنطقة، وليس لأي مندوب فيها.

---

## Expected Results | النتائج المتوقعة

| Metric | Before Scoring | After Scoring |
|---|---|---|
| Rep time on low-quality leads | ~40% of prospecting time | < 10% |
| Hot lead response time | Random, often > 2 hours | < 5 min (Slack alert) |
| Lead-to-opportunity conversion | Industry avg ~5% | 12–18% (top-tier leads) |
| Rep confidence in prioritization | Low — gut-based | High — data-backed |
| Monthly pipeline visibility | Unclear | Tiered, quantified |
| Cold lead waste | High | Redirected to automated nurture |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Automated Follow-up Sequences** — Trigger personalized email sequences per tier (Hot gets 2-touch, Warm gets 5-touch, Cold gets 8-touch drip)
- **Deal Stage Notifications** — When a scored lead advances to "Negotiation" in the CRM, alert the sales manager with the original score for context
- **Score-Based Slack Digest** — Weekly report: score distribution, conversion rate by tier, model accuracy metrics
- **Re-engagement Campaigns** — Identify Cold leads whose score just crossed 40 (Warm threshold) and immediately route them to a rep

---

*Built with n8n | Last updated: 2026-05-23*
