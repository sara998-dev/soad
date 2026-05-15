# Automated Multi-Step Follow-up Email Sequences with n8n
# تسلسلات المتابعة البريدية متعددة الخطوات تلقائياً باستخدام n8n

**Date:** 2026-05-15  
**Category:** Follow-up Automation | أتمتة المتابعة  
**Difficulty:** Intermediate–Advanced | متوسط إلى متقدم

---

## The Problem | المشكلة

### English
Studies consistently show that 80% of sales require 5 or more follow-up touches, yet most reps give up after 1–2 attempts. The reason isn't laziness — it's that manually tracking who needs a follow-up, when, and with what message is mentally exhausting at scale. Leads go cold not because they were uninterested, but because no one followed up at the right time with the right message.

### العربية
تُظهر الدراسات باستمرار أن 80% من الصفقات تتطلب 5 متابعات أو أكثر، لكن معظم المندوبين يستسلمون بعد محاولة أو اثنتين. السبب ليس الكسل — بل إن تتبع من يحتاج متابعة، ومتى، وبأي رسالة، أمر مرهق ذهنياً على نطاق واسع. تبرد الفرص ليس لأن العميل لم يكن مهتماً، بل لأنه لم يتلقَّ متابعة في الوقت المناسب برسالة مناسبة.

---

## The Solution | الحل

### English
Build an n8n workflow that **automatically launches a personalized multi-step email sequence** the moment a lead is assigned or a deal enters a specific stage. The sequence:
- Sends emails at Day 0, Day 2, Day 5, and Day 10
- Checks before each send whether the lead has already replied (and stops if so)
- Personalizes each email with the lead's name, company, and rep's signature
- Marks the CRM record at each step
- Cancels the sequence if the deal progresses or the contact unsubscribes

### العربية
قم ببناء سير عمل n8n يُطلق **تسلسل بريد إلكتروني متعدد الخطوات ومخصص** فور تعيين عميل محتمل أو دخول صفقة مرحلة معينة. يقوم التسلسل بـ:
- إرسال رسائل في اليوم 0 و2 و5 و10
- التحقق قبل كل إرسال مما إذا كان العميل قد رد (والتوقف إذا حدث ذلك)
- تخصيص كل بريد إلكتروني باسم العميل واسم شركته وتوقيع المندوب
- تحديث سجل CRM في كل خطوة
- إلغاء التسلسل إذا تقدمت الصفقة أو ألغى العميل الاشتراك

---

## Workflow Architecture | هيكل سير العمل

