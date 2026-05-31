# Automated Deal Stage Notifications & Task Creation with n8n
# أتمتة إشعارات مراحل الصفقة وإنشاء المهام باستخدام n8n

**Date:** 2026-05-31
**Category:** Pipeline Automation | أتمتة خط مبيعات
**Difficulty:** Intermediate | متوسط

---

## The Problem | المشكلة

### English

Sales pipelines stall because reps forget to act at the right moment. When a deal moves from *Proposal Sent* to *Negotiation*, someone should immediately send a tailored follow-up, create an internal task, and alert the team. In practice, these steps are done manually — hours or days late — or skipped entirely. Different reps follow different habits, creating an inconsistent buyer experience and lost revenue.

### العربية

تتوقف خطوط المبيعات لأن المندوبين ينسون التصرف في الوقت المناسب. عندما تنتقل صفقة من مرحلة "تم إرسال العرض" إلى "التفاوض"، يجب أن يقوم شخص ما فوراً بإرسال متابعة مخصصة، وإنشاء مهمة داخلية، وتنبيه الفريق. في الواقع، تتم هذه الخطوات يدوياً — متأخرة بساعات أو أيام — أو لا تتم على الإطلاق. يتبع المندوبون المختلفون عادات مختلفة، مما يخلق تجربة غير متسقة للمشتري ويؤدي إلى خسارة الإيرادات.

---

## The Solution | الحل

### English

Build an n8n workflow that **triggers the moment a deal changes stage** in your CRM. For every stage transition, the workflow:

1. Detects the stage change via a CRM webhook (Pipedrive or HubSpot)
2. Looks up the contact and rep details
3. Sends a **stage-specific email** to the prospect automatically
4. Creates a **follow-up task** inside the CRM assigned to the rep
5. Posts a **Slack notification** to the sales channel
6. Appends a row to a **Google Sheet** for pipeline reporting

### العربية

أنشئ سير عمل n8n يُطلَق **في اللحظة التي تتغير فيها مرحلة صفقة** في نظام إدارة علاقات العملاء الخاص بك. عند كل انتقال بين المراحل، يقوم سير العمل بما يلي:

1. اكتشاف تغيير المرحلة عبر webhook من CRM (Pipedrive أو HubSpot)
2. البحث عن تفاصيل جهة الاتصال والمندوب
3. إرسال **بريد إلكتروني خاص بالمرحلة** إلى العميل المحتمل تلقائياً
4. إنشاء **مهمة متابعة** داخل نظام إدارة علاقات العملاء مخصصة للمندوب
5. نشر **إشعار Slack** في قناة المبيعات
6. إضافة صف إلى **جدول Google Sheet** لتقارير خط الأنابيب

---

## Workflow Architecture | بنية سير العمل

```
[CRM Webhook] ──► [Switch: Stage?]
                        │
          ┌─────────────┼─────────────┬──────────────┐
          ▼             ▼             ▼              ▼
   [Qualified]   [Proposal Sent] [Negotiation] [Closed Won/Lost]
          │             │             │              │
          └─────────────┴─────────────┴──────────────┘
                        │
                   [Merge Node]
                        │
          ┌─────────────┼──────────────┐
          ▼             ▼              ▼
   [Send Email]  [Create CRM Task]  [Slack Alert]
                                       │
                                  [Google Sheet Log]
```

---

## Step-by-Step Node Setup | إعداد العقد خطوة بخطوة

### Node 1 — Webhook Trigger | العقدة 1: مشغّل Webhook

**English:**
- Node type: `Webhook`
- Method: `POST`
- Path: `/deal-stage-change`
- In Pipedrive: go to **Company Settings → Webhooks → Add Webhook**
  - Event: `updated.deal`
  - URL: your n8n webhook URL
- In HubSpot: go to **Settings → Integrations → Private Apps → Webhooks**
  - Subscribe to `deal.propertyChange` for property `dealstage`

**العربية:**
- نوع العقدة: `Webhook`
- الطريقة: `POST`
- المسار: `/deal-stage-change`
- في Pipedrive: اذهب إلى **إعدادات الشركة ← Webhooks ← إضافة Webhook**
  - الحدث: `updated.deal`
  - الرابط: رابط webhook الخاص بـ n8n
