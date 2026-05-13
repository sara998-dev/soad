# Automated Sales Follow-up Email Sequences with n8n
# تسلسلات متابعة المبيعات الآلية باستخدام n8n

**Date:** 2026-05-13  
**Category:** Follow-up Automation | أتمتة المتابعة  
**Difficulty:** Intermediate–Advanced | متوسط–متقدم

---

## The Problem | المشكلة

### English
Most leads go cold not because they aren't interested — but because no one followed up at the right time. Studies show it takes 5–12 touchpoints to convert a B2B lead, yet most sales reps give up after 2. Manual follow-up is inconsistent: reps forget, get busy, or don't know when a prospect opened an email. The result: deals that should have closed sit untouched until the competitor wins.

### العربية
معظم العملاء المحتملين لا يبردون لأنهم غير مهتمين — بل لأن أحداً لم يتابع معهم في الوقت المناسب. تشير الدراسات إلى أن إتمام صفقة B2B يحتاج من 5 إلى 12 نقطة تواصل، بينما يستسلم معظم مندوبي المبيعات بعد 2 فقط. المتابعة اليدوية غير متسقة: المندوبون ينسون، أو ينشغلون، أو لا يعرفون متى فتح العميل المحتمل بريده الإلكتروني. النتيجة: صفقات كان يمكن إغلاقها تُهمل حتى يفوز بها المنافس.

---

## The Solution | الحل

### English
Build an n8n workflow that **automatically runs a multi-step follow-up sequence** for every assigned lead. The sequence is:
- **Behavior-aware** — pauses or skips steps when the prospect replies or books a meeting
- **Time-gated** — each step fires on a schedule (Day 1, Day 3, Day 7, Day 14…)
- **Personalized** — uses CRM data to customize subject lines and body copy
- **Self-stopping** — halts the entire sequence the moment a positive signal is detected (reply, booking, deal moved forward)

### العربية
قم ببناء سير عمل n8n يقوم **تلقائياً بتشغيل تسلسل متابعة متعدد الخطوات** لكل عميل محتمل معيَّن. التسلسل:
- **واعٍ بالسلوك** — يتوقف أو يتخطى الخطوات عند رد العميل المحتمل أو حجزه لاجتماع
- **محدد بالوقت** — كل خطوة تُطلَق وفق جدول زمني (اليوم 1، اليوم 3، اليوم 7، اليوم 14...)
- **مخصص** — يستخدم بيانات CRM لتخصيص سطور الموضوع ومتن الرسالة
- **ذاتي الإيقاف** — يوقف التسلسل بأكمله فور رصد إشارة إيجابية (رد، حجز، تقدم الصفقة)

---

## Workflow Architecture | هيكل سير العمل

