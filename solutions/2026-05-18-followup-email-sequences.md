# Automated Follow-up Email Sequences with n8n
# أتمتة تسلسل رسائل المتابعة مع العملاء باستخدام n8n

**Date:** 2026-05-18  
**Category:** Sales Outreach | التواصل مع العملاء  
**Difficulty:** Intermediate–Advanced | متوسط–متقدم

---

## The Problem | المشكلة

### English
The fortune is in the follow-up — yet most sales reps give up after the first or second email. Studies show that 80% of deals require at least 5 touchpoints, but fewer than 10% of reps make it past 3. The reasons are simple: it's tedious, it's easy to forget, and personalizing at scale feels impossible.

Manual follow-up sequences also break down when a lead **replies** — reps keep sending automated messages to someone who already responded, which kills trust immediately.

### العربية
تكمن الصفقات في المتابعة — ومع ذلك يستسلم معظم مندوبي المبيعات بعد الرسالة الأولى أو الثانية. تشير الدراسات إلى أن 80% من الصفقات تتطلب 5 نقاط تواصل على الأقل، لكن أقل من 10% من المندوبين يتجاوزون 3 رسائل. الأسباب واضحة: الأمر ممل، من السهل نسيانه، والتخصيص على نطاق واسع يبدو مستحيلاً.

كما أن تسلسلات المتابعة اليدوية تنهار عندما **يرد** العميل المحتمل — يستمر المندوبون في إرسال رسائل آلية لشخص أجاب بالفعل، مما يدمر الثقة فوراً.

---

## The Solution | الحل

### English
Build an n8n workflow that:
1. **Triggers** when a lead is created or assigned in your CRM
2. **Sends a timed sequence** of personalized emails: Day 1 → Day 3 → Day 7 → Day 14 → Day 21
3. **Monitors for replies** — if the lead responds at any step, the sequence halts immediately
4. **Logs every touchpoint** in the CRM and Google Sheets
5. **Alerts the rep** on Slack when a lead finally replies so they can take over with a human touch

### العربية
قم ببناء سير عمل n8n يقوم بـ:
1. **التشغيل** عند إنشاء أو تعيين عميل محتمل في نظام CRM
2. **إرسال تسلسل مُوقَّت** من الرسائل الشخصية: اليوم 1 ← اليوم 3 ← اليوم 7 ← اليوم 14 ← اليوم 21
3. **مراقبة الردود** — إذا رد العميل في أي خطوة، يتوقف التسلسل فوراً
4. **تسجيل كل نقطة تواصل** في نظام CRM وGoogle Sheets
5. **تنبيه المندوب** على Slack عندما يرد العميل أخيراً حتى يتدخل بلمسة إنسانية

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Trigger: New Lead]
        ↓
[Set: Initialize Sequence State]
        ↓
[Send Email: Day 1 — Introduction]
        ↓
[Wait: 2 days]
        ↓
[Check: Did lead reply?] ──YES──→ [Stop Sequence] → [Slack Alert to Rep]
        ↓ NO
[Send Email: Day 3 — Value Proposition]
        ↓
[Wait: 4 days]
        ↓
[Check: Did lead reply?] ──YES──→ [Stop Sequence] → [Slack Alert to Rep]
        ↓ NO
[Send Email: Day 7 — Case Study / Social Proof]
        ↓
[Wait: 7 days]
        ↓
[Check: Did lead reply?] ──YES──→ [Stop Sequence] → [Slack Alert to Rep]
        ↓ NO
[Send Email: Day 14 — Objection Handler]
        ↓
[Wait: 7 days]
        ↓
[Check: Did lead reply?] ──YES──→ [Stop Sequence] → [Slack Alert to Rep]
        ↓ NO
[Send Email: Day 21 — The Breakup]
        ↓
[Update CRM: Mark as Nurture / Cold]
        ↓
[Log to Google Sheets]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger

**English:** The workflow starts when a new lead enters your pipeline. Pick the right trigger:

