# Automated Follow-Up Email Sequences with n8n
# أتمتة سلاسل متابعة البريد الإلكتروني باستخدام n8n

**Date:** 2026-04-20
**Category:** Sales Engagement | تفاعل المبيعات
**Difficulty:** Intermediate | متوسط

---

## The Problem | المشكلة

### English

Most leads don't convert on the first touch. Studies show it takes 5–8 follow-ups before a prospect engages, yet 44% of salespeople give up after just one attempt. Doing this manually is exhausting: reps forget, timings slip, and the tone is inconsistent. Meanwhile, prospects who were genuinely interested fall through the cracks because nobody followed up at the right moment.

### العربية

لا يتحول معظم العملاء المحتملين إلى عملاء من أول تواصل. تُظهر الدراسات أن الأمر يستغرق من 5 إلى 8 متابعات قبل أن يتفاعل العميل المحتمل، ومع ذلك يستسلم 44% من مندوبي المبيعات بعد محاولة واحدة فقط. القيام بذلك يدوياً مُرهِق: ينسى المندوبون، تتأخر المواعيد، ويختلف الأسلوب. في غضون ذلك، يضيع عملاء محتملون كانوا مهتمين فعلاً لأن أحداً لم يتابعهم في الوقت المناسب.

---

## The Solution | الحل

### English

Build an n8n workflow that **automatically sends a timed sequence of follow-up emails** to any prospect who hasn't replied. The sequence:

1. Sends the first follow-up **2 business days** after the initial outreach
2. Sends a second follow-up **4 business days** later with a different angle
3. Sends a final "break-up" email **5 business days** after the second
4. **Stops the entire sequence the moment the prospect replies** — no awkward emails land after a conversation has started
5. Logs every touchpoint in the CRM and notifies the rep on Slack when a prospect replies

### العربية

أنشئ سير عمل n8n يُرسل تلقائياً **سلسلة متابعات بريدية محددة زمنياً** لأي عميل محتمل لم يرد. تتضمن السلسلة:

1. إرسال المتابعة الأولى **بعد يومي عمل** من التواصل الأولي
2. إرسال متابعة ثانية **بعد 4 أيام عمل** بزاوية مختلفة
3. إرسال رسالة "الوداع" النهائية **بعد 5 أيام عمل** من الثانية
4. **إيقاف السلسلة بالكامل فور رد العميل** — لا تصل رسائل محرجة بعد بدء المحادثة
5. تسجيل كل نقطة تواصل في نظام CRM وإخطار المندوب على Slack عند رد العميل

---

## Workflow Architecture | بنية سير العمل

```
[Trigger: New Outreach Logged in CRM]
        │
        ▼
[Set: Store prospect email, name, rep, deal ID]
        │
        ▼
[Wait: 2 business days]
        │
        ▼
[Check: Did prospect reply?] ──YES──► [Stop sequence + Notify rep on Slack]
        │ NO
        ▼
[Send: Follow-up Email #1]
        │
        ▼
[Wait: 4 business days]
        │
        ▼
[Check: Did prospect reply?] ──YES──► [Stop sequence + Notify rep on Slack]
        │ NO
        ▼
[Send: Follow-up Email #2]
        │
        ▼
[Wait: 5 business days]
        │
        ▼
[Check: Did prospect reply?] ──YES──► [Stop sequence + Notify rep on Slack]
        │ NO
        ▼
[Send: Break-up Email #3]
        │
        ▼
[Update CRM: Mark sequence as completed / lead as cold]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger: Webhook or CRM Event

**English:**
Use a **Webhook** node if your CRM can send a POST request when outreach is logged, or use a **HubSpot / Pipedrive / Salesforce trigger** node configured to fire on "New Deal Created" or "Contact Stage = Outreach Sent."

**العربية:**
استخدم عقدة **Webhook** إذا كان نظام CRM الخاص بك يمكنه إرسال طلب POST عند تسجيل التواصل، أو استخدم عقدة **HubSpot / Pipedrive / Salesforce trigger** مضبوطة لتُطلَق عند "إنشاء صفقة جديدة" أو "مرحلة الاتصال = تم إرسال التواصل".

**Configuration:**
```json
{
  "node": "Webhook",
  "method": "POST",
  "path": "/outreach-logged",
  "response": "immediately"
}
```

---

### Node 2 — Set Node: Store Variables

**English:**
Capture all the data you'll need throughout the sequence so you don't have to re-query the CRM at each step.

**العربية:**
احتفظ بجميع البيانات التي ستحتاجها طوال السلسلة حتى لا تضطر إلى الاستعلام من CRM في كل خطوة.

**Fields to set:**
| Variable | Source |
|---|---|
| `prospectEmail` | `{{ $json.email }}` |
| `prospectName` | `{{ $json.first_name }}` |
| `repName` | `{{ $json.owner_name }}` |
| `repSlackId` | `{{ $json.owner_slack_id }}` |
| `dealId` | `{{ $json.deal_id }}` |
| `sequenceStarted` | `{{ $now.toISO() }}` |

---

### Node 3 — Wait Node (First Delay): 2 Business Days

**English:**
Use n8n's **Wait** node in "At specified time" mode. To skip weekends, calculate the next business day in a **Code** node before the wait.

**العربية:**
استخدم عقدة **Wait** في وضع "في وقت محدد". لتخطي عطلات نهاية الأسبوع، احسب يوم العمل التالي في عقدة **Code** قبل الانتظار.

**Code node snippet (skip weekends):**
```javascript
const now = new Date();
let target = new Date(now);
target.setDate(target.getDate() + 2);

