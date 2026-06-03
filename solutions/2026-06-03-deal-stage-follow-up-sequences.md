# Automated Follow-up Email Sequences Triggered by CRM Deal Stage
# تسلسلات البريد الإلكتروني للمتابعة المُشغَّلة تلقائياً بتغيير مرحلة الصفقة في CRM

**Date:** 2026-06-03  
**Category:** Sales Automation | أتمتة المبيعات  
**Difficulty:** Intermediate–Advanced | متوسط–متقدم

---

## The Problem | المشكلة

### English
Most sales reps are inconsistent with follow-ups. After a demo, a proposal, or a discovery call, the prospect waits — and often doesn't hear back at the right time, with the right message. Studies show it takes 8–12 touchpoints to close a deal, yet the average rep gives up after 2. The problem isn't laziness — it's that manually tracking "who needs what email on which day" across 50+ active deals is simply impossible.

### العربية
معظم مندوبي المبيعات غير متسقين في المتابعة. بعد العروض التجريبية أو اقتراحات الأسعار أو مكالمات الاستكشاف، ينتظر العميل المحتمل — وغالباً لا يتلقى رداً في الوقت المناسب وبالرسالة الصحيحة. تُظهر الدراسات أن إغلاق الصفقة يتطلب من 8 إلى 12 نقطة تواصل، لكن متوسط المندوب يستسلم بعد 2 فقط. المشكلة ليست الكسل — بل أن تتبع "من يحتاج أي بريد إلكتروني في أي يوم" عبر أكثر من 50 صفقة نشطة مستحيل يدوياً.

---

## The Solution | الحل

### English
Build an n8n workflow that watches your CRM for deal stage changes and **automatically enrolls the prospect in the right follow-up email sequence** for that stage. The sequence pauses if the prospect replies (detected via email tracking or CRM activity), escalates to the rep if silence continues too long, and logs every touchpoint back into the CRM.

The workflow covers four common deal stages:
- **Demo Scheduled** → Send pre-demo prep email
- **Demo Done / Proposal Sent** → 5-touch nurture sequence over 10 days
- **Negotiation** → Urgency + social proof sequence
- **Stalled / No Response** → Break-up email sequence (3 touches)

### العربية
ابنِ سير عمل في n8n يراقب نظام CRM الخاص بك للكشف عن تغييرات مرحلة الصفقة و**يسجّل العميل المحتمل تلقائياً في تسلسل متابعة البريد الإلكتروني المناسب** لتلك المرحلة. يتوقف التسلسل إذا رد العميل المحتمل (يتم اكتشافه عبر تتبع البريد الإلكتروني أو نشاط CRM)، يُصعّد الأمر إلى المندوب إذا استمر الصمت طويلاً، ويسجّل كل نقطة تواصل في CRM.

يغطي سير العمل أربع مراحل شائعة للصفقة:
- **موعد العرض التجريبي** ← إرسال بريد إلكتروني تحضيري قبل العرض
- **انتهاء العرض / إرسال الاقتراح** ← تسلسل رعاية من 5 رسائل على 10 أيام
- **التفاوض** ← تسلسل الإلحاح والدليل الاجتماعي
- **صفقة متوقفة / لا استجابة** ← تسلسل رسائل الانفصال (3 رسائل)

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Deal Stage Trigger]
         ↓
[Fetch Full Deal + Contact Data]
         ↓
[Check: Is Prospect Already in Active Sequence?]
         ↓ No                    ↓ Yes
[Stage Switch Router]        [Skip / Update Sequence]
         ↓
┌────────────────────────────────┐
│ Branch A: Demo Scheduled       │
│ Branch B: Proposal Sent        │
│ Branch C: Negotiation          │
│ Branch D: Stalled              │
└──────────────┬─────────────────┘
               ↓
[Build Personalized Email Content]
               ↓
[Send Email via Gmail / SMTP]
               ↓
[Log Touchpoint to CRM]
               ↓
[Wait Node (X days)]
               ↓
[Check: Did Prospect Reply?]
         ↓ No                    ↓ Yes
[Send Next Email in Sequence]  [Stop Sequence]
         ↓                             ↓
[After Max Touches: Alert Rep]  [Slack: "Prospect replied!"]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — CRM Deal Stage Trigger

**English:** This node fires every time a deal stage changes in your CRM.