```
[Lead Assigned Trigger]
        ↓
[Fetch Lead + Rep Data from CRM]
        ↓
[Check: Already in Sequence?] ── YES ──→ [Stop / Skip]
        ↓ NO
[Add to Sequence Tracker (Google Sheet)]
        ↓
[Send Email Step 1 — Day 0]
        ↓
[Wait 3 Days]
        ↓
[Check: Did Prospect Reply or Book?] ── YES ──→ [Stop Sequence + Log]
        ↓ NO
[Send Email Step 2 — Day 3]
        ↓
[Wait 4 Days]
        ↓
[Check: Reply or Booking?] ── YES ──→ [Stop Sequence + Log]
        ↓ NO
[Send Email Step 3 — Day 7 — Add Value / Case Study]
        ↓
[Wait 7 Days]
        ↓
[Check: Reply or Booking?] ── YES ──→ [Stop Sequence + Log]
        ↓ NO
[Send Email Step 4 — Day 14 — "Break-up" Email]
        ↓
[Mark Sequence Complete + Notify Rep]
        ↓
[Log All Steps to Google Sheets]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger

**English:** This workflow starts when a lead is assigned (from the Lead Routing workflow or directly from your CRM):

| Scenario | Trigger Node |
|---|---|
| Coming from Lead Routing workflow | **n8n Webhook** — called at the end of the routing workflow |
| HubSpot contact owner set | **HubSpot Trigger** → event: `contact.propertyChange` → property: `hubspot_owner_id` |
| Pipedrive deal created | **Pipedrive Trigger** → event: `deal.added` |
| Manual / CSV import | **Google Sheets Trigger** → watch for new rows in an "Import" sheet |

**العربية:** يبدأ سير العمل هذا عند تعيين عميل محتمل. إذا كنت تستخدم سير عمل توجيه العملاء من الحل السابق، أضف استدعاء **HTTP Request** في نهايته يُطلق هذا سير العمل عبر Webhook. أو استخدم **HubSpot Trigger** مع حدث تغيير خاصية المالك مباشرةً.

---

### Node 2 — Fetch Full Lead Data (HTTP Request / CRM Node)

**English:** Retrieve the full lead record so you have all fields needed for personalization:

For **HubSpot**:
- Node: **HubSpot**
- Resource: `Contact`
- Operation: `Get`
- Contact ID: `{{ $json.contact_id }}`
- Additional properties to fetch: `firstname`, `lastname`, `email`, `company`, `jobtitle`, `phone`, `hs_lead_status`, `industry`, `city`

For **Pipedrive**:
- Node: **Pipedrive**
- Resource: `Person`
- Operation: `Get`
- Person ID: `{{ $json.person_id }}`

Also fetch the **assigned rep's** name and email from the CRM or a lookup table (needed for the "From" name in emails).

**العربية:** اجلب السجل الكامل للعميل المحتمل من نظام CRM حتى تتوفر لديك جميع الحقول اللازمة للتخصيص. تأكد من جلب: الاسم، البريد الإلكتروني، اسم الشركة، المسمى الوظيفي، الصناعة، والمدينة. هذه البيانات ستُستخدم لتخصيص كل بريد إلكتروني في التسلسل.

---

### Node 3 — Deduplication Check (HTTP Request → Google Sheets)

**English:** Before starting the sequence, verify the lead isn't already enrolled. Query a "Sequence Tracker" Google Sheet:

- Node: **Google Sheets**
- Operation: `Lookup`
- Sheet: `Active Sequences`
- Lookup Column: `email`
- Lookup Value: `{{ $json.email }}`

Add an **IF** node after:
- If result is found → output to a **Stop** node (do nothing)
- If not found → continue to enrollment

**العربية:** قبل بدء التسلسل، تحقق من أن العميل المحتمل غير مسجَّل بالفعل. ابحث في ورقة "Active Sequences" في Google Sheets. إذا وُجد السجل، أوقف سير العمل وتجنب إرسال رسائل مكررة. هذا يمنع إرسال متعدد في حالة إعادة تشغيل سير العمل.

---

### Node 4 — Enroll in Sequence (Google Sheets)

**English:** Add the lead to your tracker:

- Node: **Google Sheets**
- Operation: `Append Row`
- Sheet: `Active Sequences`

| Column | Value |
|---|---|
| email | `{{ $json.email }}` |
| lead_name | `{{ $json.firstname }} {{ $json.lastname }}` |
| company | `{{ $json.company }}` |
| assigned_rep | `{{ $json.assigned_rep_name }}` |
| enrolled_at | `{{ new Date().toISOString() }}` |
| current_step | `0` |
| status | `active` |
| crm_id | `{{ $json.hs_object_id }}` |

**العربية:** سجّل العميل المحتمل في ورقة "Active Sequences". هذه الورقة هي ذاكرة التسلسل — تتيح لك معرفة أين وصل كل عميل في التسلسل، ومتى بدأ، ومن هو المندوب المسؤول.

---

### Node 5 — Send Email Step 1 (Day 0 — First Touch)

**English:** Send the initial outreach email immediately after enrollment.

- Node: **Gmail** (or **SMTP** / **Outlook**)
- Operation: `Send Email`
- To: `{{ $json.email }}`
- From Name: `{{ $json.assigned_rep_name }}`
- From Email: `{{ $json.assigned_rep_email }}`
- Subject:
```
Quick question about {{ $json.company }}'s [pain point]
```
- Body (plain text — higher deliverability):
```
Hi {{ $json.firstname }},

