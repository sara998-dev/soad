# Automated Follow-Up Email Sequences with n8n
# أتمتة تسلسلات البريد الإلكتروني للمتابعة مع العملاء المحتملين باستخدام n8n

**Date:** 2026-05-09  
**Category:** Follow-Up Automation | أتمتة المتابعة  
**Difficulty:** Intermediate | متوسط

---

## The Problem | المشكلة

### English
Sales reps close more deals by following up — yet most don't follow up enough. Studies consistently show that 80% of sales require at least 5 follow-up touches, but 44% of reps give up after just one unanswered email. The reasons are human: forgetting, prioritising active deals, or simply not knowing when to reach out again. The result: qualified leads go cold because no one sent a second email.

### العربية
يُغلق مندوبو المبيعات صفقات أكثر عندما يتابعون مع العملاء — ومع ذلك لا يتابع معظمهم بما يكفي. تُظهر الدراسات أن 80% من المبيعات تتطلب 5 نقاط تواصل على الأقل، لكن 44% من المندوبين يستسلمون بعد بريد إلكتروني واحد دون رد. والأسباب بشرية: النسيان، أو التركيز على الصفقات النشطة، أو عدم معرفة التوقيت المناسب للتواصل مجدداً. والنتيجة: عملاء محتملون مؤهلون يبردون لأن أحداً لم يرسل بريداً إلكترونياً ثانياً.

---

## The Solution | الحل

### English
Build an n8n workflow that manages a **multi-step follow-up sequence automatically**. The workflow:
1. Detects leads that have been contacted but haven't replied after N days
2. Sends the next follow-up email in the sequence (up to a configured maximum)
3. Stops automatically the moment the lead replies, books a meeting, or is marked as closed/won
4. Updates the CRM at each step and notifies the rep when a lead finally replies

The sequence runs on a schedule — no rep intervention needed until there's a response.

### العربية
قم ببناء سير عمل n8n يدير **تسلسل متابعة متعدد الخطوات تلقائياً**. يقوم سير العمل بما يلي:
1. يكتشف العملاء المحتملين الذين تم التواصل معهم ولم يردوا خلال N أيام
2. يرسل البريد الإلكتروني التالي في تسلسل المتابعة (حتى حد أقصى مُعيَّن)
3. يتوقف تلقائياً فور رد العميل المحتمل أو حجزه اجتماعاً أو تمييز الصفقة كمغلقة/مكتسبة
4. يحدّث CRM في كل خطوة ويُخطر المندوب عند ورود رد أخيراً

يعمل التسلسل وفق جدول زمني — لا تدخل من المندوب حتى يصدر رد.

---

## Workflow Architecture | هيكل سير العمل

```
[Schedule Trigger: every morning]
         ↓
[Query CRM for leads needing follow-up]
         ↓
[Filter: exclude replied / closed / max-sequence-reached]
         ↓
[Loop over each lead]
         ↓
[Pick the next email template (Step 1 / 2 / 3 / 4)]
         ↓
[Send Email via Gmail / Outlook]
         ↓
[Update CRM: increment follow_up_count, set next_follow_up_date]
         ↓
[Log to Google Sheets]

--- Parallel "Reply Listener" workflow ---

[Email Webhook / IMAP Trigger]
         ↓
[Match incoming reply to a lead]
         ↓
[Stop sequence: set replied = true in CRM]
         ↓
[Slack alert to assigned rep]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Schedule Trigger

**English:** Run the sequence check once every morning:
- Node: **Schedule Trigger**
- Mode: `Every Day`
- Time: `08:00` (local business hours)

**العربية:** ضبط المحفز ليعمل كل صباح الساعة 8:00. هذا يضمن إرسال رسائل المتابعة في بداية يوم العمل، مما يزيد من احتمالية أن يقرأها العميل المحتمل.

---

### Node 2 — Query CRM for Leads Needing Follow-Up

**English:** Fetch all active leads where:
- `follow_up_stage` is NOT `replied`, `closed`, or `unsubscribed`
- `follow_up_count` is less than your configured maximum (e.g., 4)
- `next_follow_up_date` is on or before today

**For HubSpot** — use the **HubSpot** node:
- Resource: `Contact`
- Operation: `Get Many`
- Filters:
  - `follow_up_stage` is not equal to `replied`
  - `next_follow_up_date` is less than or equal to `{{ new Date().toISOString().split('T')[0] }}`

**For Pipedrive** — use the **Pipedrive** node or an **HTTP Request**:
```
GET https://api.pipedrive.com/v1/persons/search
?fields=custom_fields
&api_token={{ $credentials.apiKey }}
```

**For a spreadsheet-based CRM** — use **Google Sheets** → `Get Many Rows` with a filter on the status column.

**العربية:** استعلم عن CRM للحصول على جميع العملاء المحتملين النشطين الذين:
- لم يردوا بعد ولم يُغلق ملفهم
- لم يصلوا إلى الحد الأقصى لعدد رسائل المتابعة
- حان موعد متابعتهم اليوم أو قبله

---

### Node 3 — Filter Node (Guard Conditions)

**English:** Add a **Filter** node as a safety net to drop any items that slipped through:

```
{{ $json.follow_up_count }}     < 4          (max 4 follow-ups)
{{ $json.follow_up_stage }}     != "replied"
{{ $json.follow_up_stage }}     != "unsubscribed"
{{ $json.email }}               is not empty
```

**العربية:** أضف عقدة **Filter** كشبكة أمان. حتى لو كان استعلام CRM جيداً، تقوم هذه العقدة بإسقاط أي سجلات لا تستوفي الشروط — على سبيل المثال، عملاء لا يملكون بريداً إلكترونياً أو تجاوزوا الحد الأقصى.

---

### Node 4 — Pick Email Template (Switch + Set Nodes)

**English:** Use a **Switch** node on `follow_up_count` to select the right template:

**follow_up_count = 0** → First outreach (Output 0)  
**follow_up_count = 1** → First follow-up after 3 days (Output 1)  
**follow_up_count = 2** → Second follow-up after 5 days (Output 2)  
**follow_up_count = 3** → Final breakup email after 7 days (Output 3)

After each Switch output, add a **Set** node with the email subject and body:

**Template 0 — Initial Outreach:**
```
Subject: Quick question about {{ $json.company_name }}'s sales process

