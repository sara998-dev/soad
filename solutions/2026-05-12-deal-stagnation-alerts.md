# Deal Stagnation Detection & Revival Automation with n8n
# اكتشاف الصفقات الراكدة وإعادة تنشيطها تلقائياً باستخدام n8n

**Date:** 2026-05-12  
**Category:** Pipeline Health | صحة خط المبيعات  
**Difficulty:** Intermediate–Advanced | متوسط–متقدم

---

## The Problem | المشكلة

### English
Every sales pipeline has a silent killer: stagnant deals. A prospect had a great first call, got added to the CRM, and then… nothing. The rep got busy, forgot to follow up, and the deal sat idle for 10, 20, even 30 days. By the time anyone notices, the prospect has gone cold, chosen a competitor, or simply moved on.

Most CRMs have basic "last activity" fields, but they don't proactively alert anyone. Sales managers discover stagnant deals only during weekly pipeline reviews — far too late to save most of them.

### العربية
في كل خط مبيعات هناك قاتل صامت: الصفقات الراكدة. يجري مع العميل المحتمل مكالمة أولى رائعة، يُضاف إلى نظام CRM، ثم... لا شيء. انشغل المندوب، نسي المتابعة، وظلت الصفقة خاملة لعشرة أو عشرين أو حتى ثلاثين يوماً. وبحلول وقت انتباه أي شخص، أصبح العميل المحتمل بارداً، أو اختار منافساً، أو ببساطة انصرف.

تمتلك معظم أنظمة CRM حقول "آخر نشاط" الأساسية، لكنها لا تُنبّه أحداً بشكل استباقي. يكتشف مديرو المبيعات الصفقات الراكدة فقط أثناء مراجعات خط الأسبوع — وهو وقت متأخر جداً لإنقاذ معظمها.

---

## The Solution | الحل

### English
Build an n8n workflow that runs on a schedule (e.g. daily at 8 AM), scans every open deal in your CRM, and automatically:
1. Detects deals with no activity for more than **N days** (configurable per deal stage)
2. Sends the owning rep a **personalised Slack alert** with context and suggested next actions
3. Creates a **follow-up task** in the CRM so the action is tracked
4. Escalates to the **sales manager** if the deal is still stagnant 3 days after the first alert
5. Logs everything to **Google Sheets** for pipeline-health reporting

Stagnation thresholds are intentionally different per stage — a deal in "Discovery" should be touched every 3 days, while "Contract Review" can afford 7.

### العربية
قم ببناء سير عمل n8n يعمل وفق جدول زمني (مثلاً يومياً الساعة 8 صباحاً)، يفحص كل صفقة مفتوحة في نظام CRM الخاص بك، ويقوم تلقائياً بـ:
1. اكتشاف الصفقات التي لم يطرأ عليها أي نشاط لأكثر من **N يوم** (قابل للتخصيص حسب مرحلة الصفقة)
2. إرسال **تنبيه Slack مخصص** للمندوب المسؤول يتضمن السياق والإجراءات المقترحة التالية
3. إنشاء **مهمة متابعة** في نظام CRM لتتبع الإجراء
4. **تصعيد الأمر لمدير المبيعات** إذا ظلت الصفقة راكدة لمدة 3 أيام بعد التنبيه الأول
5. تسجيل كل شيء في **Google Sheets** لتقارير صحة خط المبيعات

عتبات الركود تختلف عمداً حسب المرحلة — يجب أن تُلمس صفقة في مرحلة "الاستكشاف" كل 3 أيام، بينما يمكن لـ"مراجعة العقد" تحمّل 7 أيام.

---

## Workflow Architecture | هيكل سير العمل