I noticed {{ $json.company }} is in the {{ $json.industry }} space — 
we've been helping similar companies [specific outcome, e.g., "reduce 
churn by 30% in 90 days"].

I wanted to reach out personally. Would a 15-minute call this week 
make sense to explore if we could do the same for you?

Best,
{{ $json.assigned_rep_name }}
{{ $json.assigned_rep_title }}
```

**النصيحة:** Use plain-text emails (not HTML) for cold outreach — they feel more personal and land better in primary inboxes.

**العربية:** أرسل البريد الإلكتروني الأول فور تسجيل العميل في التسلسل. استخدم نص عادي (ليس HTML) للبريد البارد — يبدو أكثر شخصية ويصل بشكل أفضل إلى صندوق البريد الرئيسي. خصّص المحتوى باستخدام بيانات الصناعة واسم الشركة التي جلبتها من CRM.

---

### Node 6 — Wait 3 Days (Wait Node)

**English:**
- Node: **Wait**
- Resume: `After time interval`
- Amount: `3`
- Unit: `Days`

**Important:** n8n's Wait node suspends the workflow execution and resumes it exactly after the specified time — no polling required. The workflow instance is paused, not deleted.

**العربية:** عقدة **Wait** توقف تنفيذ سير العمل وتستأنفه بعد المدة المحددة تماماً. لا حاجة للمجدول الخارجي. سير العمل يُعلَّق، ويُستأنف بعد 3 أيام بنفس السياق والبيانات.

---

### Node 7 — Check for Reply or Booking (IF Node)

**English:** Before sending the next step, verify the prospect hasn't already responded positively. Check two signals:

**Signal A — Email Reply (Gmail):**
- Node: **Gmail**
- Operation: `Get Many Messages`
- Filter: `from:{{ $json.email }} in:inbox after:{{ $json.enrolled_at }}`
- If messages found → prospect replied → **Stop Sequence**

**Signal B — CRM Stage Change (HubSpot):**
- Node: **HubSpot**
- Resource: `Contact`
- Operation: `Get`
- Check: if `hs_lead_status` is `IN_PROGRESS` or `CONNECTED` → **Stop Sequence**

**Signal C — Meeting Booked (Calendly):**
- Node: **HTTP Request**
- URL: `https://api.calendly.com/scheduled_events?invitee_email={{ $json.email }}`
- Auth: Bearer Calendly token
- If events found → meeting booked → **Stop Sequence**

Add an **IF** node: if ANY signal is true → route to "Stop Sequence" path.

**العربية:** قبل إرسال كل خطوة، تحقق من ثلاثة إشارات إيجابية:
1. **رد بريد إلكتروني** — ابحث في Gmail عن رسائل من بريد العميل المحتمل بعد تاريخ التسجيل
2. **تغيير مرحلة CRM** — تحقق إذا تغيرت حالة العميل في HubSpot
3. **حجز اجتماع** — تحقق من Calendly إذا حجز العميل موعداً

إذا تحققت أي إشارة → أوقف التسلسل فوراً وسجّل السبب.

---

### Node 8 — Send Email Step 2 (Day 3 — Follow-up with Value)

**English:**
- Subject: `Re: Quick question about {{ $json.company }}`  
  *(Reply thread — higher open rate)*
- Body:
```
Hi {{ $json.firstname }},

Just wanted to bump this up in case it got buried.

I thought you might find this relevant: [link to a case study or 
blog post specific to their industry].

[Company in same industry] went from [before state] to [after state] 
in just [timeframe] — happy to share how they did it.

Worth a quick chat?

{{ $json.assigned_rep_name }}
```

