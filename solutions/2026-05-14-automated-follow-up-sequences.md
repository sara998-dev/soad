# Automated Multi-Touch Follow-Up Email Sequences with n8n
# تسلسلات المتابعة متعددة اللمسات المؤتمتة باستخدام n8n

**Date:** 2026-05-14  
**Category:** Follow-Up Automation | أتمتة المتابعة  
**Difficulty:** Intermediate–Advanced | متوسط–متقدم

---

## The Problem | المشكلة

### English
Studies consistently show that 80% of sales require 5+ follow-ups, yet 44% of reps give up after just one. The reason isn't laziness — it's the sheer cognitive load of tracking dozens of open leads and remembering exactly when to send the next message. The result: warm leads go cold, deals die in silence, and revenue is lost to competitors who followed up one more time.

Manual follow-up also suffers from inconsistency: some leads get three touches, others get ten, and the content quality depends on how much time the rep has that day.

### العربية
تُظهر الدراسات باستمرار أن 80% من المبيعات تتطلب 5 متابعات أو أكثر، غير أن 44% من مندوبي المبيعات يستسلمون بعد المحاولة الأولى فقط. السبب ليس الكسل — بل الضغط المعرفي الهائل لتتبع عشرات العملاء المحتملين المفتوحين وتذكّر متى بالضبط يجب إرسال الرسالة التالية. النتيجة: يبرد العملاء المحتملون الدافئون، وتموت الصفقات في صمت، ويضيع الإيراد لمنافسين تابعوا مرة واحدة إضافية.

كذلك تعاني المتابعة اليدوية من عدم الاتساق: يحصل بعض العملاء على ثلاث لمسات وآخرون على عشر، وجودة المحتوى تعتمد على مقدار الوقت المتاح للمندوب ذلك اليوم.

---

## The Solution | الحل

### English
Build an n8n workflow that launches a **timed, multi-touch email sequence** the moment a lead is assigned. The sequence:

1. Sends **4 templated emails** spaced over 14 days
2. **Automatically stops** the moment the lead replies (reply-detection via Gmail/Outlook polling)
3. Notifies the rep in Slack when a lead replies so they can take over immediately
4. Updates the CRM at every step so the activity log is always accurate
5. Escalates to the sales manager if a lead reaches the end of the sequence without engaging

Each email in the sequence uses a different angle — introduction, value, social proof, final "breakup" — to maximize the chance of getting a response.

### العربية
ابنِ سير عمل n8n يُطلق **تسلسل بريد إلكتروني متعدد اللمسات ومنظم زمنياً** في اللحظة التي يُعيَّن فيها عميل محتمل. يقوم التسلسل بـ:

1. إرسال **4 رسائل بريد إلكتروني نموذجية** موزعة على 14 يوماً
2. **التوقف التلقائي** في اللحظة التي يرد فيها العميل المحتمل (الكشف عن الرد عبر استطلاع Gmail/Outlook)
3. إخطار المندوب في Slack عند رد العميل حتى يتولى الأمر فوراً
4. تحديث CRM في كل خطوة حتى يظل سجل النشاط دقيقاً دائماً
5. التصعيد إلى مدير المبيعات إذا وصل عميل محتمل إلى نهاية التسلسل دون تفاعل

تستخدم كل رسالة في التسلسل زاوية مختلفة — مقدمة، قيمة، إثبات اجتماعي، رسالة "وداع" أخيرة — لتعظيم فرصة الحصول على رد.

---

## Sequence Timeline | الجدول الزمني للتسلسل

```
Day 0  → [Lead Assigned] → Email 1: Warm Introduction
Day 2  → [Check: Replied?] → No → Email 2: Key Value Proposition
Day 6  → [Check: Replied?] → No → Email 3: Social Proof / Case Study
Day 13 → [Check: Replied?] → No → Email 4: Breakup Email
Day 14 → [Check: Replied?] → No → [Escalate to Manager]

At any point: [Replied? YES] → Stop Sequence → Slack Alert → CRM Update
```

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Trigger / Webhook]
        ↓
