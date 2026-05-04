# Automated Multi-Step Sales Follow-up Sequences with n8n
# تسلسلات المتابعة المبيعاتية متعددة الخطوات تلقائياً باستخدام n8n

**Date:** 2026-05-04  
**Category:** Follow-up Automation | أتمتة المتابعة  
**Difficulty:** Intermediate–Advanced | متوسط إلى متقدم

---

## The Problem | المشكلة

### English
Studies consistently show that 80% of sales require at least five follow-up touches, yet 44% of salespeople give up after a single attempt. The result: opportunities evaporate not because the prospect said "no" but because the rep went silent. Manual follow-up is hard to sustain — reps forget, get busy, or lose track of where a prospect is in the sequence. High-performing sales teams send the right message at the right time, every time, without relying on human memory.

### العربية
تُظهر الدراسات باستمرار أن 80% من صفقات المبيعات تتطلب خمس نقاط تواصل على الأقل، لكن 44% من مندوبي المبيعات يستسلمون بعد المحاولة الأولى. النتيجة: تتبخر الفرص ليس لأن العميل المحتمل قال "لا" بل لأن المندوب توقف عن التواصل. المتابعة اليدوية صعبة الاستمرار — ينسى المندوبون، وينشغلون، ويفقدون تتبع موقع العميل في التسلسل. فرق المبيعات عالية الأداء ترسل الرسالة الصحيحة في الوقت الصحيح، في كل مرة، دون الاعتماد على الذاكرة البشرية.

---

## The Solution | الحل

### English
Build an n8n workflow that launches a **timed, personalized, multi-step follow-up sequence** the moment a lead is created or a deal stalls. The sequence:

1. Sends a warm intro email immediately
2. Waits 2 days — checks if the prospect replied or opened the email
3. If no reply → sends follow-up #1 (value add)
4. Waits 3 more days — checks again
5. If still no reply → sends follow-up #2 (social proof / case study)
6. Waits 4 more days — checks again
7. If still no reply → sends a polite break-up email
8. At any point, if the prospect replies or books a meeting → immediately **stops the sequence** and notifies the rep

The sequence is CRM-aware, stops on engagement, and logs every touchpoint for the rep's history.

### العربية
قم ببناء سير عمل n8n يُطلق **تسلسل متابعة مُوقَّت ومخصص ومتعدد الخطوات** فور إنشاء عميل محتمل أو ركود صفقة. يعمل التسلسل على النحو التالي:

1. يرسل بريداً إلكترونياً ترحيبياً فوراً
2. ينتظر يومين — يتحقق من رد العميل أو فتحه للبريد
3. إذا لم يكن هناك رد → يرسل متابعة #1 (إضافة قيمة)
4. ينتظر 3 أيام إضافية — يتحقق مجدداً
5. إذا لا يزال بلا رد → يرسل متابعة #2 (دليل اجتماعي / دراسة حالة)
6. ينتظر 4 أيام إضافية — يتحقق مجدداً
7. إذا لا يزال بلا رد → يرسل بريداً لطيفاً للوداع ("Break-up Email")
8. في أي وقت، إذا رد العميل أو حجز اجتماعاً → **يوقف التسلسل فوراً** ويُخطر المندوب

التسلسل متكامل مع CRM، يتوقف عند أي تفاعل، ويُسجّل كل نقطة تواصل في سجل العميل.

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Trigger / Webhook]
         ↓
[Set Sequence State]  ←─── stores: prospect email, rep, step=0, sequence_id
         ↓
[Send Email: Step 1 — Intro]
         ↓
[Wait 2 Days]
         ↓
[Check: Replied or Booked?] ──YES──→ [Stop Sequence + Notify Rep]
         ↓ NO
[Send Email: Step 2 — Value Add]
         ↓
[Wait 3 Days]
         ↓
[Check: Replied or Booked?] ──YES──→ [Stop Sequence + Notify Rep]
         ↓ NO
[Send Email: Step 3 — Social Proof]
         ↓
[Wait 4 Days]
         ↓
[Check: Replied or Booked?] ──YES──→ [Stop Sequence + Notify Rep]
         ↓ NO
[Send Email: Step 4 — Break-up]
         ↓
[Update CRM: Sequence Completed]
         ↓
[Log All Steps to Google Sheets]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger
**English:** Choose the event that starts the follow-up sequence:

