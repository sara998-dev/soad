# Automated Sales Follow-up Email Sequences with n8n
# تسلسلات متابعة المبيعات التلقائية عبر البريد الإلكتروني باستخدام n8n

**Date:** 2026-05-07  
**Category:** Follow-up Automation | أتمتة المتابعة  
**Difficulty:** Intermediate | متوسط

---

## The Problem | المشكلة

### English
Research consistently shows that 80% of sales require at least 5 follow-up touches, yet 44% of reps give up after just one attempt. The culprit isn't laziness — it's the cognitive load of manually tracking dozens of open threads: Who did I contact? When? Did they reply? Did I send the second email? The result: deals die in silence, revenue leaks, and reps waste mental energy on spreadsheet triage instead of selling.

### العربية
تُظهر الأبحاث باستمرار أن 80% من المبيعات تتطلب 5 نقاط تواصل على الأقل، لكن 44% من المندوبين يستسلمون بعد المحاولة الأولى فقط. المشكلة ليست الكسل — بل هي الضغط الذهني الهائل لتتبع عشرات المحادثات المفتوحة يدوياً: من تواصلت معه؟ متى؟ هل رد؟ هل أرسلت الإيميل الثاني؟ النتيجة: الصفقات تموت في صمت، والإيرادات تتسرب، والمندوبون يضيعون طاقتهم الذهنية في جداول البيانات بدلاً من البيع الفعلي.

---

## The Solution | الحل

### English
Build an n8n workflow that launches a **multi-step, time-delayed email sequence** automatically the moment a lead is assigned or a deal stage is reached. The sequence:
1. Sends a personalized first-touch email immediately
2. Waits 2 days — if no reply, sends follow-up #1
3. Waits 3 more days — if still no reply, sends follow-up #2
4. Waits 5 more days — sends a "breakup email" (last attempt)
5. **Stops automatically** the moment the prospect replies at any step
6. Updates the CRM and notifies the rep at each stage

### العربية
قم ببناء سير عمل n8n يُطلق **تسلسل إيميلات متعدد الخطوات ومتأخر زمنياً** تلقائياً فور تعيين عميل محتمل أو الوصول إلى مرحلة معينة في الصفقة. التسلسل:
1. يرسل إيميل اللمسة الأولى فوراً
2. ينتظر يومين — إذا لم يكن هناك رد، يرسل المتابعة الأولى
3. ينتظر 3 أيام أخرى — إذا لا يزال بدون رد، يرسل المتابعة الثانية
4. ينتظر 5 أيام أخرى — يرسل "إيميل الوداع" (المحاولة الأخيرة)
5. **يتوقف تلقائياً** فور رد العميل المحتمل في أي خطوة
6. يُحدّث نظام CRM ويُخطر المندوب في كل مرحلة

---

## Workflow Architecture | هيكل سير العمل