[Set Sequence Variables]
        ↓
[Email 1: Introduction] ──→ [Log to CRM]
        ↓
   [Wait 2 Days]
        ↓
[Check for Reply] ──→ YES → [Stop + Notify Rep] → [Update CRM: Replied]
        ↓ NO
[Email 2: Value Prop] ──→ [Log to CRM]
        ↓
   [Wait 4 Days]
        ↓
[Check for Reply] ──→ YES → [Stop + Notify Rep] → [Update CRM: Replied]
        ↓ NO
[Email 3: Social Proof] ──→ [Log to CRM]
        ↓
   [Wait 7 Days]
        ↓
[Check for Reply] ──→ YES → [Stop + Notify Rep] → [Update CRM: Replied]
        ↓ NO
[Email 4: Breakup] ──→ [Log to CRM]
        ↓
   [Wait 1 Day]
        ↓
[Final Reply Check] ──→ YES → [Stop + Notify Rep]
        ↓ NO
[Escalate to Manager via Slack]
[Tag Lead as "Sequence Complete – No Response"]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger

**English:** The workflow can be triggered in two ways:

**Option A — HubSpot Contact Owner Assignment:**
- Node: **HubSpot Trigger**
- Event: `contact.propertyChange`
- Property to watch: `hubspot_owner_id`
- This fires whenever a contact is assigned to a rep

**Option B — Webhook (Universal):**
- Node: **Webhook** (POST)
- Use this if your CRM isn't HubSpot — have your lead routing workflow (or CRM automation) POST to this URL when a lead is assigned
- Expected payload:
```json
{
  "lead_id":       "12345",
  "lead_name":     "Ali Hassan",
  "lead_email":    "ali@company.com",
  "company_name":  "TechCorp Arabia",
  "rep_name":      "Sara",
  "rep_email":     "sara@yourcompany.com",
  "rep_slack_id":  "U0123456789",
  "crm_link":      "https://app.hubspot.com/contacts/12345",
  "sequence_id":   "standard_v1"
}
```

**العربية:** يمكن تشغيل سير العمل بطريقتين: إما عبر **HubSpot Trigger** الذي يستمع لتغيير مالك جهة الاتصال، أو عبر **Webhook** عام يستقبل بيانات العميل المحتمل من أي نظام CRM. الخيار الثاني أكثر مرونة ويعمل مع Salesforce وPipedrive وأي نظام آخر.

---

### Node 2 — Set Sequence Variables (Set Node)

**English:** Initialize all variables you'll reuse throughout the sequence:

```json
{
  "lead_id":        "{{ $json.lead_id }}",
  "lead_name":      "{{ $json.lead_name }}",
  "lead_email":     "{{ $json.lead_email }}",
  "company_name":   "{{ $json.company_name }}",
  "rep_name":       "{{ $json.rep_name }}",
  "rep_email":      "{{ $json.rep_email }}",
  "rep_slack_id":   "{{ $json.rep_slack_id }}",
  "crm_link":       "{{ $json.crm_link }}",
  "sequence_start": "{{ new Date().toISOString() }}",
  "replied":        false
}
```

**العربية:** تُهيئ عقدة **Set** جميع المتغيرات التي ستُعاد استخدامها في كل نقطة في التسلسل. تأكد من تضمين `sequence_start` كطابع زمني — ستحتاجه لاحقاً عند الاستعلام عن الردود.

---

### Node 3 — Email 1: Warm Introduction (Gmail / SMTP Node)

**English:**
- Node: **Gmail** (or **Send Email** for SMTP)
- From: `{{ $json.rep_email }}`
- To: `{{ $json.lead_email }}`
- Subject: `Quick intro – {{ $json.rep_name }} from [Your Company]`
- Body (plain text for deliverability):

