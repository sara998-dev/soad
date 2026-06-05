# Automated Multi-Step Follow-Up Sequences with n8n
# تسلسلات المتابعة التلقائية متعددة الخطوات باستخدام n8n

**Date | التاريخ:** 2026-06-05  
**Category | الفئة:** Follow-Up Automation | أتمتة المتابعة  
**Difficulty | الصعوبة:** Intermediate | متوسط  
**Integrations | التكاملات:** HubSpot / Pipedrive, Gmail / SendGrid, Slack, Google Sheets, Wait node

---

## The Problem | المشكلة

### English

Studies show that **80% of sales require at least 5 follow-up touches**, yet **44% of salespeople give up after just one follow-up**. The result: qualified leads go cold, revenue is left on the table, and reps waste mental energy trying to remember who to contact and when.

Manual follow-up tracking relies on memory, sticky notes, or fragile CRM task reminders that still require a human to act. Reps get busy, deals slip through, and the follow-up cadence becomes inconsistent across the team.

**Common pain points:**
- Leads assigned but never followed up after the first email
- No consistent spacing between touches (Day 1, Day 3, Day 7, Day 14)
- Different reps use different messaging — no brand consistency
- No visibility into which leads are mid-sequence vs. responded vs. opted out
- Sequences stop when a rep goes on leave

### العربية

تُظهر الدراسات أن **80% من المبيعات تحتاج إلى 5 محاولات متابعة على الأقل**، غير أن **44% من مندوبي المبيعات يستسلمون بعد أول متابعة فقط**. النتيجة: عملاء محتملون مؤهلون يتركون دون اهتمام، وإيرادات تُهدر، ومندوبون يضيعون وقتهم في تذكّر من يجب الاتصال به ومتى.

تعتمد المتابعة اليدوية على الذاكرة أو الملاحظات اللاصقة أو تذكيرات CRM الهشة التي تتطلب تدخلاً بشرياً في كل مرحلة. حين يزداد انشغال المندوبين، تضيع الصفقات وتصبح وتيرة المتابعة متذبذبة بين أعضاء الفريق.

**أبرز نقاط الألم:**
- عملاء محتملون مُعيَّنون دون متابعة بعد الإيميل الأول
- لا توجد فترات زمنية ثابتة بين المتابعات (اليوم 1، 3، 7، 14)
- كل مندوب يستخدم رسائل مختلفة — لا تناسق في هوية العلامة التجارية
- لا رؤية واضحة لمن هو في منتصف التسلسل ومن رد ومن طلب الإلغاء
- تتوقف التسلسلات عند غياب المندوب

---

## The Solution | الحل

### English

Build an n8n workflow that **automatically triggers a time-spaced multi-step email sequence** the moment a lead is assigned or a deal enters a specific stage. The sequence pauses automatically if the lead replies, and logs every touch to a Google Sheet for full visibility.

**Sequence design (example cadence):**

| Touch | Timing     | Channel | Goal                        |
|-------|------------|---------|---------------------------- |
| 1     | Immediately| Email   | Warm intro + value prop     |
| 2     | Day 3      | Email   | Case study / social proof   |
| 3     | Day 7      | Email   | Specific pain point + offer |
| 4     | Day 14     | Email   | Breakup email (last try)    |
| 5     | Day 14+1h  | Slack   | Alert rep to call manually  |

### العربية

بناء سير عمل n8n يُطلق تلقائياً **تسلسل إيميلات متعدد الخطوات بفترات زمنية محددة** في اللحظة التي يُعيَّن فيها عميل محتمل أو عند انتقال صفقة إلى مرحلة معينة. يتوقف التسلسل تلقائياً إذا رد العميل، ويسجّل كل تواصل في Google Sheets لرؤية كاملة.

**تصميم التسلسل (مثال على الوتيرة):**

