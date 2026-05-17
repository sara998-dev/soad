# Automated Sales Follow-up Email Sequences with n8n
# أتمتة سلاسل رسائل المتابعة للمبيعات باستخدام n8n

**Date:** 2026-05-17  
**Category:** Lead Nurturing | رعاية العملاء المحتملين  
**Difficulty:** Intermediate–Advanced | متوسط–متقدم

---

## The Problem | المشكلة

### English
Most leads don't convert on first contact. Research consistently shows it takes 5–8 touchpoints before a prospect engages. Yet most sales reps give up after one or two attempts because manually tracking who needs a follow-up — and when — is mentally exhausting. Leads fall through the cracks, deals die in silence, and revenue is left on the table.

Building and maintaining email sequences inside expensive sales engagement tools (Outreach, Salesloft, Apollo) costs hundreds of dollars per seat per month. For teams on a budget, or those who want full control over their sequence logic, n8n offers a powerful, free alternative.

### العربية
معظم العملاء المحتملين لا يتحولون إلى عملاء فعليين عند أول تواصل. تُظهر الأبحاث باستمرار أن الأمر يتطلب من 5 إلى 8 نقاط تواصل قبل أن يتفاعل العميل المحتمل. ومع ذلك، يستسلم معظم مندوبي المبيعات بعد محاولة أو محاولتين، لأن تتبع من يحتاج إلى متابعة — ومتى — أمر مرهق ذهنياً. يضيع العملاء المحتملون في الفراغ، وتموت الصفقات في صمت، ويُهدر الإيراد.

بناء سلاسل بريد إلكتروني والحفاظ عليها داخل أدوات المشاركة المبيعاتية المكلفة (Outreach وSalesloft وApollo) يكلف مئات الدولارات لكل مستخدم شهرياً. بالنسبة للفرق ذات الميزانية المحدودة، أو تلك التي تريد السيطرة الكاملة على منطق سلاسلها، يقدم n8n بديلاً قوياً ومجانياً.

---

## The Solution | الحل

### English
Build an n8n workflow that triggers a **multi-step, time-delayed email sequence** the moment a new lead is assigned or a deal is created. The sequence automatically **stops** when any of these conditions are met:
- The prospect replies to any email
- The deal stage advances in the CRM (e.g., moves to "Meeting Booked")
- The rep manually marks the lead as "do not contact"
- The maximum number of steps is reached

Each step logs activity to the CRM and notifies the rep of every reply via Slack.

### العربية
قم ببناء سير عمل n8n يُشغِّل **سلسلة بريد إلكتروني متعددة الخطوات ومؤخرة زمنياً** فور تعيين عميل محتمل جديد أو إنشاء صفقة. تتوقف السلسلة تلقائياً عند تحقق أي من هذه الشروط:
- يرد العميل المحتمل على أي بريد إلكتروني
- ينتقل مرحلة الصفقة في CRM (مثلاً، ينتقل إلى "تم حجز اجتماع")
- يُحدد المندوب يدوياً أن العميل "لا يُتصل به"
- يتم الوصول إلى الحد الأقصى لعدد الخطوات

تسجّل كل خطوة النشاط في CRM وتُخطر المندوب بكل رد عبر Slack.

---

## Workflow Architecture | هيكل سير العمل

```
[Trigger: Deal Created / Lead Assigned]
          ↓
  [Check: Already in Sequence?]
          ↓ No
  [Enroll: Set Sequence State]
          ↓
  ┌───────────────────────────────────────────────┐
  │            SEQUENCE LOOP (Sub-Workflow)        │
  │                                               │
  │  Step 1: Send Email Day 0  →  Wait 2 days     │
  │          ↓                                    │
  │  [Check Stop Conditions]                      │
  │          ↓ Continue                           │
  │  Step 2: Send Email Day 2  →  Wait 3 days     │
  │          ↓                                    │
  │  [Check Stop Conditions]                      │
  │          ↓ Continue                           │
  │  Step 3: Send Email Day 5  →  Wait 4 days     │
  │          ↓                                    │
  │  [Check Stop Conditions]                      │
  │          ↓ Continue                           │
  │  Step 4: Break-up Email Day 9                 │
  │          ↓                                    │
  │  [Mark Sequence Complete]                     │
  └───────────────────────────────────────────────┘
          ↓
  [Log Final Status to CRM + Google Sheets]

─── Parallel Branch ──────────────────────────────
  [Gmail / IMAP Watch Trigger]
          ↓
  [Detect Reply to Sequence Email]
          ↓
  [Stop Sequence + Notify Rep on Slack]
  [Create CRM Task: Follow Up Manually]
```