```
Hi {{ $json.lead_name }},

I'm {{ $json.rep_name }} from [Your Company]. I noticed you recently 
expressed interest in [product/service], and I'd love to learn more 
about what you're working on at {{ $json.company_name }}.

We help companies like yours [core value prop in one line]. 

Do you have 15 minutes this week for a quick call?

Best,
{{ $json.rep_name }}
```

**Tip:** Use plain text, not HTML, for the first email. It reads as personal and has significantly better deliverability.

**العربية:** أرسل الرسالة الأولى كمقدمة دافئة بصيغة نص عادي (وليس HTML) للحصول على أفضل معدل تسليم وإيحاء بأنها رسالة شخصية. عقدة **Gmail** تتيح الإرسال باسم المندوب مباشرةً إذا منحته OAuth scope للتفويض.

**OAuth Delegation Setup (English):** To send as the rep rather than a generic inbox:
1. In Google Workspace Admin, enable "Send As" delegation
2. In n8n Gmail credentials, use Service Account with domain-wide delegation
3. In the Gmail node, set "Send As" to `{{ $json.rep_email }}`

---

### Node 4 — Log Email 1 to CRM (HubSpot / HTTP Request Node)

**English:** Log the email activity immediately after sending so the CRM reflects reality:

- Node: **HubSpot** → Resource: `Engagement` → Operation: `Create`
- Type: `EMAIL`
- Associated contact: `{{ $json.lead_id }}`
- Subject: `Sequence Email 1 – Sent`
- Body: `Automated follow-up sequence started. Email 1 (Introduction) sent.`
- Timestamp: `{{ new Date().toISOString() }}`

For non-HubSpot CRMs, use an **HTTP Request** node to POST to your CRM's API.

**العربية:** سجّل نشاط الرسالة الأولى في CRM فور إرسالها. هذا يجعل سجل النشاط الخاص بالعميل دقيقاً دائماً ويتيح للمندوب رؤية ما تم إرساله بالفعل دون الرجوع إلى n8n.

---

### Node 5 — Wait 2 Days (Wait Node)

**English:**
- Node: **Wait**
- Resume: `After time interval`
- Amount: `2`
- Unit: `Days`

**Important:** The Wait node suspends the workflow execution rather than polling — it's resource-efficient. The workflow instance resumes automatically after the interval.

**العربية:** عقدة **Wait** تُوقف تنفيذ سير العمل بدلاً من إجراء استطلاع مستمر — وهذا يستهلك موارد أقل بكثير. تستأنف سير العمل تلقائياً بعد انقضاء الفترة المحددة. لا تستخدم `Schedule Trigger` منفصلاً لهذا الغرض.

---

### Node 6 — Check for Reply (Gmail / HTTP Request Node)

**English:** This is the key intelligence in the workflow. Query the rep's inbox to see if the lead replied to any email in this thread.

**Using Gmail Node:**
- Node: **Gmail**
- Operation: `Get Many`
- Filter: `from:{{ $json.lead_email }} after:{{ $json.sequence_start.split('T')[0] }}`
- Max results: `1`

Then add an **If** node:
- Condition: `{{ $json.items.length > 0 }}`
- TRUE → Branch: Stop sequence (see Node 11)
- FALSE → Branch: Continue to Email 2

**Using Microsoft Outlook:**
- Node: **Microsoft Outlook**
- Operation: `Message: Get Many`
- Filter by sender email: `{{ $json.lead_email }}`
- Filter by received date: after `{{ $json.sequence_start }}`

**العربية:** هذه العقدة هي الذكاء الأساسي في سير العمل. تستعلم عن صندوق الوارد للمندوب بحثاً عن أي رسالة من عنوان البريد الإلكتروني للعميل المحتمل منذ بدء التسلسل. إذا وُجدت رسالة → توقف التسلسل. إذا لم توجد → استمر في الخطوة التالية.

**نصيحة:** احتفظ بمتغير `sequence_start` كطابع زمني لتجنب الإيجابيات الكاذبة من رسائل قديمة بين المندوب والعميل قبل بدء التسلسل.