```
[Trigger: Lead Assigned / Deal Stage Changed]
          ↓
  [Build Personalization Data]
          ↓
  [Send Email #1 — First Touch]
          ↓
  [Wait 2 Days]
          ↓
  [Check: Did Prospect Reply?]
      ↙          ↘
  [Yes → Stop]  [No → Send Email #2]
                    ↓
              [Wait 3 Days]
                    ↓
         [Check: Did Prospect Reply?]
             ↙          ↘
         [Yes → Stop]  [No → Send Email #3]
                           ↓
                     [Wait 5 Days]
                           ↓
              [Check: Did Prospect Reply?]
                  ↙          ↘
              [Yes → Stop]  [No → Send Breakup Email]
                                    ↓
                          [Mark as Unresponsive in CRM]
                                    ↓
                          [Notify Rep + Log to Sheet]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger

**English:** Choose the trigger that fits your process:

| Scenario | Trigger Node |
|---|---|
| Lead just assigned in HubSpot | **HubSpot Trigger** → event: `contact.propertyChange` on `hubspot_owner_id` |
| Deal moves to "Contacted" stage | **HubSpot Trigger** → event: `deal.propertyChange` on `dealstage` |
| Rep clicks "Start Sequence" in Slack | **Slack Trigger** → listen for slash command `/start-sequence` |
| Row added to Google Sheet | **Google Sheets Trigger** → on new row in `Active Leads` sheet |
| Webhook from any CRM | **Webhook** (POST) — generic endpoint |

**العربية:** اختر المحفز المناسب لعمليتك. الخيار الأكثر شيوعاً هو **HubSpot Trigger** مع `contact.propertyChange` على حقل `hubspot_owner_id` — أي عند تعيين العميل المحتمل لمندوب، يبدأ التسلسل فوراً.

**Important:** Add a filter early on to ensure the sequence only starts for leads with a valid email address and that don't already have an active sequence running.

---

### Node 2 — Fetch Personalization Data (HTTP Request / CRM Node)

**English:** Pull full lead and company data to personalize every email. Combine data from your CRM and enrichment tools:

- Node: **HubSpot** (or Pipedrive / Salesforce)
- Operation: `Contact: Get`
- Fields to retrieve: `firstname`, `lastname`, `company`, `jobtitle`, `industry`, `city`, `recent_conversion_page`, `hs_lead_status`

Then use a **Set** node to build clean personalization variables:

```json
{
  "first_name":    "{{ $json.properties.firstname.value }}",
  "last_name":     "{{ $json.properties.lastname.value }}",
  "company":       "{{ $json.properties.company.value }}",
  "job_title":     "{{ $json.properties.jobtitle.value ?? 'your team' }}",
  "industry":      "{{ $json.properties.industry.value ?? 'your industry' }}",
  "rep_name":      "{{ $json.properties.hubspot_owner.firstName }}",
  "rep_email":     "{{ $json.properties.hubspot_owner.email }}",
  "contact_id":    "{{ $json.vid }}"
}
```

**العربية:** اجلب بيانات العميل المحتمل الكاملة من CRM لتخصيص كل إيميل. استخدم عقدة **Set** لبناء متغيرات التخصيص النظيفة التي ستُستخدم في قوالب الإيميلات. `job_title` لها قيمة افتراضية `'your team'` لتجنب الإيميلات الفارغة إذا لم يكن الحقل ممتلئاً.

---

### Node 3 — Send Email #1 (First Touch)

**English:** Use the **Gmail**, **Outlook 365**, or **SMTP** node. This email should feel human — short, direct, no attachments:

- Node: **Gmail**
- Operation: `Send Email`
- To: `{{ $json.first_name }}` `<{{ $json.lead_email }}>`
- Reply-To: `{{ $json.rep_email }}`
- Subject: `Quick question about {{ $json.company }}`
- Body (plain text format):

```
Hi {{ $json.first_name }},

I noticed {{ $json.company }} is in the {{ $json.industry }} space — 
we've helped similar companies cut their sales cycle by 30% using 
[your value prop in one sentence].

Worth a 15-minute call this week to see if it's relevant?

[Calendly link]