```
[Schedule Trigger - Daily 8AM]
         ↓
[Fetch All Open Deals from CRM]
         ↓
[Split Into Items]
         ↓
[Calculate Days Since Last Activity]
         ↓
[Switch: Is Deal Stagnant?]
    ↓ Yes              ↓ No
[Check: Already       [End - Do Nothing]
 Alerted Before?]
    ↓ No      ↓ Yes (>3 days ago)
[First Alert] [Escalation Alert]
    ↓               ↓
[Create CRM Task]   [Create CRM Task]
    ↓               ↓
[Slack DM to Rep]  [Slack DM to Rep + Manager]
         ↓
[Log to Google Sheets]
```

---

## Stage-Based Stagnation Thresholds | عتبات الركود حسب المرحلة

| Deal Stage | Stagnation Threshold | الحد الزمني |
|---|---|---|
| New / Inbound | 1 day | يوم واحد |
| Discovery / Qualification | 3 days | 3 أيام |
| Demo Scheduled | 2 days | يومان |
| Proposal Sent | 5 days | 5 أيام |
| Negotiation | 4 days | 4 أيام |
| Contract Review | 7 days | 7 أيام |
| Closed Won/Lost | — (skip) | تجاهل |

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Schedule Trigger

**English:** Set up a **Schedule** node to run the workflow daily. Best times are early morning so reps see their alerts at the start of the workday.

