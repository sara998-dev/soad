# Automated Sales Follow-Up Sequences with n8n
# تسلسلات المتابعة البيعية الآلية باستخدام n8n

**Date:** 2026-05-16
**Category:** Follow-Up Automation | أتمتة المتابعة
**Difficulty:** Intermediate–Advanced | متوسط إلى متقدم

---

## The Problem | المشكلة

### English

Studies consistently show that **80% of sales require at least 5 follow-up touchpoints**, yet the majority of sales reps give up after the first or second attempt. The reason is not laziness — it is the cognitive load of tracking dozens of open leads simultaneously. A rep forgets to follow up, the lead goes cold, and a deal that could have closed is lost to silence.

Manual reminders in the CRM help a little, but they still require the rep to draft a fresh message every time, remember the context of the conversation, and decide whether this lead is worth pursuing. The result: inconsistent outreach, lost revenue, and frustrated sales managers who can't tell what's being followed up and what isn't.

### العربية

تُظهر الدراسات باستمرار أن **80% من عمليات البيع تتطلب على الأقل 5 نقاط تواصل متابعة**، ومع ذلك يستسلم معظم مندوبي المبيعات بعد المحاولة الأولى أو الثانية. السبب ليس الكسل — بل هو العبء المعرفي لتتبع عشرات العملاء المحتملين في وقت واحد. ينسى المندوب المتابعة، يبرد العميل المحتمل، وتضيع صفقة كان يمكن إغلاقها في صمت.

تساعد التذكيرات اليدوية في نظام إدارة علاقات العملاء قليلاً، لكنها لا تزال تتطلب من المندوب صياغة رسالة جديدة في كل مرة، وتذكر سياق المحادثة، والقرار بشأن ما إذا كان هذا العميل يستحق المتابعة. النتيجة: تواصل غير متسق، وإيرادات ضائعة، ومديرو مبيعات محبطون.

---

## The Solution | الحل

### English

Build an n8n workflow that **automatically sends a timed sequence of follow-up emails** whenever a lead is first contacted and goes quiet. The sequence pauses the moment the lead replies, books a meeting, or is marked as "Won" or "Disqualified" in the CRM. No human needs to manage the timing — only the conversations.

**Workflow summary:**
1. Trigger: a lead's CRM status changes to `Contacted` (webhook from HubSpot/Pipedrive/Salesforce)
2. Start a 3-step follow-up sequence with configurable delays (Day 2, Day 5, Day 10)
3. Before each email, check the lead's current CRM status — skip if replied/booked/won/lost
4. Send a personalized email via Gmail/Outlook/SendGrid
5. Log every sent email back to the CRM timeline
6. After the final step with no response, move the lead to `Nurture` stage and notify the rep on Slack

### العربية

قم ببناء سير عمل n8n يُرسل تلقائياً **تسلسلاً زمنياً من رسائل البريد الإلكتروني للمتابعة** في كل مرة يتم فيها التواصل مع عميل محتمل أول مرة ثم يتوقف الرد. يتوقف التسلسل فور رد العميل المحتمل، أو حجز اجتماع، أو تحديد حالته كـ "رُبحت" أو "غير مؤهل" في نظام إدارة علاقات العملاء.

**ملخص سير العمل:**
1. المُشغِّل: تتغير حالة العميل المحتمل في نظام إدارة علاقات العملاء إلى `تم التواصل` (webhook من HubSpot/Pipedrive/Salesforce)
2. بدء تسلسل متابعة من 3 خطوات مع تأخيرات قابلة للتهيئة (اليوم 2، اليوم 5، اليوم 10)
3. قبل كل بريد إلكتروني، تحقق من الحالة الحالية للعميل في نظام إدارة علاقات العملاء — تخطَّ إذا رد/حجز/ربح/خسر
4. أرسل بريداً إلكترونياً مخصصاً عبر Gmail/Outlook/SendGrid
5. سجّل كل بريد إلكتروني مُرسَل في جدول زمني لنظام إدارة علاقات العملاء
6. بعد الخطوة الأخيرة دون رد، انقل العميل إلى مرحلة `التغذية` وأخطر المندوب على Slack

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Webhook]
     │
     ▼
[Set Node — normalize lead data]
     │
     ▼
[Wait 2 days]
     │
     ▼