| CRM | Trigger Node | Event |
|---|---|---|
| HubSpot | **HubSpot Trigger** | `deal.propertyChange` → filter on `dealstage` |
| Pipedrive | **Pipedrive Trigger** | `deal.updated` |
| Salesforce | **Salesforce Trigger** | `Opportunity: updated` |
| Any CRM with webhooks | **Webhook** node | Configure CRM to POST on stage change |

**HubSpot-specific setup:**
- In HubSpot, go to Settings → Integrations → Private Apps → create a webhook subscription for `deal.propertyChange`
- In n8n, use the **HubSpot Trigger** node — select event: `deal.propertyChange`
- Add a filter in the next node to only act when the changed property is `dealstage`

**العربية:** تُشغَّل هذه العقدة في كل مرة تتغير مرحلة الصفقة في نظام CRM الخاص بك. في HubSpot، انتقل إلى الإعدادات وأنشئ اشتراكاً بالـ webhook لحدث `deal.propertyChange`. في Pipedrive، استخدم عقدة **Pipedrive Trigger** مع حدث `deal.updated`. تأكد من التصفية للتحقق من أن التغيير يخص `dealstage` تحديداً وليس حقلاً آخر.

---

### Node 2 — Filter: Only Process Stage Changes

**English:** Add an **IF** node to make sure we only proceed when the deal stage actually changed (not other property updates):

```javascript
// Condition (expression mode):
{{ $json.propertyName === 'dealstage' }}
// OR for Pipedrive:
{{ $json.current.stage_id !== $json.previous.stage_id }}
```

**العربية:** أضف عقدة **IF** للتأكد من أننا نتعامل فقط مع تغييرات مرحلة الصفقة الفعلية. في HubSpot، تحقق من أن `propertyName === 'dealstage'`. في Pipedrive، قارن `current.stage_id` مع `previous.stage_id`.

---

### Node 3 — Fetch Full Deal & Contact Data

**English:** The trigger payload usually contains minimal data. Fetch the full deal and contact details:

**Step 3a — Fetch Deal:**
- Node: **HubSpot** (or HTTP Request)
- Resource: `Deal`
- Operation: `Get`
- Deal ID: `{{ $json.objectId }}`

**Step 3b — Fetch Associated Contact:**
- Node: **HubSpot**
- Resource: `Contact`
- Operation: `Get`
- Contact ID: from deal associations

Build a clean object using a **Set** node:

```json
{
  "deal_id":          "{{ $('Fetch Deal').item.json.id }}",
  "deal_name":        "{{ $('Fetch Deal').item.json.properties.dealname }}",
  "deal_stage":       "{{ $('Fetch Deal').item.json.properties.dealstage }}",
  "deal_value":       "{{ $('Fetch Deal').item.json.properties.amount }}",
  "contact_email":    "{{ $('Fetch Contact').item.json.properties.email }}",
  "contact_name":     "{{ $('Fetch Contact').item.json.properties.firstname }} {{ $('Fetch Contact').item.json.properties.lastname }}",
  "contact_company":  "{{ $('Fetch Contact').item.json.properties.company }}",
  "rep_email":        "{{ $('Fetch Deal').item.json.properties.hubspot_owner_email }}",
  "rep_name":         "{{ $('Fetch Deal').item.json.properties.hubspot_owner_name }}"
}
```

**العربية:** المحفز عادةً يُرسل بيانات محدودة، لذلك استخدم عقدة HubSpot (أو HTTP Request) لجلب بيانات الصفقة والعميل بالكامل. ثم استخدم عقدة **Set** لتنظيم البيانات في حقول واضحة تستخدمها بقية سير العمل.

---

### Node 4 — Check: Is Prospect Already in Active Sequence?

**English:** Prevent duplicate sequences. Use an **HTTP Request** node to query a Google Sheet or database that tracks active sequences:

- Method: `GET`
- URL: `https://sheets.googleapis.com/v4/spreadsheets/{{ $env.SEQUENCE_SHEET_ID }}/values/ActiveSequences!A:D`
- Auth: OAuth2 (Google Sheets)

In a **Code** node after this, check:

```javascript
const activeSequences = $json.values || [];
const contactEmail = $('Normalize Fields').item.json.contact_email;
const alreadyActive = activeSequences.some(row => row[0] === contactEmail && row[3] === 'active');

return [{ json: { ...items[0].json, skip_sequence: alreadyActive } }];
```