| CRM | Trigger Node | Event |
|---|---|---|
| HubSpot | **HubSpot Trigger** | `contact.creation` |
| Pipedrive | **Pipedrive Trigger** | `deal.added` |
| Salesforce | **Salesforce Trigger** | `Lead: Created` |
| Any CRM with webhooks | **Webhook** (POST) | On new lead/deal |
| Manual / Test | **Manual Trigger** | — |

**العربية:** يبدأ سير العمل عند إضافة عميل محتمل جديد. إذا كنت تستخدم HubSpot، اختر حدث `contact.creation`. إذا كان لديك CRM مخصص، أنشئ **Webhook** واستدعِه عند إنشاء السجل.

---

### Node 2 — Set: Initialize Sequence State

**English:** Use a **Set** node to extract and normalize the fields you'll use throughout the sequence:

```json
{
  "lead_email":       "{{ $json.properties.email.value ?? $json.email }}",
  "lead_first_name":  "{{ $json.properties.firstname.value ?? $json.first_name ?? 'there' }}",
  "lead_company":     "{{ $json.properties.company.value ?? $json.company ?? '' }}",
  "lead_id":          "{{ $json.id ?? $json.hs_object_id }}",
  "assigned_rep_name":"{{ $json.assigned_rep_name ?? 'The Team' }}",
  "sequence_started_at": "{{ new Date().toISOString() }}",
  "sequence_status":  "active"
}
```

**العربية:** استخدم عقدة **Set** لاستخراج وتوحيد البيانات التي ستستخدمها في جميع خطوات التسلسل. لاحظ الـ `?? 'there'` في الاسم الأول — هذا يعني أنه إذا كان الاسم فارغاً، ستخاطب العميل بـ"there" بدلاً من إرسال رسالة فارغة.

---

### Node 3 — Send Email: Day 1 (Introduction)

**English:** Use the **Gmail** or **SMTP** node. The key is **personalization tokens** and a soft, human tone:

- Node: **Gmail** or **Send Email (SMTP)**
- To: `{{ $json.lead_email }}`
- Subject: `Quick question, {{ $json.lead_first_name }}`
- Body (plain text is better for deliverability):

```
Hi {{ $json.lead_first_name }},

I came across {{ $json.lead_company }} and noticed [specific observation 
about their business/industry — fill this in per segment].

We help [target persona] at companies like yours to [core value prop in 
one sentence].

Would it make sense to have a 15-minute call this week to see if we 
could do the same for you?

Best,
{{ $json.assigned_rep_name }}
```

**Tip:** Keep the Day 1 email under 80 words. Shorter = higher reply rate.

**العربية:** استخدم عقدة **Gmail** أو **SMTP**. رسالة اليوم الأول يجب أن تكون قصيرة وإنسانية. لا تبدأ بعروض أو أسعار — فقط تواصل بسيط وسؤال واضح. أقصر من 80 كلمة يعني معدل رد أعلى.

---

### Node 4 — Wait: 2 Days

**English:** Add a **Wait** node immediately after the Day 1 email:

- Node: **Wait**
- Wait Until: `{{ $now.plus(2, 'days').toISO() }}`
- Or use **Fixed Amount**: 2 days

This pauses the workflow execution for exactly 2 days. n8n stores the execution state and resumes it automatically — no cron jobs needed.

**العربية:** أضف عقدة **Wait** بعد الإرسال مباشرة. اضبطها على يومين. n8n يحفظ حالة التنفيذ ويستأنف تلقائياً بعد انقضاء الوقت — لا حاجة لجدولة منفصلة.

**Important:** For Wait nodes to work, you must run n8n in **queue mode** (using a database like SQLite or PostgreSQL), not in-memory mode. Check your n8n deployment settings.

**مهم:** لكي تعمل عقد Wait بشكل صحيح، يجب تشغيل n8n في **وضع queue** (باستخدام قاعدة بيانات مثل SQLite أو PostgreSQL)، وليس في الذاكرة فقط.

---

### Node 5 — Check: Did Lead Reply? (After Each Wait)