---

## Node-by-Node Setup | إعداد كل عقدة

---

### Node 1 — Entry Trigger

**English:**  
Use whichever trigger matches your CRM. The goal is to fire when a lead becomes "ready to be nurtured."

| CRM / Source | Trigger Node | Event |
|---|---|---|
| HubSpot | **HubSpot Trigger** | `deal.creation` or `contact.creation` |
| Pipedrive | **Pipedrive Trigger** | `deal.added` |
| Salesforce | **Salesforce Trigger** | `Lead: Created` |
| Google Sheets | **Google Sheets Trigger** | New row added |
| Manual / Other | **Webhook** POST | Custom payload |

**العربية:**  
استخدم أي محفز يناسب نظام CRM لديك. الهدف هو إطلاق سير العمل عندما يصبح العميل المحتمل "جاهزاً للرعاية" — سواء عند إنشاء الصفقة أو تعيين العميل المحتمل لمندوب.

**Tip:** Add a filter condition right after the trigger to only proceed when the deal stage equals your "New" stage, preventing re-enrollment of existing deals that get edited.

---

### Node 2 — Check: Already Enrolled? (HTTP Request or CRM Lookup)

**English:**  
Before enrolling, check your CRM or a Google Sheet to see if this contact already has an active sequence. This prevents duplicate sequences.

For **HubSpot**, use the **HubSpot** node:
- Resource: `Contact`
- Operation: `Get`
- Filter: by email
- Check property: `sequence_status` (custom property you create)

Add an **IF** node after:
```
{{ $json.properties.sequence_status.value === 'active' }}
→ True:  Stop (do nothing)
→ False: Continue to enrollment
```

**العربية:**  
قبل التسجيل في السلسلة، تحقق من CRM أو جدول Google Sheets لمعرفة ما إذا كان هذا الاتصال لديه بالفعل سلسلة نشطة. هذا يمنع تكرار السلاسل للعميل المحتمل نفسه.

---

### Node 3 — Enroll: Set Sequence State (Set Node)

**English:**  
Use a **Set** node to create a normalized "envelope" object that travels through the entire sequence:

```json
{
  "contact_email":   "{{ $json.email ?? $json.properties.email.value }}",
  "contact_name":    "{{ $json.firstname ?? $json.name }}",
  "company_name":    "{{ $json.company ?? $json.properties.company.value }}",
  "rep_name":        "{{ $json.rep_name ?? 'the team' }}",
  "rep_email":       "{{ $json.rep_email }}",
  "crm_contact_id":  "{{ $json.id ?? $json.vid }}",
  "deal_id":         "{{ $json.deal_id ?? $json.hs_object_id }}",
  "sequence_id":     "{{ $now.toISO() }}-{{ $json.id }}",
  "enrolled_at":     "{{ $now.toISO() }}",
  "current_step":    0,
  "sequence_status": "active"
}
```

Then immediately update the CRM contact with `sequence_status = active` and `sequence_id` so the stop-condition check (Node 2) works on re-entry.

**العربية:**  
استخدم عقدة **Set** لإنشاء كائن "مغلف" موحد يتنقل عبر السلسلة بأكملها. يتضمن هذا الكائن بريد الاتصال، اسمه، معرّف CRM، ومعرّف فريد للسلسلة (`sequence_id`). هذا المعرّف الفريد سيُستخدم لاحقاً للكشف عن الردود ووقف السلسلة.

---

### Node 4 — Step 1: Send Day-0 Email

**English:**  
Use the **Gmail** node (or **SMTP** / **SendGrid** / **Mailgun** for higher volume):

- **Node:** Gmail
- **Operation:** Send Email
- **From Name:** `{{ $json.rep_name }}`
- **To:** `{{ $json.contact_email }}`
- **Subject:** `Quick question about {{ $json.company_name }}`
- **Reply-To:** `{{ $json.rep_email }}`
- **Body (HTML):**

```html
Hi {{ $json.contact_name.split(' ')[0] }},

I noticed {{ $json.company_name }} is [insert relevant observation about their business or industry].

I work with similar companies to help them [specific value prop in one sentence]. Thought it might be relevant.

Worth a quick 15-minute call this week?

[Calendar link]

Best,
{{ $json.rep_name }}
```

