# Automated Multi-Touch Follow-up Email Sequences with n8n
# أتمتة سلاسل البريد الإلكتروني متعددة اللمسات مع n8n

**Date:** 2026-05-10  
**Category:** Follow-up Automation | أتمتة المتابعة  
**Difficulty:** Intermediate–Advanced | متوسط إلى متقدم

---

## The Problem | المشكلة

### English
Most leads don't convert on first contact. Research consistently shows it takes **6–12 touchpoints** before a prospect becomes a buyer — yet the average sales rep gives up after 2 attempts. The reason isn't laziness; it's the manual effort of tracking who to follow up with, when, and what to say. Reps forget. Leads go cold. Revenue is lost.

On top of that, the sequence needs to be **smart**: stop immediately if the lead replies, books a meeting, or unsubscribes — sending another automated email to someone who just booked a demo is embarrassing and harmful.

### العربية
معظم العملاء المحتملين لا يتحولون إلى مشترين عند أول تواصل. تُظهر الأبحاث باستمرار أن الأمر يستغرق **6–12 نقطة تواصل** قبل أن يصبح العميل المحتمل مشترياً — ومع ذلك يستسلم متوسط مندوب المبيعات بعد محاولتين فقط. السبب ليس الكسل؛ بل هو الجهد اليدوي المطلوب لتتبع من يجب المتابعة معه، ومتى، وماذا يقول.

علاوة على ذلك، يجب أن تكون السلسلة **ذكية**: توقف فوراً إذا رد العميل المحتمل، أو حجز اجتماعاً، أو أوقف الاشتراك — إرسال بريد إلكتروني آلي لشخص حجز للتو عرضاً تجريبياً أمر محرج وضار.

---

## The Solution | الحل

### English
Build an n8n workflow that **automatically enrolls new leads into a multi-step, timed email sequence** the moment they enter your CRM. The sequence:
- Sends personalized emails on Day 0, Day 2, Day 5, Day 10, and Day 20
- Pulls live CRM data (name, company, pain point) to personalize each email
- **Stops automatically** when the lead replies, books a meeting via Calendly/Cal.com, or is marked as "Qualified" / "Opportunity" in the CRM
- Logs every sent/skipped email for reporting
- Notifies the rep on Slack when the lead goes "warm" (opens multiple emails or clicks a link)

### العربية
ابنِ سير عمل n8n يقوم **تلقائياً بتسجيل العملاء المحتملين الجدد في سلسلة بريد إلكتروني متعددة الخطوات ومحددة التوقيت** فور دخولهم إلى نظام CRM الخاص بك. السلسلة:
- ترسل رسائل بريد إلكتروني مخصصة في اليوم 0، واليوم 2، واليوم 5، واليوم 10، واليوم 20
- تسحب بيانات CRM الحية (الاسم، الشركة، نقطة الألم) لتخصيص كل بريد إلكتروني
- **تتوقف تلقائياً** عندما يرد العميل المحتمل، أو يحجز اجتماعاً عبر Calendly/Cal.com، أو يُصنَّف كـ "مؤهل" أو "فرصة" في CRM
- تسجل كل بريد إلكتروني تم إرساله أو تخطيه لأغراض التقارير
- تُخطر المندوب على Slack عندما يصبح العميل المحتمل "دافئاً" (يفتح رسائل متعددة أو ينقر على رابط)

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Trigger: New Lead]
        ↓
[Check: Already in Sequence?]  ──YES──→ [Stop / Skip]
        ↓ NO
[Fetch Lead Data from CRM]
        ↓