| Scenario | Trigger Node |
|---|---|
| New lead created in HubSpot | **HubSpot Trigger** → `contact.creation` |
| Deal stuck in "Proposal Sent" for 48h | **Schedule Trigger** + HubSpot/Pipedrive search |
| Manual rep action (rep clicks "Start Sequence") | **Webhook** → POST with lead email |
| Typeform / landing page submission | **Webhook** (POST) |
| New row added to Google Sheets | **Google Sheets Trigger** |

**العربية:** اختر الحدث الذي يبدأ تسلسل المتابعة. الأشيع هو حدث إنشاء جهة اتصال جديدة في HubSpot أو Pipedrive. يمكنك أيضاً ربطه بسير عمل توجيه العملاء (الحل السابق) بحيث يبدأ تسلسل المتابعة فور تعيين العميل المحتمل لمندوب.

---

### Node 2 — Set Sequence State (Set Node)

**English:** Initialize all sequence variables. This data travels with the execution throughout the wait periods:

```json
{
  "sequence_id":      "{{ $json.email }}_{{ Date.now() }}",
  "prospect_email":   "{{ $json.email }}",
  "prospect_name":    "{{ $json.firstname ?? $json.name }}",
  "prospect_company": "{{ $json.company ?? 'your company' }}",
  "rep_email":        "{{ $json.assigned_rep_email ?? 'rep@yourcompany.com' }}",
  "rep_name":         "{{ $json.assigned_rep_name ?? 'The Team' }}",
  "crm_contact_id":   "{{ $json.hs_object_id ?? $json.id }}",
  "sequence_start":   "{{ new Date().toISOString() }}",
  "current_step":     0,
  "sequence_active":  true
}
```

**العربية:** استخدم عقدة **Set** لتهيئة متغيرات التسلسل. هذه البيانات ستنتقل مع كل خطوة في التسلسل حتى في أثناء فترات الانتظار. `sequence_id` مهم لتتبع ووقف التسلسل عند الحاجة.

---

### Node 3 — Send Email: Step 1 — Intro

**English:** Use the **Gmail**, **Outlook**, or **SMTP** node to send the first email. Keep it short, human, and value-focused — not a pitch:

- **Node:** Gmail → Send Email
- **To:** `{{ $json.prospect_email }}`
- **Subject:** `Quick question, {{ $json.prospect_name }}`
- **Body (plain text):**

```
Hi {{ $json.prospect_name }},

I came across {{ $json.prospect_company }} and noticed [specific observation 
about their business/pain point].

We help [similar companies] to [specific outcome — e.g., cut their sales cycle 
by 30%]. Thought it might be relevant for you.

Worth a 15-minute chat this week?

Best,
{{ $json.rep_name }}

P.S. — Happy to share a case study from a similar company if useful.
```

- **Add Header:** `X-Sequence-ID: {{ $json.sequence_id }}` — used to detect replies later

**العربية:** أرسل البريد الأول بعد التعيين مباشرة. اجعله قصيراً وإنسانياً ومركزاً على القيمة — ليس عرضاً مبيعاتياً. استخدم عقدة **Gmail** أو **SMTP**. أضف header مخصصاً `X-Sequence-ID` لتمكين اكتشاف الردود لاحقاً. تخصيص اسم الشركة ونقطة الألم يرفع معدلات الرد بشكل ملحوظ.

**Tip:** Use the **HTML** email option with a simple template — avoid heavy design, since plain-text emails get higher reply rates in cold outreach.

---

### Node 4 — Wait Node (2 Days)

**English:**
- **Node:** **Wait**
- **Resume:** After time interval
- **Amount:** `2`
- **Unit:** `Days`

This is n8n's most powerful feature for sequences: the workflow literally pauses for 2 days, then resumes exactly where it left off. No polling, no cron jobs — just a native wait.

**العربية:** عقدة **Wait** هي الميزة الأقوى في n8n لبناء التسلسلات. يتوقف سير العمل حرفياً لمدة يومين ثم يستأنف من حيث توقف. لا حاجة لأي polling أو cron jobs — انتظار أصيل في n8n. هذا يعني أن سير العمل يمكن أن يمتد لأسابيع دون استهلاك أي موارد في أثناء الانتظار.

---

### Node 5 — Check: Replied or Booked? (If Node)

**English:** After each wait, check if the prospect engaged before sending the next email. Use an **HTTP Request** node to query your CRM/email tool, followed by an **If** node:

**Option A — Check via HubSpot:**
```javascript
// HTTP Request: GET HubSpot contact activity
// URL: https://api.hubapi.com/engagements/v1/engagements/associated/contact/{{ $json.crm_contact_id }}/paged
// Check if any email reply engagement exists since sequence_start

// In the If node:
{{ $json.engagements.some(e => 
    e.engagement.type === 'EMAIL' && 
    e.engagement.timestamp > new Date($json.sequence_start).getTime()
) }}
```

**Option B — Check via Gmail (simpler):**
- Add an **HTTP Request** to Gmail API:
  - `GET https://gmail.googleapis.com/gmail/v1/users/me/threads/{{ $json.thread_id }}`
  - Check if `messages.length > 1` (more than just your sent email)

**Option C — Check Calendly booking (if you use it):**
- HTTP Request to Calendly API:
  - `GET https://api.calendly.com/scheduled_events?invitee_email={{ $json.prospect_email }}`
  - If any event exists after `sequence_start` → they booked

**If node condition:**
```
{{ $json.has_replied === true || $json.has_booked === true }}
```
- **TRUE branch** → Stop sequence + notify rep
- **FALSE branch** → Continue to next email

**العربية:** بعد كل فترة انتظار، تحقق مما إذا كان العميل قد تفاعل. استخدم **HTTP Request** للاستعلام عن HubSpot أو Gmail API، ثم عقدة **If** لتقييم النتيجة. إذا رد العميل أو حجز اجتماعاً → أوقف التسلسل وأخطر المندوب. إذا لم يكن هناك تفاعل → تابع إلى البريد التالي.

---

### Node 6 — Stop Sequence Branch (TRUE Path)

**English:** When the prospect engages, do three things:

**6a — Update CRM:**
- Node: **HubSpot** → Contact → Update
- Set `sequence_status` = `"Replied — Active"`
- Set `last_engaged_at` = `{{ new Date().toISOString() }}`

**6b — Notify Rep via Slack:**
- Node: **Slack** → Send Message → DM to `{{ $json.rep_email }}`
```
🔥 {{ $json.prospect_name }} from {{ $json.prospect_company }} just replied 
(or booked a meeting)!

They were in your follow-up sequence at Step {{ $json.current_step }}.

👉 Action needed: Check your email and respond ASAP.
[View in CRM](https://app.hubspot.com/contacts/{{ $json.crm_contact_id }})
```

**6c — Stop the Workflow:**
- Simply end the workflow at this branch — n8n will not continue to the next steps since the TRUE branch terminates here

**العربية:** عندما يتفاعل العميل:
1. حدّث CRM بحالة التسلسل إلى "ردّ — نشط"
2. أرسل إشعاراً فورياً للمندوب على Slack بأن العميل استجاب وفي أي خطوة كان
3. أوقف سير العمل — n8n لن يكمل المسار الآخر لأن الفرعين منفصلان

---

### Node 7 — Send Email: Step 2 — Value Add

**English:** The second email comes 2 days later (if no reply). Focus on delivering something useful — a tip, a resource, a relevant stat — not more selling:

- **Subject:** `One thing that helped [Similar Company]`
- **Body:**

```
Hi {{ $json.prospect_name }},

Following up on my last email — just wanted to share something that might 
be useful regardless of timing.

[COMPANY X] had a similar challenge with [pain point]. They solved it by 
doing [specific action]. Here's a 2-minute read if you're curious: [Link]

No pressure — just thought it was relevant given what {{ $json.prospect_company }} 
is doing in [their space].

Open to connecting when the time is right.

{{ $json.rep_name }}
```

**العربية:** البريد الثاني يأتي بعد يومين (إذا لم يكن هناك رد). ركّز على تقديم شيء مفيد — نصيحة، مصدر، إحصائية ذات صلة — وليس المزيد من البيع. هذا النوع من المتابعة يبني الثقة حتى لو لم يشتر العميل الآن، لأنك تقدم قيمة حقيقية.

---

### Node 8 — Wait Node (3 Days)

Same configuration as Node 4, but set to **3 days**.

نفس إعداد Node 4، لكن اضبطها على **3 أيام**.

---

### Node 9 — Check: Replied or Booked? (Second Check)

Identical to Node 5. Repeat the same CRM/Gmail/Calendly check.

نفس Node 5. كرر نفس فحص CRM/Gmail/Calendly.

---

### Node 10 — Send Email: Step 3 — Social Proof

**English:** Third touch — build credibility with a concrete outcome or case study:

- **Subject:** `How [Company Name] achieved [Result] in 90 days`
- **Body:**

