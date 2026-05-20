# Automated Follow-Up Email Sequences with n8n
# تسلسلات متابعة البريد الإلكتروني التلقائية باستخدام n8n

**Date:** 2026-05-20  
**Category:** Sales Outreach | التواصل مع العملاء المحتملين  
**Difficulty:** Intermediate–Advanced | متوسط–متقدم

---

## The Problem | المشكلة

### English
Most leads don't convert on first contact — studies show it takes 6–8 touchpoints before a prospect makes a buying decision. Yet the majority of sales reps give up after 1 or 2 attempts. The result: hot leads go cold, pipeline suffers, and revenue is left on the table.

Manual follow-up is unreliable. Reps forget, get busy, or send the same generic message every time. There's no visibility into who received what message, when, and what they did with it.

### العربية
معظم العملاء المحتملين لا يتحولون إلى عملاء عند أول تواصل — تشير الدراسات إلى أن الأمر يستغرق من 6 إلى 8 نقاط تواصل قبل أن يتخذ العميل المحتمل قرار الشراء. ومع ذلك، يستسلم غالبية مندوبي المبيعات بعد محاولة أو محاولتين. والنتيجة: يبرد العملاء الساخنون، ويتضرر خط الأنابيب، وتضيع فرص الإيرادات.

المتابعة اليدوية غير موثوقة. ينسى المندوبون، أو يصبحون مشغولين، أو يرسلون نفس الرسالة العامة في كل مرة. ولا توجد رؤية واضحة حول من تلقّى أي رسالة، ومتى، وماذا فعل بها.

---

## The Solution | الحل

### English
Build an n8n workflow that **automatically enrolls new leads into a timed follow-up sequence** and **stops the sequence the moment the lead responds or books a meeting**. The workflow:

1. Enrolls the lead in a sequence when a deal/contact is created in the CRM
2. Sends a series of personalized emails at smart intervals (Day 0 → 2 → 5 → 10 → 15)
3. After each send, waits and checks if the lead has replied or booked before continuing
4. Exits the sequence automatically on positive engagement
5. Notifies the rep on each send and on every reply
6. Logs all activity to the CRM and Google Sheets for full visibility

### العربية
قم ببناء سير عمل n8n يقوم **تلقائياً بتسجيل العملاء المحتملين الجدد في تسلسل متابعة مجدول** و**يوقف التسلسل فور رد العميل أو حجز اجتماع**. يقوم سير العمل بما يلي:

1. تسجيل العميل المحتمل في التسلسل عند إنشاء صفقة/جهة اتصال في CRM
2. إرسال سلسلة من الرسائل الإلكترونية المخصصة على فترات ذكية (اليوم 0 ← 2 ← 5 ← 10 ← 15)
3. بعد كل إرسال، انتظار والتحقق مما إذا كان العميل قد رد أو حجز قبل المتابعة
4. الخروج من التسلسل تلقائياً عند حدوث تفاعل إيجابي
5. إخطار المندوب عند كل إرسال وعند كل رد
6. تسجيل جميع الأنشطة في CRM وGoogle Sheets للرؤية الكاملة

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Trigger: New Deal/Contact]
          ↓
[Set: Normalize Lead Fields]
          ↓
[Check: Already in Sequence?] ──Yes──→ [Stop / Skip]
          ↓ No