Then add an **IF** node: if `skip_sequence === true` → stop. Otherwise continue.

**العربية:** لمنع إرسال تسلسلات مكررة للعميل نفسه، احتفظ بقائمة "التسلسلات النشطة" في Google Sheets. في كل مرة، تحقق أولاً هل العميل مسجّل بالفعل في تسلسل نشط. إذا كان كذلك، أوقف سير العمل. استخدم عقدة **Code** للبحث في البيانات وعقدة **IF** للقرار.

---

### Node 5 — Stage Router (Switch Node)

**English:** Route to the correct sequence based on the new deal stage. Use a **Switch** node:

**HubSpot stage IDs** (customize these to match your pipeline):

| Output | Condition | Sequence to Run |
|---|---|---|
| 0 | `{{ $json.deal_stage === 'appointmentscheduled' }}` | Pre-Demo Prep |
| 1 | `{{ $json.deal_stage === 'presentationscheduled' }}` | Post-Demo Nurture |
| 2 | `{{ $json.deal_stage === 'decisionmakerboughtin' }}` | Proposal Follow-up |
| 3 | `{{ $json.deal_stage === 'contractsent' }}` | Negotiation Push |
| 4 | `{{ $json.deal_stage === 'stalled' || $json.deal_stage === 'closedlost' }}` | Re-engagement / Break-up |

**Tip:** Go to HubSpot Settings → Deals → Pipeline to find your actual stage internal names.

**العربية:** استخدم عقدة **Switch** للتوجيه إلى التسلسل المناسب بناءً على مرحلة الصفقة الجديدة. كل فرع يُمثّل مرحلة مختلفة ويُشغّل تسلسل بريد إلكتروني مختلف. تأكد من استخدام المعرّفات الداخلية الصحيحة لمراحل الصفقات في نظامك.

---

### Node 6 — Sequence Execution (Per Branch)

Below are the email sequences for each branch. Each "step" uses:
1. A **Gmail** (or **SMTP**) node to send the email
2. A **Wait** node to pause execution for N days
3. An **IF** node to check for replies before the next email

أدناه تسلسلات البريد الإلكتروني لكل فرع. كل "خطوة" تستخدم:
1. عقدة **Gmail** (أو **SMTP**) لإرسال البريد الإلكتروني
2. عقدة **Wait** للتوقف لعدد من الأيام
3. عقدة **IF** للتحقق من الردود قبل البريد التالي

---

#### Branch A — Pre-Demo Prep (1 email, sent immediately)

**English:** Sent as soon as a demo is scheduled. Warms up the prospect and reduces no-shows.

**Email subject:** `Preparing for our call, {{ $json.contact_name.split(' ')[0] }}`

**Email body:**
```
Hi {{ $json.contact_name.split(' ')[0] }},

Looking forward to our call! To make it as useful as possible for you,
I'd love to know:

1. What's the #1 challenge you're hoping we can solve?
2. Who else from your team will join?
3. Any specific features you'd like me to focus on?

Feel free to reply here or just show up and we'll go wherever is most
valuable for you.

See you soon,
{{ $json.rep_name }}
```

**العربية:** يُرسَل فور جدولة الموعد. يُدفئ العلاقة مع العميل ويُقلل نسبة عدم الحضور. يطرح أسئلة بسيطة تجعل العميل يستثمر في الاجتماع مسبقاً.

---

#### Branch B — Post-Demo / Proposal Nurture (5 emails over 10 days)

**English:**

**Email 1 (Day 0 — sent immediately):**
- Subject: `Our call + next steps`
- Body: Thank-you + recap of pain points discussed + clear next step CTA

**Email 2 (Day 2):**
- Subject: `One thing I forgot to mention`
- Body: Share a specific case study or feature relevant to their use case

**Email 3 (Day 4):**
- Subject: `{{ $json.contact_company }}'s ROI with [Your Product]`
- Body: Send a ROI calculator or relevant customer result in their industry

**Email 4 (Day 7):**
- Subject: `Quick check-in`
- Body: Simple 2-line email asking if they have questions or want to loop in a decision-maker