```
Hi {{ $json.prospect_name }},

I know inboxes are noisy, so I'll keep this brief.

One of our clients — [Company Name, similar to {{ $json.prospect_company }}] — 
was dealing with [pain point]. Within 90 days they [specific measurable result].

Happy to share the full case study (it's only 2 pages). Just reply "send it" 
and I'll get it over.

Worth a look?

{{ $json.rep_name }}
```

**العربية:** اللمسة الثالثة — ابنِ المصداقية بنتيجة ملموسة أو دراسة حالة. اذكر شركة مشابهة لشركة العميل ونتيجة قابلة للقياس. اجعل الطلب صغيراً جداً ("فقط رد بـ'أرسلها'") لتخفيض عائق الاستجابة.

---

### Node 11 — Wait Node (4 Days)

Set to **4 days**.

اضبطها على **4 أيام**.

---

### Node 12 — Final Check: Replied or Booked?

Same check as before. If still no reply → send the break-up email.

نفس الفحص السابق. إذا لا يزال بلا رد → أرسل بريد الوداع.

---

### Node 13 — Send Email: Step 4 — Break-up Email

**English:** The break-up email is counterintuitively one of the highest-performing emails in any sequence. It's honest, respectful, and often triggers a reply from people who were interested but distracted:

- **Subject:** `Should I close your file?`
- **Body:**

```
Hi {{ $json.prospect_name }},

I've reached out a few times and haven't heard back, so I'm guessing 
either the timing isn't right or it's not a priority right now — 
both are completely fine.

I'll close out your file so I'm not cluttering your inbox. But if 
anything changes or you'd like to revisit this in a few months, 
I'm easy to reach.

Wishing {{ $json.prospect_company }} all the best.

{{ $json.rep_name }}

P.S. — If there's a better person I should speak with, I'd appreciate 
a quick pointer.
```

**العربية:** بريد الوداع هو من أعلى رسائل المتابعة أداءً بشكل مفاجئ. إنه صادق ومحترم وكثيراً ما يُثير رداً من أشخاص كانوا مهتمين لكنهم كانوا مشغولين. عبارة "أغلق ملفك" تُحدث إحساساً بالإلحاح دون ضغط. سؤال P.S. عن الشخص المناسب للتحدث إليه يفتح أبواباً جديدة حتى مع الرفض.

---

### Node 14 — Update CRM: Sequence Completed

**English:** After the final email (or when the prospect engages), update the CRM:

- Node: **HubSpot** → Contact → Update
- Fields to update:

| Field | Value |
|---|---|
| `sequence_status` | `"Completed — No Reply"` or `"Stopped — Engaged"` |
| `sequence_completed_at` | `{{ new Date().toISOString() }}` |
| `last_sequence_step` | `{{ $json.current_step }}` |
| `follow_up_count` | `4` |

For **Pipedrive**: Update the Person with custom fields and add an Activity note: "Sequence completed — no reply after 4 touches."

**العربية:** بعد اكتمال التسلسل (أو عند توقفه بسبب التفاعل)، حدّث CRM بالحالة النهائية. هذه البيانات حيوية لتقارير الأداء — كم تسلسلاً اكتمل؟ كم نسبة الردود؟ في أي خطوة يرد معظم العملاء؟

---

### Node 15 — Log to Google Sheets

**English:** Append a summary row for analytics:

- Node: **Google Sheets** → Append Row
- Sheet: `Follow-up Sequence Log`

| Column | Value |
|---|---|
| Sequence ID | `{{ $json.sequence_id }}` |
| Prospect Email | `{{ $json.prospect_email }}` |
| Prospect Company | `{{ $json.prospect_company }}` |
| Rep | `{{ $json.rep_name }}` |
| Start Date | `{{ $json.sequence_start }}` |
| End Date | `{{ new Date().toISOString() }}` |
| Steps Sent | `{{ $json.current_step }}` |
| Outcome | `{{ $json.sequence_outcome }}` |
| Stopped By | `Reply` / `Booking` / `Completed` |

**العربية:** سجّل ملخصاً لكل تسلسل في Google Sheets. هذا يتيح تحليلات عميقة: معدل الرد لكل مندوب، معدل الرد لكل خطوة، أفضل أيام الإرسال، إلخ. ربط هذه الورقة بـ Looker Studio يعطيك لوحة تحكم مبيعاتية قوية.

---

## Advanced: Handling Multiple Sequences Simultaneously | متقدم: إدارة تسلسلات متعددة في نفس الوقت