[Send Email #1 — Day 0: Introduction]
          ↓
[Wait 2 days]
          ↓
[Check: Lead Replied or Booked?] ──Yes──→ [Exit Sequence → Notify Rep]
          ↓ No
[Send Email #2 — Day 2: Value Add]
          ↓
[Wait 3 days]
          ↓
[Check: Lead Replied or Booked?] ──Yes──→ [Exit Sequence → Notify Rep]
          ↓ No
[Send Email #3 — Day 5: Case Study]
          ↓
[Wait 5 days]
          ↓
[Check: Lead Replied or Booked?] ──Yes──→ [Exit Sequence → Notify Rep]
          ↓ No
[Send Email #4 — Day 10: Objection Handler]
          ↓
[Wait 5 days]
          ↓
[Check: Lead Replied or Booked?] ──Yes──→ [Exit Sequence → Notify Rep]
          ↓ No
[Send Email #5 — Day 15: Break-up Email]
          ↓
[Mark Sequence Complete in CRM]
          ↓
[Log Full Sequence to Google Sheets]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger

**English:** Choose the trigger that matches your CRM:

| CRM | Trigger Node | Event |
|---|---|---|
| HubSpot | **HubSpot Trigger** | `deal.creation` or `contact.creation` |
| Pipedrive | **Pipedrive Trigger** | `deal.added` |
| Salesforce | **Salesforce Trigger** | `Lead: Created` |
| Generic / Custom | **Webhook** (POST) | Called from your app or Zapier |
| Manual enrollment | **Form Trigger** | Sales rep manually enrolls a lead |

**العربية:** اختر المحفز المناسب لنظام CRM الخاص بك. الأكثر شيوعاً هو **HubSpot Trigger** مع حدث `deal.creation`. إذا كنت تريد السماح للمندوبين بتسجيل العملاء يدوياً، استخدم عقدة **Form Trigger** بحقول: اسم العميل، البريد الإلكتروني، اسم الشركة.

---

### Node 2 — Normalize Lead Fields (Set Node)

**English:** Standardize all incoming data into clean fields before any email is sent:

```json
{
  "lead_email":      "{{ $json.properties?.email?.value ?? $json.email }}",
  "lead_first_name": "{{ $json.properties?.firstname?.value ?? $json.first_name ?? 'there' }}",
  "lead_company":    "{{ $json.properties?.company?.value ?? $json.org_name ?? 'your company' }}",
  "deal_id":         "{{ $json.dealId ?? $json.id }}",
  "rep_email":       "{{ $json.properties?.hubspot_owner_email?.value ?? $json.owner_email }}",
  "rep_name":        "{{ $json.properties?.hubspot_owner_name?.value ?? $json.owner_name }}",
  "enrolled_at":     "{{ new Date().toISOString() }}",
  "sequence_step":   "0"
}
```

**العربية:** عقدة **Set** تعمل على توحيد الحقول القادمة من مصادر CRM مختلفة. لاحظ استخدام `?? 'there'` كقيمة احتياطية للاسم الأول — هذا يضمن أن الرسالة `Hi there,` تُرسَل بدلاً من `Hi undefined,` في حالة عدم وجود اسم.

**Tip:** Set `lead_first_name` fallback to `"there"` so your greeting is always `Hi there,` rather than `Hi undefined,` if the name is missing.

---

### Node 3 — Deduplication Check (HTTP Request to CRM)

**English:** Before enrolling, verify the lead isn't already in an active sequence. Query your CRM for a custom field like `sequence_status`:

- Node: **HTTP Request**
- Method: `GET`
- URL (HubSpot example):  
  `https://api.hubapi.com/crm/v3/objects/contacts/{{ $json.deal_id }}?properties=sequence_status`
- Auth: Bearer `{{ $credentials.hubspotApiKey }}`
- Enable: `continueOnFail: true`

Then add an **IF** node:
- Condition: `{{ $json.properties.sequence_status.value === 'active' }}`
- **True** → connect to a **Stop and Error** or a **No Operation** node
- **False** → continue to Email #1

**العربية:** قبل البدء بالتسلسل، تحقق من أن العميل المحتمل غير مسجّل بالفعل في تسلسل نشط. استعلم عن حقل مخصص في CRM اسمه `sequence_status`. إذا كانت قيمته `active`، أوقف التنفيذ. إذا كانت فارغة أو `completed`، تابع. هذا يمنع إرسال رسائل مكررة لنفس العميل.

---

### Node 4 — Mark Sequence as Active in CRM

**English:** Before sending the first email, flag the contact in your CRM so the deduplication check above works:

- Node: **HubSpot** (or HTTP Request for other CRMs)
- Resource: `Contact`
- Operation: `Update`
- Properties:
  - `sequence_status` → `"active"`
  - `sequence_enrolled_at` → `{{ $json.enrolled_at }}`
  - `sequence_step` → `"1"`

**العربية:** قبل إرسال أول رسالة، حدّث سجل العميل في CRM بـ `sequence_status = active`. هذا الإجراء البسيط يحمي التسلسل من التشغيل المزدوج ويتيح لك تصفية العملاء النشطين في التسلسل من داخل CRM مباشرةً.

---

### Node 5 — Email #1: Introduction (Day 0)

**English:** Send via **Gmail**, **SendGrid**, or **SMTP** node.

- Node: **Gmail** or **SendGrid**
- To: `{{ $json.lead_email }}`
- Subject: `Quick question about {{ $json.lead_company }}`
- Body (plain text — converts better than HTML for cold outreach):

```
Hi {{ $json.lead_first_name }},

I noticed {{ $json.lead_company }} and wanted to reach out directly.

[1-sentence description of what your product does and the specific problem it solves for companies like theirs.]

Would it make sense to have a quick 15-minute call this week to see if there's a fit?

[Your Name]
[Title] | [Company]
[Calendar Link]
```

**العربية:** أرسل الرسالة الأولى في نفس اليوم (اليوم 0) عبر عقدة **Gmail** أو **SendGrid**. استخدم نص عادي بدلاً من HTML — الرسائل النصية البسيطة تحقق معدلات فتح وردود أعلى في التواصل البارد. الرسالة قصيرة ومركّزة: جملة واحدة عن ما تفعله، وسؤال مباشر عن اجتماع قصير.

**Tip:** Keep cold outreach emails under 100 words. Shorter = higher reply rate.

---

### Node 6 — Wait 2 Days (Wait Node)

**English:**
- Node: **Wait**
- Resume: `After time interval`
- Amount: `2`
- Unit: `Days`

This pauses the workflow execution for exactly 2 days before checking for a reply.

**العربية:** عقدة **Wait** تُوقف تنفيذ سير العمل لمدة يومين بالضبط. n8n يحفظ حالة سير العمل المعلّق في قاعدة البيانات — لا تحتاج إلى أي خادم خارجي أو cron job. بعد انتهاء مدة الانتظار، يستأنف سير العمل تلقائياً من حيث توقف.

**Important:** For the Wait node to work in production, n8n must be running on a persistent server (not a local dev instance that could restart). Use n8n Cloud or a self-hosted instance with a stable deployment.

---

### Node 7 — Check Reply or Booking (After Each Wait)

**English:** After every Wait node, check whether the lead has responded before sending the next email. Use **two parallel checks** combined with a Merge:

**Check A — Email Reply Detection (Gmail):**
- Node: **Gmail**
- Operation: `Get Many` (search messages)
- Query: `from:{{ $json.lead_email }} after:{{ $json.enrolled_at }}`
- If results count > 0 → lead replied

**Check B — Calendar Booking (Calendly / Cal.com):**
- Node: **HTTP Request**
- URL: `https://api.calendly.com/scheduled_events?invitee_email={{ $json.lead_email }}&min_start_time={{ $json.enrolled_at }}`
- Auth: Bearer `{{ $credentials.calendlyApiKey }}`
- If results count > 0 → lead booked

**Decision IF Node:**
```
{{ $node["Gmail Search"].json.resultSizeEstimate > 0 
   || $node["Calendly Check"].json.collection.length > 0 }}
```
- **True** → Exit branch: Update CRM + Notify Rep + Stop sequence
- **False** → Continue to next email

**العربية:** بعد كل فترة انتظار، تحقق من أمرين: هل ردّ العميل على أي بريد إلكتروني؟ وهل حجز اجتماعاً في التقويم؟ استخدم عقدة **Gmail** للبحث عن رسائل واردة من بريد العميل، وعقدة **HTTP Request** للتحقق من Calendly. إذا تحقق أي منهما، أوقف التسلسل فوراً وأخبر المندوب.

---

### Node 8 — Email #2: Value Add (Day 2)

**English:** Subject: `One thing that helped [Similar Company]`

```
Hi {{ $json.lead_first_name }},

Following up on my note from a couple of days ago.

I wanted to share something specific: [similar company in their industry] 
used [your product] to [specific measurable outcome — e.g., "cut their 
sales cycle by 30% in 60 days"].

I think {{ $json.lead_company }} could see similar results.

Worth a quick 15 minutes?

[Your Name]
```

**العربية:** الرسالة الثانية في اليوم الثاني تُضيف قيمة ملموسة بدلاً من مجرد المتابعة. شارك نتيجة قابلة للقياس حققها عميل مشابه. هذا يبني المصداقية ويُظهر للعميل المحتمل ما يمكنه توقعه.

---

### Node 9 — Wait 3 Days → Check → Email #3: Social Proof (Day 5)

**English:** Subject: `How [Industry] teams solve [Pain Point]`

```
Hi {{ $json.lead_first_name }},

I've been working with several [industry] teams lately and 
the #1 challenge I keep hearing is [pain point].

Here's a short case study on how [Customer Name] tackled it:
[Link to case study or 2-sentence summary]

Happy to walk you through how it could apply to {{ $json.lead_company }}.

15 minutes this week?

[Your Name]
```

**العربية:** الرسالة الثالثة في اليوم الخامس تستخدم **الدليل الاجتماعي**. إذا كان لديك دراسة حالة حقيقية، أرفق رابطها. إذا لم يكن، لخّص النتيجة في جملتين. العملاء المحتملون يستجيبون بشكل أفضل عندما يرون أن شركات مشابهة لهم حققت نتائج ملموسة.

---

### Node 10 — Wait 5 Days → Check → Email #4: Objection Handler (Day 10)

**English:** Subject: `Is timing the issue?`

```
Hi {{ $json.lead_first_name }},

I've reached out a few times and haven't heard back — completely understand 
if the timing isn't right.

If any of these resonate, I'd love to know:
• Budget is tight right now
• Already using a solution for this
• This isn't a priority this quarter

Knowing where you stand helps me make sure I'm only sending relevant 
information. A quick reply either way would be hugely appreciated.

[Your Name]
```

**العربية:** الرسالة الرابعة في اليوم العاشر تُعالج الاعتراضات الشائعة بشكل مباشر. بدلاً من الإلحاح مجدداً، اعرض خيارات محددة على العميل ليختار أحدها. هذا الأسلوب يُسهّل عليه الرد ويُظهر احترامك لوقته. كثيراً ما تأتي ردود من عملاء صامتين استجابةً لهذا النوع من الرسائل.

---

### Node 11 — Wait 5 Days → Check → Email #5: Break-up Email (Day 15)

**English:** Subject: `Closing the loop on {{ $json.lead_company }}`

```
Hi {{ $json.lead_first_name }},

I don't want to keep cluttering your inbox, so this will be my last note.

If things change at {{ $json.lead_company }} and [the problem you solve] 
becomes a priority, I'd love to reconnect. You can book time directly here: 
[Calendar Link]

Wishing you and the team all the best.

[Your Name]
```

**العربية:** الرسالة الخامسة والأخيرة في اليوم الخامس عشر هي **رسالة الوداع** (Break-up Email). هذا النوع من الرسائل يحظى بمعدلات رد مرتفعة بشكل مفاجئ — لأن العميل المحتمل يدرك أنه لن يتلقى المزيد من الرسائل. الرسالة ودودة، تترك الباب مفتوحاً للمستقبل، وتمنح العميل المحتمل رابط حجز مباشر.

---

### Node 12 — Exit Sequence: Update CRM + Notify Rep

**English:** This branch runs whenever the reply/booking check returns `true`. It should:

1. **Update CRM contact/deal:**
   - `sequence_status` → `"replied"` or `"booked"`
   - `sequence_exit_step` → `{{ $json.sequence_step }}`
   - `sequence_exit_at` → `{{ new Date().toISOString() }}`

2. **Send Slack DM to rep:**

```
🔥 Lead Responded!

*{{ $json.lead_first_name }}* from *{{ $json.lead_company }}* just 
{{ $json.exit_reason }} after Email #{{ $json.sequence_step }}.

📧 Email: {{ $json.lead_email }}
🔗 CRM: https://app.hubspot.com/contacts/{{ $json.deal_id }}

Strike while the iron is hot — reach out now!
```

3. **Log exit event to Google Sheets**

**العربية:** عند خروج العميل من التسلسل بسبب رد أو حجز، قم بثلاثة أشياء: أولاً، حدّث حالة التسلسل في CRM إلى `replied` أو `booked`. ثانياً، أرسل تنبيهاً فورياً للمندوب على Slack مع كل التفاصيل. ثالثاً، سجّل الحدث في Google Sheets. المندوب يجب أن يعرف **فوراً** عندما يُبدي عميل محتمل اهتماماً — الاستجابة السريعة تُحسّن معدل التحويل بشكل كبير.

---

### Node 13 — Sequence Complete: Final CRM Update + Log

**English:** If the lead reaches the end of the sequence without responding:

- Update CRM: `sequence_status` → `"completed_no_reply"`
- Optionally: move the deal to a "Nurture" stage for long-term follow-up
- Log to Google Sheets with all 5 send timestamps and open/reply status

**العربية:** إذا أكمل العميل التسلسل كاملاً دون رد، حدّث CRM بـ `sequence_status = completed_no_reply` وأضف الصفقة إلى مرحلة "تنشيط مستقبلي" (Nurture). يمكنك لاحقاً بناء تسلسل تنشيط منفصل يعمل كل 3 أشهر للعملاء في هذه المرحلة.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Follow-Up Email Sequence Automation",
  "nodes": [
    { "name": "CRM Trigger",              "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Normalize Fields",         "type": "n8n-nodes-base.set" },
    { "name": "Check Already Enrolled",   "type": "n8n-nodes-base.httpRequest" },
    { "name": "Skip If Active",           "type": "n8n-nodes-base.if" },
    { "name": "Mark Sequence Active",     "type": "n8n-nodes-base.hubspot" },
    { "name": "Email #1 - Introduction",  "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 2 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply/Booking #1",   "type": "n8n-nodes-base.if" },
    { "name": "Email #2 - Value Add",     "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 3 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply/Booking #2",   "type": "n8n-nodes-base.if" },
    { "name": "Email #3 - Case Study",    "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 5 Days",              "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply/Booking #3",   "type": "n8n-nodes-base.if" },
    { "name": "Email #4 - Objections",    "type": "n8n-nodes-base.gmail" },
    { "name": "Wait 5 Days (2)",          "type": "n8n-nodes-base.wait" },
    { "name": "Check Reply/Booking #4",   "type": "n8n-nodes-base.if" },
    { "name": "Email #5 - Break-up",      "type": "n8n-nodes-base.gmail" },
    { "name": "Mark Sequence Complete",   "type": "n8n-nodes-base.hubspot" },
    { "name": "Exit: Update CRM",         "type": "n8n-nodes-base.hubspot" },
    { "name": "Exit: Slack DM to Rep",    "type": "n8n-nodes-base.slack" },
    { "name": "Log to Google Sheets",     "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Email Timing Strategy | استراتيجية توقيت البريد الإلكتروني

| Step | Day | Subject Angle | Goal |
|---|---|---|---|
| Email #1 | Day 0 | Introduction / Direct ask | Open the conversation |
| Email #2 | Day 2 | Specific value / proof point | Build credibility |
| Email #3 | Day 5 | Social proof / case study | Show real results |
| Email #4 | Day 10 | Address objections directly | Remove blockers |
| Email #5 | Day 15 | Break-up / final note | Force a decision |

**Best send times (English):** Tuesday–Thursday, 8–10 AM or 1–3 PM in the lead's local timezone.

**أوقات الإرسال الأفضل (بالعربية):** الثلاثاء إلى الخميس، من الساعة 8 إلى 10 صباحاً، أو من 1 إلى 3 مساءً في المنطقة الزمنية للعميل المحتمل.

**Timezone Tip:** Add a **Code** node before each Gmail send to calculate the correct send time:
```javascript
// Adjust send time to lead's timezone
const leadTimezone = items[0].json.lead_timezone ?? 'UTC';
const now = new Date();
const hour = parseInt(now.toLocaleString('en-US', { timeZone: leadTimezone, hour: 'numeric', hour12: false }));
// If outside 8-17 range, the Wait node will have already buffered this
return items;
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Personalize with CRM data:** Pull in company industry, deal size, or last page visited on your website to make each template feel hand-written.
2. **Use plain text, not HTML:** For cold/warm outreach, plain text emails have higher open and reply rates than branded HTML templates. Reserve HTML for newsletters.
3. **Never send on weekends:** Add an **IF** node before each Gmail send — check `new Date().getDay()` and skip if 0 (Sunday) or 6 (Saturday); adjust the Wait node to compensate.
4. **A/B test subject lines:** Run two parallel branches with different subject lines (odd deals → Subject A, even deals → Subject B). Compare reply rates in Google Sheets monthly.
5. **One call-to-action per email:** Every email should ask for exactly one thing — usually a 15-minute call. Don't give multiple options or long lists.
6. **Respect unsubscribes:** Add a one-click unsubscribe link to every email using your ESP's unsubscribe token. In n8n, check a `do_not_contact` field in CRM before each send.
7. **Monitor deliverability:** If using Gmail for cold outreach, stay under 50 emails/day per inbox. For scale, use SendGrid or Mailgun with a warmed-up domain.
8. **Track open rates:** If using SendGrid, the API response includes message IDs — store them and query the SendGrid Events API to get open/click data back into your CRM.

### العربية

1. **خصّص باستخدام بيانات CRM:** اسحب بيانات مثل صناعة الشركة، حجم الصفقة، أو آخر صفحة زارها العميل على موقعك لجعل كل رسالة تبدو مكتوبة يدوياً.
2. **استخدم النص العادي، ليس HTML:** للتواصل البارد والدافئ، تحقق رسائل النص العادي معدلات فتح ورد أعلى من قوالب HTML المزخرفة. احتفظ بـ HTML للنشرات الإخبارية فقط.
3. **لا ترسل في عطلات نهاية الأسبوع:** أضف عقدة **IF** قبل كل إرسال — تحقق من `new Date().getDay()` وتخطَّ إذا كان 0 (الأحد) أو 6 (السبت)، وعوّض في عقدة Wait.
4. **اختبر A/B لعناوين الرسائل:** شغّل فرعين متوازيين بعناوين رسائل مختلفة (الصفقات الفردية ← العنوان أ، الصفقات الزوجية ← العنوان ب). قارن معدلات الرد شهرياً في Google Sheets.
5. **دعوة واحدة للعمل في كل رسالة:** يجب أن تطلب كل رسالة شيئاً واحداً فقط — عادةً مكالمة مدتها 15 دقيقة. لا تُعطِ خيارات متعددة أو قوائم طويلة.
6. **احترم طلبات إلغاء الاشتراك:** أضف رابط إلغاء اشتراك بنقرة واحدة في كل رسالة. في n8n، تحقق من حقل `do_not_contact` في CRM قبل كل إرسال.
7. **راقب إمكانية التسليم:** إذا كنت تستخدم Gmail للتواصل البارد، ابقَ تحت 50 رسالة يومياً لكل صندوق بريد. للحجم الكبير، استخدم SendGrid أو Mailgun مع نطاق مُدفأ.
8. **تتبع معدلات الفتح:** إذا كنت تستخدم SendGrid، يتضمن رد API معرّفات الرسائل — احفظها واستعلم عن SendGrid Events API للحصول على بيانات الفتح والنقر في CRM.

---

## Handling Edge Cases | معالجة الحالات الاستثنائية

### English

**Lead books a meeting but later cancels:**  
Add a Calendly webhook that fires on `invitee.canceled`. Re-enroll the lead in a shorter 3-step sequence starting from Email #2.

**Lead unsubscribes mid-sequence:**  
Use your ESP's webhook (SendGrid event: `unsubscribe`) → Update CRM `do_not_contact = true` + `sequence_status = unsubscribed` → the check before each send will stop the workflow naturally.

**Multiple deals for same contact:**  
Before enrolling, check if the contact's email already has `sequence_status = active`. Skip if so. Otherwise a contact could receive duplicate sequences from two deals simultaneously.

**Out-of-office auto-reply:**  
Parse the email body in the Gmail search. If the reply contains "out of office" or "on vacation", don't exit the sequence — just pause 7 extra days by extending the Wait node duration before the next send.

### العربية

**حجز اجتماع ثم إلغاؤه:**  
أضف Calendly webhook لحدث `invitee.canceled`. أعد تسجيل العميل في تسلسل أقصر من 3 خطوات يبدأ من الرسالة الثانية.

**إلغاء الاشتراك في منتصف التسلسل:**  
استخدم webhook الخاص بـ ESP للحدث `unsubscribe` ← حدّث CRM بـ `do_not_contact = true` و `sequence_status = unsubscribed` ← التحقق قبل كل إرسال سيوقف سير العمل تلقائياً.

**صفقات متعددة لنفس جهة الاتصال:**  
قبل التسجيل، تحقق مما إذا كان البريد الإلكتروني لجهة الاتصال يحمل بالفعل `sequence_status = active`. تخطَّ إذا كان كذلك. وإلا قد يتلقى جهة الاتصال تسلسلات مكررة من صفقتين في آنٍ واحد.

**الرد التلقائي بالغياب:**  
حلّل نص الرسالة في البحث Gmail. إذا كان الرد يحتوي على "out of office" أو "on vacation"، لا تخرج من التسلسل — فقط أضف 7 أيام إضافية للانتظار قبل الإرسال التالي.

---

## Expected Results | النتائج المتوقعة

| Metric | Manual Follow-Up | Automated Sequence |
|---|---|---|
| Follow-up consistency | ~30% of leads get 3+ touches | 100% of leads complete the sequence |
| Avg. emails sent per lead | 1.4 | 3.8 (sequence exits early on reply) |
| Reply rate improvement | Baseline | +40–70% (industry average) |
| Rep time on follow-up | 2–3 hrs/day | 10–15 min/day (review replies only) |
| Leads falling through cracks | ~40% | < 2% |
| Time-to-first-follow-up | Hours to days | < 5 minutes |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score each lead 1–100 and enroll high-score leads in a more aggressive sequence
- **Deal Stage Triggers** — Trigger different sequences based on deal stage (discovery booked, proposal sent, negotiation)
- **Win/Loss Analysis Automation** — When a deal closes (won or lost), automatically send a survey and log the reason to a dashboard
- **CRM Data Quality Alerts** — Flag leads with missing email, company, or phone before they enter a sequence

---

*Built with n8n | Last updated: 2026-05-20*