**Critical:** Add a custom header to every email so you can detect replies later:

In the Gmail node, under **Additional Fields → Headers**, add:
```
X-Sequence-ID: {{ $json.sequence_id }}
X-Step: 1
```

**العربية:**  
استخدم عقدة **Gmail** لإرسال البريد الإلكتروني الأول. اجعل الرسالة شخصية وقصيرة — جملة أو جملتان حول ملاحظة ذات صلة بشركتهم، ثم اقتراح واضح للخطوة التالية.

**نقطة حرجة:** أضف رأس HTTP مخصص (`X-Sequence-ID`) لكل بريد إلكتروني. هذا الرأس هو ما يتيح لنا لاحقاً الكشف عن الردود ومطابقتها بالسلسلة الصحيحة تلقائياً.

---

### Node 5 — Log Step 1 to CRM

**English:**  
After each sent email, log the activity in your CRM:

**HubSpot** — Use the **HubSpot** node:
- Resource: `Engagement`
- Operation: `Create`
- Type: `EMAIL`
- Contact IDs: `{{ $json.crm_contact_id }}`
- Subject: `Sequence Step 1 sent`
- Body: paste the email body for reference

**Alternative (any CRM):** Use **HTTP Request** to POST to the CRM's activity API.

Also append a row to a **Google Sheet** log:

| Column | Value |
|---|---|
| Timestamp | `{{ $now.toISO() }}` |
| Sequence ID | `{{ $json.sequence_id }}` |
| Contact | `{{ $json.contact_email }}` |
| Step | `1` |
| Action | `Email Sent` |
| Subject | `Quick question about {{ $json.company_name }}` |

**العربية:**  
بعد كل بريد إلكتروني مُرسَل، سجّل النشاط في CRM وفي Google Sheets. هذا يمنح المندوب رؤية كاملة لما أُرسل ومتى، دون الحاجة للتحقق من صندوق البريد. كما يوفر بيانات قيمة للتقارير لاحقاً.

---

### Node 6 — Wait Node (Delay Between Steps)

**English:**  
Use the **Wait** node — n8n's built-in delay mechanism that **pauses the execution without holding up a worker**:

- **Node:** Wait
- **Resume:** `After time interval`
- **Wait Amount:** `2`
- **Wait Unit:** `Days`

This is the key advantage over cron-based approaches: the workflow literally pauses and resumes, meaning no polling loops and no wasted resources.

**العربية:**  
استخدم عقدة **Wait** — آلية التأخير المدمجة في n8n التي **تُوقف التنفيذ مؤقتاً دون استهلاك موارد الخادم**. يتوقف سير العمل حرفياً لمدة يومين ثم يستأنف من حيث توقف. هذا أفضل بكثير من حلقات الاستطلاع (polling loops) لأنه لا يستهلك ذاكرة أو وحدة معالجة.

**Important:** Make sure the n8n instance has **Execution Saving** configured properly (in `Settings → Workflow Settings → Save Execution Progress`). This ensures the paused state survives server restarts.

---

### Node 7 — Check Stop Conditions (IF Node)

**English:**  
Before sending each follow-up, check whether the sequence should continue. This is the gatekeeper between every Wait node and every Send node.

**Use an IF node** with these conditions (use `OR` logic — stop if ANY is true):

**Condition A — Replied:** Look up the Google Sheet log and check if an entry exists with `action = Reply Received` and the same `sequence_id`.
```
{{ $json.reply_received === true }}
```

**Condition B — Deal Advanced:** Query the CRM for the current deal stage.
```
{{ ['Meeting Booked','Demo Scheduled','Proposal Sent'].includes($json.current_deal_stage) }}
```

**Condition C — Manual Stop:** Check for a custom CRM property.
```
{{ $json.do_not_contact === true || $json.sequence_status === 'stopped' }}
```

**If any condition is TRUE → route to a "Stop Sequence" Set node** that:
1. Updates the CRM: `sequence_status = stopped`
2. Appends to the Google Sheet log: `Action = Sequence Stopped, Reason = [reason]`
3. Ends the workflow

**If all FALSE → proceed to next Send node.**

**العربية:**  
قبل كل بريد إلكتروني للمتابعة، تحقق مما إذا كانت السلسلة يجب أن تستمر. هذه العقدة هي الحارس بين كل عقدة Wait وكل عقدة إرسال. إذا رد العميل المحتمل، أو تقدمت مرحلة الصفقة، أو وضع المندوب علامة "لا تتصل" — أوقف السلسلة على الفور وسجّل السبب.