**Email 5 (Day 10):**
- Subject: `Still thinking it over?`
- Body: Remove pressure — offer alternative next steps (trial, pilot, another call)

**n8n Implementation:** Use **Wait** nodes between each Gmail send. Set `Wait` mode to `Fixed Amount` → X days.

```
[Send Email 1] → [Wait 2 days] → [Check Reply?]
    → No reply → [Send Email 2] → [Wait 2 days] → [Check Reply?]
    → No reply → [Send Email 3] → [Wait 3 days] → ...
    → Reply detected → [Stop + Slack Alert to Rep]
```

**العربية:** تسلسل من 5 رسائل على 10 أيام. لا تبدأ الرسالة التالية إلا إذا لم يرد العميل. إذا رد، يتوقف التسلسل فوراً ويُرسَل تنبيه للمندوب على Slack ليتابع يدوياً. هذا يضمن عدم استمرار إرسال رسائل آلية لشخص يريد التحدث معك.

---

#### Branch C — Negotiation Push (3 emails, urgency-focused)

**English:**

**Email 1 (Immediate):** Reiterate the value + personalize around their specific pain from the discovery call.

**Email 2 (Day 3):** Social proof — share a 1-sentence testimonial from a similar company + link to a case study PDF.

**Email 3 (Day 6):** Create soft urgency — "Our implementation slots for Q3 are filling up" or "The current pricing locks in if signed by [date]."

**العربية:** تسلسل من 3 رسائل يركز على الإلحاح والدليل الاجتماعي. الهدف دفع الصفقة من مرحلة التفاوض إلى الإغلاق. لا تُرسل أكثر من 3 رسائل في هذه المرحلة — إذا لم يستجب، صعّد الأمر للمدير.

---

#### Branch D — Stalled / Re-engagement (Break-up Sequence, 3 emails)

**English:** These are sent when a deal goes stale. The "break-up email" technique is proven to generate responses from disengaged prospects.

**Email 1 (Day 0):**
- Subject: `Should I stay or should I go?`
- Body: Acknowledge the silence, ask if priorities changed, offer to close the deal if they've moved on.

**Email 2 (Day 5):**
- Subject: `Last check-in from me`
- Body: Shorter, warmer. "I don't want to keep cluttering your inbox if the timing isn't right."

**Email 3 (Day 10) — The Break-up:**
- Subject: `Closing your file`
- Body: "I'm going to go ahead and close this out on my end. If things change, the door is always open. Wishing you the best!"

**Why this works:** The break-up email triggers a fear-of-loss response. Typically 15–25% of stalled deals respond to Email 3.

**العربية:** هذا التسلسل يُستخدم عندما تتجمد الصفقة. أسلوب "رسالة الانفصال" مثبت علمياً ويحقق ردود فعل من 15–25% من العملاء المنقطعين. الرسالة الأخيرة بالذات تُحرّك الاستجابة بسبب مبدأ الخوف من الخسارة (Fear of Loss).

---

### Node 7 — Reply Detection (How to Check for Replies)

**English:** This is the critical piece. Use one of three methods:

**Method 1 — Gmail Thread Monitoring (Recommended):**
- After sending each email, use a **Gmail Trigger** node (separate workflow) listening for replies on the same thread ID
- When a reply arrives, update your Google Sheet `ActiveSequences` table → set status to `replied`
- The waiting sequence checks this table before each send

**Method 2 — HubSpot Activity Check:**
- After each Wait node, add an **HTTP Request** to HubSpot:
  - `GET /crm/v3/objects/contacts/{{ $json.hs_contact_id }}/associations/email`
  - Check if any inbound email activity was logged after the sequence start date
- If an inbound email exists → stop the sequence

**Method 3 — Webhook-Based (Most Reliable):**
- Use an email platform like Postmark, Mailgun, or SendGrid
- They send a webhook to n8n when a reply arrives
- n8n receives it and triggers a "Stop Sequence" sub-workflow

**Recommended Implementation:**

In the main workflow, after each Wait node, add a **Code** node to query your sequence tracking sheet:

```javascript
const sheetData = $('Check Sheet').item.json.values || [];
const contactEmail = $json.contact_email;
const sequenceStart = $json.sequence_start_date;

const contactRow = sheetData.find(row => row[0] === contactEmail);
const hasReplied = contactRow && contactRow[4] === 'replied';
const isStillActive = contactRow && contactRow[3] === 'active';

return [{ json: { ...items[0].json, has_replied: hasReplied, sequence_active: isStillActive } }];
```

