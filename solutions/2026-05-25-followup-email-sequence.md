# Automated Multi-Step Follow-up Email Sequences with n8n
# أتمتة سلاسل البريد الإلكتروني للمتابعة متعددة الخطوات باستخدام n8n

**Date:** 2026-05-25  
**Category:** Lead Nurturing | رعاية العملاء المحتملين  
**Difficulty:** Intermediate–Advanced | متوسط إلى متقدم

---

## The Problem | المشكلة

### English
Most leads don't convert on the first contact. Research shows it takes **5–8 touchpoints** before a prospect makes a decision — yet the majority of sales reps give up after one or two emails. Manual follow-up is inconsistent: some reps follow up obsessively while others forget entirely. And when a prospect finally replies after day 6, the rep often has no idea which message triggered the response.

The result: deals die in silence, not because the prospect wasn't interested, but because nobody followed up at the right time with the right message.

### العربية
معظم العملاء المحتملين لا يتحولون إلى عملاء عند أول تواصل. تشير الأبحاث إلى أن الأمر يحتاج من **5 إلى 8 نقاط تواصل** قبل أن يتخذ العميل قراره — ومع ذلك، يستسلم معظم مندوبي المبيعات بعد رسالة أو رسالتين. المتابعة اليدوية غير متسقة: بعض المندوبين يتابعون بشكل مفرط بينما ينسى آخرون تماماً. والنتيجة: تموت الصفقات في صمت، ليس لأن العميل لم يكن مهتماً، بل لأن أحداً لم يتابع في الوقت المناسب بالرسالة المناسبة.

---

## The Solution | الحل

### English
Build an n8n workflow that launches a **timed, personalized email sequence** the moment a lead is assigned or a deal is created. The sequence:
- Sends **5 emails** over 14 days (Day 1, 3, 5, 8, 14)
- **Automatically stops** if the prospect replies, books a meeting, or clicks a key link
- **Branches** based on prospect behavior (opener vs. non-opener)
- Logs every touchpoint to the CRM and a Google Sheet for reporting

### العربية
ابنِ سير عمل n8n يُطلق **سلسلة بريد إلكتروني مجدولة وشخصية** فور تعيين عميل محتمل أو إنشاء صفقة. السلسلة:
- ترسل **5 رسائل بريد إلكتروني** على مدار 14 يوماً (اليوم 1، 3، 5، 8، 14)
- **تتوقف تلقائياً** إذا رد العميل أو حجز اجتماعاً أو نقر على رابط مهم
- **تتفرع** بناءً على سلوك العميل (من فتح البريد مقابل من لم يفتحه)
- تسجّل كل نقطة تواصل في CRM وفي Google Sheets للتقارير

---

## Workflow Architecture | هيكل سير العمل