---

### Node 8 — Step 2: Send Day-2 Email (Value-Add)

**English:**  
The second email should deliver value — a resource, case study, or insight — rather than just following up for its own sake:

- **Subject:** `Resource for {{ $json.company_name }}`
- **Body:**

```html
Hi {{ $json.contact_name.split(' ')[0] }},

Following up on my last note.

I put together a [short case study / checklist / template] on how [similar company] achieved [specific result]. Given what you're working on at {{ $json.company_name }}, thought this might be useful.

[Link to resource]

Happy to walk you through it on a call if helpful.

{{ $json.rep_name }}
```

**العربية:**  
البريد الإلكتروني الثاني يجب أن يقدم قيمة — مورد أو دراسة حالة أو رؤية — بدلاً من مجرد المتابعة لأجل المتابعة. العملاء المحتملون يقدّرون المحتوى ذا الصلة، ويزيد هذا من معدلات الرد بشكل ملحوظ.

---

### Node 9 — Step 3: Send Day-5 Email (Social Proof)

**English:**  

- **Subject:** `How [Customer Name] solved this`
- **Body:**

```html
Hi {{ $json.contact_name.split(' ')[0] }},

Quick note — [Customer Name], who faced a similar challenge at a company like {{ $json.company_name }}, managed to [result] in [timeframe] using our approach.

Here's their story: [link]

If this resonates, I'd love to show you how we could do the same for your team.

{{ $json.rep_name }}
```

**العربية:**  
البريد الإلكتروني الثالث يستخدم الدليل الاجتماعي — قصة نجاح عميل مشابه. هذا النوع من الرسائل يُحقق عادةً أعلى معدلات الرد في السلسلة لأنه يُظهر النتائج الملموسة بدلاً من الوعود المجردة.

---

### Node 10 — Step 4: Break-up Email (Day 9)

**English:**  
The final email uses a well-known "break-up" framing that paradoxically drives high reply rates because it creates FOMO and removes pressure:

- **Subject:** `Closing the loop`
- **Body:**

```html
Hi {{ $json.contact_name.split(' ')[0] }},

I don't want to keep cluttering your inbox, so this will be my last note for now.

If the timing isn't right, no hard feelings — I'll check back in a few months.

But if [pain point] is still on your radar and you'd like to explore it, I'm just a reply away.

Either way, best of luck with everything at {{ $json.company_name }}.

{{ $json.rep_name }}
```

**العربية:**  
البريد الإلكتروني الأخير يستخدم صياغة "إغلاق الملف" المعروفة التي تحقق بشكل متناقض معدلات رد عالية لأنها تخلق شعوراً بالخسارة الوشيكة وتزيل الضغط في آنٍ معاً. كثير من العملاء المحتملين يردون على هذا البريد أكثر من أي بريد آخر في السلسلة.

---

### Node 11 — Mark Sequence Complete

**English:**  
After the break-up email, update all systems:

1. **CRM Update** — Set `sequence_status = completed`, `sequence_completed_at = now`
2. **Google Sheets** — Append: `Action = Sequence Completed`
3. **Slack Notification to Rep:**

```
📋 Sequence completed for {{ $json.contact_name }} ({{ $json.company_name }})
4 emails sent over 9 days — no reply received.
Suggested next action: Add to long-term nurture list or schedule a LinkedIn touch.
[View contact in CRM](link)
```

**العربية:**  
بعد بريد الإغلاق، حدّث جميع الأنظمة: CRM وGoogle Sheets وأرسل إشعاراً للمندوب على Slack يلخص نتيجة السلسلة ويقترح الخطوة التالية. هذا يمنع العميل المحتمل من الضياع بعد انتهاء السلسلة.

---

## Reply Detection Workflow (Separate Workflow) | سير عمل الكشف عن الردود (سير عمل منفصل)

**English:**  
This runs as a **second n8n workflow** that monitors the inbox and stops sequences when a reply comes in.

### Setup:

**Node 1 — Gmail Trigger:**
- Trigger: `Message Received`
- Filter: `Has reply header` OR `Subject starts with Re:`