**العربية:** في اليوم الثالث، أرسل رسالة متابعة في نفس خيط البريد الإلكتروني (استخدم `Re:` في الموضوع) وأضف قيمة حقيقية مثل دراسة حالة أو مورد مفيد للصناعة. هذا النهج يجعل المتابعة مفيدة وليست مجرد تذكير.

---

### Node 9 — Wait 4 Days (Wait Node)

- Amount: `4` Days  
- *(Total: 7 days since enrollment)*

---

### Node 10 — Check for Reply or Booking (Same as Node 7)

**English:** Duplicate the same three-signal check before step 3.

**العربية:** كرر نفس فحص الإشارات الثلاثة قبل إرسال الخطوة الثالثة.

---

### Node 11 — Send Email Step 3 (Day 7 — Social Proof + Urgency)

**English:**
- Subject: `How [Similar Company] solved [pain point]`
- Body:
```
Hi {{ $json.firstname }},

I work with a few companies in {{ $json.industry }} and one challenge 
that keeps coming up is [specific pain point].

We recently helped [similar company name] tackle this and they saw 
[specific metric improvement].

I can share a quick breakdown if useful — would 20 minutes this 
week work?

{{ $json.assigned_rep_name }}

P.S. If the timing isn't right, just let me know and I'll reach out 
again next quarter.
```

**العربية:** في اليوم السابع، استخدم الإثبات الاجتماعي — اذكر شركة مشابهة حققت نتائج ملموسة. هذا يبني الثقة ويجعل العرض أكثر مصداقية. أضف ملاحظة في النهاية تمنح العميل خياراً للانسحاب بشكل محترم.

---

### Node 12 — Wait 7 Days (Wait Node)

- Amount: `7` Days  
- *(Total: 14 days since enrollment)*

---

### Node 13 — Final Check + Send Step 4 (Day 14 — "Break-up" Email)

**English:** The "break-up" email has consistently high response rates because it creates finality:

- Subject: `Closing the loop on {{ $json.company }}`
- Body:
```
Hi {{ $json.firstname }},

I've reached out a few times but haven't heard back — totally 
understand, things get busy.

I'm going to close out my outreach for now, but wanted to leave 
the door open: if [specific pain point] becomes a priority down 
the road, I'm here.

In the meantime, here's a resource that might be useful regardless: 
[link to genuinely helpful content].

Wishing {{ $json.company }} all the best.

{{ $json.assigned_rep_name }}
```

**العربية:** بريد "إغلاق الحلقة" يحصل على معدلات رد عالية لأنه يخلق حالة من النهاية. كثير من العملاء المحتملين يردون على هذه الرسالة لأنهم يشعرون أنهم سيخسرون شيئاً. كن صادقاً وبشرياً — لا تكن آلة. أضف موارداً مفيدة حقيقية في النهاية.

---

### Node 14 — Stop Sequence (Set + Google Sheets Update)

**English:** When a positive signal is detected at any check point:

1. **Set** node — set `stop_reason`:
   ```json
   {
     "stop_reason": "{{ $json.reply_detected ? 'Reply' : $json.meeting_booked ? 'Meeting Booked' : 'CRM Stage Change' }}",
     "stopped_at_step": "{{ $json.current_step }}",
     "stopped_at": "{{ new Date().toISOString() }}"
   }
   ```

2. **Google Sheets** node — Update the tracker row:
   - Find row by `email`
   - Set `status` → `stopped`
   - Set `stop_reason` → `{{ $json.stop_reason }}`
   - Set `stopped_at` → `{{ $json.stopped_at }}`

3. **Slack** node — Notify the rep:
```
🔥 {{ $json.lead_name }} from {{ $json.company }} responded!
Reason: {{ $json.stop_reason }} (Step {{ $json.stopped_at_step }})
→ Follow up now: [CRM link]
```

**العربية:** عند رصد أي إشارة إيجابية:
1. حدّث حالة السجل في Google Sheets إلى "stopped"
2. سجّل سبب الإيقاف والخطوة التي وصل إليها العميل
3. أرسل إشعاراً فورياً للمندوب على Slack حتى يتصرف بسرعة

---