---

### Node 7 — Email 2: Value Proposition

**English:**
- Subject: `How [Company] helped [similar company] achieve [result]`
- Body:

```
Hi {{ $json.lead_name }},

Following up on my note from earlier this week.

I wanted to share one thing that often resonates with teams at 
companies like {{ $json.company_name }}:

[2-sentence value proposition with a concrete outcome — e.g., 
"We helped Acme Corp reduce their sales cycle by 30% in 90 days 
by automating lead qualification."]

Worth a 15-minute conversation?

{{ $json.rep_name }}
```

**العربية:** رسالة المتابعة الثانية تتمحور حول القيمة — لا تكتفِ بالمطالبة باجتماع، بل قدّم سبباً محدداً يجعل المحادثة تستحق وقت العميل. استخدم نتائج ملموسة وأرقاماً حقيقية كلما أمكن.

---

### Node 8 — Wait 4 Days → Check Reply → Email 3: Social Proof

**English:**
- **Wait** node: 4 days
- **Reply check** (same logic as Node 6)
- If no reply → Email 3:
  - Subject: `What {{ $json.company_name }} and [Client Name] have in common`
  - Body:

```
Hi {{ $json.lead_name }},

I've been thinking about your situation at {{ $json.company_name }}.

[Client Name], who operates in a similar space, faced the same 
challenge of [problem]. After working with us, they [specific result].

I have a quick 10-minute slot on [Day] at [Time] — would that work?

If not, feel free to grab any time that works: [Calendly link]

{{ $json.rep_name }}
```

**Tip:** Include a Calendly (or Cal.com) link in Email 3. By this point, a lead who is interested but busy needs the lowest possible friction to book.

**العربية:** الرسالة الثالثة تستخدم الإثبات الاجتماعي من خلال قصة نجاح عميل مشابه. أضف أيضاً رابط حجز مباشر (Calendly أو Cal.com) لتقليل الاحتكاك إلى أدنى مستوى — يكفي الضغط على رابط واحد للحجز.

---

### Node 9 — Wait 7 Days → Check Reply → Email 4: Breakup Email

**English:**
- **Wait** node: 7 days
- **Reply check** (same logic as Node 6)
- If no reply → Email 4 (the "breakup"):
  - Subject: `Should I close your file?`
  - Body:

```
Hi {{ $json.lead_name }},

I've reached out a few times and haven't heard back — I completely 
understand, things get busy.

I don't want to keep filling your inbox if the timing isn't right. 
I'll take this as a sign that it's not a priority right now and 
won't follow up again.

If anything changes and you'd like to explore how we can help 
{{ $json.company_name }}, my door is always open.

Wishing you all the best,
{{ $json.rep_name }}
```

**Why this works:** The "breakup email" creates a sense of finality that often triggers responses from leads who were genuinely interested but kept procrastinating. Response rates on breakup emails are typically 2–3× higher than standard follow-ups.

**العربية:** رسالة "الوداع" تُنشئ إحساساً بالنهاية يُحرّك ردود الفعل من العملاء الذين كانوا مهتمين فعلاً لكنهم كانوا يماطلون. معدلات الرد على رسائل الوداع أعلى عادةً بـ 2–3 مرات من المتابعات العادية. استخدم نبرة محترمة وخالية من أي ضغط.

---

### Node 10 — Final Wait 1 Day → Check Reply → Escalate

**English:**
- **Wait** node: 1 day
- **Reply check** (same logic)
- If no reply → **Slack message to manager:**

```
📋 Sequence Complete – No Response

Lead: {{ $json.lead_name }} ({{ $json.company_name }})
Rep: {{ $json.rep_name }}
Sequence ran: {{ $json.sequence_start }} → Today
All 4 emails sent. No reply detected.

Options:
• [Mark as Long-Term Nurture]
• [Reassign to different rep]
• [Add to retargeting list]

{{ $json.crm_link }}
```