Hi {{ $json.first_name }},

I noticed {{ $json.company_name }} is scaling quickly — 
congrats on [recent news / milestone].

Many teams at your stage struggle with [pain point]. 
We help companies like [similar company] solve this 
in under 30 days.

Worth a 15-minute call this week?

[Your name]
```

**Template 1 — Follow-up #1 (Day 3):**
```
Subject: Re: Quick question about {{ $json.company_name }}'s sales process

Hi {{ $json.first_name }},

Just bumping this up — 
did you get a chance to see my previous note?

Happy to share a quick case study from 
[similar company in their industry] if helpful.

[Your name]
```

**Template 2 — Follow-up #2 (Day 8):**
```
Subject: One more thought for {{ $json.company_name }}

Hi {{ $json.first_name }},

I know inboxes get busy — I'll keep this short.

[One-sentence value prop]

Is this something worth 15 minutes?
If the timing is off, I completely understand.

[Your name]
```

**Template 3 — Breakup Email (Day 15):**
```
Subject: Closing the loop

Hi {{ $json.first_name }},

I don't want to keep filling your inbox 
if this isn't a priority right now — 
so this will be my last note.

If anything changes, my door is always open.

Wishing {{ $json.company_name }} continued success.

[Your name]
```

**العربية:** استخدم عقدة **Switch** للتحقق من `follow_up_count` وتحديد القالب الصحيح. لكل فرع، أضف عقدة **Set** بموضوع ونص البريد الإلكتروني. أربعة قوالب تكفي في الغالب — التدرج مهم:
- البريد الأول: طرح السؤال وتقديم القيمة
- المتابعة الأولى: إعادة الطرح مع مثال ملموس
- المتابعة الثانية: اختصار وإظهار الاحترام لوقتهم
- البريد الأخير: "إغلاق الحلقة" — هذا الأكثر فعالية بشكل مفاجئ لأنه إنساني وصادق

---

### Node 5 — Send Email

**English:** Use a **Gmail** or **Outlook** / **Microsoft 365 Email** node:

**Gmail setup:**
- Node: **Gmail**
- Operation: `Send`
- To: `{{ $json.email }}`
- Subject: `{{ $json.email_subject }}`
- Body (HTML): `{{ $json.email_body }}`
- From Name: `{{ $json.assigned_rep_name }}`

**Important:** Connect the rep's own Gmail/Outlook account (via OAuth2) so the emails arrive from a real person's address — not a generic no-reply. This dramatically improves reply rates.

**Tip:** Enable `Reply-To` header matching the rep's email so replies thread correctly.

**العربية:** استخدم حساب Gmail أو Outlook الحقيقي للمندوب (عبر OAuth2) وليس بريد no-reply. هذا يُحسّن معدلات الرد بشكل كبير لأن البريد يبدو وكأنه مرسل يدوياً من شخص حقيقي. تأكد من إعداد رأس `Reply-To` بشكل صحيح حتى تُجمَّع الردود في نفس الخيط (thread).

---

### Node 6 — Update CRM (Post-Send)

**English:** After sending, update the lead record:

**Fields to update:**
```json
{
  "follow_up_count":     "{{ $json.follow_up_count + 1 }}",
  "last_follow_up_date": "{{ new Date().toISOString() }}",
  "next_follow_up_date": "{{ computeNextDate($json.follow_up_count) }}",
  "follow_up_stage":     "{{ $json.follow_up_count + 1 >= 4 ? 'sequence_complete' : 'in_sequence' }}"
}
```

**Compute next follow-up date** with a **Code** node before the CRM update:

```javascript
const count = items[0].json.follow_up_count;  // current count (before increment)
const delayDays = [3, 5, 7][count] ?? 7;      // Day 3, Day 8, Day 15
const next = new Date();
next.setDate(next.getDate() + delayDays);