**Node 2 — Extract Sequence ID (Code Node):**
```javascript
// Parse the In-Reply-To header or X-Sequence-ID from the email headers
const headers = items[0].json.payload.headers;
const seqHeader = headers.find(h => h.name === 'X-Sequence-ID');
const sequenceId = seqHeader ? seqHeader.value : null;

return [{
  json: {
    ...items[0].json,
    detected_sequence_id: sequenceId,
    reply_from: items[0].json.from,
    reply_subject: items[0].json.subject,
    reply_snippet: items[0].json.snippet
  }
}];
```

**Node 3 — IF: Is this a sequence reply?**
```
{{ $json.detected_sequence_id !== null }}
```

**Node 4 — Update Google Sheets log:**
- Find the row matching `sequence_id = detected_sequence_id`
- Append: `Action = Reply Received, Timestamp = now`

**Node 5 — Update CRM:**
- Set `sequence_status = replied`
- Log a "Reply received" email activity

**Node 6 — Slack DM to Rep:**
```
🔔 Reply received from {{ $json.reply_from }}!

*Subject:* {{ $json.reply_subject }}
*Preview:* {{ $json.reply_snippet }}

[Open in Gmail](link) | [View in CRM](link)

⚡ Respond now while interest is hot!
```

**العربية:**  
سير العمل الثاني يعمل بشكل مستمر كمراقب للبريد الإلكتروني. عندما يصل رد من عميل محتمل:
1. يستخرج معرّف السلسلة من رأس البريد الإلكتروني
2. يُحدّث Google Sheets لتسجيل الرد
3. يُحدّث CRM بحالة السلسلة
4. يُرسل إشعاراً فورياً للمندوب على Slack مع معاينة الرد

هذا يضمن أن المندوب يتجاوب بسرعة بينما لا يزال العميل المحتمل في حالة تفاعل.

---

## Email Templates Summary | ملخص قوالب البريد الإلكتروني