### Node 15 — Mark Sequence Complete (End of Step 4)

**English:** After the break-up email is sent:
- **Google Sheets** → Update row: `status` = `completed`, `completed_at` = timestamp
- **HubSpot** → Update contact: set custom property `sequence_completed` = `true`
- **Slack** to rep's DM:
```
📋 Follow-up sequence completed for {{ $json.lead_name }} ({{ $json.company }}).
No response after 4 steps. Consider re-engaging in Q3 or moving to nurture list.
```

**العربية:** بعد إرسال البريد الأخير، حدّث الحالة إلى "completed" وأخطر المندوب. هذا يتيح للمندوب اتخاذ قرار: هل يضيف العميل لقائمة التغذية طويلة المدى أم يغلق السجل؟

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Sales Follow-up Sequence",
  "nodes": [
    { "name": "Lead Assigned Trigger",      "type": "n8n-nodes-base.webhook" },
    { "name": "Fetch Lead from CRM",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Check Already Enrolled",     "type": "n8n-nodes-base.googleSheets" },
    { "name": "IF: Skip if Enrolled",       "type": "n8n-nodes-base.if" },
    { "name": "Enroll in Sequence",         "type": "n8n-nodes-base.googleSheets" },
    { "name": "Send Email Step 1",          "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 3 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply / Booking #1",   "type": "n8n-nodes-base.if" },
    { "name": "Send Email Step 2",          "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 4 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply / Booking #2",   "type": "n8n-nodes-base.if" },
    { "name": "Send Email Step 3",          "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 7 Days",               "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply / Booking #3",   "type": "n8n-nodes-base.if" },
    { "name": "Send Email Step 4 (Breakup)","type": "n8n-nodes-base.gmail" },
    { "name": "Mark Sequence Complete",     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Stop Sequence Handler",      "type": "n8n-nodes-base.set" },
    { "name": "Update Tracker on Stop",     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Slack: Notify Rep (Stop)",   "type": "n8n-nodes-base.slack" },
    { "name": "Slack: Notify Rep (Done)",   "type": "n8n-nodes-base.slack" }
  ]
}
```

---

## Email Templates Summary | ملخص قوالب البريد الإلكتروني

| Step | Day | Subject Line | Goal |
|---|---|---|---|
| Step 1 | 0 | `Quick question about [Company]` | First touch — personal hook |
| Step 2 | 3 | `Re: Quick question about [Company]` | Bump + add value (resource) |
| Step 3 | 7 | `How [Similar Co] solved [pain]` | Social proof + soft urgency |
| Step 4 | 14 | `Closing the loop on [Company]` | Break-up — triggers replies |

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English
1. **Use the Wait node, not Schedule:** n8n's built-in `Wait` node suspends a running workflow instance — far simpler than building a scheduler that re-queries a database to find "due" sequences.
2. **Plain text wins for cold outreach:** Strip HTML formatting for steps 1 and 2. Use a simple signature. Spam filters and open-rate psychology both favor it.
3. **Reply-thread continuity:** Prefix step 2 and 3 subjects with `Re:` and include the original message ID in the email headers so they thread together in the recipient's inbox.
4. **Personalization tokens matter:** At minimum, use `{{ $json.firstname }}`, `{{ $json.company }}`, and `{{ $json.industry }}` — generic emails get ignored.
5. **Send window:** Use the **DateTime** node or a JS expression to only send emails Mon–Thu between 7–9 AM in the prospect's timezone. Avoid Friday afternoons and weekends.
6. **Sequence for opt-out:** Always honor unsubscribe requests. Add an IF check: if `email_opted_out === true` in CRM, skip and stop the sequence immediately.
7. **Keep a "cold" list:** After sequence completion with no reply, tag the contact in CRM as `cold-sequence-completed` with the date. Re-enroll them in a lighter "quarterly touch" sequence after 90 days.
8. **A/B test subject lines:** Use n8n's **Switch** node to randomly split 50/50 between two subject lines. Log which variant each lead received. Analyze open/reply rates monthly.

### العربية
1. **استخدم عقدة Wait وليس المجدول:** عقدة Wait في n8n توقف تنفيذ سير العمل وتستأنفه لاحقاً — أبسط بكثير من بناء مجدول يستعلم عن قاعدة البيانات لإيجاد التسلسلات "المستحقة".
2. **النص العادي يفوز في البريد البارد:** احذف تنسيق HTML في الخطوتين الأولى والثانية. استخدم توقيعاً بسيطاً. فلاتر الرسائل غير المرغوب فيها ونفسية معدلات الفتح كلاهما يفضلان ذلك.
3. **استمرارية خيط الرد:** أضف `Re:` في بداية موضوعات الخطوة 2 و 3 حتى تظهر في نفس خيط المحادثة في صندوق بريد العميل المحتمل.
4. **رموز التخصيص مهمة:** استخدم على الأقل `{{ $json.firstname }}` و`{{ $json.company }}` و`{{ $json.industry }}` — الرسائل العامة تُتجاهل.
5. **نافذة الإرسال:** أرسل البريد الإلكتروني من الاثنين إلى الخميس بين 7-9 صباحاً بتوقيت العميل المحتمل. تجنب مساءات الجمعة وعطلات نهاية الأسبوع.
6. **احترم إلغاء الاشتراك:** دائماً تحقق من حالة الاشتراك في CRM قبل كل خطوة — إذا كان العميل قد أوقف الاشتراك، أوقف التسلسل فوراً.
7. **قائمة "بارد":** بعد اكتمال التسلسل بدون رد، صنّف جهة الاتصال في CRM كـ `cold-sequence-completed` مع التاريخ. أعد تسجيلها في تسلسل "لمسة فصلية" خفيفة بعد 90 يوماً.
8. **اختبر A/B لسطور الموضوع:** استخدم عقدة **Switch** لتقسيم 50/50 بين موضوعين مختلفين. سجّل أي متغير تلقى كل عميل محتمل. حلل معدلات الفتح والرد شهرياً.

---

## Sequence Tracker Google Sheet Schema | مخطط Google Sheets لتتبع التسلسل

| Column | Type | Description |
|---|---|---|
| `email` | String | Unique identifier for dedup |
| `lead_name` | String | Full name |
| `company` | String | Company name |
| `assigned_rep` | String | Rep name |
| `enrolled_at` | Timestamp | When sequence started |
| `current_step` | Number | Last step sent (0–4) |
| `status` | Enum | `active` / `stopped` / `completed` |
| `stop_reason` | String | `Reply` / `Meeting Booked` / `CRM Stage` / — |
| `stopped_at` | Timestamp | When sequence was halted |
| `completed_at` | Timestamp | When step 4 was sent |
| `crm_id` | String | CRM contact/deal ID |
| `step1_sent_at` | Timestamp | Timestamp of each step |
| `step2_sent_at` | Timestamp | |
| `step3_sent_at` | Timestamp | |
| `step4_sent_at` | Timestamp | |

---

## Expected Results | النتائج المتوقعة

| Metric | Without Automation | With Automation |
|---|---|---|
| Average follow-up touches per lead | 1.8 | 4 (always) |
| Leads that receive all 4 steps | ~15% (manual) | 100% |
| Rep time on follow-up emails | 45–90 min/day | < 5 min/day (review only) |
| Sequence stop rate (positive signals) | N/A | 15–30% (industry avg) |
| Lead-to-meeting conversion | Baseline | +40–60% typical lift |
| Leads falling through the cracks | 50–70% | < 5% |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score leads 1–100 so the sequence template adapts by score tier (hot leads get more aggressive follow-up)
- **Deal Stage Notifications** — Trigger Slack alerts and manager reports when deals advance or stall
- **Meeting No-Show Re-engagement** — Auto-send a reschedule email if a booked meeting is missed
- **CRM Data Quality Enforcement** — Flag and auto-fix missing fields before they enter any sequence

---

*Built with n8n | Last updated: 2026-05-13*