| التواصل | التوقيت     | القناة  | الهدف                               |
|---------|-------------|---------|--------------------------------------|
| 1       | فوري        | إيميل   | تعريف دافئ + عرض القيمة             |
| 2       | اليوم 3     | إيميل   | دراسة حالة / دليل اجتماعي          |
| 3       | اليوم 7     | إيميل   | نقطة ألم محددة + عرض               |
| 4       | اليوم 14    | إيميل   | إيميل الوداع (آخر محاولة)           |
| 5       | اليوم 14+ساعة | Slack | تنبيه المندوب للاتصال يدوياً        |

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Trigger]
     │
     ▼
[Check: Already in Sequence?]
     │
     ├─ YES ──► [Stop / Skip]
     │
     └─ NO ───► [Get Lead & Rep Details]
                      │
                      ▼
               [Send Touch 1 Email]
                      │
                      ▼
               [Log Touch 1 to Sheet]
                      │
                      ▼
               [Wait 3 Days]
                      │
                      ▼
               [Check: Did Lead Reply?]
                      │
                      ├─ YES ──► [Mark Sequence Complete] ──► [Notify Rep via Slack]
                      │
                      └─ NO ───► [Send Touch 2 Email]
                                       │
                                       ▼
                                [Log Touch 2 to Sheet]
                                       │
                                       ▼
                                [Wait 4 Days]
                                       │
                                      ...
                                (repeat pattern for Touch 3, 4)
                                       │
                                       ▼
                                [Send Touch 4 - Breakup Email]
                                       │
                                       ▼
                                [Wait 1 Hour]
                                       │
                                       ▼
                                [Slack Alert: Call This Lead Now]
                                       │
                                       ▼
                                [Mark Sequence Exhausted in CRM]
```

---

## Node-by-Node Setup | إعداد العقد خطوة بخطوة

### Node 1 — CRM Trigger | العقدة 1: محفّز CRM

**English:**  
Use a **HubSpot Trigger** (or Pipedrive webhook) that fires when:
- A contact's lifecycle stage changes to `Lead` or `SQL`  
- A deal is moved into the `Contacted` stage  
- A rep is assigned to a contact

**Configuration:**
- Node type: `HubSpot Trigger` (or `Webhook` for Pipedrive)
- Event: `contact.lifecyclestage.change` → filter for `lead` or `salesqualifiedlead`
- Authentication: HubSpot Private App token

**العربية:**  
استخدم **HubSpot Trigger** (أو Pipedrive webhook) ليُطلق عند:
- تغيير مرحلة دورة حياة جهة الاتصال إلى `Lead` أو `SQL`
- نقل صفقة إلى مرحلة `Contacted`
- تعيين مندوب لجهة الاتصال

---

### Node 2 — Check: Already in Sequence | العقدة 2: التحقق من التسلسل

**English:**  
Before sending anything, check if the lead is already enrolled in a sequence to avoid duplicate emails. Query Google Sheets (or a HubSpot contact property `in_sequence = true`).

- Node type: `Google Sheets` → `Read Rows`
- Filter: match `lead_email` against the `active_sequences` sheet
- If found → route to a `Stop` node (No Operation)
- If not found → continue to Node 3

**العربية:**  
قبل إرسال أي شيء، تحقق من أن العميل المحتمل لم يُدرج بالفعل في تسلسل لتجنب تكرار الإيميلات. استعلم من Google Sheets (أو خاصية `in_sequence = true` في HubSpot).

- نوع العقدة: `Google Sheets` → `Read Rows`
- الفلتر: مطابقة `lead_email` مع جدول `active_sequences`
- إذا وُجد → التوجيه إلى عقدة `Stop` (بلا عملية)
- إذا لم يُوجد → الاستمرار إلى العقدة 3

---

### Node 3 — Get Lead & Rep Details | العقدة 3: جلب بيانات العميل والمندوب

**English:**  
Fetch the full contact record from HubSpot/Pipedrive to get:
- First name, email, company
- Assigned rep name + email
- Lead source (to personalize the sequence)

- Node type: `HubSpot` → `Get Contact`
- Map: `contactId` from the trigger payload

**العربية:**  
استرجع سجل جهة الاتصال الكامل من HubSpot/Pipedrive للحصول على:
- الاسم الأول، البريد الإلكتروني، الشركة
- اسم المندوب المعيَّن + بريده الإلكتروني
- مصدر العميل (لتخصيص التسلسل)

- نوع العقدة: `HubSpot` → `Get Contact`
- ربط: `contactId` من payload المُشغِّل

---

### Node 4 — Mark Sequence Started | العقدة 4: تسجيل بدء التسلسل

**English:**  
Immediately log the lead as "in sequence" to prevent re-enrollment:

- Node type: `Google Sheets` → `Append Row`
- Sheet: `active_sequences`
- Fields: `lead_email`, `lead_name`, `rep_email`, `sequence_start`, `status = active`

Also update the CRM contact property `in_sequence = true`.

**العربية:**  
سجّل فوراً أن العميل "في تسلسل" لمنع إعادة التسجيل:

- نوع العقدة: `Google Sheets` → `Append Row`
- الجدول: `active_sequences`
- الحقول: `lead_email`، `lead_name`، `rep_email`، `sequence_start`، `status = active`

حدّث أيضاً خاصية CRM `in_sequence = true`.

---

### Node 5 — Send Touch 1 (Intro Email) | العقدة 5: التواصل الأول (إيميل التعريف)

**English:**  
Send the first email immediately using Gmail or SendGrid.

- Node type: `Gmail` → `Send Email` (or `SendGrid`)
- To: `{{ $json.email }}`
- Subject: `Quick question for you, {{ $json.firstname }}`
- Body (template):

```
Hi {{ $json.firstname }},