- في HubSpot: اذهب إلى **الإعدادات ← التكاملات ← التطبيقات الخاصة ← Webhooks**
  - اشترك في `deal.propertyChange` للخاصية `dealstage`

---

### Node 2 — IF / Filter: Detect Real Stage Change | العقدة 2: فلترة تغيير المرحلة الحقيقي

**English:**
Pipedrive fires webhooks for any deal update, not just stage changes. Add an `IF` node to filter:

- **Condition:** `{{ $json.meta.change_source }}` equals `"web"` OR check that `current.stage_id` ≠ `previous.stage_id`
- If no real stage change → Stop (connect to `No Operation` node)
- If real stage change → Continue

**العربية:**
يُطلق Pipedrive الـ webhooks عند أي تحديث للصفقة، ليس فقط تغيير المرحلة. أضف عقدة `IF` للفلترة:

- **الشرط:** تحقق أن `current.stage_id` ≠ `previous.stage_id`
- إذا لم يكن هناك تغيير حقيقي في المرحلة → توقف (اربط بعقدة `No Operation`)
- إذا كان هناك تغيير حقيقي → استمر

---

### Node 3 — Switch: Route by Stage | العقدة 3: التوجيه حسب المرحلة

**English:**
- Node type: `Switch`
- Mode: `Rules`
- Value to evaluate: `{{ $json.current.stage_id }}` (replace IDs with your actual CRM stage IDs)

| Output | Stage ID | Stage Name |
|--------|----------|------------|
| 1 | `1` | Qualified |
| 2 | `2` | Proposal Sent |
| 3 | `3` | Negotiation |
| 4 | `4` | Closed Won |
| 5 | `5` | Closed Lost |
| Default | — | Any other stage |

**العربية:**
- نوع العقدة: `Switch`
- الوضع: `Rules`
- القيمة للتقييم: `{{ $json.current.stage_id }}` (استبدل المعرفات بمعرفات مراحل CRM الفعلية الخاصة بك)

| المخرج | معرف المرحلة | اسم المرحلة |
|--------|-------------|-------------|
| 1 | `1` | مؤهَّل |
| 2 | `2` | تم إرسال العرض |
| 3 | `3` | التفاوض |
| 4 | `4` | صفقة مغلقة (ناجحة) |
| 5 | `5` | صفقة مغلقة (خاسرة) |
| افتراضي | — | أي مرحلة أخرى |

---

### Node 4 — Set: Build Stage Context | العقدة 4: بناء سياق المرحلة

**English:**
After the Switch, add a `Set` node on **each branch** to define stage-specific data. Example for the "Proposal Sent" branch:

```json
{
  "stage_name": "Proposal Sent",
  "email_subject": "Your Proposal from {{company_name}} — Any Questions?",
  "email_body": "Hi {{contact_first_name}},\n\nI wanted to follow up on the proposal I sent. Do you have any questions I can answer?\n\nHappy to jump on a quick call this week.\n\nBest,\n{{rep_name}}",
  "task_subject": "Follow up on proposal — call {{contact_first_name}}",
  "task_due_days": 2,
  "slack_emoji": "📄",
  "slack_message": "📄 *Proposal Sent* stage reached for *{{deal_title}}* ({{deal_value}} {{currency}}). Rep: {{rep_name}}"
}
```

Repeat for each stage with appropriate copy and timing.

**العربية:**
بعد عقدة Switch، أضف عقدة `Set` على **كل فرع** لتحديد بيانات خاصة بالمرحلة. مثال لفرع "تم إرسال العرض":

```json
{
  "stage_name": "تم إرسال العرض",
  "email_subject": "عرضك من {{company_name}} — هل لديك أسئلة؟",
  "email_body": "مرحباً {{contact_first_name}}،\n\nأردت المتابعة بشأن العرض الذي أرسلته. هل لديك أي أسئلة يمكنني الإجابة عليها؟\n\nيسعدني إجراء مكالمة سريعة هذا الأسبوع.\n\nمع أطيب التحيات،\n{{rep_name}}",
  "task_subject": "متابعة العرض — اتصل بـ {{contact_first_name}}",
  "task_due_days": 2,
  "slack_emoji": "📄",
  "slack_message": "📄 *تم إرسال العرض* للصفقة *{{deal_title}}* ({{deal_value}} {{currency}}). المندوب: {{rep_name}}"
}
```