[HTTP Request — GET lead from CRM]
     │
     ▼
[IF — status still "Contacted"?]
    ├── NO  ──► [Stop — lead already responded or disqualified]
    └── YES ─► [Send Follow-Up Email #1]
                    │
                    ▼
              [CRM — log email activity]
                    │
                    ▼
              [Wait 3 more days]
                    │
                    ▼
              [HTTP Request — GET lead again]
                    │
                    ▼
              [IF — status still "Contacted"?]
                  ├── NO  ──► [Stop]
                  └── YES ─► [Send Follow-Up Email #2]
                                  │
                                  ▼
                            [CRM — log email activity]
                                  │
                                  ▼
                            [Wait 5 more days]
                                  │
                                  ▼
                            [HTTP Request — GET lead again]
                                  │
                                  ▼
                            [IF — status still "Contacted"?]
                                ├── NO  ──► [Stop]
                                └── YES ─► [Send Follow-Up Email #3 — "Break-up"]
                                                │
                                                ▼
                                          [CRM — move to Nurture stage]
                                                │
                                                ▼
                                          [Slack — notify rep]
```

---

## Step-by-Step Node Setup | إعداد العقد خطوة بخطوة

### Step 1 — Webhook Trigger | الخطوة 1 — مُشغِّل Webhook

**Node type:** Webhook

**English:**
In HubSpot (or your CRM), create a workflow that fires a POST request to your n8n webhook URL when a contact's lifecycle stage changes to "Lead" and "First Contact Date" is set for the first time. The payload should include at minimum:

```json
{
  "lead_id": "12345",
  "email": "prospect@company.com",
  "first_name": "Sarah",
  "last_name": "Johnson",
  "company": "Acme Corp",
  "rep_email": "rep@yourcompany.com",
  "rep_slack_id": "U0123456789",
  "status": "contacted",
  "deal_value": 15000,
  "contacted_at": "2026-05-16T09:00:00Z"
}
```

**العربية:**
في HubSpot (أو نظام إدارة علاقات العملاء الخاص بك)، أنشئ سير عمل يُرسل طلب POST إلى عنوان URL لـ webhook الخاص بـ n8n عند تغيير مرحلة دورة الحياة إلى "عميل محتمل" وتعيين "تاريخ أول تواصل" لأول مرة.

**Settings:**
- Method: `POST`
- Authentication: `Header Auth` with a shared secret for security
- Response mode: `Immediately`

---

### Step 2 — Set Node (Normalize Data) | الخطوة 2 — عقدة الضبط (تطبيع البيانات)

**Node type:** Set

**English:**
Normalize the incoming data and precompute the follow-up email subjects and bodies. Keeping the content in this single node makes it easy to update copy without touching the rest of the workflow.

```javascript
// In the Set node — Expression mode
{
  "lead_id":      "{{ $json.lead_id }}",
  "email":        "{{ $json.email }}",
  "first_name":   "{{ $json.first_name }}",
  "company":      "{{ $json.company }}",
  "rep_email":    "{{ $json.rep_email }}",
  "rep_slack_id": "{{ $json.rep_slack_id }}",
  "contacted_at": "{{ $json.contacted_at }}",

  "subject_1": "Quick follow-up, {{ $json.first_name }}",
  "body_1": "Hi {{ $json.first_name }},\n\nI wanted to make sure my last message didn't get buried. Would a 20-minute call this week make sense to explore how we can help {{ $json.company }}?\n\nBest,\n{{ $json.rep_name }}",

  "subject_2": "Still worth a conversation?",
  "body_2": "Hi {{ $json.first_name }},\n\nI know inboxes get busy. I genuinely think there's a fit here — happy to make this as easy as possible. Here's my calendar link if that helps: [CALENDAR_LINK]\n\nTalk soon,\n{{ $json.rep_name }}",

  "subject_3": "Closing the loop, {{ $json.first_name }}",
  "body_3": "Hi {{ $json.first_name }},\n\nI don't want to keep filling your inbox if the timing isn't right. I'll leave the door open — feel free to reach out whenever makes sense for you.\n\nWishing you all the best,\n{{ $json.rep_name }}"
}
```

**العربية:**
تطبيع البيانات الواردة والتحضير المسبق لمحتوى رسائل البريد الإلكتروني للمتابعة. يجعل الاحتفاظ بالمحتوى في هذه العقدة الواحدة من السهل تحديث النصوص دون لمس باقي سير العمل.

---

### Step 3 — Wait Node (2 Days) | الخطوة 3 — عقدة الانتظار (يومان)

**Node type:** Wait

**English:**
The Wait node pauses execution of this specific workflow instance. Unlike a `Cron` + database approach, the Wait node is **stateful** — n8n stores the paused execution and resumes it automatically after the delay, even if the n8n server restarts.

**Settings:**
- Resume: `After time interval`
- Amount: `2`
- Unit: `Days`

> **Tip:** For enterprise plans or high-volume scenarios, consider using n8n's `Schedule Trigger` + a separate database (Supabase, Airtable, Postgres) to track sequences. The Wait node works well for up to a few thousand concurrent executions.

**العربية:**
تُوقف عقدة الانتظار تنفيذ نموذج سير العمل هذا مؤقتاً. على عكس نهج `Cron` + قاعدة البيانات، تكون عقدة الانتظار **ذات حالة** — يخزن n8n التنفيذ الموقوف ويستأنفه تلقائياً بعد التأخير.

**الإعدادات:**
- الاستئناف: `بعد فترة زمنية`
- المقدار: `2`
- الوحدة: `أيام`

---

### Step 4 — Check Lead Status Before Each Email | الخطوة 4 — التحقق من حالة العميل قبل كل بريد إلكتروني

**Node type:** HTTP Request (GET)

**English:**
Before sending each follow-up, fetch the latest lead data from your CRM to check whether the status has changed. This is the **most important safety check** — it prevents sending a follow-up to someone who already replied, booked a demo, or was marked lost.

For HubSpot:
```
GET https://api.hubapi.com/crm/v3/objects/contacts/{{ $json.lead_id }}?properties=lifecyclestage,hs_lead_status
Headers:
  Authorization: Bearer {{ $credentials.hubspotApiKey }}
```

For Pipedrive:
```
GET https://api.pipedrive.com/v1/persons/{{ $json.lead_id }}?api_token={{ $credentials.pipedriveToken }}
```

**العربية:**
قبل إرسال كل متابعة، احضر أحدث بيانات العميل من نظام إدارة علاقات العملاء للتحقق مما إذا كانت الحالة قد تغيرت. هذا هو **أهم فحص أمان** — يمنع إرسال متابعة لشخص رد بالفعل أو حجز عرضاً توضيحياً.

---

### Step 5 — IF Node (Status Check) | الخطوة 5 — عقدة IF (فحص الحالة)

**Node type:** IF

**English:**
Route based on whether the lead is still "reachable". Any status other than `contacted` means a human has taken action and the sequence should stop.

**Condition:**
```
{{ $json.properties.hs_lead_status.value }} == "contacted"
```

- `true` → proceed to send the email
- `false` → connect to a **No Operation (Stop)** node — the workflow ends cleanly

**العربية:**
التوجيه بناءً على ما إذا كان العميل المحتمل لا يزال "قابلاً للوصول". أي حالة غير `contacted` تعني أن إنساناً اتخذ إجراءً ويجب إيقاف التسلسل.

**الشرط:**
```
{{ $json.properties.hs_lead_status.value }} == "contacted"
```
- `صحيح` → تابع لإرسال البريد الإلكتروني
- `خطأ` → اتصل بعقدة **No Operation** — ينتهي سير العمل بشكل نظيف

---

### Step 6 — Send Email | الخطوة 6 — إرسال البريد الإلكتروني

**Node type:** Gmail (or Microsoft Outlook / SendGrid)

**English:**
Use the Gmail node with OAuth2 authentication. Send as the assigned rep by configuring the "From" field or using a shared sales alias. Each of the three follow-up steps uses a different subject and body (precomputed in Step 2).

**Gmail node settings (Follow-up #1):**
- From: `{{ $('Set').item.json.rep_email }}`
- To: `{{ $('Set').item.json.email }}`
- Subject: `{{ $('Set').item.json.subject_1 }}`
- Message: `{{ $('Set').item.json.body_1 }}`
- Email Type: `Text` (or `HTML` for branded templates)

> **Tip:** Reference the Set node's data using `$('Set').item.json` in later nodes so you don't have to pass fields through every Wait node.

**العربية:**
استخدم عقدة Gmail مع مصادقة OAuth2. أرسل بوصفك المندوب المعين عن طريق تهيئة حقل "من" أو استخدام اسم مستعار مشترك للمبيعات.

**إعدادات عقدة Gmail (متابعة رقم 1):**
- من: `{{ $('Set').item.json.rep_email }}`
- إلى: `{{ $('Set').item.json.email }}`
- الموضوع: `{{ $('Set').item.json.subject_1 }}`
- الرسالة: `{{ $('Set').item.json.body_1 }}`

---

### Step 7 — Log Activity to CRM | الخطوة 7 — تسجيل النشاط في نظام إدارة علاقات العملاء

**Node type:** HTTP Request (POST)

**English:**
After each email, log it as an activity on the contact's timeline in the CRM. This gives the rep full visibility into what was sent and when, without needing to check a separate system.

For HubSpot — create an engagement:
```
POST https://api.hubapi.com/engagements/v1/engagements
Headers:
  Authorization: Bearer {{ $credentials.hubspotApiKey }}
Body:
{
  "engagement": {
    "active": true,
    "type": "EMAIL",
    "timestamp": {{ Date.now() }}
  },
  "associations": {
    "contactIds": [{{ $('Set').item.json.lead_id }}]
  },
  "metadata": {
    "from": { "email": "{{ $('Set').item.json.rep_email }}" },
    "to": [{ "email": "{{ $('Set').item.json.email }}" }],
    "subject": "{{ $('Set').item.json.subject_1 }}",
    "html": "{{ $('Set').item.json.body_1 }}"
  }
}
```

**العربية:**
بعد كل بريد إلكتروني، سجّله كنشاط في الجدول الزمني للاتصال في نظام إدارة علاقات العملاء. يمنح هذا المندوب رؤية كاملة لما تم إرساله ومتى، دون الحاجة إلى التحقق من نظام منفصل.

---

### Step 8 — Final Step: Move to Nurture + Slack Alert | الخطوة 8 — الخطوة الأخيرة: الانتقال إلى التغذية + تنبيه Slack

**Node type:** HTTP Request (PATCH) + Slack

**English:**
After the third unanswered follow-up, update the lead's CRM status to `Nurture` and send a Slack message to the assigned rep so they can make a final judgment call.

**CRM Status Update (HubSpot PATCH):**
```
PATCH https://api.hubapi.com/crm/v3/objects/contacts/{{ $('Set').item.json.lead_id }}
Body:
{
  "properties": {
    "hs_lead_status": "IN_PROGRESS",
    "lifecyclestage": "lead",
    "n8n_sequence_status": "nurture"
  }
}
```

**Slack node settings:**
- Channel: `#sales-nurture` (or DM the rep)
- Message:
```
:wave: Hey <@{{ $('Set').item.json.rep_slack_id }}> — *{{ $('Set').item.json.first_name }} {{ $('Set').item.json.last_name }}* from *{{ $('Set').item.json.company }}* completed the 3-step follow-up sequence with no response.

They've been moved to *Nurture*. Worth a LinkedIn touch or a revisit in 30 days?

Deal value: ${{ $('Set').item.json.deal_value }}
```

**العربية:**
بعد المتابعة الثالثة التي لم تحصل على رد، حدّث حالة العميل في نظام إدارة علاقات العملاء إلى `تغذية` وأرسل رسالة Slack إلى المندوب المعين حتى يتمكن من اتخاذ قرار نهائي.

---

## Complete Workflow JSON (importable) | JSON كامل لسير العمل (قابل للاستيراد)

```json
{
  "name": "Sales Follow-Up Sequence",
  "nodes": [
    {
      "id": "1",
      "name": "CRM Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [200, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "sales-followup-trigger",
        "responseMode": "onReceived",
        "responseData": "allEntries"
      }
    },
    {
      "id": "2",
      "name": "Normalize Lead Data",
      "type": "n8n-nodes-base.set",
      "typeVersion": 1,
      "position": [420, 300],
      "parameters": {
        "values": {
          "string": [
            { "name": "lead_id",      "value": "={{ $json.lead_id }}" },
            { "name": "email",        "value": "={{ $json.email }}" },
            { "name": "first_name",   "value": "={{ $json.first_name }}" },
            { "name": "company",      "value": "={{ $json.company }}" },
            { "name": "rep_email",    "value": "={{ $json.rep_email }}" },
            { "name": "rep_slack_id", "value": "={{ $json.rep_slack_id }}" },
            { "name": "subject_1",    "value": "=Quick follow-up, {{ $json.first_name }}" },
            { "name": "subject_2",    "value": "Still worth a conversation?" },
            { "name": "subject_3",    "value": "=Closing the loop, {{ $json.first_name }}" }
          ]
        }
      }
    },
    {
      "id": "3",
      "name": "Wait 2 Days",
      "type": "n8n-nodes-base.wait",
      "typeVersion": 1,
      "position": [640, 300],
      "parameters": {
        "resume": "timeInterval",
        "amount": 2,
        "unit": "days"
      }
    },
    {
      "id": "4",
      "name": "Check Status Before Email 1",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 3,
      "position": [860, 300],
      "parameters": {
        "method": "GET",
        "url": "=https://api.hubapi.com/crm/v3/objects/contacts/{{ $('Normalize Lead Data').item.json.lead_id }}?properties=hs_lead_status",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth"
      }
    },
    {
      "id": "5",
      "name": "Still Reachable?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 1,
      "position": [1080, 300],
      "parameters": {
        "conditions": {
          "string": [
            {
              "value1": "={{ $json.properties.hs_lead_status.value }}",
              "operation": "equal",
              "value2": "contacted"
            }
          ]
        }
      }
    }
  ],
  "connections": {
    "CRM Webhook": { "main": [[{ "node": "Normalize Lead Data", "type": "main", "index": 0 }]] },
    "Normalize Lead Data": { "main": [[{ "node": "Wait 2 Days", "type": "main", "index": 0 }]] },
    "Wait 2 Days": { "main": [[{ "node": "Check Status Before Email 1", "type": "main", "index": 0 }]] },
    "Check Status Before Email 1": { "main": [[{ "node": "Still Reachable?", "type": "main", "index": 0 }]] }
  }
}
```

> **Note:** This is a skeleton. Import it into n8n and connect the remaining Gmail, Wait, and Slack nodes following the architecture diagram above.

---

## Pro Tips | نصائح احترافية

### English

**1. Avoid the "spray and pray" trap**
Always check the CRM status immediately before sending — not just at the start of the sequence. A 5-second API call prevents a career-damaging email to a lead who already signed a contract.

**2. Personalize with CRM data**
Pull in the lead's industry, the page they visited on your website, or the content they downloaded. Use a `Code` node to build a personalized sentence:
```javascript
const industry = items[0].json.industry;
const hook = {
  "SaaS": "I noticed you're in the SaaS space — we work closely with companies like yours on retention workflows.",
  "eCommerce": "Given your eCommerce focus, the abandoned cart recovery results our clients see might be relevant."
}[industry] || "I'd love to share some results relevant to your industry.";
return [{ json: { hook } }];
```

**3. Time-zone aware sending**
Use the `DateTime` node or a Code node to check the lead's local time before sending. If it's outside 8 AM–6 PM local time, route to a second Wait node to delay until the next business morning.

**4. Reply detection**
If you use Gmail, add a separate polling workflow (Schedule Trigger every 15 min) that searches for replies from sequence recipients using the Gmail Search node. On reply found: update CRM status to `replied` and stop any running sequences.

**5. A/B test your copy**
Add a `Code` node after the trigger that assigns the lead to group A or B using `Math.random()`. Each group gets a different subject line. After 100 executions, compare reply rates in your CRM to decide the winner.

**6. Escalation for high-value deals**
Add an IF node that checks `deal_value`. If the deal is over $50,000, skip automated email 3 entirely and instead Slack the Sales Manager to make a personal phone call.

---

### العربية

**1. تجنب فخ "الإرسال العشوائي"**
تحقق دائماً من حالة نظام إدارة علاقات العملاء مباشرة قبل الإرسال — وليس فقط في بداية التسلسل. مكالمة API مدتها 5 ثوانٍ تمنع إرسال بريد إلكتروني محرج إلى عميل وقّع عقداً بالفعل.

**2. التخصيص ببيانات نظام إدارة علاقات العملاء**
اسحب صناعة العميل، أو الصفحة التي زارها على موقعك، أو المحتوى الذي نزّله. استخدم عقدة `Code` لبناء جملة مخصصة تجعل الرسالة تبدو يدوية حتى وإن كانت آلية.

**3. الإرسال مع مراعاة المنطقة الزمنية**
استخدم عقدة `DateTime` أو عقدة `Code` للتحقق من الوقت المحلي للعميل قبل الإرسال. إذا كان خارج 8 صباحاً - 6 مساءً بالتوقيت المحلي، وجّه إلى عقدة انتظار ثانية للتأخير حتى صباح يوم العمل التالي.

**4. اكتشاف الردود**
إذا كنت تستخدم Gmail، أضف سير عمل استطلاع منفصلاً (مُشغِّل جدولة كل 15 دقيقة) يبحث عن الردود من مستلمي التسلسل. عند العثور على رد: حدّث حالة نظام إدارة علاقات العملاء إلى `ردّ` وأوقف أي تسلسلات جارية.

**5. اختبار A/B لنصوصك**
أضف عقدة `Code` بعد المُشغِّل تعيّن العميل إلى المجموعة A أو B باستخدام `Math.random()`. تحصل كل مجموعة على سطر موضوع مختلف. بعد 100 تنفيذ، قارن معدلات الرد في نظام إدارة علاقات العملاء.

**6. التصعيد للصفقات ذات القيمة العالية**
أضف عقدة IF تتحقق من `deal_value`. إذا تجاوزت الصفقة 50,000 دولار، تخطَّ البريد الإلكتروني الآلي الثالث كلياً وأرسل بدلاً من ذلك رسالة Slack لمدير المبيعات لإجراء مكالمة شخصية.

---

## Key Metrics to Track | المقاييس الرئيسية للتتبع

| Metric | Target | How to measure |
|---|---|---|
| Sequence open rate | > 40% | Gmail/SendGrid analytics |
| Reply rate per step | Step 1: ~8%, Step 2: ~5%, Step 3: ~3% | CRM reply detection |
| Sequences stopped early (lead replied) | > 30% | n8n execution logs |
| Deals won from sequence | > 5% | CRM pipeline report |
| Unsubscribe / spam complaints | < 0.2% | Email provider dashboard |

---

## Compliance Notes | ملاحظات الامتثال

### English
- **GDPR / CAN-SPAM:** Always include an unsubscribe link in every email. Route opt-outs to a webhook that immediately marks the contact as `unsubscribed` in the CRM and sets a `do_not_email` flag that every future n8n workflow checks before sending.
- **Frequency caps:** Three emails over 10 days is acceptable in B2B outreach. Going beyond this without a reply starts hurting deliverability.
- **Sender reputation:** Use a dedicated sending subdomain (e.g., `mail.yourcompany.com`) and warm it up gradually. Never send sequences from your main domain's root address.

### العربية
- **GDPR / CAN-SPAM:** أدرج دائماً رابط إلغاء الاشتراك في كل بريد إلكتروني. وجّه طلبات إلغاء الاشتراك إلى webhook يضع علامة فورية على جهة الاتصال كـ `ألغى الاشتراك` ويعيّن علامة `do_not_email` يتحقق منها كل سير عمل n8n مستقبلي قبل الإرسال.
- **حدود التكرار:** ثلاثة رسائل بريد إلكتروني خلال 10 أيام مقبول في التواصل بين الشركات. تجاوز ذلك دون رد يبدأ في الإضرار بقابلية التسليم.
- **سمعة المرسل:** استخدم نطاقاً فرعياً مخصصاً للإرسال وقم بتسخينه تدريجياً.

---

## Related Workflows to Build Next | سير عمل ذات صلة لبنائها لاحقاً

- **Reply Detection & Sequence Stopper** — Gmail polling that auto-halts any active sequence the moment a reply arrives
- **Meeting Booked Handler** — Calendly/HubSpot Meetings webhook that marks the lead, notifies the rep, and cancels pending follow-ups
- **Re-engagement Campaign** — A separate sequence for leads in `Nurture` that triggers 60 days after they were moved there
- **Deliverability Monitor** — Weekly report node that pulls bounce/spam rates from SendGrid and alerts if thresholds are breached