I noticed {{ $json.company }} is in the [industry] space — we help companies 
like yours [specific value prop in one line].

Would it make sense to connect for 15 minutes this week?

[Rep Name]
[Rep Title] | [Company]
```

- Reply-To: `{{ $json.rep_email }}` ← **crucial**: replies go to the rep, not n8n

**العربية:**  
أرسل الإيميل الأول فوراً باستخدام Gmail أو SendGrid.

- نوع العقدة: `Gmail` → `Send Email` (أو `SendGrid`)
- إلى: `{{ $json.email }}`
- الموضوع: `سؤال سريع، {{ $json.firstname }}`
- المحتوى (قالب):

```
مرحباً {{ $json.firstname }}،

لاحظتُ أن {{ $json.company }} تعمل في مجال [الصناعة] — نحن نساعد شركات مثلكم
على [عرض القيمة في جملة واحدة].

هل من المنطقي أن نتواصل لـ 15 دقيقة هذا الأسبوع؟

[اسم المندوب]
[المسمى الوظيفي] | [الشركة]
```

- Reply-To: `{{ $json.rep_email }}` ← **بالغ الأهمية**: الردود تذهب للمندوب، ليس لـ n8n

---

### Node 6 — Log Touch 1 | العقدة 6: تسجيل التواصل الأول

**English:**  
Log every send to a `sequence_log` sheet for audit and reporting:

- Node type: `Google Sheets` → `Append Row`
- Fields: `timestamp`, `lead_email`, `touch_number = 1`, `subject`, `status = sent`

**العربية:**  
سجّل كل عملية إرسال في جدول `sequence_log` للمراجعة والتقارير:

- نوع العقدة: `Google Sheets` → `Append Row`
- الحقول: `timestamp`، `lead_email`، `touch_number = 1`، `subject`، `status = sent`

---

### Node 7 — Wait 3 Days | العقدة 7: الانتظار 3 أيام

**English:**  
Pause the workflow for 3 days before the next touch.

- Node type: `Wait`
- Wait type: `Time Interval`
- Amount: `3`
- Unit: `Days`

> **Tip:** Use "Resume at specific time" instead of interval if you want emails to always arrive at 9 AM on business days.

**العربية:**  
أوقف سير العمل مؤقتاً لمدة 3 أيام قبل التواصل التالي.

- نوع العقدة: `Wait`
- نوع الانتظار: `Time Interval`
- المقدار: `3`
- الوحدة: `Days`

> **نصيحة:** استخدم "استئناف في وقت محدد" بدلاً من الفاصل الزمني إذا أردت وصول الإيميلات دائماً عند الساعة 9 صباحاً في أيام العمل.

---

### Node 8 — Check: Did Lead Reply? | العقدة 8: هل رد العميل؟

**English:**  
Before sending Touch 2, check if the lead has replied. This prevents sending to someone who already responded.

**Option A — Gmail label check (simple):**
- Node type: `Gmail` → `Get Messages`
- Query: `from:{{ $json.email }} after:{{ sequence_start_date }}`
- If messages found → branch to "Sequence Complete" path

**Option B — HubSpot last activity (recommended):**
- Node type: `HubSpot` → `Get Contact`
- Check property: `hs_last_sales_activity_timestamp` — if it's after `sequence_start`, a rep logged activity (reply received)
- If activity found → stop sequence

**العربية:**  
قبل إرسال التواصل الثاني، تحقق مما إذا كان العميل قد رد. هذا يمنع الإرسال لمن أجاب بالفعل.

**الخيار أ — فحص تسمية Gmail (بسيط):**
- نوع العقدة: `Gmail` → `Get Messages`
- الاستعلام: `from:{{ $json.email }} after:{{ sequence_start_date }}`
- إذا وُجدت رسائل → التفرع إلى مسار "اكتمل التسلسل"

**الخيار ب — آخر نشاط في HubSpot (موصى به):**
- نوع العقدة: `HubSpot` → `Get Contact`
- تحقق من الخاصية: `hs_last_sales_activity_timestamp` — إذا كانت بعد `sequence_start`، سجّل المندوب نشاطاً (تم استلام الرد)
- إذا وُجد نشاط → إيقاف التسلسل

---

### Node 9 — Send Touch 2 (Social Proof) | العقدة 9: التواصل الثاني (دليل اجتماعي)

**English:**

- Subject: `How [Similar Company] achieved [Result] in 90 days`
- Body: Share a relevant case study in 3-4 sentences. Include one compelling metric.
- End with a soft CTA: `Would this be relevant to {{ $json.company }}?`

**العربية:**

- الموضوع: `كيف حققت [شركة مشابهة] [نتيجة] في 90 يوماً`
- المحتوى: شارك دراسة حالة ذات صلة في 3-4 جمل. أدرج مقياساً واحداً مقنعاً.
- اختم بدعوة خفيفة للتصرف: `هل هذا ذو صلة بـ {{ $json.company }}؟`

---

### Node 10 — Wait 4 Days | العقدة 10: الانتظار 4 أيام

Same as Node 7 — `Wait` node set to 4 days.

نفس العقدة 7 — عقدة `Wait` تُضبط على 4 أيام.

---

### Node 11 — Check Reply Again → Send Touch 3 | العقدة 11: التحقق مجدداً → التواصل الثالث

**English:**

- Check reply (same logic as Node 8)
- Subject: `Struggling with [specific pain point]?`
- Body: Address a specific challenge you know their company faces (based on lead source/industry). Offer a concrete resource (guide, template, demo).

**العربية:**

- تحقق من الرد (نفس منطق العقدة 8)
- الموضوع: `هل تواجه تحديات في [نقطة ألم محددة]؟`
- المحتوى: تناول تحدياً محدداً تعلم أن شركتهم تواجهه (بناءً على مصدر العميل/الصناعة). قدّم مورداً ملموساً (دليل، قالب، عرض توضيحي).

---

### Node 12 — Wait 7 Days | العقدة 12: الانتظار 7 أيام

`Wait` node — 7 days.

---

### Node 13 — Check Reply → Send Touch 4 (Breakup Email) | العقدة 13: التحقق → التواصل الرابع (إيميل الوداع)

**English:**

The breakup email is psychologically effective — it creates urgency by signaling you're moving on.

- Subject: `Should I close your file, {{ $json.firstname }}?`
- Body:

```
Hi {{ $json.firstname }},