**English:** After every Wait node, check if the lead has replied before sending the next email. Use an **HTTP Request** node to query your email API:

**For Gmail API:**
- Method: `GET`
- URL: `https://gmail.googleapis.com/gmail/v1/users/me/threads/{{ $json.gmail_thread_id }}`
- Auth: OAuth2 (Gmail credentials)
- Then use an **IF** node:
  - Condition: `{{ $json.messages.length > 1 }}` → TRUE means they replied

**For a simpler approach using HubSpot email tracking:**
- Use **HubSpot** node → `Contact: Get`
- Check the `hs_email_last_reply_date` property
- IF: `{{ new Date($json.properties.hs_email_last_reply_date.value) > new Date($json.sequence_started_at) }}`

**العربية:** بعد كل فترة انتظار، تحقق مما إذا كان العميل قد رد. يمكنك فعل ذلك عبر Gmail API للتحقق من سلسلة الرسائل، أو عبر HubSpot للتحقق من `hs_email_last_reply_date`. إذا تاريخ آخر رد أحدث من تاريخ بدء التسلسل، فهذا يعني أنهم ردوا.

---

### Node 6 — Stop Sequence Branch (IF: Reply Detected = YES)

**English:** Connect the TRUE output of the IF node to a **Stop and Error** node (or simply end the branch). Before stopping, do three things:

**Step A — Update CRM:**
- Node: **HubSpot** / **Pipedrive**
- Update contact/deal: set `sequence_status = replied`, `last_reply_date = now`

**Step B — Slack Alert to Rep:**
- Node: **Slack**
- Channel: DM the assigned rep
- Message:
```
🔔 Lead replied! Time to take over.

*Lead:* {{ $json.lead_first_name }} {{ $json.lead_last_name }}
*Company:* {{ $json.lead_company }}
*Email:* {{ $json.lead_email }}
*Step they replied at:* Day {{ $json.current_step }}

Act now while they're warm!
[Open in CRM](https://app.hubspot.com/contacts/{{ $json.lead_id }})
```

**Step C — Log to Google Sheets:**
- Append a row with: timestamp, lead name, company, step replied at, total days in sequence

**العربية:** عند اكتشاف رد، افعل ثلاثة أشياء: حدّث CRM بحالة الرد، أرسل تنبيهاً فورياً للمندوب على Slack، وسجّل في Google Sheets. المندوب يتدخل الآن لأن العميل "دافئ" ومتفاعل.

---

### Node 7–10 — Remaining Email Steps (Days 3, 7, 14, 21)

**English:** Repeat the pattern: **Send Email** → **Wait** → **Check Reply** for each step. Here are the email templates for each stage:

#### Day 3 — Value Proposition
```
Subject: How [Similar Company] achieved [specific result]

Hi {{ $json.lead_first_name }},

Just wanted to share a quick win from one of our customers: 
[Customer name] reduced their [pain point] by [X%] in [timeframe].

They were in a similar situation to {{ $json.lead_company }} before 
working with us.

Happy to show you exactly how they did it — does [Day] at [Time] work?

{{ $json.assigned_rep_name }}
```

#### Day 7 — Social Proof / Case Study
```
Subject: [Industry] companies solving [problem] — thought of you

Hi {{ $json.lead_first_name }},

I've been working with a few [industry] teams recently and keep seeing 
the same challenge: [core problem].

Here's a 2-minute case study on how we solved it:
[Link to case study]

Worth a look?

{{ $json.assigned_rep_name }}
```

#### Day 14 — Objection Handler
```
Subject: Not the right time?

Hi {{ $json.lead_first_name }},

I want to be respectful of your time — if this isn't a priority 
right now, just say the word and I'll stop reaching out.

But if [core problem] is something you're still dealing with, 
I'd love to show you a solution that takes less than 15 minutes 
to evaluate.

Your call,
{{ $json.assigned_rep_name }}
```