- Also update CRM: tag lead as `sequence-complete-no-response`

**العربية:** بعد انتهاء التسلسل دون استجابة، أرسل تنبيهاً للمدير مع خيارات واضحة للإجراءات التالية. هذا يحول نهاية التسلسل من "فشل صامت" إلى فرصة لاتخاذ قرار واعٍ بشأن العميل المحتمل.

---

### Node 11 — Stop Sequence + Notify Rep (Reply Detected)

**English:** This branch fires whenever a reply is detected at any check point:

**Step A — Slack DM to Rep:**
- Node: **Slack**
- To: `{{ $json.rep_slack_id }}`
- Message:
```
🔥 {{ $json.lead_name }} just replied!

Company: {{ $json.company_name }}
Email: {{ $json.lead_email }}

The automated sequence has been stopped. Time to take over — 
reply within the next 10 minutes for best results.

{{ $json.crm_link }}
```

**Step B — Update CRM:**
- Tag lead: `replied-to-sequence`
- Set custom date field: `sequence_reply_date` = today
- Add CRM note: `Lead replied to automated sequence on [date]. Manual follow-up required.`

**Step C — Log to Google Sheets:**
- Append row to a "Sequence Results" sheet with:
  - Lead name, company, email sent count, reply date, rep name

**العربية:** عند اكتشاف رد، يتوقف التسلسل فوراً ويُرسل إشعار Slack عاجل للمندوب. السرعة في هذه اللحظة حاسمة — العميل المحتمل في حالة تفاعل الآن، والاستجابة خلال 10 دقائق تُضاعف معدلات التحويل بشكل كبير.

---

## Handling Multiple Active Sequences | التعامل مع تسلسلات متعددة نشطة

### English
If you have many leads in active sequences simultaneously, use n8n's **execution data** combined with a **Postgres** or **Redis** node to track which leads are currently in sequence and prevent duplicates:

```javascript
// Code node: Check if lead already has an active sequence
const activeSequences = await $node["Postgres"].json;
const leadInSequence = activeSequences.some(
  row => row.lead_email === $json.lead_email && row.status === 'active'
);

if (leadInSequence) {
  return []; // Stop — don't start duplicate sequence
}

// Otherwise, insert a record and continue
return [{ json: $json }];
```

### العربية
إذا كان لديك عملاء محتملون متعددون في تسلسلات نشطة في آنٍ واحد، استخدم قاعدة بيانات **Postgres** أو **Redis** لتتبع التسلسلات النشطة ومنع التكرار. أضف سجلاً عند بدء كل تسلسل وحدّثه عند انتهائه أو اكتشاف رد.

---

## Complete Node List | قائمة العقد الكاملة