I've reached out a few times without hearing back — completely understand 
you're busy.

I'll assume the timing isn't right and won't reach out again unless you'd 
like to reconnect. If things change, you can always reply here.

Wishing {{ $json.company }} continued success.

[Rep Name]
```

**العربية:**

إيميل الوداع فعّال نفسياً — يخلق إلحاحاً بالإشارة إلى أنك ستمضي قُدُماً.

- الموضوع: `هل أُغلق ملفك، {{ $json.firstname }}؟`
- المحتوى:

```
مرحباً {{ $json.firstname }}،

تواصلتُ معك عدة مرات دون أن أتلقى رداً — أفهم تماماً أنك مشغول.

سأفترض أن التوقيت غير مناسب ولن أتواصل مجدداً إلا إذا أردتَ إعادة الاتصال.
إذا تغيرت الأمور، يمكنك دائماً الرد هنا.

أتمنى لـ {{ $json.company }} مزيداً من النجاح.

[اسم المندوب]
```

---

### Node 14 — Wait 1 Hour + Slack Alert | العقدة 14: انتظار ساعة + تنبيه Slack

**English:**

Wait 1 hour after the breakup email, then alert the rep on Slack for a manual call attempt.

- Node type: `Slack` → `Send Message`
- Channel: Direct message to rep (`@{{ rep_slack_id }}`)
- Message:

```
📞 *Call now:* {{ lead_name }} at {{ company }} hasn't responded to your 
4-email sequence. This is your last chance before they go cold.