#### Day 21 — The Breakup Email
```
Subject: Closing your file, {{ $json.lead_first_name }}

Hi {{ $json.lead_first_name }},

I've reached out a few times without hearing back, so I'll 
assume the timing isn't right and close your file for now.

If things change at {{ $json.lead_company }} and [core problem] 
becomes a priority, my door is always open.

Wishing you all the best,
{{ $json.assigned_rep_name }}

P.S. If I've completely missed the mark and this isn't relevant 
to you at all, a quick "not interested" reply helps me improve — 
I appreciate the honesty!
```

**العربية:** لكل خطوة في التسلسل، اتبع نفس النمط: **إرسال بريد** → **انتظار** → **فحص الرد**. تطور محتوى الرسائل بهذا الشكل:
- **اليوم 3:** دليل اجتماعي — أظهر نتيجة حقيقية لعميل مماثل
- **اليوم 7:** دراسة حالة — رابط لمحتوى يشرح الحل
- **اليوم 14:** معالجة الاعتراض — ارفع الضغط وأعطِ خياراً للخروج
- **اليوم 21:** رسالة الوداع — أخبرهم أنك تغلق ملفهم، وغالباً هذه الرسالة تحصل على أعلى معدل رد!

---

### Node 11 — Final Logging (End of Sequence, No Reply)

**English:** If the lead never replied after all 5 steps, update their record as "cold" and log the full sequence completion:

**HubSpot Update:**
- `lifecycle_stage` → `lead` (downgrade from MQL)
- `sequence_status` → `completed_no_reply`
- `sequence_last_email_date` → `{{ new Date().toISOString() }}`

**Google Sheets Log — Columns:**

| Column | Value |
|---|---|
| Date | `{{ new Date().toISOString() }}` |
| Lead Name | `{{ $json.lead_first_name }} {{ $json.lead_last_name }}` |
| Company | `{{ $json.lead_company }}` |
| Email | `{{ $json.lead_email }}` |
| Sequence Result | `completed_no_reply` / `replied_at_step_N` |
| Total Steps Sent | `5` or `N` |
| Days in Sequence | `21` or calculated |
| Assigned Rep | `{{ $json.assigned_rep_name }}` |

