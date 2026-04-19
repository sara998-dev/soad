# Automated Post-Demo Follow-Up with AI-Drafted Emails
# أتمتة المتابعة بعد العرض التجريبي مع رسائل بريد إلكتروني مُولَّدة بالذكاء الاصطناعي

**Date:** 2026-04-19
**Category:** Sales Follow-Up | متابعة المبيعات
**Difficulty:** Intermediate–Advanced | متوسط إلى متقدم

---

## The Problem | المشكلة

### English

After a product demo, the window to close a deal is narrow. Studies show that 50% of deals go to the vendor who responds first. Yet most sales reps are juggling back-to-back meetings — personalized follow-up emails get delayed, forgotten, or sent as generic templates that prospects can spot a mile away.

The result: warm leads go cold, next steps are never defined, and deals stall in the pipeline.

### العربية

بعد العرض التجريبي للمنتج، تضيق الفرصة لإغلاق الصفقة بسرعة. تشير الدراسات إلى أن 50% من الصفقات تذهب للبائع الذي يستجيب أولاً. ومع ذلك، يجد معظم مندوبي المبيعات أنفسهم في اجتماعات متواصلة — فتتأخر رسائل المتابعة المخصصة أو تُنسى أو تُرسَل كقوالب جاهزة يدركها العميل المحتمل من النظرة الأولى.

النتيجة: العملاء المهتمون يبردون، والخطوات التالية لا تُحدَّد، وتتعثر الصفقات في خط الأنابيب.

---

## The Solution | الحل

### English

Build an n8n workflow that fires the moment a demo meeting ends. It:
1. Detects a completed Calendly / Google Calendar meeting
2. Pulls attendee and deal details from the CRM (HubSpot / Salesforce / Pipedrive)
3. Sends meeting context to Claude (or GPT-4) to draft a **personalized** follow-up email
4. Sends the email automatically via Gmail or Outlook
5. Creates a follow-up task in the CRM with a due date
6. Posts a Slack summary to the rep so they stay in the loop

### العربية

ابنِ سير عمل n8n يُطلق فور انتهاء اجتماع العرض التجريبي. يقوم بما يلي:
1. اكتشاف انتهاء اجتماع Calendly أو Google Calendar
2. سحب بيانات الحضور وتفاصيل الصفقة من نظام إدارة علاقات العملاء (HubSpot / Salesforce / Pipedrive)
3. إرسال سياق الاجتماع إلى Claude أو GPT-4 لصياغة رسالة متابعة **مخصصة**
4. إرسال الرسالة تلقائياً عبر Gmail أو Outlook
5. إنشاء مهمة متابعة في نظام CRM مع موعد استحقاق
6. نشر ملخص على Slack لإبقاء المندوب على اطلاع

---

## Workflow Architecture | بنية سير العمل

```
[Trigger: Calendly Webhook]
        │
        ▼
[Wait: 5 min after meeting end]
        │
        ▼
[HTTP Request → Calendly API: Get invitee details]
        │
        ▼
[HubSpot: Search Contact by email]
        │
        ├── Found ──────────────────────────────────────────────┐
        │                                                        │
        └── Not Found → [HubSpot: Create Contact]               │
                                │                               │
                                └───────────────────────────────┤
                                                                 ▼
                                              [HubSpot: Get associated Deal]
                                                                 │
                                                                 ▼
                                              [AI Node (Claude/OpenAI): Draft email]
                                                                 │
                                                                 ▼
                                              [Gmail: Send follow-up email]
                                                                 │
                                                        ─────────┴─────────
                                                       │                   │
                                                       ▼                   ▼
                                          [HubSpot: Create Task]   [Slack: Notify rep]
```

---

## Step-by-Step Node Setup | إعداد العقد خطوة بخطوة

---

### Node 1 — Trigger: Calendly Webhook
**Node type:** Webhook (n8n built-in)