📧 Email: {{ lead_email }}
🏢 Company: {{ company }}
📅 Sequence started: {{ sequence_start }}

Reply "called" or update in HubSpot once you've reached out.
```

**العربية:**

انتظر ساعة بعد إيميل الوداع، ثم أرسل تنبيهاً للمندوب عبر Slack لمحاولة الاتصال يدوياً.

- نوع العقدة: `Slack` → `Send Message`
- القناة: رسالة مباشرة للمندوب (`@{{ rep_slack_id }}`)
- الرسالة:

```
📞 *اتصل الآن:* {{ lead_name }} من {{ company }} لم يرد على تسلسل 4 إيميلات.
هذه فرصتك الأخيرة قبل أن يبرد.

📧 الإيميل: {{ lead_email }}
🏢 الشركة: {{ company }}
📅 بدء التسلسل: {{ sequence_start }}

رد بـ "تم الاتصال" أو حدّث في HubSpot بمجرد تواصلك.
```

---

### Node 15 — Mark Sequence Exhausted | العقدة 15: تسجيل انتهاء التسلسل

**English:**

Update all records to reflect the sequence is complete:

- `Google Sheets`: update `active_sequences` row — `status = exhausted`
- `HubSpot`: update contact property `in_sequence = false`, add note: `4-touch sequence completed without reply on [date]`

**العربية:**

حدّث جميع السجلات لتعكس اكتمال التسلسل:

- `Google Sheets`: حدّث صف `active_sequences` — `status = exhausted`
- `HubSpot`: حدّث خاصية جهة الاتصال `in_sequence = false`، أضف ملاحظة: `اكتمل تسلسل 4 تواصلات دون رد في [التاريخ]`

---

### Node 16 (Branch) — Sequence Complete on Reply | العقدة 16 (فرع): اكتمال التسلسل عند الرد

**English:**

When any reply check (Nodes 8, 11, 13) detects a response:

1. Stop waiting / skip remaining touches
2. Update Google Sheets: `status = replied`
3. Update HubSpot: `in_sequence = false`
4. Notify rep via Slack: `🎉 {{ lead_name }} replied! Check your inbox and follow up now.`

**العربية:**

عند اكتشاف أي تحقق للرد (العقد 8، 11، 13) استجابةً:

1. أوقف الانتظار / تخطَّ التواصلات المتبقية
2. حدّث Google Sheets: `status = replied`
3. حدّث HubSpot: `in_sequence = false`
4. أخطر المندوب عبر Slack: `🎉 {{ lead_name }} رد! تحقق من صندوق الوارد وتابع الآن.`

---

## Complete Workflow JSON Skeleton | هيكل JSON الكامل لسير العمل

```json
{
  "name": "Multi-Step Follow-Up Sequence",
  "nodes": [
    {
      "name": "HubSpot Trigger",
      "type": "n8n-nodes-base.hubspotTrigger",
      "parameters": {
        "eventsUi": {
          "eventValues": [
            { "name": "contact.lifecyclestage.change" }
          ]
        }
      },
      "position": [100, 300]
    },
    {
      "name": "Check Already In Sequence",
      "type": "n8n-nodes-base.googleSheets",
      "parameters": {
        "operation": "read",
        "sheetId": "YOUR_SHEET_ID",
        "range": "active_sequences!A:F"
      },
      "position": [300, 300]
    },
    {
      "name": "IF Already Enrolled",
      "type": "n8n-nodes-base.if",
      "parameters": {
        "conditions": {
          "string": [
            {
              "value1": "={{ $json.lead_email }}",
              "operation": "contains",
              "value2": "={{ $('HubSpot Trigger').item.json.email }}"
            }
          ]
        }
      },
      "position": [500, 300]
    },
    {
      "name": "Get Lead Details",
      "type": "n8n-nodes-base.hubspot",
      "parameters": {
        "resource": "contact",
        "operation": "get",
        "contactId": "={{ $('HubSpot Trigger').item.json.objectId }}"
      },
      "position": [700, 300]
    },
    {
      "name": "Mark Sequence Started",
      "type": "n8n-nodes-base.googleSheets",
      "parameters": {
        "operation": "append",
        "sheetId": "YOUR_SHEET_ID",
        "range": "active_sequences!A:F",
        "dataMode": "autoMapInputData"
      },
      "position": [900, 300]
    },
    {
      "name": "Send Touch 1",
      "type": "n8n-nodes-base.gmail",
      "parameters": {
        "operation": "send",
        "toList": "={{ $json.email }}",
        "subject": "Quick question for you, {{ $json.firstname }}",
        "message": "Hi {{ $json.firstname }},\n\nI noticed {{ $json.company }}...",
        "options": {
          "replyTo": "={{ $json.rep_email }}"
        }
      },
      "position": [1100, 300]
    },
    {
      "name": "Log Touch 1",
      "type": "n8n-nodes-base.googleSheets",
      "parameters": {
        "operation": "append",
        "sheetId": "YOUR_SHEET_ID",
        "range": "sequence_log!A:E"
      },
      "position": [1300, 300]
    },
    {
      "name": "Wait 3 Days",
      "type": "n8n-nodes-base.wait",
      "parameters": {
        "resume": "timeInterval",
        "amount": 3,
        "unit": "days"
      },
      "position": [1500, 300]
    },
    {
      "name": "Check Reply After Touch 1",
      "type": "n8n-nodes-base.gmail",
      "parameters": {
        "operation": "getAll",
        "filters": {
          "q": "from:{{ $json.email }} after:{{ $json.sequence_start }}"
        }
      },
      "position": [1700, 300]
    },
    {
      "name": "Send Touch 2",
      "type": "n8n-nodes-base.gmail",
      "parameters": {
        "subject": "How [Similar Company] achieved [Result] in 90 days",
        "message": "..."
      },
      "position": [1900, 300]
    },
    {
      "name": "Wait 4 Days",
      "type": "n8n-nodes-base.wait",
      "parameters": { "resume": "timeInterval", "amount": 4, "unit": "days" },
      "position": [2100, 300]
    },
    {
      "name": "Send Touch 3",
      "type": "n8n-nodes-base.gmail",
      "parameters": {
        "subject": "Struggling with [specific pain point]?",
        "message": "..."
      },
      "position": [2300, 300]
    },
    {
      "name": "Wait 7 Days",
      "type": "n8n-nodes-base.wait",
      "parameters": { "resume": "timeInterval", "amount": 7, "unit": "days" },
      "position": [2500, 300]
    },
    {
      "name": "Send Touch 4 - Breakup Email",
      "type": "n8n-nodes-base.gmail",
      "parameters": {
        "subject": "Should I close your file, {{ $json.firstname }}?",
        "message": "..."
      },
      "position": [2700, 300]
    },
    {
      "name": "Wait 1 Hour",
      "type": "n8n-nodes-base.wait",
      "parameters": { "resume": "timeInterval", "amount": 1, "unit": "hours" },
      "position": [2900, 300]
    },
    {
      "name": "Slack Alert - Call Now",
      "type": "n8n-nodes-base.slack",
      "parameters": {
        "channel": "={{ $json.rep_slack_id }}",
        "text": "📞 *Call now:* {{ $json.lead_name }} at {{ $json.company }} hasn't responded to your 4-email sequence."
      },
      "position": [3100, 300]
    },
    {
      "name": "Mark Sequence Exhausted",
      "type": "n8n-nodes-base.googleSheets",
      "parameters": {
        "operation": "update",
        "sheetId": "YOUR_SHEET_ID"
      },
      "position": [3300, 300]
    }
  ],
  "connections": {
    "HubSpot Trigger": { "main": [[{ "node": "Check Already In Sequence" }]] },
    "Check Already In Sequence": { "main": [[{ "node": "IF Already Enrolled" }]] },
    "IF Already Enrolled": {
      "main": [
        [{ "node": "No Operation - Already Enrolled" }],
        [{ "node": "Get Lead Details" }]
      ]
    },
    "Get Lead Details": { "main": [[{ "node": "Mark Sequence Started" }]] },
    "Mark Sequence Started": { "main": [[{ "node": "Send Touch 1" }]] },
    "Send Touch 1": { "main": [[{ "node": "Log Touch 1" }]] },
    "Log Touch 1": { "main": [[{ "node": "Wait 3 Days" }]] },
    "Wait 3 Days": { "main": [[{ "node": "Check Reply After Touch 1" }]] },
    "Check Reply After Touch 1": {
      "main": [
        [{ "node": "Sequence Complete - Replied" }],
        [{ "node": "Send Touch 2" }]
      ]
    },
    "Send Touch 2": { "main": [[{ "node": "Wait 4 Days" }]] },
    "Wait 4 Days": { "main": [[{ "node": "Send Touch 3" }]] },
    "Send Touch 3": { "main": [[{ "node": "Wait 7 Days" }]] },
    "Wait 7 Days": { "main": [[{ "node": "Send Touch 4 - Breakup Email" }]] },
    "Send Touch 4 - Breakup Email": { "main": [[{ "node": "Wait 1 Hour" }]] },
    "Wait 1 Hour": { "main": [[{ "node": "Slack Alert - Call Now" }]] },
    "Slack Alert - Call Now": { "main": [[{ "node": "Mark Sequence Exhausted" }]] }
  }
}
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Always set Reply-To on emails** — replies must go to the rep's inbox, not bounce into n8n. Without this, reps miss real leads responding.