**العربية:** إذا انتهى التسلسل دون رد، حدّث سجل العميل في CRM بحالة "باردة" وسجّل النتيجة الكاملة في Google Sheets. هذه البيانات مهمة لتحليل فعالية التسلسل — أي يوم يحصل على أكثر ردود؟ أي صناعة أكثر استجابة؟

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Follow-up Email Sequence Automation",
  "nodes": [
    { "name": "CRM Trigger",               "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Initialize Sequence State", "type": "n8n-nodes-base.set" },
    { "name": "Send Day 1 Email",          "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 2 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply After Day 1",   "type": "n8n-nodes-base.httpRequest" },
    { "name": "IF: Reply Detected?",       "type": "n8n-nodes-base.if" },
    { "name": "Stop: Update CRM (Reply)",  "type": "n8n-nodes-base.hubspot" },
    { "name": "Slack Alert: Lead Replied", "type": "n8n-nodes-base.slack" },
    { "name": "Send Day 3 Email",          "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 4 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply After Day 3",   "type": "n8n-nodes-base.httpRequest" },
    { "name": "IF: Reply Detected? (2)",   "type": "n8n-nodes-base.if" },
    { "name": "Send Day 7 Email",          "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 7 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply After Day 7",   "type": "n8n-nodes-base.httpRequest" },
    { "name": "IF: Reply Detected? (3)",   "type": "n8n-nodes-base.if" },
    { "name": "Send Day 14 Email",         "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 7 Days (2)",           "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply After Day 14",  "type": "n8n-nodes-base.httpRequest" },
    { "name": "IF: Reply Detected? (4)",   "type": "n8n-nodes-base.if" },
    { "name": "Send Day 21 Breakup Email", "type": "n8n-nodes-base.gmail" },
    { "name": "Update CRM: Sequence Done", "type": "n8n-nodes-base.hubspot" },
    { "name": "Log to Google Sheets",      "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Advanced Enhancements | تحسينات متقدمة

### Enhancement 1 — Send-Time Optimization

**English:** Don't send at midnight. Add a **Code** node before each Gmail node to calculate the next business-day send time in the lead's timezone:

```javascript
const lead_timezone = $json.lead_timezone ?? 'America/New_York';
const now = DateTime.now().setZone(lead_timezone);

// Find next Tuesday or Thursday at 9:15 AM local time
// (highest open rates for cold outreach)
let sendAt = now.plus({ hours: 1 });
while (![2, 4].includes(sendAt.weekday)) { // 2=Tue, 4=Thu
  sendAt = sendAt.plus({ days: 1 }).set({ hour: 9, minute: 15 });
}

return [{ json: { ...items[0].json, send_at: sendAt.toISO() } }];
```

Then set the Wait node to "Wait Until: `{{ $json.send_at }}`".

**العربية:** لا ترسل في منتصف الليل. أضف عقدة **Code** لحساب أفضل وقت للإرسال بناءً على المنطقة الزمنية للعميل — الثلاثاء والخميس الساعة 9:15 صباحاً محلياً هي أعلى معدلات فتح للبريد البارد.

---

### Enhancement 2 — Unsubscribe Handling

**English:** Add a dedicated **Webhook** endpoint that your emails' unsubscribe link calls. When triggered, it immediately updates the CRM contact with `email_unsubscribed = true` and stops any active sequences for that contact.

- Create a Webhook trigger: `POST /unsubscribe?lead_id={{ $json.lead_id }}`
- HubSpot update: `unsubscribed_from_all_email = true`
- Set contact property: `sequence_status = unsubscribed`

Include this in every email footer:
```
[Unsubscribe](https://your-n8n.app/webhook/unsubscribe?lead_id={{ $json.lead_id }})
```

**العربية:** أضف رابط إلغاء اشتراك في أسفل كل رسالة. عند النقر عليه، يُشغّل Webhook في n8n يُوقف التسلسل ويحدّث CRM. هذا ليس فقط مهذب — بل مطلوب قانونياً بموجب GDPR و CAN-SPAM.

---

### Enhancement 3 — Segment-Specific Templates

**English:** Use a **Switch** node after "Initialize Sequence State" to branch into different email templates based on the lead's industry or company size:

```
Switch on: {{ $json.industry }}
  → "SaaS"       → Output 0 (tech-focused templates)
  → "Retail"     → Output 1 (ROI-focused templates)
  → "Healthcare" → Output 2 (compliance-focused templates)
  → Default      → Output 3 (generic templates)
```

Each branch runs the full 5-step sequence with industry-specific subject lines, pain points, and case studies.

**العربية:** أضف عقدة **Switch** في البداية لتوجيه العميل إلى قالب مختلف بناءً على قطاعه. قالب شركات SaaS يتحدث عن زيادة الإيرادات؛ قالب الرعاية الصحية يتحدث عن الامتثال وتقليل المخاطر. التخصيص يضاعف معدلات الرد.

---

### Enhancement 4 — A/B Testing Subject Lines

**English:** Use a **Code** node before each email send to randomly assign subject line variant A or B, and track which variant the lead received:

```javascript
const variants = {
  A: `Quick question, {{ $json.lead_first_name }}`,
  B: `{{ $json.lead_company }} + [Your Company] — worth a chat?`
};
const variant = Math.random() < 0.5 ? 'A' : 'B';

return [{
  json: {
    ...items[0].json,
    subject_line: variants[variant],
    ab_variant: variant
  }
}];
```

Log `ab_variant` in Google Sheets. After 100+ sends, you'll know which subject line wins.

**العربية:** استخدم عقدة **Code** قبل كل إرسال لاختيار نسخة عنوان بريد عشوائياً (A أو B). سجّل النسخة المستخدمة في Google Sheets. بعد 100+ إرسال، ستعرف أي عنوان يحصل على معدل رد أعلى وتعتمده للجميع.

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English
1. **Plain text beats HTML:** Plain text emails get significantly higher reply rates for cold outreach because they look personal, not promotional. Avoid heavy HTML templates for sequences.
2. **Same thread:** Use Gmail's `threadId` to send all follow-ups as replies in the same email thread. This keeps the conversation visible and makes it easier for the lead to respond.
3. **Business hours only:** Never send at weekends. Use the send-time optimization code above to always land in business hours.
4. **One CTA per email:** Never ask two things in the same email. Each step has exactly one call to action: book a call, read a case study, or simply reply.
5. **Respect unsubscribes instantly:** Build the unsubscribe webhook on day one, not as an afterthought. Legal compliance is non-negotiable.
6. **Monitor deliverability:** If you're sending from Gmail, stay under 500 emails/day per account. For higher volume, use SendGrid or Mailgun via SMTP node and monitor your domain's reputation.
7. **The breakup email is your best performer:** Counterintuitively, the Day 21 "breakup" email often gets the highest reply rate of the entire sequence. The finality triggers action. Don't skip it.
8. **Pause on CRM activity:** If the lead books a meeting, opens a proposal, or gets updated by the rep in the CRM, trigger a webhook to pause or cancel the sequence immediately.

### العربية
1. **النص العادي يتفوق على HTML:** رسائل النص العادي تحصل على معدلات رد أعلى بكثير لأنها تبدو شخصية وليست إعلانية. تجنب القوالب المزخرفة في تسلسلات المتابعة.
2. **نفس سلسلة الرسائل:** استخدم `threadId` في Gmail لإرسال كل متابعة كرد في نفس سلسلة الرسائل الأصلية. هذا يجعل المحادثة مرئية ويسهّل على العميل الرد.
3. **ساعات العمل فقط:** لا ترسل في عطل نهاية الأسبوع. استخدم كود تحسين وقت الإرسال أعلاه لتضمن الوصول دائماً في ساعات العمل.
4. **دعوة واحدة للتصرف في كل رسالة:** لا تطلب شيئين في نفس الرسالة. كل خطوة لها دعوة واحدة فقط: احجز مكالمة، اقرأ دراسة الحالة، أو أرسل رداً.
5. **احترم إلغاء الاشتراك فوراً:** ابنِ Webhook إلغاء الاشتراك من اليوم الأول. الامتثال القانوني غير قابل للتفاوض.
6. **راقب قابلية التسليم:** إذا كنت ترسل من Gmail، لا تتجاوز 500 رسالة يومياً لكل حساب. للكميات الأكبر، استخدم SendGrid أو Mailgun عبر عقدة SMTP.
7. **رسالة الوداع هي الأفضل أداءً:** بشكل مفاجئ، رسالة "إغلاق الملف" في اليوم 21 غالباً تحصل على أعلى معدل رد في التسلسل كله. النهائية تحفّز التصرف. لا تتخطاها أبداً.
8. **أوقف التسلسل عند أي نشاط في CRM:** إذا حجز العميل اجتماعاً، أو فتح عرضاً، أو قام المندوب بتحديث ملفه، أرسل Webhook لإيقاف التسلسل فوراً.

---

## Expected Results | النتائج المتوقعة

| Metric | Manual Follow-up | Automated Sequence |
|---|---|---|
| Average follow-up touchpoints | 1.8 emails | 5 emails (full sequence) |
| Time spent per lead | 15–20 min/week | ~0 min (fully automated) |
| Reply rate (cold outreach) | 2–4% | 8–15% (with personalization) |
| Leads that get 5+ touchpoints | <10% | 100% |
| Unsubscribe compliance | Inconsistent | 100% automated |
| Rep time freed per week | — | ~4–6 hours |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Meeting Prep Intelligence Brief** — Auto-generate a rep briefing doc 1 hour before every discovery call
- **CRM Data Quality Watchdog** — Flag and auto-fix missing/invalid fields in new CRM records
- **Deal Stage Change Notifications** — Alert the right stakeholders when deals advance or go cold
- **Weekly Sales Pipeline Digest** — Auto-generate and distribute a pipeline health report every Monday morning

---

*Built with n8n | Last updated: 2026-05-18*