return [{
  json: {
    ...items[0].json,
    next_follow_up_date: next.toISOString().split('T')[0]
  }
}];
```

**العربية:** بعد إرسال كل بريد إلكتروني، حدّث سجل CRM بما يلي:
- زيادة `follow_up_count` بمقدار 1
- تسجيل `last_follow_up_date` بالتوقيت الحالي
- حساب `next_follow_up_date` بناءً على الجدول الزمني (3 أيام، 5 أيام، 7 أيام)
- تحديث `follow_up_stage` إلى `sequence_complete` إذا وصل إلى الحد الأقصى

---

### Node 7 — Log to Google Sheets

**English:** Append a row to your tracking sheet:

| Column | Value |
|---|---|
| Timestamp | `{{ new Date().toISOString() }}` |
| Lead Name | `{{ $json.first_name }} {{ $json.last_name }}` |
| Company | `{{ $json.company_name }}` |
| Email | `{{ $json.email }}` |
| Follow-Up # | `{{ $json.follow_up_count + 1 }}` |
| Template Used | `{{ $json.email_subject }}` |
| Assigned Rep | `{{ $json.assigned_rep_name }}` |
| Next Follow-Up | `{{ $json.next_follow_up_date }}` |

**العربية:** سجّل كل بريد إلكتروني مُرسَل في Google Sheets. هذا يتيح لمدير المبيعات رؤية كم بريداً تم إرساله لكل عميل، ومتى، ومن أرسله. يمكن ربط هذا بـ Google Looker Studio لإنشاء لوحة متابعة مرئية.

---

## The Reply Listener — Parallel Workflow | مستمع الردود — سير عمل موازٍ

**English:** This is a **separate workflow** that runs permanently in the background and stops the sequence the moment a lead replies.

### Option A — Gmail Label Watch (Recommended)
- Node: **Gmail Trigger**
- Event: `Message Received`
- Filter: Label = `INBOX` and `from` matches any tracked lead email

When triggered:
1. **Code node:** Extract sender email from the incoming message
2. **HubSpot / Pipedrive node:** Find the contact by email
3. **Update CRM:** Set `follow_up_stage = replied`, `replied_at = now()`
4. **Slack node:** Alert the assigned rep immediately

### Option B — Webhook Reply Detection
If your email provider supports webhooks (e.g., SendGrid Inbound Parse, Mailgun Routes):
- Set up an inbound webhook URL pointing to an n8n **Webhook** node
- Parse the `from` field and match it to your CRM

**Slack notification template:**
```
🎉 Lead Replied!

*{{ $json.lead_name }}* from *{{ $json.company_name }}* 
just replied to your follow-up sequence!

📧 Subject: {{ $json.reply_subject }}
💬 Preview: {{ $json.reply_snippet }}