```
[Trigger: New Lead / Deal Created]
           ↓
    [Set Sequence Data]
           ↓
    [Send Email #1 — Day 0]
           ↓
    [Wait 2 Days]
           ↓
    [Check: Did Prospect Reply or Convert?]
       ↙          ↘
  [YES: Stop]   [NO: Continue]
                    ↓
           [Send Email #2 — Day 3]
                    ↓
           [Wait 2 Days]
                    ↓
    [Check: Did Prospect Reply or Convert?]
       ↙          ↘
  [YES: Stop]   [NO: Continue]
                    ↓
           [Send Email #3 — Day 5 — Value Add]
                    ↓
           [Wait 3 Days]
                    ↓
    [Check: Did Prospect Reply or Convert?]
       ↙          ↘
  [YES: Stop]   [NO: Continue]
                    ↓
           [Send Email #4 — Day 8 — Social Proof]
                    ↓
           [Wait 6 Days]
                    ↓
    [Check: Did Prospect Reply or Convert?]
       ↙          ↘
  [YES: Stop]   [NO: Break-Up Email #5 — Day 14]
                              ↓
                    [Update CRM: Sequence Completed]
                    [Log All Touchpoints → Google Sheets]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger

**English:** Choose how the sequence starts:

| Scenario | Trigger Node |
|---|---|
| New lead assigned in HubSpot | **HubSpot Trigger** → event: `contact.propertyChange` → property: `hubspot_owner_id` |
| New deal created in Pipedrive | **Pipedrive Trigger** → event: `deal.added` |
| Webhook from lead routing workflow | **Webhook** — chain from your routing workflow's final node |
| Manual list import | **Google Sheets Trigger** → watches a new-row event on an import sheet |

**العربية:** اختر كيف تبدأ السلسلة. إذا كان لديك بالفعل سير عمل لتوجيه العملاء المحتملين (Lead Routing)، يمكنك توصيل هذا السير من نهاية ذلك السير مباشرةً عبر Webhook. هذا يجعل السلسلتين تعملان معاً كمنظومة متكاملة.

---

### Node 2 — Set Sequence Data (Set Node)

**English:** Normalize the incoming data and set sequence metadata:

```json
{
  "prospect_email":   "{{ $json.email ?? $json.person.email[0].value }}",
  "prospect_name":    "{{ $json.firstname ?? $json.person.name.split(' ')[0] }}",
  "company_name":     "{{ $json.company ?? $json.organization.name ?? 'your company' }}",
  "assigned_rep":     "{{ $json.assigned_rep_name ?? $json.owner.name }}",
  "rep_email":        "{{ $json.assigned_rep_email ?? $json.owner.email }}",
  "rep_first_name":   "{{ ($json.assigned_rep_name ?? $json.owner.name).split(' ')[0] }}",
  "crm_record_id":    "{{ $json.hs_object_id ?? $json.id }}",
  "sequence_started": "{{ new Date().toISOString() }}",
  "sequence_step":    "1",
  "sequence_active":  "true"
}
```

**العربية:** استخدم عقدة **Set** لتوحيد البيانات من أي مصدر. المتغيرات المهمة هنا هي بريد العميل المحتمل واسمه واسم الشركة، إلى جانب بيانات المندوب المعيَّن. تخصيص الرسائل باسم المندوب (وليس "فريق المبيعات") يزيد معدلات الرد بشكل ملحوظ.

---

### Node 3 — Send Email #1 (Day 0 — The Introduction)

**English:** Use the **Gmail** node (or **SMTP / SendGrid / Mailgun**):

- **Operation:** Send Email  
- **From:** `{{ $json.rep_email }}`  
- **From Name:** `{{ $json.assigned_rep }}`  
- **To:** `{{ $json.prospect_email }}`  
- **Subject:** `Quick question about {{ $json.company_name }}`  
- **Body (HTML):**

```html
Hi {{ $json.prospect_name }},

I noticed {{ $json.company_name }} and wanted to reach out personally.

We help sales teams like yours [key benefit in one sentence — e.g., "cut time-to-contact by 80% using automated lead routing"].

Would it make sense to connect for a quick 15-minute call this week to see if we could help?