Then IF `has_replied === true` → go to the "Reply Received" branch.

**العربية:** اكتشاف الردود هو الجزء الأهم في سير العمل. الطريقة الموصى بها هي:
1. استخدم خدمة بريد مثل Postmark أو Mailgun التي تُرسل webhook عند استلام رد.
2. هذا الـ webhook يُحدّث جدول تتبع التسلسلات في Google Sheets ويضع `replied = true`.
3. قبل كل رسالة في التسلسل، يتحقق سير العمل من هذا الجدول. إذا كانت الحالة `replied` يتوقف التسلسل.

---

### Node 8 — Reply Received Branch

**English:** When a reply is detected, immediately:

1. **Stop the sequence** — update the tracking sheet to `status: completed`
2. **Notify the rep on Slack:**

```
⚡ {{ $json.contact_name }} replied to your follow-up sequence!

Deal: {{ $json.deal_name }} ({{ $json.deal_value | toCurrency }})
Stage: {{ $json.deal_stage }}

📧 Check your email and respond within 1 hour for best results.
[View Deal in CRM](https://app.hubspot.com/deals/{{ $json.deal_id }})
```

3. **Update HubSpot** — log a note: `"Prospect replied to automated follow-up sequence. Rep notified via Slack."`
4. **Create a CRM Task** — "Follow up on replied sequence" due in 1 hour

**العربية:** عند اكتشاف رد، يجب:
1. إيقاف التسلسل فوراً وتحديث الجدول.
2. إرسال تنبيه Slack للمندوب مع تفاصيل الصفقة ورابط مباشر لـ CRM.
3. تسجيل ملاحظة في HubSpot وإنشاء مهمة للمتابعة الفورية.
هذا يضمن أن المندوب يعرف بالرد خلال ثوانٍ ويستطيع الاستجابة في الوقت المناسب.

---

### Node 9 — Sequence Completed Without Reply

**English:** If the prospect goes through all emails without replying, trigger a final escalation:

1. **Update deal stage** in CRM → `Cold / Archived`
2. **Slack the rep + manager:**

```
🔴 Sequence Exhausted — No Response

Contact: {{ $json.contact_name }} ({{ $json.contact_company }})
Deal: {{ $json.deal_name }}
Emails sent: {{ $json.emails_sent }} over {{ $json.sequence_days }} days
Last email: {{ $json.last_email_subject }}

💡 Recommended: Try a direct LinkedIn message or phone call.
Mark deal as lost if no response within 7 days.
```

3. **Log to Google Sheets** — mark as `exhausted`

**العربية:** إذا انتهى التسلسل دون رد، أرسل تنبيهاً للمندوب والمدير. قم بتحديث مرحلة الصفقة إلى "بارد" وسجّل البيانات في Google Sheets. اقترح على المندوب تجربة قناة مختلفة مثل LinkedIn أو الهاتف.

---

### Node 10 — Sequence Tracker (Google Sheets)

**English:** Maintain a Google Sheet with these columns to track all active sequences:

| Column | Description |
|---|---|
| A: contact_email | Prospect's email address |
| B: deal_id | CRM deal ID |
| C: sequence_type | `pre_demo`, `post_demo`, `negotiation`, `stalled` |
| D: status | `active`, `replied`, `completed`, `exhausted` |
| E: start_date | ISO timestamp when sequence started |
| F: emails_sent | Count of emails sent so far |
| G: last_email_date | Timestamp of the last email |
| H: rep_email | Assigned sales rep |

**Write to this sheet** at the start of each sequence (Node: **Google Sheets** → Append Row) and **update it** after each email sent and on reply/completion.