```json
{
  "name": "Multi-Touch Follow-Up Sequence",
  "nodes": [
    { "name": "CRM Webhook Trigger",       "type": "n8n-nodes-base.webhook" },
    { "name": "Set Sequence Variables",    "type": "n8n-nodes-base.set" },
    { "name": "Email 1 – Introduction",    "type": "n8n-nodes-base.gmail" },
    { "name": "Log Email 1 to CRM",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Wait 2 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply After Day 2",   "type": "n8n-nodes-base.gmail" },
    { "name": "If Replied (Day 2)",        "type": "n8n-nodes-base.if" },
    { "name": "Email 2 – Value Prop",      "type": "n8n-nodes-base.gmail" },
    { "name": "Log Email 2 to CRM",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Wait 4 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply After Day 6",   "type": "n8n-nodes-base.gmail" },
    { "name": "If Replied (Day 6)",        "type": "n8n-nodes-base.if" },
    { "name": "Email 3 – Social Proof",    "type": "n8n-nodes-base.gmail" },
    { "name": "Log Email 3 to CRM",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Wait 7 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply After Day 13",  "type": "n8n-nodes-base.gmail" },
    { "name": "If Replied (Day 13)",       "type": "n8n-nodes-base.if" },
    { "name": "Email 4 – Breakup",         "type": "n8n-nodes-base.gmail" },
    { "name": "Log Email 4 to CRM",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Wait 1 Day",                "type": "n8n-nodes-base.wait" },
    { "name": "Final Reply Check",         "type": "n8n-nodes-base.gmail" },
    { "name": "If Replied (Final)",        "type": "n8n-nodes-base.if" },
    { "name": "Escalate to Manager Slack", "type": "n8n-nodes-base.slack" },
    { "name": "Tag Lead No-Response",      "type": "n8n-nodes-base.hubspot" },
    { "name": "Stop + Slack Rep Alert",    "type": "n8n-nodes-base.slack" },
    { "name": "Update CRM Replied",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Log to Google Sheets",      "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Never send on weekends:** Wrap each email-send node in an **If** node that checks `{{ new Date().getDay() }}` — skip if 0 (Sunday) or 6 (Saturday) and add 1–2 days to the wait instead.

2. **Randomize send time:** Don't always send at the same time. Use a **Code** node to pick a random minute between 09:00–11:30 AM in the lead's timezone before sending.
   ```javascript
   const hour = Math.floor(Math.random() * 3) + 9; // 9, 10, or 11
   const minute = Math.floor(Math.random() * 60);
   return [{ json: { ...items[0].json, send_at: `${hour}:${minute}` } }];
   ```

3. **Personalize with CRM data:** Enrich email templates with lead-specific data from CRM before sending — company size, industry, recent news (use a news API). Even one personalized line dramatically improves reply rates.

4. **Test reply detection carefully:** Gmail's search API can have a few minutes of indexing delay. If using Gmail node, add a small **Wait** node (2 minutes) before the reply check to ensure the inbox is up to date.

5. **Unsubscribe compliance:** Add a plain-text unsubscribe line to every email: `"To stop receiving these emails, reply STOP."` In the reply-detection logic, also check if the reply body contains "STOP" or "unsubscribe" and handle it separately (add to suppression list, don't alert rep as a hot lead).

6. **Sequence variants:** Build different sequences for different lead types (inbound vs. outbound, SMB vs. Enterprise) by adding a **Switch** node at the beginning that routes to different sequence paths.

7. **Execution timeout awareness:** n8n Cloud has a maximum execution time of 24 hours for a single workflow run. A 14-day sequence will time out. Solution: at each **Wait** node, instead of continuing the same execution, **trigger a new workflow** via an HTTP Request node with the current state in the payload. This "relay" pattern keeps each sub-execution short.

8. **Suppress opted-out leads:** Before every email send, query a suppression list (Google Sheet or database) to ensure the lead hasn't unsubscribed. Add an **If** node: if lead email is in suppression list → skip this step and the rest of the sequence.

### العربية

1. **لا ترسل أبداً في عطلة نهاية الأسبوع:** افحص رقم اليوم قبل كل إرسال — إذا كان 0 (الأحد) أو 6 (السبت) أضف يوماً أو يومين إضافيين للانتظار.

2. **عشوائية وقت الإرسال:** لا ترسل دائماً في نفس الوقت. استخدم عقدة **Code** لاختيار وقت عشوائي بين 9:00 و11:30 صباحاً بتوقيت العميل المحتمل — الرسائل المرسلة في أوقات عشوائية تبدو أكثر طبيعية ويُقل تصفيتها كبريد عشوائي.

3. **خصّص الرسائل ببيانات CRM:** أضف بيانات خاصة بالعميل المحتمل من CRM — حجم الشركة، الصناعة، آخر الأخبار (استخدم API إخباري). حتى جملة واحدة مخصصة تُحسّن معدلات الرد بشكل كبير.

4. **اختبر اكتشاف الردود بعناية:** يمكن أن يتأخر فهرسة Gmail API بضع دقائق. أضف عقدة **Wait** صغيرة (دقيقتان) قبل فحص الرد للتأكد من تحديث صندوق الوارد.

5. **امتثال إلغاء الاشتراك:** أضف سطر إلغاء اشتراك نصياً واضحاً في كل رسالة: "للتوقف عن استلام هذه الرسائل، أرسل رداً بـ STOP." في منطق اكتشاف الرد، تحقق أيضاً مما إذا كان الرد يحتوي على "STOP" أو "unsubscribe" وتعامل معه بشكل منفصل.

6. **متغيرات التسلسل:** ابنِ تسلسلات مختلفة لأنواع مختلفة من العملاء المحتملين (الوارد مقابل الصادر، الشركات الصغيرة مقابل المؤسسات) بإضافة عقدة **Switch** في البداية.

7. **تحديث مهلة التنفيذ:** تبلغ مهلة تنفيذ سير العمل الواحد في n8n Cloud 24 ساعة كحد أقصى. للتسلسلات التي تمتد 14 يوماً، استخدم نمط "الترحيل" — في نهاية كل مرحلة انتظار، أطلق سير عمل جديداً عبر HTTP Request مع حالة البيانات الحالية في الحمولة.

8. **قائمة الإلغاء:** قبل كل إرسال، استعلم عن قائمة الإلغاء (Google Sheet أو قاعدة بيانات) للتأكد من أن العميل المحتمل لم يلغِ اشتراكه. أضف عقدة **If** تُوقف التسلسل تلقائياً للعملاء المُلغيين.

---

## Relay Pattern for Long-Running Sequences | نمط الترحيل للتسلسلات الطويلة

### English
Since n8n has a 24-hour execution limit, use this relay pattern to chain workflow executions for multi-day sequences:

**Workflow A** (handles Days 0–2):
1. Trigger → Set Variables → Email 1 → Wait 2 days → Check Reply
2. If no reply: **HTTP Request** node → POST to Workflow B with full `$json` state
3. If reply: Stop + Notify

**Workflow B** (handles Days 2–6):
1. Webhook trigger (receives state from Workflow A)
2. Email 2 → Wait 4 days → Check Reply
3. If no reply: POST to Workflow C
4. If reply: Stop + Notify

**Workflow C** (handles Days 6–13):  
**Workflow D** (handles Days 13–14 + escalation):

Each workflow in the chain receives the full lead context in the webhook payload and picks up exactly where the previous one left off.

### العربية
بما أن n8n يحدّ من وقت التنفيذ بـ 24 ساعة، استخدم نمط "الترحيل" لربط عمليات تنفيذ سير العمل للتسلسلات متعددة الأيام:

**سير العمل A** (الأيام 0–2) → **سير العمل B** (الأيام 2–6) → **سير العمل C** (الأيام 6–13) → **سير العمل D** (الأيام 13–14 + التصعيد)

كل سير عمل في السلسلة يستقبل السياق الكامل للعميل المحتمل عبر payload الـ Webhook ويستأنف من حيث توقف السابق.

---

## Expected Results | النتائج المتوقعة

| Metric | Manual Follow-Up | Automated Sequence |
|---|---|---|
| Follow-up consistency | ~40% of leads get 2+ touches | 100% of leads complete sequence |
| Average touches per lead | 1.3 | 4 (or until reply) |
| Rep time per lead | 15–20 min/week | < 2 min (review + respond) |
| Reply rate improvement | Baseline | +35–60% (industry avg) |
| Leads falling through cracks | ~30% | ~0% |
| Manager visibility | Low | Full (Slack + CRM + Sheets log) |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring Automation** — Score inbound leads 1–100 before the sequence starts so reps prioritize their queue
- **Deal Stage Velocity Alerts** — Notify manager when a deal has been stuck in a stage for more than X days
- **Meeting Booked → Prep Brief** — When Calendly records a booking, auto-generate a research brief about the lead and deliver it to the rep 30 minutes before the call
- **Won Deal Onboarding Trigger** — When a deal is marked Closed-Won, automatically kick off the customer onboarding workflow

---

*Built with n8n | Last updated: 2026-05-14*