2. **Personalize at least the first line** — use `{{ $json.company }}` and `{{ $json.industry }}` from your CRM. Generic blasts kill deliverability.

3. **Send during business hours** — use the `Wait` node with "Resume at specific time" to ensure Touch 1 arrives at 9 AM Tuesday–Thursday (highest open rates for cold outreach).

4. **Cap sequences per rep** — avoid overwhelming leads by limiting sequences. If a rep has more than 50 active sequences, pause new enrollments until some complete.

5. **Use a subdomain for sending** — send from `sales@mail.yourcompany.com` not your main domain. This protects deliverability if the sequence gets flagged.

6. **A/B test your subjects** — split leads randomly (use `IF` node with `Math.random() > 0.5`) to test two subject lines and track open rates in your log sheet.

7. **Build an unsubscribe path** — include a plain-text "Reply STOP to unsubscribe" line. When a rep marks a contact as unsubscribed in HubSpot, the sequence check node will catch it.

8. **Monitor bounce rates** — add a `SendGrid` node to catch delivery failures and update the log sheet. High bounce rates can blacklist your sending domain.

### العربية

1. **اضبط دائماً Reply-To في الإيميلات** — يجب أن تذهب الردود إلى صندوق وارد المندوب، وليس إلى n8n. بدون هذا، يفوت المندوبين العملاء الفعليون الذين يردون.