#### English
- Go to **Settings → Webhooks** inside Calendly and add your n8n webhook URL.
- Select the event type: `invitee.canceled` is excluded; listen only to `invitee.created` (booking confirmed).
- In n8n, set the Webhook node method to **POST**.
- Activate the workflow — n8n will respond with a `200 OK` to Calendly automatically.

> **Tip:** Use a separate webhook per meeting type (e.g., "Product Demo", "Discovery Call") so you can customize the AI prompt per meeting type.

#### العربية
- اذهب إلى **Settings → Webhooks** داخل Calendly وأضف رابط webhook الخاص بـ n8n.
- اختر نوع الحدث: استبعد `invitee.canceled` واستمع فقط لـ `invitee.created` (الحجز المؤكد).
- في n8n، اضبط طريقة عقدة Webhook على **POST**.
- فعِّل سير العمل — سيستجيب n8n بـ `200 OK` لـ Calendly تلقائياً.

> **نصيحة:** استخدم webhook منفصلاً لكل نوع اجتماع (مثل "عرض المنتج"، "مكالمة الاستكشاف") حتى تتمكن من تخصيص موجّه الذكاء الاصطناعي لكل نوع.

---

### Node 2 — Wait Node (Schedule after meeting ends)
**Node type:** Wait

#### English
- Calendly sends the webhook when the meeting is **booked**, not when it ends.
- Use a **Wait** node with a dynamic resume time.
- Set the resume timestamp using an expression:
  ```
  {{ $json.payload.scheduled_event.end_time }}
  ```
- Add a 5-minute buffer: use a **Code node** before the Wait to compute `end_time + 5 minutes` in ISO 8601 format.

#### العربية
- يرسل Calendly الـ webhook عند **الحجز**، وليس عند انتهاء الاجتماع.
- استخدم عقدة **Wait** مع وقت استئناف ديناميكي.
- اضبط الطابع الزمني للاستئناف باستخدام التعبير:
  ```
  {{ $json.payload.scheduled_event.end_time }}
  ```
- أضف هامش 5 دقائق: استخدم **Code node** قبل Wait لحساب `end_time + 5 دقائق` بصيغة ISO 8601.

```javascript
// Code Node: compute resume time
const endTime = new Date($input.item.json.payload.scheduled_event.end_time);
endTime.setMinutes(endTime.getMinutes() + 5);
return [{ json: { resumeAt: endTime.toISOString() } }];
```

---

### Node 3 — HTTP Request: Get Calendly Invitee Details
**Node type:** HTTP Request

#### English
- **Method:** GET
- **URL:** `https://api.calendly.com/scheduled_events/{{ $('Webhook').item.json.payload.scheduled_event.uuid }}/invitees`
- **Headers:**
  - `Authorization: Bearer YOUR_CALENDLY_API_TOKEN`
- Extract from response: `invitee name`, `invitee email`, `questions_and_answers` (custom intake form fields like company size, role, use case).

#### العربية
- **الطريقة:** GET
- **الرابط:** `https://api.calendly.com/scheduled_events/{{ uuid }}/invitees`
- **الترويسات:**
  - `Authorization: Bearer YOUR_CALENDLY_API_TOKEN`
- استخرج من الاستجابة: `اسم المدعو`، `البريد الإلكتروني`، `الأسئلة والإجابات` (حقول نموذج الاستقبال المخصص مثل حجم الشركة، الدور، حالة الاستخدام).

---

### Node 4 — HubSpot: Search Contact
**Node type:** HubSpot (n8n built-in integration)

#### English
- **Resource:** Contact
- **Operation:** Search
- **Filter by:** `email = {{ invitee_email }}`
- If the contact is found, pass their `contact_id` and `owner_id` downstream.
- Connect a **Switch** node: one branch for "found", one for "create new".

#### العربية
- **المورد:** Contact (جهة اتصال)
- **العملية:** Search (بحث)
- **تصفية بواسطة:** `email = {{ invitee_email }}`
- إذا وُجد الاتصال، مرِّر `contact_id` و`owner_id` إلى الخطوات التالية.
- اربط عقدة **Switch**: فرع لـ "موجود"، وفرع لـ "إنشاء جديد".