- Node: **Schedule Trigger**
- Mode: `Every Day`
- Time: `08:00` (rep's local timezone — use separate workflow instances per timezone if your team is global)

**العربية:** أعدّ عقدة **Schedule** لتشغيل سير العمل يومياً. أفضل وقت هو الصباح الباكر حتى يرى المندوبون تنبيهاتهم في بداية يوم العمل. إذا كان فريقك عالمياً، أنشئ نسخاً منفصلة من سير العمل لكل منطقة زمنية.

---

### Node 2 — Fetch All Open Deals from CRM

**English:** Pull all open deals from your CRM. Example for **HubSpot**:

- Node: **HubSpot**
- Resource: `Deal`
- Operation: `Get All`
- Filters:
  - `dealstage` is not `closedwon` and not `closedlost`
- Properties to return:
  - `dealname`, `dealstage`, `hubspot_owner_id`, `hs_lastmodifieddate`, `notes_last_updated`, `hs_activity_count`, `amount`, `closedate`
- Enable **Return All** (or set limit to 1000+)

**For Pipedrive:**
- Node: **Pipedrive**
- Resource: `Deal`
- Operation: `Get All`
- Filter: `status = open`

**For Salesforce:**
- Node: **Salesforce**
- Resource: `Opportunity`
- Operation: `Get All`
- Filter SOQL: `SELECT Id, Name, StageName, OwnerId, LastActivityDate, Amount, CloseDate FROM Opportunity WHERE IsClosed = false`

**العربية:** اسحب كل الصفقات المفتوحة من نظام CRM الخاص بك. في HubSpot، استخدم عقدة **HubSpot** مع عملية `Get All` للصفقات، مع تصفية المراحل المغلقة. تأكد من إرجاع حقل `hs_lastmodifieddate` أو `notes_last_updated` حتى نعرف آخر نشاط.

**Tip / نصيحة:** In HubSpot, `hs_lastmodifieddate` updates on ANY field change (including internal notes). Use `notes_last_updated` or `engagements_last_meeting_booked` for more accurate "last meaningful activity" tracking.

---

### Node 3 — Split Into Items

**English:** If the CRM returns deals as a single array, use a **Split In Batches** or **Item Lists** node to process them one at a time. Set batch size to `1` for per-deal processing.

- Node: **Split In Batches**
- Batch Size: `1`

**العربية:** إذا أعاد نظام CRM الصفقات كمصفوفة واحدة، استخدم عقدة **Split In Batches** لمعالجتها واحدة تلو الأخرى. هذا يضمن تطبيق منطق التحقق بشكل صحيح على كل صفقة بشكل مستقل.

---

### Node 4 — Calculate Days Since Last Activity (Code Node)

**English:** Use a **Code** node to compute how many days have passed since the last activity, and look up the stagnation threshold for this deal's stage:

```javascript
const deal = items[0].json;

// Map of stage → stagnation threshold in days
const thresholds = {
  "new":              1,
  "appointmentscheduled": 3,   // Discovery/Qualification
  "qualifiedtobuy":   3,
  "presentationscheduled": 2,  // Demo Scheduled
  "decisionmakerboughtin": 5,  // Proposal Sent
  "contractsent":     7,       // Contract Review
  "closedwon":        null,    // skip
  "closedlost":       null,    // skip
};

// Adjust stage key to match your CRM's internal values
const stage = (deal.properties?.dealstage ?? deal.stage_id ?? "").toLowerCase();
const threshold = thresholds[stage] ?? 5; // default 5 days if stage unknown

// Last activity timestamp — try multiple fields in order of preference
const lastActivityRaw =
  deal.properties?.notes_last_updated ??
  deal.properties?.hs_lastmodifieddate ??
  deal.last_activity_date ??
  deal.update_time ??
  null;

const now = new Date();
const lastActivity = lastActivityRaw ? new Date(lastActivityRaw) : null;
const daysSince = lastActivity
  ? Math.floor((now - lastActivity) / (1000 * 60 * 60 * 24))
  : 999; // treat unknown as very stale

const isStagnant = daysSince >= threshold;

return [{
  json: {
    ...deal,
    _meta: {
      stage,
      threshold,
      daysSince,
      isStagnant,
      lastActivity: lastActivity?.toISOString() ?? null,
    }
  }
}];
```

**العربية:** استخدم عقدة **Code** لحساب عدد الأيام منذ آخر نشاط على الصفقة، مع مقارنتها بالحد الزمني المحدد لمرحلة هذه الصفقة. أضف الحقول المحسوبة تحت مفتاح `_meta` حتى تبقى بيانات الصفقة الأصلية نظيفة.

**نصيحة مهمة:** تحقق من أسماء حقول نظام CRM الخاص بك — تختلف بين HubSpot وPipedrive وSalesforce. نفّذ تشغيلاً اختبارياً أولاً وافحص بيانات الاستجابة لمعرفة الأسماء الدقيقة.

---

### Node 5 — Filter: Stagnant Deals Only (IF Node)

**English:** Add an **IF** node to pass through only stagnant deals. Non-stagnant deals exit through the `false` branch and are ignored.

- Node: **IF**
- Condition: `{{ $json._meta.isStagnant }}` equals `true`

The `false` output goes to a **No Operation** node (or simply leave it unconnected).

**العربية:** أضف عقدة **IF** لتمرير الصفقات الراكدة فقط. الصفقات غير الراكدة تخرج من الفرع `false` ويتم تجاهلها. هذا يضمن أن التنبيهات تُرسل فقط عند الحاجة الفعلية.

---

### Node 6 — Check: Was This Deal Already Alerted? (HTTP Request / Google Sheets Lookup)

**English:** Before sending an alert, check whether this deal was already flagged recently to avoid spamming the rep every single day. Use a Google Sheets log as your state store:

- Node: **Google Sheets**
- Operation: `Lookup`
- Spreadsheet: `Deal Stagnation Log`
- Sheet: `Alerts`
- Lookup Column: `deal_id`
- Lookup Value: `{{ $json.id ?? $json.properties.hs_object_id }}`

Then add another **IF** node:

```
Has a row been found?
  → Yes: Check if alert_sent_at was more than 3 days ago (→ Escalation path)
  → No:  This is the first alert (→ First Alert path)
```

**Code node for date check:**
```javascript
const existing = items[0].json;
const alertSentAt = existing.alert_sent_at ? new Date(existing.alert_sent_at) : null;
const daysSinceAlert = alertSentAt
  ? Math.floor((new Date() - alertSentAt) / (1000 * 60 * 60 * 24))
  : 999;

return [{
  json: {
    ...existing,
    _alert: {
      isFirstAlert: !alertSentAt,
      daysSinceAlert,
      shouldEscalate: daysSinceAlert >= 3,
    }
  }
}];
```

**العربية:** قبل إرسال التنبيه، تحقق مما إذا كانت هذه الصفقة قد تم تنبيهها مؤخراً لتجنب إرباك المندوب بتنبيهات يومية متكررة. استخدم Google Sheets كمخزن للحالة — ابحث عن معرّف الصفقة في ورقة السجل. إذا وُجد سجل ومر عليه أكثر من 3 أيام، فهذا مسار التصعيد.

---

### Node 7 — Create CRM Follow-up Task

**English:** Whether it's a first alert or escalation, create a task in the CRM so the action is tracked and visible in the deal timeline:

**HubSpot example:**
- Node: **HubSpot**
- Resource: `Engagement`
- Operation: `Create`
- Type: `TASK`
- Associations: Deal ID `{{ $json.id }}`
- Properties:
  ```json
  {
    "hs_task_subject": "⚠️ Follow up — Deal stagnant for {{ $json._meta.daysSince }} days",
    "hs_task_body": "This deal has had no activity since {{ $json._meta.lastActivity }}. Stage: {{ $json._meta.stage }}. Please reach out to the prospect today.",
    "hs_task_priority": "HIGH",
    "hs_timestamp": "{{ new Date().toISOString() }}",
    "hs_task_status": "NOT_STARTED"
  }
  ```

**Pipedrive example:**
- Node: **Pipedrive**
- Resource: `Activity`
- Operation: `Create`
- Type: `call` or `email`
- Deal ID: `{{ $json.id }}`
- Subject: `Follow up — Stagnant {{ $json._meta.daysSince }}d`
- Due Date: today

**العربية:** سواء كان تنبيهاً أولاً أو تصعيداً، أنشئ مهمة في نظام CRM حتى يُتتبع الإجراء ويكون مرئياً في الجدول الزمني للصفقة. في HubSpot، استخدم نوع Engagement من `TASK`. في Pipedrive، أنشئ `Activity` بنوع `call`. تأكد من ربط المهمة بمعرّف الصفقة حتى تظهر في السياق الصحيح.

---

### Node 8 — Slack Alert to Rep (First Alert Path)

**English:** Send the rep a rich, actionable Slack message:

- Node: **Slack**
- Operation: `Send Message`
- Send To: `{{ $json.owner_email }}` (you may need a prior lookup to get email from owner ID)

**Message (use Block Kit for formatting):**

```
⚠️ *Deal Going Cold — Action Required*

*Deal:* {{ $json.dealname ?? $json.title }}
*Stage:* {{ $json._meta.stage }}
*Value:* ${{ $json.amount ?? '—' }}
*Close Date:* {{ $json.closedate ?? '—' }}
*Last Activity:* {{ $json._meta.lastActivity ?? 'Unknown' }} ({{ $json._meta.daysSince }} days ago)
*Threshold for this stage:* {{ $json._meta.threshold }} days

💡 *Suggested Next Actions:*
• Send a quick check-in email ("Just wanted to see if you had any questions…")
• Share a relevant case study or ROI calculator
• Propose a short call to keep momentum
• If truly dead — mark as Lost and free up your pipeline

🔗 *View Deal in CRM:* [Open →](https://app.hubspot.com/contacts/deals/{{ $json.id }})
```

**العربية:** أرسل للمندوب رسالة Slack غنية وقابلة للتنفيذ. الرسالة تتضمن اسم الصفقة ومرحلتها وقيمتها وتاريخ الإغلاق المتوقع وتاريخ آخر نشاط وعدد الأيام المنقضية. الأهم هو قسم "الإجراءات المقترحة" — يعطي المندوب خيارات محددة بدلاً من مجرد تحذير عام.

**Tip / نصيحة:** Look up the HubSpot owner's email before this node using:
- Node: **HubSpot** → Resource: `Owner` → Operation: `Get` → Owner ID: `{{ $json.properties.hubspot_owner_id }}`

---

### Node 9 — Slack Escalation to Manager (Escalation Path)

**English:** If the deal is still stagnant 3+ days after the first alert, send a second message — this time CC-ing the sales manager:

- Node: **Slack**
- Channel: `#sales-manager-alerts` (or DM the manager)

```
🚨 *ESCALATION: Deal Stagnant for {{ $json._meta.daysSince }} Days*

A deal assigned to *{{ $json.owner_name }}* has had no activity for *{{ $json._meta.daysSince }} days* and was already flagged {{ $json._alert.daysSinceAlert }} days ago with no action taken.

*Deal:* {{ $json.dealname }}
*Stage:* {{ $json._meta.stage }}
*Value:* ${{ $json.amount }}
*Owner:* {{ $json.owner_name }}

Please review with the rep today. The deal may need to be reassigned or closed as Lost.

🔗 [View Deal →](https://app.hubspot.com/contacts/deals/{{ $json.id }})
```

Also send a DM to the rep so they know the manager has been notified:
```
👋 Heads up — I just alerted {{ $json.manager_name }} about the stagnant deal "{{ $json.dealname }}". Please take action today so we can update them.
```

**العربية:** إذا ظلت الصفقة راكدة لأكثر من 3 أيام بعد التنبيه الأول، أرسل رسالة تصعيد لمدير المبيعات. أرسل أيضاً رسالة للمندوب لإعلامه بأن المدير تم تنبيهه — هذا يخلق شعوراً بالمساءلة دون إحراج عام.

---

### Node 10 — Log to Google Sheets

**English:** Append or update a row in your stagnation log. The same sheet is used for the lookup in Node 6.

- Node: **Google Sheets**
- Operation: `Append or Update Row` (match on `deal_id`)
- Spreadsheet: `Deal Stagnation Log`
- Sheet: `Alerts`

| Column | Value |
|---|---|
| `deal_id` | `{{ $json.id }}` |
| `deal_name` | `{{ $json.dealname }}` |
| `owner_name` | `{{ $json.owner_name }}` |
| `stage` | `{{ $json._meta.stage }}` |
| `amount` | `{{ $json.amount }}` |
| `days_stagnant` | `{{ $json._meta.daysSince }}` |
| `alert_sent_at` | `{{ new Date().toISOString() }}` |
| `escalated` | `{{ $json._alert.shouldEscalate }}` |
| `escalation_sent_at` | `{{ $json._alert.shouldEscalate ? new Date().toISOString() : '' }}` |

**العربية:** سجّل أو حدّث صفاً في جدول Google Sheets الخاص بسجل الركود. نفس الجدول يُستخدم للبحث في الخطوة 6، مما يجعله مخزن الحالة الوحيد. استخدم عملية "Append or Update" مع مطابقة على `deal_id` حتى لا تتراكم الصفوف المكررة.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Deal Stagnation Detection & Revival",
  "nodes": [
    { "name": "Schedule Trigger",          "type": "n8n-nodes-base.scheduleTrigger" },
    { "name": "Fetch Open Deals",          "type": "n8n-nodes-base.hubspot" },
    { "name": "Split Into Items",          "type": "n8n-nodes-base.splitInBatches" },
    { "name": "Calculate Stagnation",      "type": "n8n-nodes-base.code" },
    { "name": "Is Stagnant?",              "type": "n8n-nodes-base.if" },
    { "name": "Lookup Previous Alert",     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Check Alert Age",           "type": "n8n-nodes-base.code" },
    { "name": "First Alert or Escalation?","type": "n8n-nodes-base.if" },
    { "name": "Get Rep Email",             "type": "n8n-nodes-base.hubspot" },
    { "name": "Create CRM Task (First)",   "type": "n8n-nodes-base.hubspot" },
    { "name": "Create CRM Task (Escalate)","type": "n8n-nodes-base.hubspot" },
    { "name": "Slack DM to Rep (First)",   "type": "n8n-nodes-base.slack" },
    { "name": "Slack DM to Rep (Escalate)","type": "n8n-nodes-base.slack" },
    { "name": "Slack DM to Manager",       "type": "n8n-nodes-base.slack" },
    { "name": "Merge Paths",               "type": "n8n-nodes-base.merge" },
    { "name": "Log to Google Sheets",      "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Advanced Enhancements | تحسينات متقدمة

### A — AI-Powered Next-Action Suggestions

**English:** Add a **Claude / OpenAI** node between the stagnation check and the Slack message. Feed in the deal details and last activity notes to generate a bespoke re-engagement message for the rep:

```javascript
// Claude prompt in the AI node
const prompt = `
You are a senior B2B sales coach.
Deal: ${deal.dealname}
Stage: ${deal.stage}
Days stagnant: ${deal.daysSince}
Company size: ${deal.company_size}
Last known touchpoint: ${deal.last_note}

Write a short, warm, non-pushy follow-up email subject line and 2-sentence body
that the rep can send RIGHT NOW to revive this deal.
Keep it under 50 words total.
`;
```

The generated copy lands in the Slack message under "Suggested Email Draft," saving the rep minutes per deal.

**العربية:** أضف عقدة **Claude / OpenAI** بين فحص الركود ورسالة Slack. أرسل تفاصيل الصفقة وملاحظات آخر نشاط لتوليد مسودة رسالة متابعة مخصصة للمندوب. نتيجتها تظهر في رسالة Slack تحت "مسودة البريد الإلكتروني المقترحة"، مما يوفر على المندوب دقائق ثمينة لكل صفقة.

---

### B — Weekend / Holiday Awareness

**English:** Add a **Code** node at the start to skip running on weekends or public holidays:

```javascript
const today = new Date();
const day = today.getDay(); // 0=Sun, 6=Sat
if (day === 0 || day === 6) {
  // Stop execution — return empty array
  return [];
}
// Public holidays — extend as needed
const holidays = ["2026-01-01", "2026-12-25"];
const dateStr = today.toISOString().slice(0, 10);
if (holidays.includes(dateStr)) return [];

return items;
```

**العربية:** أضف عقدة **Code** في البداية للتخطي عند تشغيل سير العمل في عطل نهاية الأسبوع أو الأعياد الرسمية. إرسال تنبيهات الركود يوم الجمعة مساءً لا قيمة له — أرجئها لصباح أول يوم عمل.

---

### C — Per-Rep Digest Instead of Per-Deal Alerts

**English:** Instead of a separate Slack message per stagnant deal, group all stagnant deals per rep and send one daily digest. Use a **Code** node after filtering:

```javascript
// Group deals by owner email
const byOwner = {};
for (const item of items) {
  const owner = item.json.owner_email;
  if (!byOwner[owner]) byOwner[owner] = [];
  byOwner[owner].push(item.json);
}

return Object.entries(byOwner).map(([email, deals]) => ({
  json: { owner_email: email, stagnant_deals: deals, count: deals.length }
}));
```

Then build a single Slack message listing all stagnant deals for that rep. This is less intrusive and easier to act on.

**العربية:** بدلاً من رسالة Slack منفصلة لكل صفقة راكدة، اجمع كل الصفقات الراكدة لكل مندوب وأرسل ملخصاً يومياً واحداً. استخدم عقدة **Code** لتجميع الصفقات حسب البريد الإلكتروني للمالك، ثم أرسل رسالة Slack واحدة تسرد جميع الصفقات الراكدة لذلك المندوب. هذا أقل إزعاجاً وأسهل في التصرف.

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English
1. **Start permissive, then tighten:** Begin with generous thresholds (e.g. 7 days across all stages) and reduce them monthly as the team builds the habit of prompt follow-up.
2. **Exclude deals close to their close date:** A deal in final contract negotiation that goes 6 days without a "log note" may still be alive. Add an extra check: if `closedate` is within 7 days, halve the stagnation threshold or skip the alert.
3. **Give the rep an easy "snooze" option:** Add a Slack button (n8n webhook) that lets the rep click "Snooze 3 days" — this updates the log sheet and prevents repeat alerts.
4. **Don't alert on weekends:** Deals don't move on Saturday and Sunday. Account for this in your day count calculation: `daysSince = business_days_since(lastActivity)`.
5. **Close date pressure:** Add an urgency multiplier — if `closedate` is this quarter and the deal is stagnant, shorten the threshold by 50%.
6. **Use deal value tiers:** Tier 1 deals (>$50K) warrant daily monitoring. Tier 3 (<$5K) can tolerate 10 days before alerting.
7. **Track resolution rate:** Log a `resolved_at` timestamp when a deal gets activity after an alert. Measure "stagnation resolution rate" per rep — a great coaching metric.

### العربية
1. **ابدأ بسخاء ثم اشدد:** ابدأ بعتبات سخية (مثلاً 7 أيام لجميع المراحل) وقلّصها شهرياً مع اعتياد الفريق على المتابعة السريعة.
2. **استثنِ الصفقات القريبة من تاريخ الإغلاق:** صفقة في مرحلة التفاوض النهائي تمر 6 أيام دون تسجيل ملاحظة قد تكون حية. أضف فحصاً إضافياً: إذا كان تاريخ الإغلاق خلال 7 أيام، قلّص عتبة الركود إلى النصف أو تخطَّ التنبيه.
3. **امنح المندوب خيار "تأجيل":** أضف زراً في Slack يتيح للمندوب النقر على "تأجيل 3 أيام" — هذا يحدّث جدول السجل ويمنع التنبيهات المتكررة.
4. **لا تنبّه في عطل نهاية الأسبوع:** الصفقات لا تتحرك يوم السبت والأحد. اعتنِ بذلك في حساب عدد الأيام: `daysSince = أيام_العمل_منذ(lastActivity)`.
5. **ضغط تاريخ الإغلاق:** أضف مضاعف إلحاح — إذا كان تاريخ الإغلاق هذا الربع والصفقة راكدة، قصّر العتبة بنسبة 50%.
6. **استخدم فئات قيمة الصفقة:** الصفقات من الفئة الأولى (>50 ألف دولار) تستحق المراقبة اليومية. الفئة الثالثة (<5 آلاف دولار) يمكنها تحمّل 10 أيام قبل التنبيه.
7. **تتبع معدل الحل:** سجّل طابع زمني `resolved_at` عند حصول الصفقة على نشاط بعد التنبيه. قِس "معدل حل الركود" لكل مندوب — مقياس تدريبي ممتاز.

---

## Expected Results | النتائج المتوقعة

| Metric | Before Automation | After Automation |
|---|---|---|
| Average deal stagnation time | 12–18 days | 2–4 days |
| Deals lost to "went cold" | ~25% of lost deals | <10% |
| Manager time on pipeline reviews | 2–3 hrs/week | 30 min/week |
| Rep accountability | Informal | Tracked & measurable |
| Re-engagement rate | Untracked | Measurable per rep |
| Pipeline accuracy | Low (stale deals) | High (cleaned weekly) |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score and prioritise deals so reps focus on the highest-value opportunities first
- **Automated Email Follow-up Sequences** — Multi-touch drip campaigns triggered when a lead is first assigned
- **Win/Loss Analysis Automation** — Auto-log close reasons and send analysis to management when deals close
- **CRM Data Quality Alerts** — Flag deals with missing close dates, amounts, or stage info before they corrupt reporting
- **Renewal Pipeline Monitoring** — Apply the same stagnation logic to customer success / renewal deals

---

*Built with n8n | Last updated: 2026-05-12*