{{ $json.rep_name }}
```

**العربية:** الإيميل الأول يجب أن يبدو بشرياً وطبيعياً — قصير، مباشر، بدون مرفقات. استخدم اسم الشركة والصناعة للتخصيص. أضف رابط Calendly مباشراً لتسهيل حجز الموعد.

**Tip:** Use `Reply-To` set to the rep's email so replies go to the rep's inbox, not n8n. This is critical for the reply-detection logic later.

**نصيحة:** اضبط `Reply-To` على بريد المندوب حتى تذهب الردود إلى صندوق بريده مباشرةً، وليس إلى n8n. هذا ضروري لمنطق اكتشاف الردود لاحقاً.

---

### Node 4 — Log Sequence Start + Update CRM

**English:** Before starting the wait, immediately update the CRM to flag that this lead is in an active sequence:

- Node: **HubSpot**
- Operation: `Contact: Update`
- Properties:
  - `sequence_status` → `active`
  - `sequence_step` → `1`
  - `sequence_started_at` → `{{ new Date().toISOString() }}`

Also append a row to your tracking Google Sheet:

| Column | Value |
|---|---|
| Contact ID | `{{ $json.contact_id }}` |
| Email | `{{ $json.lead_email }}` |
| Name | `{{ $json.first_name }} {{ $json.last_name }}` |
| Company | `{{ $json.company }}` |
| Sequence Started | `{{ new Date().toISOString() }}` |
| Current Step | `1` |
| Status | `active` |

**العربية:** فور إرسال الإيميل الأول، حدّث CRM لتعليم العميل المحتمل بأنه في تسلسل نشط. هذا يمنع التسلسلات المتداخلة (إذا جاء نفس العميل مرة أخرى من مصدر آخر) وييسّر متابعة الحالة.

---

### Node 5 — Wait Node (2 Days)

**English:** Add a **Wait** node to pause execution:

- Node: **Wait**
- Resume: `After time interval`
- Amount: `2`
- Unit: `Days`

n8n stores the paused execution state and resumes automatically after the interval. This works even if n8n restarts, as long as the execution is saved (requires n8n with a database, not in-memory mode).

**العربية:** عقدة **Wait** توقف التنفيذ وتستأنفه تلقائياً بعد الوقت المحدد. n8n يحفظ حالة التنفيذ المتوقف في قاعدة البيانات، لذلك تعمل حتى لو أُعيد تشغيل الخادم. تأكد من أنك تستخدم n8n مع قاعدة بيانات (PostgreSQL أو SQLite) وليس في وضع In-Memory.

---

### Node 6 — Check for Reply (The Critical Gate)

**English:** This is the most important logic. After the wait, check whether the prospect replied before sending the next email. Use an **HTTP Request** to the Gmail API to search for replies:

- Node: **HTTP Request**
- Method: `GET`
- URL:
```
https://gmail.googleapis.com/gmail/v1/users/me/threads/{{ $json.gmail_thread_id }}
```
- Auth: OAuth2 (Gmail credentials)
- This returns all messages in the thread.

Then add an **IF** node:

- Condition: `{{ $json.messages.length > 1 }}`
- If TRUE (reply exists) → branch to "Stop Sequence"
- If FALSE (no reply yet) → branch to "Send Next Email"

**Alternative approach for non-Gmail setups:** Poll HubSpot's email engagement API to check if the contact has any inbound email activity since the sequence started:

```
GET https://api.hubapi.com/engagements/v1/engagements/associated/CONTACT/{{ $json.contact_id }}/paged
```
Filter for engagements of type `EMAIL` with `direction: INBOUND` after `sequence_started_at`.

**العربية:** هذه هي النقطة الأكثر أهمية في سير العمل. بعد الانتظار، نتحقق مما إذا كان العميل المحتمل قد رد قبل إرسال الإيميل التالي. إذا كان هناك رد، نوقف التسلسل فوراً. إذا لم يكن هناك رد، نكمل للخطوة التالية.

**نصيحة مهمة:** لتحديد رابط الخيط (Thread ID)، احفظ `thread_id` من استجابة Gmail عند إرسال الإيميل الأول في Node 3. ستستخدمه في كل خطوة تحقق.

---

### Node 7 — Stop Sequence Branch

**English:** When a reply is detected, run this branch:

1. **HubSpot node** → Update contact: `sequence_status = replied`, `sequence_step = replied`
2. **Google Sheets node** → Update the tracking row: Status = `replied`, Reply Date = now
3. **Slack node** → DM the rep:

```
🎉 {{ $json.first_name }} from {{ $json.company }} replied to your sequence!
Check your inbox and follow up now while they're engaged.
[View Contact in HubSpot]
```

**العربية:** عند اكتشاف رد، نُحدّث CRM، نُسجّل في Google Sheets، ونُرسل إشعاراً فورياً للمندوب على Slack. هذا يضمن أن المندوب يتحرك بسرعة بينما العميل المحتمل منخرط.

---

### Node 8 — Send Email #2 (Follow-up #1)

**English:** If no reply after 2 days, send the first follow-up. Reference the previous email naturally:

Subject: `Re: Quick question about {{ $json.company }}`

Body:
```
Hi {{ $json.first_name }},