كرر لكل مرحلة مع نص وتوقيت مناسبين.

---

### Node 5 — HTTP Request: Get Full Deal & Contact Details | العقدة 5: جلب تفاصيل الصفقة وجهة الاتصال

**English:**
The webhook payload often contains minimal data. Fetch the full deal and contact:

- Node type: `HTTP Request`
- Method: `GET`
- URL (Pipedrive): `https://api.pipedrive.com/v1/deals/{{ $json.current.id }}?api_token={{ $credentials.pipedrive_api_key }}`
- Parse from the response: `contact_name`, `contact_email`, `deal_value`, `rep_email`, `rep_name`

**العربية:**
يحتوي payload الـ webhook عادةً على بيانات محدودة. قم بجلب تفاصيل الصفقة وجهة الاتصال الكاملة:

- نوع العقدة: `HTTP Request`
- الطريقة: `GET`
- الرابط (Pipedrive): `https://api.pipedrive.com/v1/deals/{{ $json.current.id }}?api_token={{ $credentials.pipedrive_api_key }}`
- استخرج من الاستجابة: `contact_name`، `contact_email`، `deal_value`، `rep_email`، `rep_name`

---

### Node 6 — Send Email | العقدة 6: إرسال البريد الإلكتروني

**English:**
- Node type: `Gmail` or `SMTP` or `SendGrid`
- **To:** `{{ $json.contact_email }}`
- **Subject:** `{{ $json.email_subject }}`
- **Body (HTML):** Use the `email_body` field set in Node 4
- **From Name:** `{{ $json.rep_name }}`
- **Reply-To:** `{{ $json.rep_email }}`

> **Tip:** Use `Send on behalf of rep` by setting the From address to the rep's email. This keeps all replies going to the rep's inbox, not a generic company address.

**العربية:**
- نوع العقدة: `Gmail` أو `SMTP` أو `SendGrid`
- **إلى:** `{{ $json.contact_email }}`
- **الموضوع:** `{{ $json.email_subject }}`
- **النص (HTML):** استخدم حقل `email_body` الذي تم تعيينه في العقدة 4
- **اسم المرسل:** `{{ $json.rep_name }}`
- **الرد إلى:** `{{ $json.rep_email }}`

> **نصيحة:** استخدم ميزة الإرسال نيابةً عن المندوب عن طريق تعيين عنوان الإرسال إلى بريد المندوب الإلكتروني. هذا يجعل جميع الردود تذهب إلى صندوق وارد المندوب، وليس عنوان الشركة العام.

---

### Node 7 — Create CRM Task | العقدة 7: إنشاء مهمة في CRM

**English:**
- Node type: `Pipedrive` (built-in node) or `HTTP Request`
- Operation: Create Activity
- Fields:
  - `subject`: `{{ $json.task_subject }}`
  - `type`: `call` (or `email`, `meeting`)
  - `due_date`: `{{ $now.plus($json.task_due_days, 'days').toISODate() }}`
  - `deal_id`: `{{ $json.deal_id }}`
  - `user_id`: `{{ $json.rep_id }}`

**العربية:**
- نوع العقدة: `Pipedrive` (العقدة المدمجة) أو `HTTP Request`
- العملية: إنشاء نشاط
- الحقول:
  - `subject`: `{{ $json.task_subject }}`
  - `type`: `call` (أو `email` أو `meeting`)
  - `due_date`: `{{ $now.plus($json.task_due_days, 'days').toISODate() }}`
  - `deal_id`: `{{ $json.deal_id }}`
  - `user_id`: `{{ $json.rep_id }}`

---

### Node 8 — Slack Notification | العقدة 8: إشعار Slack