// Push forward if landing on Saturday (6) or Sunday (0)
while (target.getDay() === 0 || target.getDay() === 6) {
  target.setDate(target.getDate() + 1);
}

// Send at 9 AM local business time
target.setHours(9, 0, 0, 0);

return [{ json: { resumeAt: target.toISOString() } }];
```

---

### Node 4 — Check Reply: HTTP Request to Gmail/Outlook API

**English:**
Before sending each follow-up, query the inbox to see if the prospect has replied. Search the thread using the `dealId` or a custom header you injected into the original email (`X-Deal-ID`).

**العربية:**
قبل إرسال كل متابعة، استعلم من صندوق البريد الوارد للتحقق مما إذا كان العميل قد رد. ابحث في المحادثة باستخدام `dealId` أو رأس مخصص أضفته في البريد الأصلي (`X-Deal-ID`).

**Gmail API call (HTTP Request node):**
```
Method: GET
URL: https://www.googleapis.com/gmail/v1/users/me/threads/{{ $json.threadId }}
Authentication: OAuth2 (Gmail account)
```

**IF node condition:**
```
{{ $json.messages.length }} > 1   →  YES branch = prospect replied
                                   →  NO branch  = continue sequence
```

---

### Node 5 — Send Follow-Up Email #1 (Gmail / SMTP node)

**English:**
Keep it short. Reference the original email and offer one specific value point. Personalise with the prospect's name and company.

**العربية:**
اجعلها مختصرة. أشر إلى البريد الأصلي وقدم نقطة قيمة واحدة محددة. خصِّصها باسم العميل واسم شركته.

**Email template:**
```
Subject: Re: [Original Subject]

Hi {{ $json.prospectName }},

I wanted to follow up on my last email — I know things get busy.

I thought this might be relevant: [one-sentence value prop or case study link].

Worth a quick 15-minute call this week?

Best,
{{ $json.repName }}
```

---

### Node 6 — Send Follow-Up Email #2 (Different Angle)

**English:**
Change the angle. If the first email led with ROI, this one leads with risk/pain. Or share a relevant customer story.

**العربية:**
غيِّر الزاوية. إذا كانت الرسالة الأولى تتحدث عن العائد على الاستثمار، فاجعل هذه تتحدث عن المخاطر أو الألم. أو شارك قصة نجاح عميل مشابه.

**Email template:**
```
Subject: Quick question, {{ $json.prospectName }}

Hi {{ $json.prospectName }},

Most [job title]s I talk to tell me their biggest headache is [pain point].

We helped [similar company] cut that by 40% in 3 months — happy to show you how.

Open to a quick chat?

{{ $json.repName }}
```

---

### Node 7 — Send Break-Up Email #3

**English:**
The break-up email has surprisingly high open and reply rates. It signals you're removing them from your list — many prospects respond just to stay in control of the relationship.

**العربية:**
رسالة "الوداع" لديها معدلات فتح ورد مرتفعة بشكل مدهش. إنها تُشير إلى أنك تُزيلهم من قائمتك — يرد كثير من العملاء المحتملين فقط للحفاظ على السيطرة على العلاقة.

**Email template:**
```
Subject: Closing the loop

Hi {{ $json.prospectName }},

I don't want to keep bothering you, so this will be my last email.

If the timing isn't right — completely understood. I'll leave the door open on our end.

If anything changes, you know where to find me.

Wishing you all the best,
{{ $json.repName }}
```

---

### Node 8 — Slack Notification (When Prospect Replies)

**English:**
When the "Check Reply" node detects a response, immediately ping the sales rep on Slack so they can strike while the iron is hot.

**العربية:**
عندما تكتشف عقدة "التحقق من الرد" استجابةً، أرسل فوراً إشعاراً لمندوب المبيعات على Slack حتى يتصرف في الوقت المناسب.

**Slack node configuration:**
```
Channel: Direct message to {{ $json.repSlackId }}
Message:
🔥 *Reply Alert!*
*{{ $json.prospectName }}* just replied to your follow-up sequence.
Deal: {{ $json.dealId }}
👉 <https://your-crm.com/deals/{{ $json.dealId }}|Open in CRM>
```

---

### Node 9 — Update CRM (HubSpot / Pipedrive)

**English:**
After every email sent or reply received, update the contact/deal in the CRM:
- Log the email activity
- Update the "Last Contacted" date
- Change the stage to "Replied" or "Cold" as appropriate

**العربية:**
بعد كل بريد مُرسَل أو رد مستلَم، حدِّث جهة الاتصال/الصفقة في CRM:
- سجِّل نشاط البريد الإلكتروني
- حدِّث تاريخ "آخر تواصل"
- غيِّر المرحلة إلى "ردَّ" أو "بارد" حسب الحالة

**HubSpot node (Update Contact):**
```
Resource: Contact
Operation: Update
Contact ID: {{ $json.dealId }}
Properties:
  hs_email_last_reply_date: {{ $now.toISO() }}
  lifecyclestage: lead  (or "opportunity" if replied)
  hs_lead_status: IN_PROGRESS / UNQUALIFIED
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