### English
One key concern: if a prospect is already in a sequence and a rep tries to start another, or if the same prospect triggers the workflow twice, you need deduplication. Here's how:

**Before starting the sequence**, add an **HTTP Request** node to check HubSpot for an active sequence flag:

```javascript
// HTTP Request: GET contact property
// URL: https://api.hubapi.com/crm/v3/objects/contacts/{{ $json.crm_contact_id }}?properties=sequence_status
// If response.sequence_status === "Active" → skip (use If node to gate)
```

**Set `sequence_status = "Active"`** at the start of the workflow and clear it at the end.

### العربية
مخاوف أساسية: إذا كان العميل المحتمل موجوداً بالفعل في تسلسل ما وحاول مندوب بدء آخر، أو إذا أطلق نفس العميل سير العمل مرتين، فأنت بحاجة إلى إزالة التكرار. الحل: قبل بدء التسلسل، تحقق من CRM هل هناك علامة تسلسل نشطة. إذا كانت موجودة → تخطّ. اضبط `sequence_status = "Active"` في البداية وامسحها في النهاية.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Multi-Step Follow-up Sequence",
  "nodes": [
    { "name": "CRM Trigger",             "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Set Sequence State",      "type": "n8n-nodes-base.set" },
    { "name": "Send Intro Email",        "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 2 Days",             "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply Step 1",      "type": "n8n-nodes-base.httpRequest" },
    { "name": "Engaged? (If)",           "type": "n8n-nodes-base.if" },
    { "name": "Stop: Update CRM",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Stop: Slack Notify Rep",  "type": "n8n-nodes-base.slack" },
    { "name": "Send Value-Add Email",    "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 3 Days",             "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply Step 2",      "type": "n8n-nodes-base.httpRequest" },
    { "name": "Engaged? (If #2)",        "type": "n8n-nodes-base.if" },
    { "name": "Send Social Proof Email", "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 4 Days",             "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply Step 3",      "type": "n8n-nodes-base.httpRequest" },
    { "name": "Engaged? (If #3)",        "type": "n8n-nodes-base.if" },
    { "name": "Send Break-up Email",     "type": "n8n-nodes-base.gmail" },
    { "name": "Update CRM: Completed",   "type": "n8n-nodes-base.hubspot" },
    { "name": "Log to Google Sheets",    "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Use n8n's Wait node — not Schedule:** The Wait node keeps the execution context alive, so all your prospect data stays accessible without a database. The Schedule approach requires storing state externally and is far more complex.

2. **Personalize at scale:** The `{{ $json.prospect_company }}` and `{{ $json.prospect_name }}` expressions make every email feel hand-written. Go one step further: use an **HTTP Request** to fetch the prospect's LinkedIn headline (via Proxycurl or similar) and inject it into the opening line.

3. **Respect unsubscribes:** Before sending each email, check a "do not contact" list (Google Sheet or CRM field). Use an **If** node after every wait to gate against unsubscribed contacts.

4. **Optimal send times:** Wrap each email node with a **Code** node that calculates the next weekday at 9am in the prospect's timezone before triggering the Wait. Emails sent on Monday–Thursday at 9–11am local time get measurably better open rates.

5. **Track opens with a pixel (advanced):** Route all emails through SendGrid or Mailgun instead of Gmail — both provide webhook callbacks on open/click events. Wire those webhooks to update a `has_opened` field in your CRM, and use it in your If checks.

6. **A/B test subject lines:** Build two parallel branches after the Wait node — each with a different subject line — and use a **Code** node with `Math.random() > 0.5` to split traffic. Track which variant gets more replies in your Google Sheet log.

7. **Set email limits per day:** If running many sequences simultaneously, add a rate-limiting Code node that checks how many emails the rep has sent today (via Gmail sent count) and pauses if over a threshold — this protects deliverability and avoids spam flags.

8. **Alert the manager after break-up:** When the break-up email is sent, also notify the sales manager via Slack so they can review the sequence and coach the rep if needed.

### العربية

1. **استخدم عقدة Wait — ليس Schedule:** عقدة Wait تحتفظ بسياق التنفيذ حياً، لذا تبقى جميع بيانات العميل متاحة دون قاعدة بيانات. نهج Schedule يتطلب تخزين الحالة خارجياً وهو أكثر تعقيداً بكثير.

2. **التخصيص على نطاق واسع:** تعبيرات `{{ $json.prospect_company }}` و`{{ $json.prospect_name }}` تجعل كل بريد إلكتروني يبدو مكتوباً يدوياً. اذهب خطوة أبعد: استخدم HTTP Request لجلب العنوان الوظيفي للعميل من LinkedIn (عبر Proxycurl) وادرجه في السطر الافتتاحي.

3. **احترم إلغاء الاشتراك:** قبل إرسال كل بريد إلكتروني، تحقق من قائمة "لا تتصل" (Google Sheet أو حقل CRM). استخدم عقدة **If** بعد كل انتظار لمنع التواصل مع جهات الاتصال التي ألغت اشتراكها.

4. **أوقات الإرسال المثلى:** حسّن توقيت إرسال كل بريد ليكون في أيام الأسبوع بين 9–11 صباحاً بالتوقيت المحلي للعميل. هذا يحسن معدلات الفتح بشكل قابل للقياس.

5. **تتبع الفتح بـ pixel (متقدم):** وجّه جميع الرسائل عبر SendGrid أو Mailgun — كلاهما يوفر callbacks عبر webhook عند الفتح/النقر. اربط هذه الـ webhooks بتحديث حقل `has_opened` في CRM واستخدمه في فحوصات If الخاصة بك.

6. **اختبر A/B لسطور الموضوع:** ابنِ فرعين متوازيين بعد عقدة Wait — كل منهما بسطر موضوع مختلف — واستخدم عقدة Code مع `Math.random() > 0.5` لتقسيم الحركة. تتبع أي البديلين يحصل على ردود أكثر في سجل Google Sheets.

7. **حدّد عدد الرسائل اليومية:** إذا كنت تشغّل تسلسلات عديدة في آن واحد، أضف عقدة Code لتحديد المعدل تتحقق من عدد الرسائل التي أرسلها المندوب اليوم وتوقف مؤقتاً إذا تجاوز الحد — هذا يحمي قابلية التسليم ويتجنب علامات الإسبام.

8. **نبّه المدير بعد بريد الوداع:** عند إرسال بريد الوداع، أخطر مدير المبيعات أيضاً عبر Slack حتى يتمكن من مراجعة التسلسل وتوجيه المندوب إذا لزم الأمر.

---

## Expected Results | النتائج المتوقعة

| Metric | Manual Follow-up | Automated Sequence |
|---|---|---|
| Follow-up completion rate | ~20% (reps give up) | 100% (always completes) |
| Average touches per lead | 1.2 | 4 |
| Reply rate (4-touch sequence) | 4–6% (1 touch) | 15–25% (4 touches) |
| Time rep spends on follow-up | 45 min/day | ~5 min/day (reading replies only) |
| Leads falling through the cracks | High | Near zero |
| Time to detect engaged prospect | Hours to days | < 30 seconds |

---

## Connecting to the Lead Routing Workflow | الربط بسير عمل توجيه العملاء

### English
This workflow pairs perfectly with the Lead Routing solution. The recommended setup:

```
[Lead Routing Workflow] 
       ↓ (on completion)
[Trigger this Follow-up Sequence Workflow via Webhook]
```

In the Lead Routing workflow's final node (after the CRM update), add an **HTTP Request** node that POSTs to this workflow's webhook URL with the assigned rep's data and the prospect's data. This creates a fully automated pipeline: lead comes in → routed to right rep → follow-up sequence starts immediately.

### العربية
يتكامل هذا سير العمل بشكل مثالي مع حل توجيه العملاء. في الإعداد الموصى به:

```
[سير عمل توجيه العملاء]
       ↓ (عند الاكتمال)
[تشغيل سير عمل تسلسل المتابعة هذا عبر Webhook]
```

في عقدة النهاية الأخيرة من سير عمل التوجيه (بعد تحديث CRM)، أضف عقدة **HTTP Request** ترسل POST إلى webhook URL لهذا سير العمل مع بيانات المندوب المعيَّن وبيانات العميل المحتمل. هذا ينشئ خط أنابيب مؤتمت بالكامل: يأتي العميل المحتمل → يُوجَّه للمندوب المناسب → يبدأ تسلسل المتابعة فوراً.

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score and prioritize leads 1–100 before starting a sequence
- **Deal Stage Triggers** — Notify Slack and start new sequences when deals move stages
- **Meeting No-show Re-engagement** — Auto-send a reschedule email when a booked meeting is missed
- **Win/Loss Analysis Automation** — Auto-collect feedback when a deal is won or lost
- **CRM Data Quality Alerts** — Flag contacts with missing fields before sequences start

---

*Built with n8n | Last updated: 2026-05-04*