**العربية:** احتفظ بـ Google Sheet لتتبع جميع التسلسلات النشطة. يُضاف سجل جديد عند بدء كل تسلسل، ويُحدَّث بعد كل رسالة مُرسَلة وعند الرد أو الانتهاء. هذا الجدول هو "قاعدة البيانات" التي يعتمد عليها سير العمل لاتخاذ القرارات.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Deal Stage Follow-up Sequence",
  "nodes": [
    { "name": "HubSpot Deal Stage Trigger",  "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Filter: Stage Changed",       "type": "n8n-nodes-base.if" },
    { "name": "Fetch Full Deal",             "type": "n8n-nodes-base.hubspot" },
    { "name": "Fetch Contact",               "type": "n8n-nodes-base.hubspot" },
    { "name": "Normalize Fields",            "type": "n8n-nodes-base.set" },
    { "name": "Check: Already in Sequence?", "type": "n8n-nodes-base.googleSheets" },
    { "name": "Skip If Active",              "type": "n8n-nodes-base.if" },
    { "name": "Stage Router",               "type": "n8n-nodes-base.switch" },
    { "name": "Log Sequence Start",         "type": "n8n-nodes-base.googleSheets" },
    { "name": "Send Email 1",               "type": "n8n-nodes-base.gmail" },
    { "name": "Update Sheet: Email 1 Sent", "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 2 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply Status",         "type": "n8n-nodes-base.googleSheets" },
    { "name": "Has Replied?",              "type": "n8n-nodes-base.if" },
    { "name": "Send Email 2",               "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 2 Days (2)",           "type": "n8n-nodes-base.wait" },
    { "name": "Send Email 3",               "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 3 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Send Email 4",               "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 3 Days (2)",           "type": "n8n-nodes-base.wait" },
    { "name": "Send Email 5",               "type": "n8n-nodes-base.gmail" },
    { "name": "Slack: Reply Received",      "type": "n8n-nodes-base.slack" },
    { "name": "Slack: Sequence Exhausted",  "type": "n8n-nodes-base.slack" },
    { "name": "Update CRM Deal Stage",     "type": "n8n-nodes-base.hubspot" },
    { "name": "Create CRM Task",           "type": "n8n-nodes-base.hubspot" },
    { "name": "Log Completion to Sheet",   "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

**Note on Wait Nodes:** n8n's **Wait** node pauses workflow execution for the exact duration set, then resumes automatically. This means your workflow will "sleep" for 2 days and then continue — no polling or cron jobs needed. Make sure your n8n instance is self-hosted or on a paid cloud plan that supports long-running workflows.

**ملاحظة عن عقد الانتظار:** عقدة **Wait** في n8n تُوقف تنفيذ سير العمل للمدة المحددة، ثم تستأنف تلقائياً. هذا يعني أن سير العمل سيكون في حالة "نوم" لمدة يومين ثم يستمر. تأكد من أن نسختك من n8n تدعم تشغيل سير العمل لفترات طويلة (Self-hosted أو خطة سحابية مدفوعة).

---

## Email Personalization Tips | نصائح تخصيص البريد الإلكتروني

### English
Personalization dramatically improves open and reply rates. Use these n8n expressions:

```javascript
// First name only
{{ $json.contact_name.split(' ')[0] }}

// Company name
{{ $json.contact_company }}

// Deal value formatted
{{ Number($json.deal_value).toLocaleString('en-US', { style: 'currency', currency: 'USD' }) }}

// Days since last contact
{{ Math.floor((Date.now() - new Date($json.last_activity_date).getTime()) / 86400000) }} days

// Conditional line (use in Code node):
const industry = $json.industry;
const industryLine = industry === 'Healthcare'
  ? 'Given the compliance requirements in healthcare, our SOC-2 certification is especially relevant.'
  : industry === 'E-commerce'
  ? 'For high-volume e-commerce teams, our real-time sync feature typically saves 4+ hours per week.'
  : 'Many teams in your space find the ROI kicks in within 30 days.';
```

### العربية
التخصيص يُحسّن معدلات الفتح والرد بشكل كبير. استخدم تعبيرات n8n لإدراج اسم العميل وشركته وقيمة الصفقة والصناعة في نص البريد الإلكتروني. يمكنك إضافة جمل شرطية مخصصة لكل صناعة باستخدام عقدة **Code** لجعل الرسائل تبدو كأنها كُتبت يدوياً لكل عميل على حدة.

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English
1. **Send at the Right Time:** Use a **Code** node to calculate the optimal send time (e.g., Tuesday–Thursday, 9–11 AM prospect's local time). Combine with `$json.contact_timezone` if available.

2. **Respect Unsubscribes:** Always include an unsubscribe link. In n8n, use a **Webhook** node to receive unsubscribe signals and immediately stop any active sequences for that email.

3. **Limit Daily Sends:** If you have many deals, add a **Rate Limit** check to avoid Gmail sending limits (500/day for regular Gmail, higher for Workspace). Spread sends with a **Wait** node set to a few minutes between each.

4. **Test Before Going Live:** Use the **Manual Trigger** to inject a fake deal object and trace through the entire sequence. Use n8n's pin-data feature to freeze output at each node for easy debugging.

5. **A/B Test Subject Lines:** Run two variants for 30 days by adding a **Code** node that randomly assigns Variant A or B, then track open rates in your sheet.

6. **Separate Workflows per Sequence:** Rather than one giant workflow, build one master workflow that detects the stage change and triggers sub-workflows via n8n's **Execute Workflow** node. Easier to maintain and debug.

7. **Never Send on Weekends:** Wrap each Gmail send with an **IF** node checking `new Date().getDay()` — skip if 0 (Sunday) or 6 (Saturday) and re-schedule for Monday.

8. **CRM Opt-Out Check:** Before every email, query the CRM to verify the contact hasn't been marked as `Do Not Contact`. One extra API call can save significant reputation damage.

### العربية
1. **الإرسال في الوقت المناسب:** استخدم عقدة **Code** لحساب أفضل وقت للإرسال (الثلاثاء–الخميس، 9–11 صباحاً بالتوقيت المحلي للعميل).

2. **احترم إلغاء الاشتراك:** أضف دائماً رابط إلغاء الاشتراك في كل بريد إلكتروني. استخدم **Webhook** لاستقبال إشارات إلغاء الاشتراك وإيقاف التسلسلات فوراً.

3. **حدّ من الرسائل اليومية:** إذا كان لديك صفقات كثيرة، تحقق من حدود Gmail (500 رسالة/يوم للحسابات العادية). وزّع الإرسال بعقد **Wait** لدقائق قليلة.

4. **اختبر قبل التشغيل:** استخدم **Manual Trigger** مع بيانات اختبارية وتتبّع كل عقدة. استخدم ميزة Pin Data لتثبيت البيانات عند كل عقدة للتشخيص السهل.

5. **اختبر A/B للعناوين:** شغّل نوعين من العناوين لمدة 30 يوماً عبر عقدة **Code** التي تُعيّن عشوائياً النوع A أو B، وتتبّع النتائج في Google Sheets.

6. **سير عمل منفصل لكل تسلسل:** بدلاً من سير عمل ضخم واحد، ابنِ سير عمل رئيسياً يكتشف تغيير المرحلة ويُشغّل سير عمل فرعياً عبر عقدة **Execute Workflow**. أسهل في الصيانة والتشخيص.

7. **لا ترسل في عطلة نهاية الأسبوع:** افحص `new Date().getDay()` — إذا كان 0 (الأحد) أو 6 (السبت)، أجّل الإرسال للاثنين.

8. **تحقق من "لا تتصل" في CRM:** قبل كل بريد إلكتروني، تحقق من أن العميل لم يُعلَّم بـ `Do Not Contact` في CRM.

---

## Expected Results | النتائج المتوقعة

| Metric | Before Automation | After Automation |
|---|---|---|
| Follow-up consistency | ~30% of reps follow up consistently | 100% — every deal gets touched |
| Avg. follow-up emails per deal | 1.8 | 4–5 (full sequence) |
| Deal re-engagement rate (stalled) | ~5% | 15–25% (break-up sequence effect) |
| Rep time on manual follow-ups | 2–3 hrs/day | 15–20 min/day (replies only) |
| Deal closure speed | Slower due to missed touchpoints | Up to 20% faster pipeline velocity |
| Deals lost to "going dark" | High | Significantly reduced |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring Engine** — Score leads 1–100 before they enter sequences to prioritize rep attention on the hottest deals
- **Meeting Scheduling Automation** — Auto-send Calendly/Google Calendar links at the right moment in the sequence instead of a generic follow-up
- **Sales Call Intelligence** — After a recorded call (Gong / Chorus), auto-extract action items, update CRM, and trigger the next sequence step
- **Win/Loss Analysis Automation** — When a deal closes (won or lost), auto-trigger a survey, aggregate insights, and generate a weekly win/loss report for the team

---

*Built with n8n | Last updated: 2026-06-03*