| # | Tip |
|---|-----|
| 1 | **Use a thread reply, not a new email** — keeps all messages in one conversation and improves reply detection |
| 2 | **Send at business hours** — 9–11 AM in the prospect's timezone converts best; use a timezone lookup node |
| 3 | **Never send on Fridays** — low open rates; skip to Monday with the Code node |
| 4 | **A/B test subject lines** — use n8n's IF node to randomly split 50/50 between two subject variants and track opens |
| 5 | **Rate-limit bulk sequences** — if you start sequences for 200 leads at once, space sends out with a Wait node to avoid hitting Gmail's daily send limits |
| 6 | **Store sequence state in a Google Sheet or database** — so the workflow survives server restarts and you can audit which step each lead is on |
| 7 | **Add an unsubscribe link** — required by CAN-SPAM / GDPR; check a Suppression List sheet before each send |

### العربية

| # | النصيحة |
|---|---------|
| 1 | **استخدم رداً على نفس المحادثة وليس بريداً جديداً** — يحافظ على جميع الرسائل في محادثة واحدة ويحسِّن اكتشاف الردود |
| 2 | **أرسل في ساعات العمل** — من 9 إلى 11 صباحاً بتوقيت العميل يُحقق أفضل النتائج؛ استخدم عقدة البحث عن المنطقة الزمنية |
| 3 | **لا ترسل أبداً يوم الجمعة** — معدلات فتح منخفضة؛ انتقل إلى الاثنين باستخدام عقدة Code |
| 4 | **اختبر سطور الموضوع A/B** — استخدم عقدة IF في n8n للتقسيم العشوائي 50/50 بين نسختين وتتبع معدلات الفتح |
| 5 | **حدِّد معدل الإرسال للسلاسل الجماعية** — إذا بدأت سلاسل لـ200 عميل محتمل دفعة واحدة، وزِّع الإرسال بعقدة Wait لتجنب تجاوز حدود Gmail اليومية |
| 6 | **خزِّن حالة السلسلة في Google Sheet أو قاعدة بيانات** — حتى يظل سير العمل مستمراً بعد إعادة تشغيل الخادم وتتمكن من مراجعة المرحلة التي وصل إليها كل عميل |
| 7 | **أضف رابط إلغاء الاشتراك** — مطلوب بموجب CAN-SPAM / GDPR؛ تحقق من قائمة القمع قبل كل إرسال |

---

## Example Credentials Needed | البيانات المطلوبة

| Service | Auth Type |
|---|---|
| Gmail / Google Workspace | OAuth2 |
| HubSpot / Pipedrive / Salesforce | API Key or OAuth2 |
| Slack | Bot Token (OAuth) |
| n8n itself | n8n Cloud or self-hosted |

---

## Metrics to Track | المقاييس التي يجب تتبعها

### English
- **Open rate per step** — are subject lines working?
- **Reply rate per step** — which follow-up performs best?
- **Sequence stop rate** — how many prospects reply before the sequence ends?
- **Conversion rate** — of those who replied, how many became opportunities?

### العربية
- **معدل الفتح لكل خطوة** — هل سطور الموضوع فعالة؟
- **معدل الرد لكل خطوة** — أي متابعة تحقق أفضل النتائج؟
- **معدل إيقاف السلسلة** — كم عميلاً يرد قبل انتهاء السلسلة؟
- **معدل التحويل** — من بين مَن ردُّوا، كم منهم أصبح فرصة فعلية؟

---

## Summary | ملخص

### English
This workflow ensures no prospect is ever forgotten. Every lead gets a thoughtful, timely follow-up — automatically — and the moment they respond, the sequence stops and the rep is alerted. It saves hours of manual work per week and typically lifts reply rates by 20–35% compared to one-and-done outreach.

### العربية
يضمن سير العمل هذا أنه لا يُنسى أي عميل محتمل أبداً. يحصل كل عميل على متابعة مدروسة وفي الوقت المناسب — تلقائياً — وبمجرد ردِّه، تتوقف السلسلة ويُنبَّه المندوب. يوفر ذلك ساعات من العمل اليدوي أسبوعياً ويرفع معدلات الرد عادةً بنسبة 20–35% مقارنةً بالتواصل لمرة واحدة.