Just bumping this up in case it got buried.

We recently helped [similar company in their industry] achieve [specific result].
I think there might be a fit for {{ $json.company }} too.

Still interested in a quick call?

[Calendly link]

{{ $json.rep_name }}
```

- Node: **Gmail** → `Send Email`
- **Critical:** Use the same `threadId` from the first email to keep emails in the same thread. Add parameter: `threadId: {{ $json.gmail_thread_id }}`

**العربية:** الإيميل الثاني يجب أن يكون في نفس الخيط (Thread) حتى يظهر كـ "Reply" في صندوق بريد العميل المحتمل وليس كإيميل منفصل. أضف `threadId` لتحقيق ذلك. المحتوى يجب أن يضيف قيمة جديدة — اذكر شركة مشابهة حققت نتيجة ملموسة.

**Update CRM:** `sequence_step = 2`

---

### Node 9 — Wait Node (3 Days) + Check Reply → Send Email #3

**English:** Repeat the same Wait → Check → Branch pattern:

- **Wait:** 3 days
- **Check:** Gmail/HubSpot reply detection (same as Node 6)
- **Email #3** if no reply:

Subject: `One more thought for {{ $json.company }}`

Body:
```
Hi {{ $json.first_name }},

I know you're busy, so I'll keep this brief.

[One-sentence industry-specific insight or stat relevant to their pain point].

This is exactly what we help {{ $json.industry }} companies tackle.
Happy to share how in a short call — does [Day] or [Day] work?

{{ $json.rep_name }}
```

**Update CRM:** `sequence_step = 3`

**العربية:** الإيميل الثالث يجب أن يقدم قيمة مختلفة — إحصائية صناعية أو رؤية تتعلق بمجال عملهم. لا تكرر نفس الرسالة. كل إيميل يجب أن يُضيف شيئاً جديداً.

---

### Node 10 — Wait Node (5 Days) + Check Reply → Breakup Email

**English:** The final wait is 5 days. If still no reply, send the breakup email:

Subject: `Should I close your file?`

Body:
```
Hi {{ $json.first_name }},

I've reached out a few times and haven't heard back — totally understand 
if the timing isn't right or this isn't relevant for {{ $json.company }}.

I'll close out my follow-ups for now. If things change down the road, 
feel free to reach out directly.

Wishing you and the team at {{ $json.company }} all the best.

{{ $json.rep_name }}
```

**Why this works:** Breakup emails have the highest reply rates of any sequence step because they trigger a fear-of-missing-out response and feel human. Many prospects reply specifically to breakup emails asking to reschedule.

**Update CRM:** `sequence_status = unresponsive`, `sequence_step = 4 (breakup sent)`

**العربية:** "إيميل الوداع" له أعلى معدل رد في أي تسلسل لأنه يُحفّز مشاعر الندم وفوات الفرصة، ويبدو بشرياً تماماً. كثير من العملاء المحتملين يردون تحديداً على هذا الإيميل طالبين إعادة الجدولة. بعد إرساله، علّم العميل المحتمل كـ `unresponsive` في CRM.

---

### Node 11 — Final Cleanup + Manager Report

**English:** After the breakup email (or after any stop), run this cleanup branch:

1. **Google Sheets** → Update row: `Status = unresponsive`, `Sequence Ended = [timestamp]`, `Total Emails Sent = 4`
2. **Slack** → Post to `#sales-manager` channel:

```
📊 Sequence Complete — No Response
Contact: {{ $json.first_name }} {{ $json.last_name }} ({{ $json.company }})
Rep: {{ $json.rep_name }}
Emails sent: 4 over 10 days
Status: Unresponsive — consider re-engaging in 3 months
```