[Send Email #1 — Day 0: Introduction]
        ↓
[Log Email #1 to Sheets]
        ↓
[Wait 2 Days]
        ↓
[Check Exit Conditions] ──REPLIED/BOOKED──→ [Mark Sequence Done] → [Slack Alert to Rep]
        ↓ STILL ACTIVE
[Send Email #2 — Day 2: Value Prop]
        ↓
[Wait 3 Days]
        ↓
[Check Exit Conditions] ──EXIT──→ [Mark Sequence Done]
        ↓ STILL ACTIVE
[Send Email #3 — Day 5: Social Proof]
        ↓
[Wait 5 Days]
        ↓
[Check Exit Conditions] ──EXIT──→ [Mark Sequence Done]
        ↓ STILL ACTIVE
[Send Email #4 — Day 10: Objection Handling]
        ↓
[Wait 10 Days]
        ↓
[Check Exit Conditions] ──EXIT──→ [Mark Sequence Done]
        ↓ STILL ACTIVE
[Send Email #5 — Day 20: Break-up Email]
        ↓
[Mark Sequence Complete]
        ↓
[Final Log to Sheets]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger: New Lead in CRM

**English:** This workflow starts whenever a new lead/contact is created in your CRM.

| CRM | Trigger Node | Event |
|---|---|---|
| HubSpot | **HubSpot Trigger** | `contact.creation` |
| Pipedrive | **Pipedrive Trigger** | `person.added` |
| Salesforce | **Salesforce Trigger** | `Contact Created` |
| Airtable | **Airtable Trigger** | Record created in Leads table |
| Google Sheets | **Google Sheets Trigger** | Row added |

**Alternative trigger:** If you already have the lead routing workflow (see `2026-04-16-lead-routing.md`), chain this workflow by adding a **Call Another Workflow** node at the end of routing to immediately kick off the sequence.

**العربية:** يبدأ سير العمل هذا كلما تم إنشاء عميل محتمل/جهة اتصال جديدة في نظام CRM الخاص بك. إذا كان لديك بالفعل سير عمل توجيه العملاء المحتملين، يمكنك ربطه بهذا السير بإضافة عقدة **Execute Workflow** في نهايته لتشغيل سلسلة المتابعة مباشرةً.

---

### Node 2 — Check: Already Enrolled (HTTP Request / CRM Lookup)

**English:** Prevent duplicate enrollment. Before starting the sequence, check if this contact already has `sequence_enrolled = true` in your CRM or a tracking sheet.

Using Google Sheets as a tracker:
- Node: **Google Sheets**
- Operation: `Lookup Row`
- Lookup Column: `email`
- Lookup Value: `{{ $json.email }}`

Then add an **IF** node:
```
Condition: {{ $json.row_number > 0 }}
  → TRUE branch: Stop (do nothing / add Stop node)
  → FALSE branch: Continue to enrollment
```

**العربية:** امنع التسجيل المزدوج. قبل بدء السلسلة، تحقق مما إذا كان جهة الاتصال هذه مسجلة مسبقاً في ورقة التتبع باستخدام عقدة **Google Sheets** للبحث عن البريد الإلكتروني، ثم عقدة **IF** لإيقاف سير العمل إذا كانت موجودة مسبقاً.

---

### Node 3 — Fetch Lead Data from CRM (HTTP Request or CRM Node)

**English:** Pull all the personalization data you'll need for all 5 emails at once. Store it in a **Set** node for easy reference later in the workflow.

For HubSpot, use the **HubSpot** node:
- Resource: `Contact`
- Operation: `Get`
- Contact ID: `{{ $json.vid ?? $json.objectId }}`

Then normalize with a **Set** node:

```json
{
  "lead_email":       "{{ $json.properties.email.value }}",
  "lead_first_name":  "{{ $json.properties.firstname.value }}",
  "lead_company":     "{{ $json.properties.company.value }}",
  "lead_role":        "{{ $json.properties.jobtitle.value }}",
  "industry":         "{{ $json.properties.industry.value }}",
  "pain_point":       "{{ $json.properties.hs_lead_status.value ?? 'growing faster' }}",
  "rep_name":         "{{ $json.properties.hubspot_owner_id_label.value ?? 'the team' }}",
  "crm_id":           "{{ $json.vid }}"
}
```

**العربية:** اسحب كل بيانات التخصيص التي ستحتاجها لجميع الرسائل الخمس دفعة واحدة من CRM. خزّنها في عقدة **Set** للرجوع إليها بسهولة لاحقاً في سير العمل. هذا يتجنب استدعاء API متعددة في كل خطوة.

---

### Node 4 — Email #1: Introduction (Day 0)

**English:** Send immediately when the lead is enrolled. The goal: introduce yourself, establish relevance, ask one question.

- Node: **Gmail** / **SMTP** / **SendGrid** / **Mailgun**
- To: `{{ $json.lead_email }}`
- Subject: `Quick question for you, {{ $json.lead_first_name }}`
- Body (HTML or plain text):

```
Hi {{ $json.lead_first_name }},

I came across {{ $json.lead_company }} and noticed you're in the {{ $json.industry }} space.

We help companies like yours solve [specific pain point] — typically saving teams 
5–10 hours a week on [manual process].

One quick question: is [specific problem] currently on your radar at {{ $json.lead_company }}?

Happy to share how we've helped similar teams if timing is right.

Best,
{{ $json.rep_name }}
```

**Tips for Email #1:**
- Keep it under 5 sentences
- Ask ONE question — not "let me know if you're interested"
- No attachments, no calendly link yet (too early)
- Use plain text style, not heavy HTML (higher deliverability)

**العربية:** أرسل فوراً عند تسجيل العميل المحتمل. الهدف: تقديم نفسك، وإثبات الصلة، وطرح سؤال واحد. حافظ على الرسالة أقل من 5 جمل، واطرح سؤالاً واحداً فقط، ولا مرفقات أو روابط Calendly بعد (مبكر جداً). استخدم نص عادي بدلاً من HTML الثقيل لزيادة معدل التسليم.

---

### Node 5 — Log to Google Sheets (After Each Email)

**English:** After every email sent, append a row to your tracking sheet. This serves two purposes: prevents re-enrollment AND gives you a deliverability audit trail.

- Node: **Google Sheets**
- Operation: `Append Row`
- Sheet: `Sequence Log`

| Column | Value |
|---|---|
| Timestamp | `{{ new Date().toISOString() }}` |
| Lead Email | `{{ $json.lead_email }}` |
| Lead Name | `{{ $json.lead_first_name }}` |
| Company | `{{ $json.lead_company }}` |
| Email # | `1` |
| Status | `Sent` |
| CRM ID | `{{ $json.crm_id }}` |

**العربية:** بعد كل بريد إلكتروني يُرسل، أضف صفاً إلى ورقة التتبع. هذا يخدم غرضين: يمنع إعادة التسجيل ويمنحك سجل مراجعة لقابلية التسليم.

---

### Node 6 — Wait (n8n Wait Node)

**English:** Between each email, use the **Wait** node (not a Sleep/Delay) — this is critical. The **Wait** node **pauses the workflow execution** and resumes it at the specified time without consuming resources or blocking other workflows. It is specifically designed for long delays like days.

- Node: **Wait**
- Wait Until: `{{ $now.plus({days: 2}).toISO() }}` *(for the 2-day gap)*
- Resume On: `Time Interval`

> **Important:** Unlike a delay/sleep, the Wait node persists across server restarts. Your n8n instance does NOT need to stay running for 2 days — the workflow state is saved to the database and resumes automatically.

**العربية:** بين كل بريد إلكتروني، استخدم عقدة **Wait** (وليس Sleep/Delay) — هذا أمر حاسم. عقدة **Wait** توقف تنفيذ سير العمل مؤقتاً وتستأنفه في الوقت المحدد دون استهلاك الموارد. على عكس التأخير البسيط، تستمر عقدة Wait عبر إعادة تشغيل الخادم — حالة سير العمل محفوظة في قاعدة البيانات وتُستأنف تلقائياً.

**Wait durations for each gap:**

| Between Emails | Wait Duration | Expression |
|---|---|---|
| Email 1 → 2 | 2 days | `{{ $now.plus({days: 2}).toISO() }}` |
| Email 2 → 3 | 3 days | `{{ $now.plus({days: 3}).toISO() }}` |
| Email 3 → 4 | 5 days | `{{ $now.plus({days: 5}).toISO() }}` |
| Email 4 → 5 | 10 days | `{{ $now.plus({days: 10}).toISO() }}` |

---

### Node 7 — Check Exit Conditions (IF Node) — After Each Wait

**English:** Before sending the next email, always check if the lead should exit the sequence. This is the most important safety gate.

Add an **IF** node after every Wait. It calls your CRM (or checks your Google Sheet) for any of these exit signals:

**Exit Condition 1 — Lead Replied to Any Email:**
If you send via Gmail, use a **Gmail** node:
- Operation: `Get Many Messages`
- Filters: `from:{{ $json.lead_email }} after:{{ $json.sequence_start_date }}`
- Check: if count > 0 → EXIT

**Exit Condition 2 — Lead Booked a Meeting:**
Poll Calendly or Cal.com via HTTP Request:
```
GET https://api.calendly.com/scheduled_events
?invitee_email={{ $json.lead_email }}
&min_start_time={{ $json.sequence_start_date }}
```
If any events found → EXIT

**Exit Condition 3 — CRM Stage Changed:**
Check HubSpot contact lifecycle stage:
```
GET /crm/v3/objects/contacts/{{ $json.crm_id }}
Check: properties.lifecyclestage in ['opportunity','customer','salesqualifiedlead']
```
If any match → EXIT

Combine into one IF node using OR logic:
```javascript
// In a Code node before the IF
const gmailReplied = $('Check Gmail Replies').first().json.messages?.length > 0;
const meetingBooked = $('Check Calendly').first().json.collection?.length > 0;
const stageAdvanced = ['opportunity','customer'].includes(
  $('Check CRM Stage').first().json.properties?.lifecyclestage?.value
);

return [{ json: { should_exit: gmailReplied || meetingBooked || stageAdvanced } }];
```

**العربية:** قبل إرسال أي بريد إلكتروني تالٍ، تحقق دائماً مما إذا كان يجب على العميل المحتمل الخروج من السلسلة. هذه أهم بوابة أمان. افحص ثلاثة شروط: هل رد العميل على أي بريد إلكتروني؟ هل حجز اجتماعاً؟ هل تغيرت مرحلته في CRM إلى "فرصة" أو "عميل"؟

---

### Node 8 — Exit Branch: Mark Sequence Done + Slack Alert

**English:** When a lead exits the sequence (replied, booked, advanced in CRM), trigger two actions:

**Action A — Update Google Sheet:**
- Find the lead's row and update column `Status` to `Exited — [reason]`
- Add column `Exit Date` with `{{ new Date().toISOString() }}`

**Action B — Slack Notification to Rep:**
- Node: **Slack**
- Channel: DM to `{{ $json.rep_email }}`
- Message:
```
🔥 Hot lead alert!

{{ $json.lead_first_name }} from {{ $json.lead_company }} just [replied to your email / booked a meeting / advanced in CRM].

They were in your follow-up sequence. Strike while the iron is hot!

[View in CRM](https://app.hubspot.com/contacts/{{ $json.crm_id }})
```

**العربية:** عندما يخرج عميل محتمل من السلسلة (رد، أو حجز، أو تقدم في CRM)، قم بتحديث ورقة التتبع وأرسل إشعار Slack للمندوب فوراً. هذا يضمن عدم تفويت أي لحظة دافئة — الرد السريع خلال دقائق بعد رد العميل المحتمل يزيد معدلات التحويل بشكل كبير.

---

### Node 9 — Emails #2 through #5 Templates

**English:** Each email has a distinct purpose. Here are the proven frameworks:

#### Email #2 — Day 2: Value Proposition
```
Subject: How [Company Similar to Theirs] solved [Problem] 

Hi {{ $json.lead_first_name }},

Wanted to share a quick example: [Similar Company] in the {{ $json.industry }} space 
was dealing with [specific pain point].

After working with us, they [specific measurable outcome — e.g., reduced onboarding 
time by 40%, or closed 3x more deals in Q2].

Could something like that be valuable at {{ $json.lead_company }}?

{{ $json.rep_name }}
```

#### Email #3 — Day 5: Social Proof + Soft CTA
```
Subject: A few companies you might recognize...

Hi {{ $json.lead_first_name }},

Thought this might be relevant — we work with [3 recognizable logos or names in 
their industry].

They all came to us because [common pain point].

I've put together a 15-minute slot if you'd like to see what we built for them:
[Calendly Link]

No pressure — happy to share the case study over email too if that's easier.

{{ $json.rep_name }}
```

#### Email #4 — Day 10: Objection Handling
```
Subject: Just in case...

Hi {{ $json.lead_first_name }},

I realize I've reached out a few times. In case this isn't a priority right now 
because of [common objection — budget, timing, existing solution], I totally understand.

Most teams we work with had the same hesitation. The thing that changed their mind 
was [key differentiator or insight].

Happy to share how we handle [specific concern] if that's what's holding things up.

{{ $json.rep_name }}
```

#### Email #5 — Day 20: Break-up Email
```
Subject: Closing the loop

Hi {{ $json.lead_first_name }},

I don't want to keep filling your inbox if the timing isn't right.

I'll assume [solving this problem] isn't a priority for {{ $json.lead_company }} 
right now — completely fine!

I'll leave the door open. If things change, just reply to this email and I'll 
pick up right where we left off.

Wishing you a great [quarter / year],
{{ $json.rep_name }}
```

> **Why a break-up email?** Counterintuitively, break-up emails get the highest reply rates (often 15–30%) because they create urgency and feel human. Many deals are saved by the last email.

**العربية:** لكل بريد إلكتروني هدف مميز:
- **اليوم 0:** تقديم + سؤال واحد
- **اليوم 2:** عرض القيمة + مثال مشابه
- **اليوم 5:** دليل اجتماعي + دعوة للعمل (CTA) خفيفة
- **اليوم 10:** معالجة الاعتراضات الشائعة
- **اليوم 20:** بريد "إغلاق الحلقة" — الأعلى معدل رد لأنه يخلق إلحاحاً ويبدو إنسانياً

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Multi-Touch Follow-up Sequence",
  "nodes": [
    { "name": "CRM Trigger",              "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Check Enrolled",           "type": "n8n-nodes-base.googleSheets" },
    { "name": "IF Already Enrolled",      "type": "n8n-nodes-base.if" },
    { "name": "Fetch Lead Data",          "type": "n8n-nodes-base.hubspot" },
    { "name": "Normalize Fields",         "type": "n8n-nodes-base.set" },
    { "name": "Email #1 — Intro",         "type": "n8n-nodes-base.gmail" },
    { "name": "Log Email #1",             "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 2 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Exit After Wait 1",  "type": "n8n-nodes-base.code" },
    { "name": "IF Exit #1",               "type": "n8n-nodes-base.if" },
    { "name": "Email #2 — Value Prop",    "type": "n8n-nodes-base.gmail" },
    { "name": "Log Email #2",             "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 3 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Exit After Wait 2",  "type": "n8n-nodes-base.code" },
    { "name": "IF Exit #2",               "type": "n8n-nodes-base.if" },
    { "name": "Email #3 — Social Proof",  "type": "n8n-nodes-base.gmail" },
    { "name": "Log Email #3",             "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 5 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Exit After Wait 3",  "type": "n8n-nodes-base.code" },
    { "name": "IF Exit #3",               "type": "n8n-nodes-base.if" },
    { "name": "Email #4 — Objections",    "type": "n8n-nodes-base.gmail" },
    { "name": "Log Email #4",             "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 10 Days",             "type": "n8n-nodes-base.wait" },
    { "name": "Check Exit After Wait 4",  "type": "n8n-nodes-base.code" },
    { "name": "IF Exit #4",               "type": "n8n-nodes-base.if" },
    { "name": "Email #5 — Break-up",      "type": "n8n-nodes-base.gmail" },
    { "name": "Log Sequence Complete",    "type": "n8n-nodes-base.googleSheets" },
    { "name": "Exit: Slack Alert",        "type": "n8n-nodes-base.slack" },
    { "name": "Exit: Update Sheet",       "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Google Sheets Tracker Schema | هيكل جدول Google Sheets للتتبع

**Sheet name:** `Sequence Tracker`

| Column | Purpose |
|---|---|
| `email` | Lead email (used as lookup key) |
| `lead_name` | Full name |
| `company` | Company name |
| `crm_id` | CRM record ID |
| `enrolled_at` | ISO timestamp of enrollment |
| `sequence_status` | `Active`, `Exited`, `Completed` |
| `last_email_sent` | Number (1–5) |
| `exit_reason` | `Replied`, `Booked`, `CRM Stage`, `Completed` |
| `exit_date` | ISO timestamp |
| `rep_email` | Assigned rep |

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Use the Wait node, not Sleep/Delay:** The Wait node saves workflow state to the database. The workflow doesn't need to stay "alive" between emails — it resumes automatically days later even after server restarts.

2. **Business hours only:** Wrap your email send node in a time check so emails only go out Mon–Fri, 9 AM–5 PM in the lead's timezone. Add a second Wait if the current time is outside business hours.
   ```javascript
   const hour = new Date().getHours();
   const day = new Date().getDay();
   const isBusinessHours = day >= 1 && day <= 5 && hour >= 9 && hour < 17;
   ```

3. **Personalize beyond first name:** Use `lead_role`, `industry`, and `company` in the body. Generic "Hi [First Name]" sequences perform far worse than contextually relevant ones.

4. **A/B test subject lines:** Run two versions of each subject line by splitting leads 50/50 in a **Switch** node before the email send. Track open rates in your email provider and retire the loser monthly.

5. **Unsubscribe handling:** Always include an unsubscribe link in your email footer. When triggered, add an **Webhook** that catches unsubscribes, marks the lead in your Google Sheet, and skips all future emails. Sending to opted-out contacts is illegal in many jurisdictions (GDPR, CAN-SPAM).

6. **Email deliverability:**
   - Send via a dedicated subdomain: `sales.yourcompany.com`, not `yourcompany.com`
   - Warm up new domains gradually (start with 50/day, scale up)
   - Never send more than 200–300 cold emails/day from a single Gmail account
   - Use SendGrid or Mailgun for larger volumes

7. **Reply detection via Gmail:** The Gmail node's `Get Many Messages` operation can filter by sender email and date range. Poll it every 4 hours via a separate **Schedule** workflow if you need near-real-time reply detection.

8. **Calendly webhooks for instant exit:** Instead of polling Calendly, set up a **Webhook** node in n8n as a Calendly webhook receiver. When a meeting is booked, the webhook fires instantly, and you can immediately stop the sequence for that lead.

9. **Don't re-use sequences:** Once a lead completes or exits a sequence, never auto-enroll them in the same one again. Create a separate "re-engagement" sequence for cold contacts after 90 days.

10. **Track sequence performance:** Connect your Google Sheets log to Looker Studio or Google Data Studio to visualize:
    - Open rate per email step
    - Exit rate per step (where do people reply most?)
    - Sequence-to-meeting conversion rate per rep
    - Average days-to-exit

### العربية

1. **استخدم عقدة Wait وليس Sleep/Delay:** عقدة Wait تحفظ حالة سير العمل في قاعدة البيانات. لا يحتاج سير العمل إلى البقاء "حياً" بين الرسائل — يُستأنف تلقائياً بعد أيام حتى بعد إعادة تشغيل الخادم.

2. **ساعات العمل فقط:** أضف فحص الوقت حتى لا ترسل رسائل في عطل نهاية الأسبوع أو خارج ساعات العمل في المنطقة الزمنية للعميل المحتمل.

3. **خصّص أكثر من الاسم الأول:** استخدم `lead_role` و`industry` و`company` في نص الرسالة. السلاسل العامة "مرحباً [الاسم الأول]" تعمل بشكل أسوأ بكثير من تلك ذات الصلة السياقية.

4. **اختبر A/B لسطور الموضوع:** شغّل نسختين من كل سطر موضوع بتقسيم العملاء 50/50 في عقدة **Switch** قبل إرسال البريد الإلكتروني. تتبع معدلات الفتح في مزود البريد الإلكتروني وتخلص من الأسوأ شهرياً.

5. **معالجة إلغاء الاشتراك:** دائماً أدرج رابط إلغاء الاشتراك في تذييل بريدك الإلكتروني. الإرسال لجهات الاتصال التي أوقفت الاشتراك مخالف للقانون في كثير من الدول (GDPR، CAN-SPAM).

6. **قابلية تسليم البريد الإلكتروني:** أرسل عبر نطاق فرعي مخصص، ولا ترسل أكثر من 200–300 بريد بارد يومياً من حساب Gmail واحد. استخدم SendGrid أو Mailgun للأحجام الأكبر.

7. **Webhooks فورية من Calendly:** بدلاً من الاستطلاع، اضبط Webhook في n8n كمستقبل لـ Calendly. عند حجز اجتماع، يُطلق Webhook فوراً ويمكنك إيقاف السلسلة لهذا العميل المحتمل على الفور.

8. **تتبع أداء السلسلة:** وصّل سجل Google Sheets بـ Looker Studio لتصور معدل الفتح لكل خطوة، ومعدل الخروج لكل خطوة، ومعدل تحويل السلسلة إلى اجتماع.

---

## Expected Results | النتائج المتوقعة

| Metric | Manual Follow-up | Automated Sequence |
|---|---|---|
| Average follow-up attempts | 1.8 per lead | 5 (consistent) |
| Leads contacted within 24h | ~40% | 100% |
| Reply rate (all 5 emails) | Varies | 8–20% (industry avg) |
| Meeting booking rate | ~2–5% | 4–12% |
| Rep time on follow-ups | 2–3 hrs/day | 15 min/day (review only) |
| Leads that "fall through cracks" | ~35% | <1% |

---

## Compliance Checklist | قائمة الامتثال

Before going live, confirm all of the following:

- [ ] Every email includes a visible unsubscribe link
- [ ] You have a legitimate basis for contact (lead opted in, or you're doing B2B outreach under CAN-SPAM/GDPR legitimate interest)
- [ ] Unsubscribes are honored within 10 business days (CAN-SPAM) or immediately (GDPR)
- [ ] Your company name and physical address appear in the footer
- [ ] Domain has valid SPF, DKIM, and DMARC DNS records
- [ ] You're not using misleading subject lines

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score leads 1–100 based on email engagement before routing them to a rep
- **Deal Stage Trigger Automations** — Trigger specific actions when deals advance to "Proposal" or "Negotiation"
- **Meeting No-Show Re-engagement** — Detect when a booked meeting isn't attended and trigger a recovery sequence
- **CRM Data Quality Alerts** — Flag contacts with missing email/phone before they enter a sequence

---

*Built with n8n | Last updated: 2026-05-10*