| Step | Day | Focus | Target Open Rate |
|---|---|---|---|
| Step 1 | 0 | Introduction + ask | 40–55% |
| Step 2 | 2 | Value / resource | 35–45% |
| Step 3 | 5 | Social proof | 30–40% |
| Step 4 | 9 | Break-up | 45–60% |

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Sales Follow-up Email Sequence",
  "nodes": [
    { "name": "Deal Created Trigger",     "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Check: Already Enrolled",  "type": "n8n-nodes-base.hubspot" },
    { "name": "IF: Skip if Active",       "type": "n8n-nodes-base.if" },
    { "name": "Set Sequence Envelope",    "type": "n8n-nodes-base.set" },
    { "name": "Enroll in CRM",            "type": "n8n-nodes-base.hubspot" },
    { "name": "Send Step 1 Email",        "type": "n8n-nodes-base.gmail" },
    { "name": "Log Step 1",               "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 2 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Stop Conditions",    "type": "n8n-nodes-base.if" },
    { "name": "Send Step 2 Email",        "type": "n8n-nodes-base.gmail" },
    { "name": "Log Step 2",               "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 3 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Stop Conditions 2",  "type": "n8n-nodes-base.if" },
    { "name": "Send Step 3 Email",        "type": "n8n-nodes-base.gmail" },
    { "name": "Log Step 3",               "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 4 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Stop Conditions 3",  "type": "n8n-nodes-base.if" },
    { "name": "Send Step 4 Break-up",     "type": "n8n-nodes-base.gmail" },
    { "name": "Mark Complete in CRM",     "type": "n8n-nodes-base.hubspot" },
    { "name": "Log Completion",           "type": "n8n-nodes-base.googleSheets" },
    { "name": "Slack: Sequence Complete", "type": "n8n-nodes-base.slack" }
  ]
}
```

**Reply Detection Workflow:**
```json
{
  "name": "Reply Detection - Stop Sequences",
  "nodes": [
    { "name": "Gmail Watch Trigger",      "type": "n8n-nodes-base.gmailTrigger" },
    { "name": "Extract Sequence ID",      "type": "n8n-nodes-base.code" },
    { "name": "IF: Is Sequence Reply",    "type": "n8n-nodes-base.if" },
    { "name": "Update Sheets: Reply",     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Update CRM: Replied",      "type": "n8n-nodes-base.hubspot" },
    { "name": "Slack DM to Rep",          "type": "n8n-nodes-base.slack" }
  ]
}
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Use plain-text emails, not HTML.** Sequences with heavy HTML look like marketing blasts. Plain text with a name personalization converts far better — it looks like a real email from a real person.

2. **Vary send times.** Don't always send at the same time. Use a **Code** node before each Gmail node to randomize the send time slightly:
   ```javascript
   // Add 0-90 minute jitter to avoid spam filters pattern-matching exact send times
   const jitter = Math.floor(Math.random() * 90);
   // Then use a Wait node for `jitter` minutes before sending
   return [{ json: { ...items[0].json, jitter_minutes: jitter } }];
   ```

3. **Respect business hours.** Add a check before each send: if the current hour is outside 8 AM–6 PM in the prospect's timezone, wait until the next business morning.

4. **A/B test subjects.** Use a **Code** node with `Math.random() < 0.5` to split contacts between two subject lines and log which variant was used. After 100 sends, compare reply rates.

5. **Don't send on weekends.** Before each send, check `new Date().getDay()` — if it's 0 (Sunday) or 6 (Saturday), use a **Wait** node to delay until Monday 9 AM.

6. **Throttle for high volume.** If you're enrolling many contacts simultaneously, use n8n's **Rate Limit** setting on the workflow to avoid hitting Gmail's sending limits (500/day for free Gmail, 2000/day for Workspace).

7. **Build a re-engagement branch.** After the sequence completes with no reply, automatically add the contact to a "90-day re-engagement" list in your CRM with a scheduled touchpoint for later.

8. **Monitor deliverability.** Connect your sending domain's Google Postmaster Tools or MXroute spam reports to a **Schedule** node that alerts you if your domain reputation drops.

### العربية

1. **استخدم رسائل نص عادي، ليس HTML.** السلاسل ذات HTML الثقيل تبدو كرسائل تسويقية جماعية. النص العادي مع تخصيص الاسم يُحوِّل بشكل أفضل بكثير — يبدو كبريد إلكتروني حقيقي من شخص حقيقي.

2. **تنويع أوقات الإرسال.** لا ترسل دائماً في نفس الوقت. استخدم عقدة **Code** قبل كل عقدة Gmail لإضافة تذبذب عشوائي بسيط لتجنب نماذج مرشحات البريد العشوائي.

3. **احترم ساعات العمل.** أضف فحصاً قبل كل إرسال: إذا كانت الساعة الحالية خارج 8 صباحاً - 6 مساءً بالتوقيت المحلي للعميل المحتمل، انتظر حتى صباح يوم العمل التالي.

4. **اختبر A/B للعناوين.** استخدم عقدة **Code** مع `Math.random()` لتقسيم جهات الاتصال بين خطين مختلفين للموضوع وسجّل أيهما استُخدم. بعد 100 إرسال، قارن معدلات الرد.

5. **لا ترسل في عطلات نهاية الأسبوع.** قبل كل إرسال، تحقق من `new Date().getDay()` — إذا كان 0 (الأحد) أو 6 (السبت)، استخدم عقدة **Wait** للتأخير حتى الاثنين الساعة 9 صباحاً.

6. **تحكم في الحجم العالي.** إذا كنت تسجّل جهات اتصال كثيرة في وقت واحد، استخدم إعداد **Rate Limit** في n8n لتجنب الوصول إلى حدود الإرسال في Gmail.

7. **ابنِ فرع إعادة التفاعل.** بعد اكتمال السلسلة بدون رد، أضف تلقائياً جهة الاتصال إلى قائمة "إعادة التفاعل بعد 90 يوماً" في CRM.

8. **راقب قابلية التسليم.** ربط أدوات Google Postmaster لنطاق الإرسال بعقدة **Schedule** تُنبّهك إذا انخفضت سمعة نطاقك.

---

## Expected Results | النتائج المتوقعة

| Metric | Manual Follow-up | Automated Sequence |
|---|---|---|
| % of leads who receive 4+ touchpoints | ~15% | 100% |
| Average time-to-first-email | 4–24 hours | < 2 minutes |
| Rep time spent per sequence | 30–45 min | 0 min (after setup) |
| Reply rate (4-step sequence) | 3–5% (1 email) | 12–22% (full sequence) |
| Leads falling through the cracks | High | Near zero |
| Sequence consistency across reps | Very low | 100% |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score and prioritize which leads enter the sequence first
- **Meeting Booked Automation** — When a prospect books a call, auto-send a prep email and create CRM tasks
- **Deal Stage Triggers** — When a deal moves stages, trigger a new context-appropriate sequence
- **Win/Loss Analysis** — After a deal closes or is lost, trigger a survey and update ICP data automatically

---

*Built with n8n | Last updated: 2026-05-17*