**English:**
- Node type: `Slack`
- Channel: `#sales-pipeline` (or the rep's DM for private deals)
- Message:

```
{{ $json.slack_message }}

🏢 *Company:* {{ $json.company_name }}
👤 *Contact:* {{ $json.contact_name }}
💰 *Value:* {{ $json.deal_value }} {{ $json.currency }}
🧑‍💼 *Assigned Rep:* {{ $json.rep_name }}
🔗 <{{ $json.deal_url }}|Open Deal in CRM>
```

**العربية:**
- نوع العقدة: `Slack`
- القناة: `#sales-pipeline` (أو رسالة مباشرة للمندوب للصفقات الخاصة)
- الرسالة:

```
{{ $json.slack_message }}

🏢 *الشركة:* {{ $json.company_name }}
👤 *جهة الاتصال:* {{ $json.contact_name }}
💰 *القيمة:* {{ $json.deal_value }} {{ $json.currency }}
🧑‍💼 *المندوب المعيَّن:* {{ $json.rep_name }}
🔗 <{{ $json.deal_url }}|افتح الصفقة في CRM>
```

---

### Node 9 — Google Sheets Log | العقدة 9: تسجيل في Google Sheets

**English:**
- Node type: `Google Sheets`
- Operation: `Append Row`
- Spreadsheet: your pipeline tracking sheet
- Columns to append:

| Column | Value |
|--------|-------|
| Timestamp | `{{ $now.toISO() }}` |
| Deal ID | `{{ $json.deal_id }}` |
| Deal Title | `{{ $json.deal_title }}` |
| Previous Stage | `{{ $json.previous_stage_name }}` |
| New Stage | `{{ $json.stage_name }}` |
| Deal Value | `{{ $json.deal_value }}` |
| Rep Name | `{{ $json.rep_name }}` |
| Contact Name | `{{ $json.contact_name }}` |
| Company | `{{ $json.company_name }}` |

**العربية:**
- نوع العقدة: `Google Sheets`
- العملية: `Append Row` (إضافة صف)
- جدول البيانات: ورقة تتبع خط الأنابيب الخاصة بك
- الأعمدة المراد إضافتها:

| العمود | القيمة |
|--------|--------|
| الطابع الزمني | `{{ $now.toISO() }}` |
| معرّف الصفقة | `{{ $json.deal_id }}` |
| عنوان الصفقة | `{{ $json.deal_title }}` |
| المرحلة السابقة | `{{ $json.previous_stage_name }}` |
| المرحلة الجديدة | `{{ $json.stage_name }}` |
| قيمة الصفقة | `{{ $json.deal_value }}` |
| اسم المندوب | `{{ $json.rep_name }}` |
| اسم جهة الاتصال | `{{ $json.contact_name }}` |
| الشركة | `{{ $json.company_name }}` |

---

## Stage-Specific Email Templates | قوالب البريد الإلكتروني الخاصة بكل مرحلة

### English

| Stage | Email Goal | Tone | CTA |
|-------|-----------|------|-----|
| Qualified | Confirm next step | Warm, eager | Book a discovery call |
| Proposal Sent | Check for questions | Helpful | Reply or schedule a call |
| Negotiation | Keep momentum | Confident | Confirm timeline |
| Closed Won | Welcome aboard | Celebratory | Onboarding next steps |
| Closed Lost | Leave the door open | Gracious | Stay in touch |

### العربية

| المرحلة | هدف البريد الإلكتروني | النبرة | دعوة للتصرف |
|---------|----------------------|--------|-------------|
| مؤهَّل | تأكيد الخطوة التالية | دافئة ومتحمسة | احجز مكالمة استكشافية |
| تم إرسال العرض | التحقق من وجود أسئلة | مفيدة | رد أو جدوِل مكالمة |
| التفاوض | الحفاظ على الزخم | واثقة | تأكيد الجدول الزمني |
| مغلقة (ناجحة) | ترحيب بانضمامهم | احتفالية | خطوات الإعداد التالية |
| مغلقة (خاسرة) | إبقاء الباب مفتوحاً | ممتنة | البقاء على تواصل |

---

## Pro Tips | نصائح احترافية

### English

1. **Suppress emails on test deals:** Add an IF check for a deal tag like `test` or `internal` before the email node so your team's demo deals don't spam real contacts.

2. **Throttle Slack noise:** Use n8n's `Wait` node with a 30-second delay + a deduplication check to prevent duplicate Slack messages if the CRM fires two webhooks rapidly.

3. **Personalize with AI:** Insert an `OpenAI` node before the email step to generate a fully personalized one-liner based on the rep's last note on the deal. Feed it: deal title, contact name, last CRM note → get back a custom sentence to inject into the email template.

4. **Skip email on internal moves:** Some CRMs create "administrative" stage moves (e.g., bulk pipeline reordering). Filter these out by checking `meta.change_source !== "bulk_update"` in the Pipedrive payload.

5. **Track email opens:** Use a tool like Mailgun or SendGrid and capture the `message_id` returned after sending. Store it in the Google Sheet so you can join it later with open/click data.

### العربية

1. **منع إرسال رسائل لصفقات الاختبار:** أضف فحص IF للبحث عن وسم مثل `test` أو `internal` على الصفقة قبل عقدة البريد الإلكتروني حتى لا ترسل اختبارات فريقك بريداً عشوائياً لجهات اتصال حقيقية.

2. **تقليل إشعارات Slack:** استخدم عقدة `Wait` في n8n مع تأخير 30 ثانية + فحص التكرار لمنع رسائل Slack المكررة إذا أطلق CRM اثنين من الـ webhooks بسرعة.

3. **التخصيص بالذكاء الاصطناعي:** أدرج عقدة `OpenAI` قبل خطوة البريد الإلكتروني لإنشاء جملة مخصصة بالكامل بناءً على آخر ملاحظة للمندوب على الصفقة. قدّم لها: عنوان الصفقة، اسم جهة الاتصال، آخر ملاحظة في CRM ← احصل على جملة مخصصة لإدراجها في قالب البريد الإلكتروني.

4. **تجاهل التحركات الإدارية:** بعض أنظمة إدارة علاقات العملاء تنشئ تغييرات "إدارية" في المراحل (مثل إعادة ترتيب خط الأنابيب الجماعي). قم بتصفيتها عن طريق التحقق من `meta.change_source !== "bulk_update"` في بيانات Pipedrive.

5. **تتبع فتح البريد الإلكتروني:** استخدم أداة مثل Mailgun أو SendGrid واحفظ `message_id` المُعاد بعد الإرسال. خزّنه في Google Sheet حتى تتمكن لاحقاً من ربطه ببيانات الفتح والنقر.

---

## Estimated Time Savings | توفير الوقت المقدَّر

### English

| Manual Task | Time per Deal | With n8n |
|-------------|--------------|----------|
| Write & send stage email | ~8 min | 0 sec (automated) |
| Create follow-up task | ~3 min | 0 sec (automated) |
| Post Slack update | ~2 min | 0 sec (automated) |
| Log to spreadsheet | ~2 min | 0 sec (automated) |
| **Total per stage change** | **~15 min** | **<5 sec** |

For a team of 5 reps each advancing 4 deals/day across 2 stages → **10 hours saved per week**.

### العربية

| المهمة اليدوية | الوقت لكل صفقة | مع n8n |
|----------------|---------------|--------|
| كتابة وإرسال بريد المرحلة | ~8 دقائق | 0 ثانية (آلي) |
| إنشاء مهمة متابعة | ~3 دقائق | 0 ثانية (آلي) |
| نشر تحديث Slack | ~2 دقيقة | 0 ثانية (آلي) |
| التسجيل في جدول البيانات | ~2 دقيقة | 0 ثانية (آلي) |
| **الإجمالي لكل تغيير مرحلة** | **~15 دقيقة** | **<5 ثوانٍ** |

لفريق مكون من 5 مندوبين يتقدم كل منهم في 4 صفقات/يوم عبر مرحلتين ← **توفير 10 ساعات أسبوعياً**.

---

## Summary | الخلاصة

### English

This workflow turns your CRM stage changes into a fully automated sales engine. Every time a deal moves forward, the right email goes out, the right task gets created, the team stays informed, and everything is logged — all within seconds, with zero manual effort. It also enforces consistency: every rep's deals get the same professional treatment, regardless of how busy or forgetful a rep might be.

### العربية

يحوّل سير العمل هذا تغييرات مراحل CRM إلى محرك مبيعات مؤتمت بالكامل. في كل مرة تتقدم صفقة للأمام، يُرسَل البريد الإلكتروني المناسب، وتُنشأ المهمة الصحيحة، ويبقى الفريق على اطلاع، ويُسجَّل كل شيء — كل ذلك في غضون ثوانٍ، دون أي جهد يدوي. كما يضمن الاتساق: تحصل صفقات كل مندوب على نفس المعاملة الاحترافية، بصرف النظر عن مدى انشغال المندوب أو نسيانه.