👉 Reply now while they're engaged:
[View in CRM]({{ $json.crm_link }})
```

**العربية:** هذا سير عمل **منفصل** يعمل باستمرار في الخلفية ويوقف التسلسل فور ورود رد من العميل المحتمل.

استخدم **Gmail Trigger** للاستماع إلى الرسائل الواردة، ثم طابق البريد الإلكتروني للمرسل مع سجلات CRM. عند تطابقه:
1. حدّث CRM بتعيين `follow_up_stage = replied`
2. أرسل تنبيهاً فورياً على Slack للمندوب المعيَّن

لحظة رد العميل المحتمل هي اللحظة الأكثر قيمة — المندوب الذي يرد خلال 5 دقائق يُحقق معدل إغلاق أعلى بثلاث مرات.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Follow-Up Sequence Automation",
  "nodes": [
    { "name": "Schedule Trigger",          "type": "n8n-nodes-base.scheduleTrigger" },
    { "name": "Query CRM Leads",           "type": "n8n-nodes-base.hubspot" },
    { "name": "Filter Active Leads",       "type": "n8n-nodes-base.filter" },
    { "name": "Loop Over Each Lead",       "type": "n8n-nodes-base.splitInBatches" },
    { "name": "Pick Email Template",       "type": "n8n-nodes-base.switch" },
    { "name": "Template 0 – Initial",     "type": "n8n-nodes-base.set" },
    { "name": "Template 1 – Follow-up 1", "type": "n8n-nodes-base.set" },
    { "name": "Template 2 – Follow-up 2", "type": "n8n-nodes-base.set" },
    { "name": "Template 3 – Breakup",     "type": "n8n-nodes-base.set" },
    { "name": "Merge Templates",           "type": "n8n-nodes-base.merge" },
    { "name": "Compute Next Date",         "type": "n8n-nodes-base.code" },
    { "name": "Send via Gmail",            "type": "n8n-nodes-base.gmail" },
    { "name": "Update CRM",               "type": "n8n-nodes-base.hubspot" },
    { "name": "Log to Google Sheets",     "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

```json
{
  "name": "Reply Listener – Stop Sequence",
  "nodes": [
    { "name": "Gmail Trigger",       "type": "n8n-nodes-base.gmailTrigger" },
    { "name": "Extract Sender",      "type": "n8n-nodes-base.code" },
    { "name": "Lookup in CRM",       "type": "n8n-nodes-base.hubspot" },
    { "name": "Filter: In Sequence", "type": "n8n-nodes-base.filter" },
    { "name": "Mark as Replied",     "type": "n8n-nodes-base.hubspot" },
    { "name": "Slack Alert to Rep",  "type": "n8n-nodes-base.slack" }
  ]
}
```

---

## Custom Fields to Add in Your CRM | الحقول المخصصة التي تحتاج إضافتها في CRM

**English:** Add these custom properties to your Contact/Lead object:

| Field Name | Type | Description |
|---|---|---|
| `follow_up_count` | Number | How many follow-ups sent so far (0 = none yet) |
| `follow_up_stage` | Dropdown | `not_started`, `in_sequence`, `sequence_complete`, `replied`, `unsubscribed` |
| `last_follow_up_date` | Date | When was the last email sent |
| `next_follow_up_date` | Date | When should the next one go out |
| `replied_at` | Date/Time | When the lead first replied |
| `sequence_enrolled_by` | Text | Which rep enrolled this lead |

**العربية:** أضف هذه الحقول المخصصة إلى كائن جهة الاتصال / العميل المحتمل في CRM. هي أساس منطق سير العمل كله:
- `follow_up_count`: العداد الذي يحدد القالب التالي وإيقاف التسلسل
- `follow_up_stage`: الحالة الحالية للعميل في التسلسل
- `next_follow_up_date`: التاريخ الذي يتحقق منه سير العمل كل صباح

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Personalize at Scale:** Add a **Code** node before sending to inject one dynamic line per lead — e.g., pull their latest LinkedIn post via an API, or mention their funding round. Even one personalized sentence lifts reply rates by 30%.

2. **Respect Time Zones:** Add a timezone check before sending. Use the `Intl` API in a Code node:
   ```javascript
   const tz = items[0].json.timezone ?? 'UTC';
   const localHour = new Date().toLocaleString('en-US', { timeZone: tz, hour: 'numeric', hour12: false });
   if (localHour < 8 || localHour > 17) return []; // skip, too early/late
   ```

3. **Unsubscribe Handling:** Include an unsubscribe link in every email. When clicked, use a webhook to set `follow_up_stage = unsubscribed` in the CRM immediately. Non-compliance with CAN-SPAM / GDPR is a legal risk.

4. **Test Your Sequence First:** Use n8n's **Manual Trigger** and a test email address to walk through all 4 templates before going live. Check formatting, personalization tokens, and that the CRM updates correctly.

5. **Don't Over-Automate the Copy:** Keep the emails short (under 5 sentences) and conversational. Heavily templated emails feel robotic — leads can tell. Simple text emails outperform HTML newsletters in cold outreach.

6. **Throttle Your Sends:** If you have 200 leads in the queue, don't blast all at once. Use a **Split In Batches** node with a batch size of 10 and add a **Wait** node (30 seconds) between batches to avoid hitting email API rate limits and triggering spam filters.

7. **A/B Test Subject Lines:** Add a **Code** node that randomly assigns variant A or B subject lines. Log which variant was used in Google Sheets, then compare open rates monthly to refine your templates.

8. **Engagement Triggers:** Connect to your email tracking tool (e.g., Mixmax, Yesware, or HubSpot's tracking pixel). If a lead opens the email 3+ times but doesn't reply, trigger an immediate Slack alert to the rep — this is a hot signal.

### العربية

1. **التخصيص على نطاق واسع:** أضف عقدة **Code** قبل الإرسال لحقن سطر ديناميكي واحد لكل عميل — مثل ذكر آخر منشور له على LinkedIn أو جولة تمويله الأخيرة. جملة واحدة مخصصة ترفع معدلات الرد بنسبة 30%.

2. **احترام المناطق الزمنية:** أضف فحص المنطقة الزمنية قبل الإرسال. لا ترسل بريداً إلكترونياً في الساعة 2 صباحاً بتوقيت العميل المحتمل.

3. **معالجة إلغاء الاشتراك:** ضع رابط إلغاء اشتراك في كل بريد إلكتروني. عند النقر عليه، استخدم Webhook لتعيين `follow_up_stage = unsubscribed` في CRM فوراً. عدم الامتثال لقوانين CAN-SPAM / GDPR يُعد مخاطرة قانونية.

4. **اختبر تسلسلك أولاً:** استخدم **Manual Trigger** وعنوان بريد إلكتروني اختباري لتجربة القوالب الأربعة قبل الإطلاق. تحقق من التنسيق، ورموز التخصيص، وتحديثات CRM.

5. **لا تُفرط في الأتمتة في كتابة النصوص:** اجعل الرسائل قصيرة (أقل من 5 جمل) وبنبرة محادثة. النصوص المُقولَبة كثيراً تبدو آلية — والعملاء يلاحظون ذلك. رسائل النص البسيطة تتفوق على رسائل HTML في التواصل البارد.

6. **تحكم في وتيرة الإرسال:** إذا كان لديك 200 عميل في القائمة، لا ترسل لهم جميعاً دفعة واحدة. استخدم **Split In Batches** مع حجم دفعة 10 وأضف عقدة **Wait** (30 ثانية) بين كل دفعة لتجنب تجاوز حدود API وإثارة مرشحات البريد العشوائي.

7. **اختبر A/B لأسطر الموضوع:** أضف عقدة **Code** تُعيّن عشوائياً نوعي الموضوع A أو B. سجّل النوع المستخدم في Google Sheets، ثم قارن معدلات الفتح شهرياً لتحسين قوالبك.

8. **مشغلات التفاعل:** إذا فتح عميل محتمل البريد الإلكتروني 3 مرات أو أكثر دون رد، فهذا مؤشر اهتمام قوي — أرسل تنبيهاً فورياً على Slack للمندوب ليتصل به على الفور.

---

## Sequence Timing Cheat Sheet | جدول التوقيت المثالي

| Step | Trigger | Wait | Email Type |
|---|---|---|---|
| Email 0 | Lead created / enrolled | Immediately (day 0) | Initial outreach |
| Email 1 | No reply after email 0 | +3 days | Soft bump |
| Email 2 | No reply after email 1 | +5 days (day 8) | Value + social proof |
| Email 3 | No reply after email 2 | +7 days (day 15) | Breakup / close the loop |
| ✅ STOP | Any reply received | — | Mark replied, alert rep |
| ✅ STOP | Meeting booked | — | Update CRM, remove from sequence |
| ✅ STOP | Unsubscribe clicked | — | Mark unsubscribed, never contact |

---

## Expected Results | النتائج المتوقعة

| Metric | Without Automation | With Automation |
|---|---|---|
| Average follow-up emails sent per lead | 1.2 | 3.8 |
| Reply rate (4-touch sequence) | 2–3% | 8–14% |
| Rep time spent on follow-up | ~2 hrs/day | ~15 min/day |
| Leads that "go cold" due to no follow-up | ~60% | < 10% |
| Time from lead in to first follow-up | Often never | Always, next morning |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Deal Stage Triggers** — Fire actions when a deal moves stage in the CRM (e.g., send proposal, create task, notify manager)
- **Meeting Scheduler Integration** — When a lead clicks a Calendly link, auto-stop the sequence and prep the rep with briefing notes
- **Lead Scoring** — Score leads 1–100 before enrolling them in sequences so high-score leads get personalized manual outreach instead
- **Churn-Risk Alerts** — Apply a similar sequence pattern to existing customers who haven't logged in or engaged in 30 days

---

*Built with n8n | Last updated: 2026-05-09*