```
[Trigger: CRM Event / Lead Assigned]
          │
          ▼
[Fetch Lead + Rep Details]
          │
          ▼
[Send Email — Day 0: Initial Outreach]
          │
          ▼
[Wait 2 Days]
          │
          ▼
[Check: Did Lead Reply? / Did Deal Progress?]
     ┌────┴────┐
   YES         NO
     │          │
  [Stop]   [Send Email — Day 2: Value Add]
                │
                ▼
          [Wait 3 Days]
                │
                ▼
     [Check: Reply or Deal Progress?]
          ┌────┴────┐
        YES         NO
          │          │
       [Stop]   [Send Email — Day 5: Social Proof]
                     │
                     ▼
               [Wait 5 Days]
                     │
                     ▼
          [Check: Reply or Deal Progress?]
               ┌────┴────┐
             YES         NO
               │          │
            [Stop]   [Send Email — Day 10: Breakup]
                          │
                          ▼
                   [Update CRM: Sequence Complete]
                          │
                          ▼
                   [Log to Google Sheets]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger
**English:** Choose the trigger that fits your CRM:

| CRM / Scenario | Trigger Node |
|---|---|
| HubSpot: Contact assigned to owner | **HubSpot Trigger** → `contact.propertyChange` → property: `hubspot_owner_id` |
| Pipedrive: Deal added | **Pipedrive Trigger** → `deal.added` |
| CRM stage change (any) | **Webhook** — configure your CRM to POST on stage change |
| Manual list upload (CSV) | **Schedule** + **Google Sheets** node to read new rows |
| Typeform/Tally form submit | **Webhook** trigger → form POST |

**العربية:** اختر المحفز المناسب لنظام CRM الخاص بك. إذا كنت تستخدم HubSpot، يمكنك الاستماع لحدث تغيير خاصية `hubspot_owner_id` — بمعنى أنه بمجرد تعيين مندوب للعميل يبدأ التسلسل تلقائياً.

---

### Node 2 — Fetch Lead + Rep Details (HTTP Request / CRM Node)

**English:** Retrieve the full contact record and the assigned rep's details (name, email, phone). This ensures the emails are truly personalized.

For HubSpot, use the **HubSpot** node:
- Resource: `Contact`
- Operation: `Get`
- Contact ID: `{{ $json.objectId }}`
- Properties to return: `firstname`, `lastname`, `company`, `email`, `hs_lead_source`, `hubspot_owner_id`

Then use a second **HubSpot** node to fetch the owner (rep):
- Resource: `Owner`
- Operation: `Get`
- Owner ID: `{{ $json.properties.hubspot_owner_id.value }}`

Store these in a **Set** node for clean access throughout the workflow:
```json
{
  "lead_first_name":   "{{ $json.properties.firstname.value }}",
  "lead_last_name":    "{{ $json.properties.lastname.value }}",
  "lead_email":        "{{ $json.properties.email.value }}",
  "lead_company":      "{{ $json.properties.company.value }}",
  "rep_name":          "{{ $('Fetch Owner').item.json.firstName }} {{ $('Fetch Owner').item.json.lastName }}",
  "rep_email":         "{{ $('Fetch Owner').item.json.email }}",
  "contact_id":        "{{ $json.objectId }}"
}
```

**العربية:** جلب التفاصيل الكاملة للعميل والمندوب المعيَّن ضروري للتخصيص الحقيقي. استخدم عقدة **Set** لتوحيد الحقول وتسهيل استخدامها في عقد البريد الإلكتروني اللاحقة.

---

### Node 3 — Send Email: Day 0 (Initial Outreach)

**English:** Use the **Gmail**, **Outlook**, or **SMTP** node to send the first email from the rep's address.

- Node: **Gmail** (or Send Email)
- From: `{{ $json.rep_email }}` *(requires Gmail OAuth with send-as permission)*
- To: `{{ $json.lead_email }}`
- Subject: `Quick question about {{ $json.lead_company }}`
- Body (HTML):

```html
Hi {{ $json.lead_first_name }},

I came across {{ $json.lead_company }} and noticed [specific relevant observation].

I help companies like yours [one-line value proposition — e.g., "reduce sales cycle time by 30% using workflow automation"].

Would it be worth a 15-minute call this week to see if there's a fit?

[Calendly link or "Reply to this email to schedule"]

Best,
{{ $json.rep_name }}
```

**Tip:** Keep Day 0 short. One observation, one value prop, one ask. No attachments.

**العربية:** رسالة اليوم صفر يجب أن تكون قصيرة ومباشرة. ملاحظة واحدة، قيمة مقترحة واحدة، طلب واحد. لا تُرفق ملفات في البريد الأول.

**Important Node Setting:** Set `replyTo` to `{{ $json.rep_email }}` so replies land in the rep's inbox, not a generic mailbox.

---

### Node 4 — Wait Node: 2 Days

**English:** Add a **Wait** node immediately after the Day 0 email:
- Wait type: `Time Interval`
- Amount: `2`
- Unit: `Days`

This pauses the workflow execution for exactly 2 days before continuing.

**العربية:** عقدة **Wait** توقف تنفيذ سير العمل لمدة يومين بالضبط. n8n يحفظ حالة التنفيذ ويستأنف تلقائياً — لا يلزم جدولة خارجية.

**Note:** The workflow execution stays "waiting" in n8n. On self-hosted n8n, ensure your instance stays running (use Docker or PM2). On n8n Cloud, this is handled automatically.

---

### Node 5 — Check: Did Lead Reply? (HTTP Request to Gmail API)

**English:** Before sending the next email, verify the lead hasn't already replied. Use the **Gmail** node:

- Node: **Gmail**
- Operation: `Get Many Messages`
- Filters:
  - `q`: `from:{{ $json.lead_email }} is:unread`
  - Max results: `1`

Then add an **IF** node:
- Condition: `{{ $json.messages.length > 0 }}`  
  - `true` → **Stop and Error** node (or a **Set** node that records "sequence stopped: replied") then exit
  - `false` → Continue to Day 2 email

**Bonus check — Did deal progress?** Add a parallel CRM lookup:
- Fetch the contact from HubSpot
- Check `lifecyclestage` — if it's `opportunity` or `customer`, stop the sequence

**العربية:** هذا الفحص هو الجزء الأهم. لا شيء أسوأ من إرسال متابعة آلية لعميل يسير وفق جدول مكالمة مع مندوبك بالفعل! تحقق من صندوق الوارد والـ CRM معاً قبل كل خطوة.

---

### Node 6 — Send Email: Day 2 (Value-Add Touch)

**English:** This email should deliver standalone value — no pitch yet.

- Subject: `{{ $json.lead_first_name }}, thought this might help`
- Body:

```html
Hi {{ $json.lead_first_name }},