2. **خصّص السطر الأول على الأقل** — استخدم `{{ $json.company }}` و`{{ $json.industry }}` من CRM. الإرسال العام يُضر بإمكانية التسليم.

3. **أرسل خلال ساعات العمل** — استخدم عقدة `Wait` مع "استئناف في وقت محدد" لضمان وصول التواصل الأول في الساعة 9 صباحاً من الثلاثاء إلى الخميس (أعلى معدلات فتح لإيميلات التواصل البارد).

4. **حدّد الحد الأقصى للتسلسلات لكل مندوب** — تجنب إرهاق العملاء بالحد من التسلسلات. إذا كان لدى المندوب أكثر من 50 تسلسلاً نشطاً، أوقف التسجيلات الجديدة حتى يكتمل بعضها.

5. **استخدم نطاقاً فرعياً للإرسال** — أرسل من `sales@mail.yourcompany.com` وليس من نطاقك الرئيسي. هذا يحمي إمكانية التسليم إذا تم وضع علامة على التسلسل.

6. **اختبر A/B لموضوعاتك** — قسّم العملاء عشوائياً (استخدم عقدة `IF` مع `Math.random() > 0.5`) لاختبار سطري موضوع وتتبع معدلات الفتح في جدول السجل.

7. **ابنِ مساراً لإلغاء الاشتراك** — أدرج سطر نص عادي "رد بـ STOP لإلغاء الاشتراك". عند وضع المندوب علامة على جهة الاتصال كـ "غير مشترك" في HubSpot، ستكتشفه عقدة التحقق من التسلسل.