**العربية:** بعد اكتمال التسلسل (سواء برد أو بعدم الاستجابة)، سجّل النتيجة النهائية في Google Sheets وأرسل ملخصاً لقناة المدير على Slack. هذا يوفر بيانات قيّمة لتحسين التسلسل بمرور الوقت.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Automated Follow-up Email Sequence",
  "nodes": [
    { "name": "Trigger (HubSpot / Webhook)",    "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Get Lead Data from CRM",          "type": "n8n-nodes-base.hubspot" },
    { "name": "Build Personalization Variables", "type": "n8n-nodes-base.set" },
    { "name": "Send Email #1 — First Touch",     "type": "n8n-nodes-base.gmail" },
    { "name": "Update CRM — Sequence Started",   "type": "n8n-nodes-base.hubspot" },
    { "name": "Log to Google Sheets",            "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 2 Days",                     "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply #1 (Gmail API)",      "type": "n8n-nodes-base.httpRequest" },
    { "name": "Has Reply? (IF)",                 "type": "n8n-nodes-base.if" },
    { "name": "STOP — Update CRM (Replied)",     "type": "n8n-nodes-base.hubspot" },
    { "name": "Notify Rep — Reply Detected",     "type": "n8n-nodes-base.slack" },
    { "name": "Send Email #2 — Follow-up 1",     "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 3 Days",                     "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply #2 (Gmail API)",      "type": "n8n-nodes-base.httpRequest" },
    { "name": "Has Reply? (IF)",                 "type": "n8n-nodes-base.if" },
    { "name": "Send Email #3 — Follow-up 2",     "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 5 Days",                     "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply #3 (Gmail API)",      "type": "n8n-nodes-base.httpRequest" },
    { "name": "Has Reply? (IF)",                 "type": "n8n-nodes-base.if" },
    { "name": "Send Breakup Email #4",           "type": "n8n-nodes-base.gmail" },
    { "name": "Update CRM — Unresponsive",       "type": "n8n-nodes-base.hubspot" },
    { "name": "Final Log to Google Sheets",      "type": "n8n-nodes-base.googleSheets" },
    { "name": "Manager Slack Summary",           "type": "n8n-nodes-base.slack" }
  ]
}
```

---

## Handling Edge Cases | معالجة الحالات الطرفية

### English

**1. Prospect books a meeting (but doesn't reply by email)**  
Connect a **Calendly Trigger** or **HubSpot Meeting Trigger** as a parallel watchdog workflow. If a meeting is booked for the contact, that workflow sets `sequence_status = meeting_booked` in HubSpot. Before each email send, add an **IF** node that checks this flag — if set, skip the email.

**2. Lead unsubscribes**  
Always include a one-click unsubscribe link in every email. In Gmail/SMTP, add the `List-Unsubscribe` header. When triggered, use a webhook to set `sequence_status = unsubscribed` and immediately halt the workflow execution via a **Stop and Error** node.

**3. Multiple people from the same company**  
Add a deduplication check using an HTTP Request to your CRM: search for existing active sequences at the same company domain. If another contact is already in a sequence, delay the start by 5 days to avoid overwhelming the prospect's company.

**4. Out-of-office auto-replies**  
Check the Gmail API thread for messages with subject lines containing "out of office" or "away". If detected, extend the wait timer by an extra 5 days automatically using a **Code** node.

### العربية

**1. العميل المحتمل يحجز اجتماعاً (لكن لا يرد بإيميل)**  
أنشئ سير عمل موازٍ يستمع لـ Calendly أو HubSpot Meetings. إذا حُجز اجتماع، يضع `sequence_status = meeting_booked` في CRM. قبل كل إرسال، تحقق من هذا العلم.

**2. إلغاء الاشتراك**  
أضف دائماً رابط إلغاء اشتراك في كل إيميل. عند تفعيله، أوقف سير العمل فوراً وعلّم العميل المحتمل في CRM.

**3. أشخاص متعددون من نفس الشركة**  
تحقق من وجود تسلسل نشط لشركة العميل قبل البدء. إذا كان هناك تسلسل آخر جارٍ، أخّر البداية 5 أيام.

**4. الردود التلقائية "خارج المكتب"**  
تحقق من عنوان موضوع الإيميلات في الخيط. إذا وجدت "out of office"، مدّد وقت الانتظار 5 أيام إضافية تلقائياً.

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Never send from a shared alias.** Each sequence must come from the rep's actual email address so replies route correctly and the email feels personal.

2. **Vary send times.** Don't send all emails at 9:00 AM. Use a **Code** node to randomize the send time within a 2-hour window (e.g., 8:45–10:45 AM in the prospect's timezone) to avoid spam filter pattern-matching.

3. **Respect timezone.** Use the prospect's country/city from CRM to calculate their local time. Never send emails at 2 AM their time. Add an IF check: if current hour in their timezone is outside 8AM–6PM, wait until 8AM next business day.

4. **A/B test subject lines.** Use a **Code** node to randomly assign variant A or B at sequence start, log the variant, and compare open rates over time in Google Sheets.

5. **Cap the sequence.** 4 emails over 10 days is the sweet spot. More than 5 emails gets flagged as spam and damages your domain reputation.

6. **Don't automate the reply.** The sequence stops when a prospect replies — at that point, a human takes over. Never auto-respond to replies.

7. **Build a re-engagement queue.** Set a reminder in your CRM to re-add unresponsive prospects to a "cool-down" sequence in 90 days with fresh messaging.

8. **Monitor domain health.** Watch Google Postmaster Tools for spam rate spikes. If it exceeds 0.1%, pause sequences and review your list quality.

### العربية

1. **لا ترسل من عنوان مشترك.** كل تسلسل يجب أن يأتي من البريد الإلكتروني الفعلي للمندوب حتى تذهب الردود إليه مباشرةً ويبدو الإيميل شخصياً.

2. **تنويع أوقات الإرسال.** لا ترسل جميع الإيميلات في الساعة 9 صباحاً. استخدم عقدة **Code** لعشوائية وقت الإرسال ضمن نافذة ساعتين لتجنب فلاتر البريد العشوائي.

3. **احترم المنطقة الزمنية.** استخدم دولة/مدينة العميل المحتمل من CRM لحساب توقيته المحلي. لا ترسل إيميلات في الساعة 2 صباحاً بتوقيته.

4. **اختبر A/B لعناوين الموضوع.** استخدم عقدة **Code** لتعيين الإصدار أ أو ب عشوائياً عند بدء التسلسل، وقارن معدلات الفتح بمرور الوقت.

5. **حدّد عدد الإيميلات.** 4 إيميلات على مدار 10 أيام هو المعدل الأمثل. أكثر من 5 إيميلات يُصنَّف كبريد عشوائي ويضر بسمعة نطاقك.

6. **لا تؤتمت الرد.** التسلسل يتوقف عند رد العميل المحتمل — عندها يتدخل الإنسان. لا تردّ تلقائياً على الردود أبداً.

7. **ابنِ قائمة إعادة التفاعل.** اضبط تذكيراً في CRM لإضافة العملاء غير المستجيبين إلى تسلسل "فترة التبريد" بعد 90 يوماً برسائل جديدة.

8. **راقب صحة النطاق.** تابع Google Postmaster Tools لرصد ارتفاعات معدل البريد العشوائي. إذا تجاوز 0.1%، أوقف التسلسلات وراجع جودة قوائمك.

---

## Expected Results | النتائج المتوقعة

| Metric | Manual Follow-up | Automated Sequence |
|---|---|---|
| Follow-up completion rate | ~20% (reps forget) | 100% (always runs) |
| Average touches per lead | 1.2 | 4 (or until reply) |
| Reply rate (total sequence) | ~5% | 15–25% |
| Time rep spends on follow-up admin | ~2 hrs/day | ~5 min/day |
| Deals lost to "forgot to follow up" | High | Near zero |
| Avg sequence setup time per lead | 10–15 min | 0 min (automatic) |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score leads before sequencing so high-value prospects get more personalized outreach
- **Meeting Booked → Prep Package** — When a prospect books, auto-send the rep a prep dossier with company news, LinkedIn data, and previous interactions
- **Deal Stage Triggers** — Launch different sequences depending on pipeline stage (discovery vs. proposal vs. negotiation)
- **CRM Data Quality Alerts** — Flag leads with missing email or company fields before they enter any sequence

---

*Built with n8n | Last updated: 2026-05-07*