---

### Node 5 — HubSpot: Get Associated Deal
**Node type:** HTTP Request (HubSpot API v3)

#### English
- **URL:** `https://api.hubapi.com/crm/v3/objects/contacts/{{ contact_id }}/associations/deals`
- Parse the response to get the latest open deal ID and its current stage.
- If no deal exists, create one with stage = `Presentation Scheduled`.

#### العربية
- **الرابط:** `https://api.hubapi.com/crm/v3/objects/contacts/{{ contact_id }}/associations/deals`
- حلِّل الاستجابة للحصول على أحدث معرِّف صفقة مفتوحة ومرحلتها الحالية.
- إذا لم توجد صفقة، أنشئ واحدة بمرحلة = `Presentation Scheduled`.

---

### Node 6 — AI Node: Draft Personalized Follow-Up Email
**Node type:** HTTP Request → Claude API  (or use n8n's OpenAI node)

#### English

Use Claude to generate a warm, specific follow-up email. Send a structured prompt:

```
System: You are an expert B2B sales assistant. Write concise, human-sounding emails.

User:
Write a personalized follow-up email after a product demo with these details:

- Prospect name: {{ invitee_name }}
- Company: {{ company_name }}
- Role: {{ invitee_role }}
- Use case they mentioned: {{ use_case }}
- Pain points discussed: {{ pain_points }}
- Current tool they use: {{ current_tool }}
- Deal stage: {{ deal_stage }}
- Sales rep name: {{ rep_name }}

Instructions:
1. Reference a specific thing they said during the demo
2. Remind them of the primary value prop relevant to their use case
3. Propose a clear next step (second meeting, trial, pricing call)
4. Keep it under 150 words
5. Do NOT use generic phrases like "Hope this email finds you well"
6. Sign off from {{ rep_name }}

Return ONLY the email body, no subject line.
```

**API call setup:**
- **URL:** `https://api.anthropic.com/v1/messages`
- **Method:** POST
- **Headers:**
  - `x-api-key: YOUR_ANTHROPIC_KEY`
  - `anthropic-version: 2023-06-01`
  - `Content-Type: application/json`
- **Body:**
  ```json
  {
    "model": "claude-opus-4-7",
    "max_tokens": 400,
    "messages": [{ "role": "user", "content": "{{ constructed_prompt }}" }]
  }
  ```
- Extract the response: `$json.content[0].text`

#### العربية

استخدم Claude لإنشاء رسالة متابعة دافئة ومحددة. أرسل موجِّهاً منظَّماً:

```
النظام: أنت مساعد مبيعات B2B خبير. اكتب رسائل إلكترونية موجزة تبدو إنسانية.

المستخدم:
اكتب رسالة متابعة مخصصة بعد عرض المنتج بهذه التفاصيل:
- اسم العميل المحتمل: {{ اسم_المدعو }}
- الشركة: {{ اسم_الشركة }}
- الدور: {{ دور_المدعو }}
- حالة الاستخدام التي ذكروها: {{ حالة_الاستخدام }}
...إلخ
```

**إعداد استدعاء API:**
- **الرابط:** `https://api.anthropic.com/v1/messages`
- **الطريقة:** POST
- استخرج الاستجابة من: `$json.content[0].text`

> **نصيحة:** خزِّن مفتاح API في بيانات اعتماد n8n المشفرة، وليس في العقدة مباشرةً.

---

### Node 7 — Gmail: Send Follow-Up Email
**Node type:** Gmail (n8n built-in)

#### English
- **Operation:** Send Email
- **To:** `{{ invitee_email }}`
- **Subject:** `Following up on our demo, {{ invitee_name }}`
- **Body:** `{{ $('AI Draft').item.json.content[0].text }}`
- **From Name:** `{{ rep_name }}` (use a shared sales alias or rep's connected account)
- Check **"Reply-To"** so replies land in the rep's inbox, not a no-reply address.

#### العربية
- **العملية:** Send Email (إرسال بريد إلكتروني)
- **إلى:** `{{ invitee_email }}`
- **الموضوع:** `متابعة العرض التجريبي، {{ invitee_name }}`
- **النص:** `{{ $('AI Draft').item.json.content[0].text }}`
- فعِّل **"Reply-To"** حتى تصل الردود إلى صندوق بريد المندوب، لا إلى عنوان no-reply.

---

### Node 8 — HubSpot: Create Follow-Up Task
**Node type:** HubSpot

#### English
- **Resource:** Task
- **Operation:** Create
- **Fields:**
  - `hs_task_subject`: `Follow up: demo with {{ invitee_name }}`
  - `hs_task_body`: `Email sent automatically. Check for reply and schedule next step.`
  - `hs_timestamp`: now + 2 business days (compute in a Code node)
  - `hs_task_status`: `NOT_STARTED`
  - `hubspot_owner_id`: `{{ rep_owner_id }}`
- Associate the task with the contact and deal using the HubSpot Associations API.

#### العربية
- **المورد:** Task (مهمة)
- **العملية:** Create (إنشاء)
- **الحقول:**
  - `hs_task_subject`: `متابعة: عرض مع {{ invitee_name }}`
  - `hs_timestamp`: الآن + يومي عمل (احسبها في Code node)
  - `hubspot_owner_id`: `{{ rep_owner_id }}`
- اربط المهمة بجهة الاتصال والصفقة باستخدام HubSpot Associations API.

---

### Node 9 — Slack: Notify the Sales Rep
**Node type:** Slack

#### English
- **Channel:** Direct message to `{{ rep_slack_id }}` (store email→Slack ID mapping in a Google Sheet or Airtable)
- **Message:**

```
:rocket: *Post-Demo Follow-Up Sent*

*Prospect:* {{ invitee_name }} ({{ company_name }})
*Meeting ended:* {{ end_time }}
*Email sent to:* {{ invitee_email }}
*Next task due:* {{ task_due_date }}

*Email preview:*
> {{ first_100_chars_of_email }}...

<{{ hubspot_deal_url }}|Open Deal in HubSpot>
```

- Use **Block Kit** for a richer message with buttons (e.g., "View Email", "Log Call", "Mark Closed-Won").

#### العربية
- **القناة:** رسالة مباشرة إلى `{{ rep_slack_id }}`
- **الرسالة:** تتضمن اسم العميل، وقت الاجتماع، معاينة الرسالة المُرسَلة، وتاريخ استحقاق المهمة.
- استخدم **Block Kit** للحصول على رسالة أغنى بأزرار تفاعلية.

---

## Handling Edge Cases | التعامل مع الحالات الاستثنائية

### English

| Scenario | Handling |
|---|---|
| Meeting was canceled | Filter in Trigger: skip if `status = canceled` |
| No intake form data | Use a fallback prompt with just name + company |
| Rep not in Slack | Log error to a Notion/Sheet instead of failing |
| AI returns empty response | Add an Error Trigger node; send raw template instead |
| Multiple invitees (group demo) | Loop over invitees with a **SplitInBatches** node |

### العربية

| السيناريو | المعالجة |
|---|---|
| تم إلغاء الاجتماع | تصفية في Trigger: تخطَّ إذا كان `status = canceled` |
| لا توجد بيانات نموذج الاستقبال | استخدم موجِّهاً احتياطياً بالاسم والشركة فقط |
| المندوب غير موجود في Slack | سجِّل الخطأ في Notion/Sheet بدلاً من الفشل |
| استجابة الذكاء الاصطناعي فارغة | أضف عقدة Error Trigger؛ أرسل قالباً جاهزاً عوضاً عن ذلك |
| عدة مدعوين (عرض جماعي) | كرِّر على المدعوين باستخدام عقدة **SplitInBatches** |

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Human review option:** Add an approval step — instead of sending immediately, post the draft to Slack with an "Approve & Send" button. The rep clicks it; n8n receives the Slack interaction webhook and sends the email. This combines speed with human oversight.

2. **Tone tuning:** Include deal size or industry in the AI prompt to adjust tone. Enterprise prospects get more formal language; startup founders get casual and direct.

3. **A/B testing:** Route 50% of follow-ups through two different prompt templates using a **Switch** node with `Math.random() > 0.5`. Track open rates in HubSpot to find what works.

4. **Avoid spam triggers:** Don't include more than one link in the AI-drafted email. Keep it plain text — HTML emails with images score lower on spam filters and feel less personal.

5. **CRM activity logging:** After sending the email, use the HubSpot **Engagements API** to log the email as an activity so it appears in the contact timeline — reps and managers can see it without leaving HubSpot.

6. **Rate limiting:** If you have many demos per day, add a **Wait** node between email sends (1–2 seconds) to stay within Gmail/Outlook sending limits.

### العربية

1. **خيار المراجعة البشرية:** أضف خطوة موافقة — بدلاً من الإرسال الفوري، انشر المسودة في Slack مع زر "موافقة وإرسال". ينقر المندوب عليه؛ يستقبل n8n webhook تفاعل Slack ويرسل البريد الإلكتروني. يجمع هذا بين السرعة والإشراف البشري.

2. **ضبط النبرة:** أدرج حجم الصفقة أو القطاع في موجِّه الذكاء الاصطناعي لضبط الأسلوب. العملاء المحتملون من المؤسسات الكبيرة يستحقون لغةً أكثر رسمية؛ مؤسسو الشركات الناشئة يفضلون أسلوباً غير رسمي ومباشراً.

3. **اختبار A/B:** وجِّه 50% من المتابعات عبر قالبَي موجِّه مختلفين باستخدام عقدة **Switch** مع `Math.random() > 0.5`. تتبع معدلات الفتح في HubSpot لمعرفة الأفضل.

4. **تجنب مرشحات الرسائل غير المرغوب فيها:** لا تضمِّن أكثر من رابط واحد في البريد المُولَّد بالذكاء الاصطناعي. استخدم النص العادي — رسائل HTML مع الصور تحصل على درجات أقل في مرشحات الرسائل المزعجة وتبدو أقل شخصية.

5. **تسجيل نشاط CRM:** بعد إرسال البريد الإلكتروني، استخدم **Engagements API** لـ HubSpot لتسجيل البريد الإلكتروني كنشاط حتى يظهر في الجدول الزمني لجهة الاتصال.

6. **تحديد المعدل:** إذا كان لديك العديد من العروض يومياً، أضف عقدة **Wait** بين عمليات الإرسال (1-2 ثانية) للبقاء ضمن حدود إرسال Gmail/Outlook.

---

## Expected Results | النتائج المتوقعة

### English

| Metric | Before | After |
|---|---|---|
| Average time to follow-up | 4–24 hours | < 10 minutes |
| Follow-up completion rate | 60–70% | ~100% |
| Email personalization | Generic template | Specific to each demo |
| Rep time per follow-up | 10–15 minutes | 0 minutes (review only) |

### العربية

| المقياس | قبل | بعد |
|---|---|---|
| متوسط وقت المتابعة | 4-24 ساعة | أقل من 10 دقائق |
| معدل إتمام المتابعة | 60-70% | ~100% |
| تخصيص البريد الإلكتروني | قالب عام | محدد لكل عرض |
| وقت المندوب لكل متابعة | 10-15 دقيقة | 0 دقيقة (مراجعة فقط) |

---

## Required Credentials | بيانات الاعتماد المطلوبة

| Service | What you need |
|---|---|
| Calendly | Personal Access Token (Settings → Integrations → API & Webhooks) |
| HubSpot | Private App token with `crm.objects.contacts`, `crm.objects.deals`, `crm.objects.tasks` scopes |
| Claude / Anthropic | API key from console.anthropic.com |
| Gmail / Outlook | OAuth2 connected account in n8n credentials |
| Slack | Bot token with `chat:write` and `users:read.email` scopes |

---

*Built with n8n · Powered by Claude AI · Designed for B2B sales teams*