8. **راقب معدلات الارتداد** — أضف عقدة `SendGrid` لاكتشاف أخطاء التسليم وتحديث جدول السجل. معدلات الارتداد المرتفعة قد تُدرج نطاق الإرسال في القائمة السوداء.

---

## Google Sheets Setup | إعداد Google Sheets

Create two sheets inside one Google Sheets document:

أنشئ جدولين داخل مستند Google Sheets واحد:

### Sheet 1: `active_sequences`

| lead_email | lead_name | rep_email | rep_slack_id | sequence_start | status   |
|------------|-----------|-----------|--------------|----------------|----------|
| ex@co.com  | Jane Doe  | rep@co.com| U12345ABC    | 2026-06-05     | active   |

### Sheet 2: `sequence_log`

| timestamp           | lead_email | touch_number | subject              | status |
|---------------------|------------|--------------|----------------------|--------|
| 2026-06-05 09:00:00 | ex@co.com  | 1            | Quick question...    | sent   |
| 2026-06-08 09:00:00 | ex@co.com  | 2            | How Company X...     | sent   |

---

## Expected Results | النتائج المتوقعة

### English

Teams using automated follow-up sequences typically see:

- **3x more replies** compared to single-touch outreach
- **Zero missed follow-ups** — the workflow never forgets
- **40–60% reduction** in rep time spent on manual follow-up tracking
- **Consistent brand voice** across all reps and geographies
- **Clear pipeline data** — know exactly how many leads are in which touch

A realistic response rate on a 4-touch cold sequence: **8–15%** (industry average for well-personalized sequences).

### العربية

الفرق الذي يستخدم تسلسلات المتابعة التلقائية يرى عادةً:

- **3 أضعاف الردود** مقارنة بالتواصل المفرد
- **صفر متابعات فائتة** — سير العمل لا ينسى أبداً
- **تخفيض 40-60%** في وقت المندوب المُنفق على تتبع المتابعة اليدوية
- **صوت علامة تجارية ثابت** عبر جميع المندوبين والمناطق الجغرافية
- **بيانات pipeline واضحة** — معرفة عدد العملاء في كل مرحلة تواصل بدقة

معدل استجابة واقعي لتسلسل بارد من 4 تواصلات: **8–15%** (المتوسط الصناعي للتسلسلات المخصصة جيداً).

---

## Related Workflows to Build Next | سير عمل مرتبطة لبنائها لاحقاً

- **Lead Scoring Before Sequence Enrollment** — only auto-enroll leads scoring above 60/100
- **SMS Touch Integration** — add a Twilio SMS node between Touch 2 and 3
- **Meeting Booked = Auto-Stop Sequence** — connect Calendly webhook to halt the sequence the moment a meeting is scheduled
- **Re-engagement Campaign** — re-enroll exhausted leads 90 days later with a new angle
- **Sequence Performance Dashboard** — aggregate sequence_log data into a Looker Studio report

---

*Built with n8n | بُني باستخدام n8n*