I wanted to share something that might be relevant for {{ $json.lead_company }}:

[Link to a case study, blog post, or short video relevant to their industry]

[One sentence explaining why it's relevant to them specifically]

Happy to chat if questions come up.

{{ $json.rep_name }}
```

**العربية:** البريد الثاني يقدّم قيمة حقيقية — مقالة، دراسة حالة، أو مقطع فيديو ذو صلة — دون ضغط للشراء. هذا يبني الثقة ويُظهر أنك مهتم بمساعدتهم لا بإتمام الصفقة فحسب.

---

### Node 7 — Wait Node: 3 Days

Same configuration as Node 4, but with `3 Days`.

---

### Node 8 — Check: Reply or Progress? (Same as Node 5)

Clone Node 5 and reuse the same Gmail + IF logic.

---

### Node 9 — Send Email: Day 5 (Social Proof)

**English:** Build credibility with a customer story.

- Subject: `How [Similar Company] achieved [result]`
- Body:

```html
Hi {{ $json.lead_first_name }},

I worked with [Customer Name], a company similar to {{ $json.lead_company }} in [shared characteristic].

They were facing [pain point]. After [solution], they saw [specific result — e.g., "40% reduction in manual data entry"].

I thought it might resonate with what you're working on.

Worth a quick call? I have slots on [Day] at [Time 1] or [Time 2].

{{ $json.rep_name }}
```

**العربية:** البريد الخامس يستخدم الدليل الاجتماعي — قصة نجاح عميل مشابه. هذا يعالج الشك الضمني "هل هذا يعمل فعلاً بالنسبة لشركة مثلنا؟"

---

### Node 10 — Wait Node: 5 Days

Same configuration, `5 Days`.

---

### Node 11 — Check: Reply or Progress? (Same logic)

---

### Node 12 — Send Email: Day 10 ("Breakup" Email)

**English:** The final email. Be honest — it's the most replied-to email in any sequence.

- Subject: `Should I close your file, {{ $json.lead_first_name }}?`
- Body:

```html
Hi {{ $json.lead_first_name }},

I've reached out a few times and haven't heard back, so I'll assume the timing isn't right.

I'll close out your file for now — no hard feelings at all.

If things change at {{ $json.lead_company }} and you'd like to revisit, just hit reply and I'll pick right up where we left off.

Wishing you and the team all the best.

{{ $json.rep_name }}
```

**Why this works:** The "breakup" email creates FOMO and removes pressure simultaneously. It consistently generates the highest response rate of the sequence.

**العربية:** بريد "الوداع" هو الأكثر استجابة في أي تسلسل. إخبار العميل بأنك ستغلق ملفه يزيل الضغط ويخلق شعوراً بالخوف من الفوات (FOMO). كثير من الردود الحقيقية تأتي في هذه الخطوة.

---

### Node 13 — Update CRM: Sequence Complete

**English:** Use the **HubSpot** (or Pipedrive) node to record the sequence outcome:
- Update contact property `follow_up_sequence_status` → `completed`
- Update `last_follow_up_date` → `{{ new Date().toISOString() }}`
- Add a CRM note: `"Automated 10-day follow-up sequence completed. No response."`

For HubSpot, use:
- Node: **HubSpot**
- Resource: `Engagement`
- Operation: `Create`
- Type: `NOTE`
- Body: `Follow-up sequence completed. Emails sent on Day 0, 2, 5, 10. No reply received.`

**العربية:** تحديث CRM بنتيجة التسلسل ضروري للتقارير. المدير يجب أن يرى بوضوح: هذا العميل تلقى 4 رسائل على مدى 10 أيام ولم يرد — مما يساعد في اتخاذ قرار التصنيف أو إعادة المحاولة لاحقاً.

---

### Node 14 — Log to Google Sheets

**English:** Append a row to track all sequence outcomes:

| Column | Value |
|---|---|
| Date Started | `{{ $execution.startedAt }}` |
| Lead Email | `{{ $json.lead_email }}` |
| Lead Company | `{{ $json.lead_company }}` |
| Rep | `{{ $json.rep_name }}` |
| Outcome | `completed` / `replied` / `progressed` |
| Emails Sent | Count (1–4) |
| Stop Reason | reply / deal-progress / completed |

**العربية:** سجّل كل تسلسل في Google Sheets مع سبب الإيقاف. هذا يتيح لك قياس أي خطوة تولّد أكبر عدد من الردود، وأي المندوبين تُحقق تسلسلاتهم أفضل النتائج، وتحسين الرسائل باستمرار.

---

## Handling Unsubscribes | التعامل مع إلغاء الاشتراك

### English
Add an unsubscribe check before **every** email node. Use a **Google Sheets** lookup against an "Unsubscribe List" sheet:

1. Add a **Google Sheets** node (Read Rows) filtered by email
2. Add an **IF** node: if found → skip to CRM update with reason "unsubscribed"
3. In the breakup email footer, add:
```
To stop receiving emails: reply with UNSUBSCRIBE
```
4. Create a second workflow triggered by Gmail when a reply contains "UNSUBSCRIBE" → add to the sheet + update CRM opt-out field

### العربية
أضف فحص إلغاء الاشتراك قبل كل بريد إلكتروني. احتفظ بقائمة في Google Sheets وتحقق منها في كل خطوة. عندما يرد شخص بـ "UNSUBSCRIBE"، أضف بريده الإلكتروني تلقائياً للقائمة وحدّث حقل الـ opt-out في CRM.

**Compliance Note:** If you operate in markets covered by GDPR, CAN-SPAM, or CASL, always include:
- Physical mailing address in every email footer
- One-click unsubscribe mechanism
- Honour opt-outs within 10 business days (or immediately, best practice)

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Multi-Step Follow-up Sequence",
  "nodes": [
    { "name": "CRM Trigger",              "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Fetch Contact",            "type": "n8n-nodes-base.hubspot" },
    { "name": "Fetch Owner (Rep)",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Normalize Fields",         "type": "n8n-nodes-base.set" },
    { "name": "Check Unsubscribe List",   "type": "n8n-nodes-base.googleSheets" },
    { "name": "Unsubscribed?",            "type": "n8n-nodes-base.if" },
    { "name": "Send Email Day 0",         "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 2 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply Day 2",        "type": "n8n-nodes-base.gmail" },
    { "name": "Replied or Progressed?",   "type": "n8n-nodes-base.if" },
    { "name": "Send Email Day 2",         "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 3 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply Day 5",        "type": "n8n-nodes-base.gmail" },
    { "name": "Replied or Progressed? 2", "type": "n8n-nodes-base.if" },
    { "name": "Send Email Day 5",         "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 5 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply Day 10",       "type": "n8n-nodes-base.gmail" },
    { "name": "Replied or Progressed? 3", "type": "n8n-nodes-base.if" },
    { "name": "Send Email Day 10",        "type": "n8n-nodes-base.gmail" },
    { "name": "Update CRM: Complete",     "type": "n8n-nodes-base.hubspot" },
    { "name": "Add CRM Note",             "type": "n8n-nodes-base.hubspot" },
    { "name": "Log to Google Sheets",     "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English
1. **Send from the rep's real address:** Use Gmail OAuth configured per rep, not a shared `noreply@` address. Replies must reach the rep's inbox.
2. **Vary send times:** Don't always send at the same time. Use a **Code** node before each send to pick a random time between 8 AM–11 AM in the lead's local timezone.
3. **Never send on weekends:** Add an IF check — `new Date().getDay()` returns 0 (Sunday) or 6 (Saturday) → add a **Wait** node until Monday morning.
4. **Subject line A/B testing:** Use n8n's random number feature to route 50% to Subject A and 50% to Subject B; log which drove more replies.
5. **Sequence for warm leads vs cold:** Create two versions — one for inbound leads (warmer, shorter, move faster) and one for cold outbound (longer, more value).
6. **Limit concurrent sequences per rep:** Add a check at Node 2 — if the rep already has >50 active sequences, delay the new one by 1 day to avoid inbox overload.
7. **Monitor bounce rates:** Add error handling on every Gmail send. Log bounced emails to a "Bounced" sheet and update `email_valid = false` in your CRM immediately.
8. **Re-engagement sequence:** For leads who completed the sequence without reply, wait 90 days and trigger a separate "we're back" workflow with fresh messaging.

### العربية
1. **أرسل من عنوان المندوب الحقيقي:** استخدم Gmail OAuth لكل مندوب على حدة، وليس بريداً مشتركاً. الردود يجب أن تصل لصندوق المندوب مباشرة.
2. **تنويع أوقات الإرسال:** لا ترسل دائماً في نفس الوقت. استخدم عقدة **Code** لاختيار وقت عشوائي بين 8 صباحاً و11 صباحاً بالتوقيت المحلي للعميل.
3. **لا ترسل في عطل نهاية الأسبوع:** أضف فحص IF — إذا كان اليوم السبت أو الأحد، انتظر حتى الاثنين صباحاً.
4. **اختبار A/B لعناوين الرسائل:** وجّه 50% من الإرسالات لعنوان A و50% لعنوان B وتتبع أيهما يولّد ردوداً أكثر.
5. **تسلسل للعملاء الدافئين والباردين:** أنشئ نسختين — واحدة للعملاء الواردين (أقصر وأسرع) وأخرى للتواصل الصادر البارد (أطول وأكثر قيمة).
6. **حدّ من التسلسلات المتزامنة لكل مندوب:** أضف فحصاً في العقدة الثانية — إذا كان لدى المندوب أكثر من 50 تسلسلاً نشطاً، أخّر الجديد يوماً واحداً.
7. **راقب معدلات الارتداد:** أضف معالجة أخطاء على كل إرسال. سجّل الرسائل المرتدة في ورقة "Bounced" وحدّث `email_valid = false` في CRM فوراً.
8. **تسلسل إعادة التفاعل:** للعملاء الذين أنهوا التسلسل دون رد، انتظر 90 يوماً ثم أطلق سير عمل منفصل بـ "رسائل عودة" جديدة.

---

## Timing Strategy | استراتيجية التوقيت

### English
The 0 → 2 → 5 → 10 day cadence works because:
- **Day 0:** While interest is freshest (they just filled a form or were just assigned)
- **Day 2:** Quick enough to seem responsive, long enough not to seem desperate
- **Day 5:** One business week in — a natural re-check point
- **Day 10:** Two weeks — enough time that re-engaging feels fresh, not annoying

For shorter sales cycles (e.g., SMB SaaS), compress to 0 → 1 → 3 → 7.  
For longer enterprise cycles, extend to 0 → 3 → 8 → 18 → 30.

### العربية
إيقاع 0 ← 2 ← 5 ← 10 أيام يعمل لأسباب واضحة:
- **اليوم 0:** الاهتمام في أعلى مستوياته
- **اليوم 2:** سريع بما يكفي للمتابعة دون إيحاء باليأس
- **اليوم 5:** أسبوع عمل كامل — نقطة إعادة تحقق طبيعية
- **اليوم 10:** أسبوعان — كافيان لأن تبدو الرسالة منعشة لا مزعجة

للمبيعات القصيرة (SaaS للشركات الصغيرة): اضغط إلى 0 ← 1 ← 3 ← 7.  
للمبيعات المؤسسية الطويلة: مد إلى 0 ← 3 ← 8 ← 18 ← 30.

---

## Expected Results | النتائج المتوقعة

| Metric | Manual Follow-up | Automated Sequence |
|---|---|---|
| Average follow-up touches per lead | 1.3 | 4 (all steps run) |
| Leads contacted within 24h of assignment | ~40% | 100% |
| Response rate (industry avg.) | 8–12% | 18–25% |
| Rep time spent on follow-up per week | 4–6 hours | 15 minutes (review only) |
| Leads that "go cold" uncontacted | ~35% | <2% |
| Breakup email response rate alone | N/A | 5–10% (consistently highest) |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score leads before entering the sequence so high-value leads get personal outreach instead of automation
- **Reply Detection & Handoff** — When a reply is detected, auto-create a CRM task for the rep with the reply context and suggested next step
- **Meeting Booked Confirmation** — When a Calendly invite is accepted mid-sequence, cancel remaining emails and send a pre-meeting prep email
- **Deal Stage Notifications** — Notify Slack when a sequence-generated lead moves to "Demo Scheduled" or "Proposal Sent"

---

*Built with n8n | Last updated: 2026-05-15*