[Book a time here → https://cal.com/{{ $json.rep_first_name.toLowerCase() }}]

Best,
{{ $json.rep_first_name }}
{{ $json.assigned_rep }}
```

**Tip:** Keep Email #1 short — 5 sentences max. The only goal is to get a reply or a booking. No attachments, no feature lists.

**العربية:** الرسالة الأولى يجب أن تكون **قصيرة جداً** — 5 جمل كحد أقصى. هدفها الوحيد هو الحصول على رد أو حجز اجتماع. لا مرفقات، لا قوائم مميزات. خصّصها باسم العميل المحتمل وشركته. إرسالها من بريد المندوب الشخصي (وليس `noreply@`) يزيد معدل الفتح بنسبة كبيرة.

---

### Node 4 — Wait 2 Days (Wait Node)

**English:** Add a **Wait** node:
- **Wait:** `2 days`  
- **Resume:** `At a specific time` → set to business hours (e.g., 9:00 AM in the prospect's timezone if you know it, otherwise use your timezone)

**Important:** The n8n workflow execution is **paused** during the wait — it doesn't consume resources. This is n8n's native time-based resumption.

**العربية:** عقدة **Wait** تُوقف تنفيذ سير العمل مؤقتاً دون استهلاك موارد. بعد يومين، يستأنف تلقائياً. تأكد من أنك تُرسل الرسائل خلال ساعات العمل وليس في منتصف الليل — استخدم خيار "Resume At Specific Time" لضبط وقت الإرسال.

---

### Node 5 — Check: Has Prospect Converted? (HTTP Request + IF Node)

**English:** Before each follow-up, check the CRM to see if the prospect has replied, booked a meeting, or been moved to a later deal stage. This is the **stop condition**.

**Step A — Check CRM Status (HTTP Request):**
```
Method: GET
URL: https://api.hubapi.com/crm/v3/objects/contacts/{{ $json.crm_record_id }}?properties=lifecyclestage,hs_email_replied,notes_last_contacted
Auth: Bearer {{ $credentials.hubspot.accessToken }}
```

**Step B — Evaluate (IF Node):**
```
Condition 1: {{ $json.properties.lifecyclestage }} equals "customer"
Condition 2: {{ $json.properties.hs_email_replied }} equals "true"
Condition 3: {{ $json.properties.notes_last_contacted }} is not empty
→ IF any condition is TRUE: route to [Stop Sequence]
→ IF all FALSE: route to [Send Next Email]
```

**العربية:** قبل إرسال كل رسالة متابعة، تحقق من CRM لمعرفة ما إذا كان العميل المحتمل قد رد أو حجز اجتماعاً أو تقدم في مراحل الصفقة. هذا هو **شرط التوقف** الأساسي. استخدم عقدة **HTTP Request** للاستعلام عن HubSpot أو Pipedrive، ثم عقدة **IF** لتقييم النتائج.

---

### Node 6 — Stop Sequence Branch (Set + HubSpot Update)

**English:** When the prospect has converted, stop the sequence and log it:

**Set Node:**
```json
{
  "sequence_active":   "false",
  "sequence_stopped_reason": "Prospect replied or converted",
  "sequence_stopped_at": "{{ new Date().toISOString() }}"
}
```

**HubSpot Update Node:**
- Property: `email_sequence_active` → `false`
- Property: `email_sequence_stop_reason` → `{{ $json.sequence_stopped_reason }}`

Then terminate the workflow branch (no further nodes connected).

**العربية:** عند توقف السلسلة، سجّل السبب في CRM. هذا يمنع إزعاج العميل المحتمل الذي رد بالفعل أو أصبح عميلاً برسائل آلية غير مرغوب فيها. التوقف الذكي بنفس أهمية البدء الذكي.

---

### Node 7 — Send Email #2 (Day 3 — The Follow-Up)

**English:** If the prospect hasn't converted, send a gentle follow-up:

- **Subject:** `Re: Quick question about {{ $json.company_name }}`  
- **Body:**

```html
Hi {{ $json.prospect_name }},

Just wanted to make sure my previous email didn't get buried.

Many teams in [industry] are using our solution to [specific outcome — e.g., "reduce manual lead routing time from hours to seconds"].

Would a 15-minute call be worthwhile?

{{ $json.rep_first_name }}
```

**Tip:** Use `Re:` in the subject line. It increases open rates by 30–50% because it looks like part of an ongoing thread.

**العربية:** استخدم `Re:` في سطر الموضوع — فهو يبدو وكأنه جزء من محادثة جارية مما يزيد معدلات الفتح بنسبة 30–50%. الرسالة الثانية يجب أن تكون أقصر من الأولى وأكثر تحديداً بشأن النتيجة التي يحصل عليها العميل.

---

### Node 8 — Wait 2 Days + Check Again

Repeat the same **Wait (2 days)** → **Check CRM** → **IF** pattern from Nodes 4–5.

---

### Node 9 — Send Email #3 (Day 5 — Value Add)

**English:** Shift from selling to giving. Provide something genuinely useful:

- **Subject:** `[Resource] Something useful for {{ $json.company_name }}`  
- **Body:**

```html
Hi {{ $json.prospect_name }},

No pressure to reply — I just thought this might be useful for your team:

[Link to a relevant blog post, case study, or template]

This shows how [similar company] achieved [specific result] using a similar approach.

Happy to walk you through how this could apply to {{ $json.company_name }} if the timing is right.

{{ $json.rep_first_name }}
```

**العربية:** الرسالة الثالثة تتحول من البيع إلى العطاء. أرسل شيئاً مفيداً فعلاً — دراسة حالة لشركة مماثلة، أو قالب، أو مقال ذو صلة. هذا يبني الثقة ويُظهر أنك تفهم مجال عمل العميل المحتمل، حتى لو لم يرد على الفور.

---

### Node 10 — Wait 3 Days + Check Again

**Wait (3 days)** → **Check CRM** → **IF** (same pattern).

---

### Node 11 — Send Email #4 (Day 8 — Social Proof)

**English:** Use a proof-based approach to rebuild credibility:

- **Subject:** `How [Similar Company] achieved [Result]`  
- **Body:**

```html
Hi {{ $json.prospect_name }},

Thought you'd find this relevant:

[Customer Name], a [similar company type], was facing [problem similar to what the prospect likely faces]. In [timeframe], they achieved [specific measurable result] using our solution.

Full story here: [link]

Worth a quick chat to see if similar results are possible for {{ $json.company_name }}?

{{ $json.rep_first_name }}
```

**العربية:** الرسالة الرابعة تعتمد على الإثبات الاجتماعي. استخدم قصة نجاح حقيقية لشركة مماثلة مع نتيجة قابلة للقياس. العملاء المحتملون يثقون بتجارب الآخرين أكثر من وعود البائع. كن محدداً: "زادت مبيعاتها 40% في 3 أشهر" أفضل من "حسّنت نتائجها".

---

### Node 12 — Wait 6 Days + Final Check

**Wait (6 days)** → **Check CRM** → **IF** (same pattern).

---

### Node 13 — Send Email #5 (Day 14 — The Break-Up Email)

**English:** The break-up email is counterintuitively your **highest-converting email**. It signals scarcity and triggers decision-making:

- **Subject:** `Closing the loop on {{ $json.company_name }}`  
- **Body:**

```html
Hi {{ $json.prospect_name }},

I've reached out a few times but haven't heard back, so I'll assume the timing isn't right.

I'll stop reaching out — I don't want to be a nuisance.

If things change and [core pain point] becomes a priority, feel free to reach out anytime: {{ $json.rep_email }}

Wishing you and the {{ $json.company_name }} team all the best.

{{ $json.rep_first_name }}
```

**Tip:** Do NOT include a CTA link in this email. The absence of a hard sell is what makes it work.

**العربية:** رسالة "الوداع" هي بشكل مثير للاهتمام **أعلى الرسائل في معدل التحويل**. إنها تُشعر العميل المحتمل بأنه على وشك فقدان الفرصة (FOMO)، وكثيراً ما تثير ردوداً من أناس لم يردوا طوال السلسلة. **لا تضع رابط CTA في هذه الرسالة** — غياب المحاولة البيعية هو ما يجعلها تنجح.

---

### Node 14 — Update CRM: Sequence Complete

**English:** After Email #5 (whether sent or skipped via stop), update the CRM:

- **HubSpot Node → Contact: Update**
  - `email_sequence_active` → `false`
  - `email_sequence_completed_at` → `{{ new Date().toISOString() }}`
  - `email_sequence_emails_sent` → `{{ $json.sequence_step }}`
  - `lifecyclestage` → `lead` (keep as lead for re-engagement later)

**العربية:** بعد اكتمال السلسلة، حدّث CRM بعدد الرسائل المُرسلة وتاريخ الانتهاء. هذا يساعد في التقارير: كم عميلاً محتملاً أكمل السلسلة الكاملة؟ وكم رداً جاء بعد أي رسالة بالتحديد؟

---

### Node 15 — Log to Google Sheets

**English:** Append a row after each email is sent (place this after every Send Email node):

- **Google Sheets Node → Append Row**
- Sheet: `Sequence Log`

| Column | Value |
|---|---|
| Timestamp | `{{ new Date().toISOString() }}` |
| Prospect Email | `{{ $json.prospect_email }}` |
| Prospect Name | `{{ $json.prospect_name }}` |
| Company | `{{ $json.company_name }}` |
| Sequence Step | `{{ $json.sequence_step }}` |
| Email Subject | `{{ $json.email_subject }}` |
| Assigned Rep | `{{ $json.assigned_rep }}` |
| Status | `Sent` |

**العربية:** سجّل كل رسالة مُرسلة في Google Sheets. بمرور الوقت، ستتمكن من رؤية أي رسالة في السلسلة تحقق أفضل معدلات الرد، وأي مندوب يحقق أفضل نتائج، وما متوسط عدد نقاط التواصل قبل التحويل.

---

## Handling Replies — The Loop-Closing Trigger | معالجة الردود

### English
The sequence uses a **polling check** against the CRM to detect replies. For a more real-time approach, add a **separate trigger workflow**:

1. **Gmail Trigger** → watches `rep_email` inbox for new emails from `prospect_email`
2. **IF Node** → subject contains `Re:` AND sender matches prospect
3. **HubSpot Update** → set `hs_email_replied = true`
4. **Slack Notification** → `@rep_name: 🎉 {{ prospect_name }} just replied! Check your inbox.`

This second workflow runs in parallel and updates the CRM flag that the sequence checks before every email.

### العربية
السلسلة تتحقق من CRM قبل كل رسالة للكشف عن الردود. لكن لنهج أكثر فورية، أضف **سير عمل منفصل** لمراقبة صندوق البريد الوارد:

1. **Gmail Trigger** ← يراقب صندوق بريد المندوب بحثاً عن رسائل من العميل المحتمل
2. **IF Node** ← الموضوع يحتوي على `Re:` والمُرسِل يطابق العميل المحتمل
3. **HubSpot Update** ← ضبط `hs_email_replied = true`
4. **Slack Notification** ← `@rep_name: 🎉 {{ prospect_name }} just replied! Check your inbox.`

هذا السير الثاني يعمل بالتوازي ويحدّث علامة CRM التي تفحصها السلسلة الرئيسية قبل كل بريد إلكتروني.

---

## Complete Workflow Node List | قائمة عقد سير العمل الكاملة

```json
{
  "name": "Follow-up Email Sequence Automation",
  "nodes": [
    { "name": "Trigger: New Lead Assigned",     "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Set Sequence Data",              "type": "n8n-nodes-base.set" },
    { "name": "Send Email #1 — Introduction",   "type": "n8n-nodes-base.gmail" },
    { "name": "Log Step 1",                     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 2 Days",                    "type": "n8n-nodes-base.wait" },
    { "name": "Check CRM — Step 1",             "type": "n8n-nodes-base.httpRequest" },
    { "name": "IF: Converted After Step 1?",    "type": "n8n-nodes-base.if" },
    { "name": "Stop Sequence (Step 1)",         "type": "n8n-nodes-base.set" },
    { "name": "Send Email #2 — Follow-Up",      "type": "n8n-nodes-base.gmail" },
    { "name": "Log Step 2",                     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 2 Days (2)",                "type": "n8n-nodes-base.wait" },
    { "name": "Check CRM — Step 2",             "type": "n8n-nodes-base.httpRequest" },
    { "name": "IF: Converted After Step 2?",    "type": "n8n-nodes-base.if" },
    { "name": "Stop Sequence (Step 2)",         "type": "n8n-nodes-base.set" },
    { "name": "Send Email #3 — Value Add",      "type": "n8n-nodes-base.gmail" },
    { "name": "Log Step 3",                     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 3 Days",                    "type": "n8n-nodes-base.wait" },
    { "name": "Check CRM — Step 3",             "type": "n8n-nodes-base.httpRequest" },
    { "name": "IF: Converted After Step 3?",    "type": "n8n-nodes-base.if" },
    { "name": "Stop Sequence (Step 3)",         "type": "n8n-nodes-base.set" },
    { "name": "Send Email #4 — Social Proof",   "type": "n8n-nodes-base.gmail" },
    { "name": "Log Step 4",                     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Wait 6 Days",                    "type": "n8n-nodes-base.wait" },
    { "name": "Check CRM — Step 4",             "type": "n8n-nodes-base.httpRequest" },
    { "name": "IF: Converted After Step 4?",    "type": "n8n-nodes-base.if" },
    { "name": "Stop Sequence (Step 4)",         "type": "n8n-nodes-base.set" },
    { "name": "Send Email #5 — Break-Up",       "type": "n8n-nodes-base.gmail" },
    { "name": "Log Step 5",                     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Update CRM: Sequence Complete",  "type": "n8n-nodes-base.hubspot" }
  ]
}
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Send from Real Rep Email, Not a Generic Address:** Use `rep@company.com` as the From address. Generic `sales@` or `noreply@` addresses destroy reply rates. Configure Gmail OAuth per rep or use SendGrid with reply-to set to the rep.

2. **Avoid Spam Triggers:** Keep HTML minimal. Avoid all-caps, excessive exclamation marks, "FREE", "GUARANTEED", or images in the first email. Plain-text or near-plain-text emails land in primary inboxes more reliably.

3. **Respect Business Hours:** Use the Wait node's "Resume at specific time" to send emails at 9–10 AM local time. Emails sent in the morning get 30% higher open rates than those sent in the afternoon.

4. **Personalize Beyond First Name:** Include `company_name`, `industry`, and ideally a reference to something specific about their business. Generic outreach is noise; specific outreach is signal.

5. **Never Send on Weekends:** Add an IF node after each Wait to check `{{ new Date().getDay() }}` — if 0 (Sunday) or 6 (Saturday), add a 1-day additional wait.

6. **A/B Test Subject Lines:** Duplicate the workflow and change only the subject line. Compare open rates in your Google Sheet log after 50+ sends.

7. **Set a Global Sequence Kill Switch:** Create an n8n variable or read a flag from a Google Sheet row. If you need to pause all sequences (e.g., company rebrand, product outage), flip the flag and every live sequence stops before the next send.

8. **Track Unsubscribes:** Add an unsubscribe link to every email pointing to a Webhook URL. When triggered, the webhook sets a CRM property `email_unsubscribed = true` and logs it. The CRM check node catches this and stops the sequence.

### العربية

1. **أرسل من بريد المندوب الحقيقي، ليس عنوان عام:** استخدم `rep@company.com` كعنوان مُرسِل. العناوين العامة مثل `sales@` تُدمّر معدلات الرد. قم بإعداد Gmail OAuth لكل مندوب أو استخدم SendGrid مع ضبط reply-to لبريد المندوب.

2. **تجنب مشغّلات البريد المزعج:** أبقِ HTML في الحد الأدنى. تجنب الأحرف الكبيرة كلها، علامات التعجب المفرطة، كلمات مثل "مجاني" أو "مضمون"، أو الصور في الرسالة الأولى. الرسائل ذات النص البسيط أو شبه البسيط تصل إلى صندوق الوارد الرئيسي بشكل أكثر موثوقية.

3. **احترم ساعات العمل:** استخدم خيار "Resume at specific time" في عقدة Wait لإرسال الرسائل بين الساعة 9–10 صباحاً بالتوقيت المحلي. الرسائل المُرسلة في الصباح تحصل على معدلات فتح أعلى بنسبة 30% من تلك المُرسلة في فترة ما بعد الظهر.

4. **خصّص أكثر من الاسم الأول:** أدرج `company_name` والقطاع الصناعي وإن أمكن إشارة إلى شيء محدد حول أعمالهم. التواصل العام ضوضاء؛ التواصل المحدد هو الإشارة.

5. **لا ترسل في عطلة نهاية الأسبوع:** أضف عقدة IF بعد كل Wait للتحقق من `{{ new Date().getDay() }}` — إذا كانت 0 (الأحد) أو 6 (السبت)، أضف انتظاراً إضافياً ليوم واحد.

6. **اختبر A/B لسطور الموضوع:** انسخ سير العمل وغيّر سطر الموضوع فقط. قارن معدلات الفتح في سجل Google Sheets بعد 50+ عملية إرسال.

7. **اضبط مفتاح إيقاف عالمي للسلاسل:** أنشئ متغيراً في n8n أو اقرأ علامة من صف Google Sheets. إذا احتجت لإيقاف جميع السلاسل (مثلاً: إعادة تسمية الشركة، انقطاع في المنتج)، اقلب العلامة وستتوقف كل سلسلة نشطة قبل الإرسال التالي.

8. **تتبع إلغاء الاشتراك:** أضف رابط إلغاء اشتراك في كل رسالة يشير إلى Webhook URL. عند تفعيله، يضبط الـ Webhook خاصية CRM `email_unsubscribed = true` ويسجلها. عقدة فحص CRM تكتشف هذا وتوقف السلسلة.

---

## Expected Results | النتائج المتوقعة

| Metric | Manual Follow-up | Automated Sequence |
|---|---|---|
| Average touchpoints sent | 1–2 | 5 (consistent) |
| Reply rate | 2–5% | 8–15% |
| Meeting booked rate | 1–3% | 4–8% |
| Rep time per lead | 15–30 min | < 2 min (setup only) |
| Consistency across reps | Low (depends on rep) | 100% — every lead gets the same sequence |
| Unsubscribe-safe | Manual risk | Automated opt-out handling |

---

## Sequence Email Schedule Summary | ملخص جدول رسائل السلسلة

| Email | Day | Angle | Length |
|---|---|---|---|
| #1 Introduction | Day 0 | Short intro + single CTA | 5 sentences |
| #2 Follow-Up | Day 3 | Gentle nudge + specific outcome | 4 sentences |
| #3 Value Add | Day 5 | Give something useful (resource) | 6 sentences |
| #4 Social Proof | Day 8 | Case study / customer story | 5 sentences |
| #5 Break-Up | Day 14 | Close the loop / permission to say no | 4 sentences |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score leads 1–100 so high-priority leads get a more aggressive sequence (Day 1, 2, 3) while low-priority leads get a slower one
- **Meeting Booking Automation** — When a prospect books via Calendly, trigger pre-meeting prep: send agenda, create CRM task, brief the rep on Slack
- **Deal Stage Change Alerts** — Notify Slack when a deal moves to Negotiation or Proposal Sent
- **CRM Data Quality Cleaner** — Auto-flag leads missing phone, LinkedIn, or company size before sequences start

---

*Built with n8n | Last updated: 2026-05-25*
