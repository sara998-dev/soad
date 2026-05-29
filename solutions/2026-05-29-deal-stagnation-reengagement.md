# Automated Deal Stagnation Alert & Re-engagement
# تنبيه الصفقات الراكدة وإعادة التفاعل تلقائياً باستخدام n8n

**Date:** 2026-05-29  
**Category:** Pipeline Management | إدارة خط الصفقات  
**Difficulty:** Intermediate–Advanced | متوسط–متقدم

---

## The Problem | المشكلة

### English
Deals die silently. A prospect goes quiet, the rep gets busy with newer leads, and a deal that was 70% of the way to closing just… disappears. Studies show that **44% of deals are lost simply because no one followed up.** Most CRMs show you the dead deals after the fact — they don't proactively tell you a deal is going cold *while there's still time to save it*.

### العربية
الصفقات تموت في صمت. يصمت العميل المحتمل، ينشغل المندوب بعملاء جدد، وصفقة كانت على بُعد خطوة من الإغلاق تختفي ببساطة. تشير الدراسات إلى أن **44% من الصفقات تُفقد لأنه لم يتابعها أحد.** معظم أنظمة CRM تُظهر لك الصفقات الميتة بعد فوات الأوان — لا تحذرك مسبقاً أن الصفقة تبرد *بينما لا يزال هناك وقت لإنقاذها*.

---

## The Solution | الحل

### English
Build an n8n workflow that runs on a **daily schedule**, scans your CRM for deals that have had **no activity for N days** (configurable per pipeline stage), and automatically:
1. Sends the **rep a Slack alert** with context and a suggested action
2. Sends the **prospect a personalized re-engagement email**
3. **Creates a follow-up task** in the CRM so the rep is reminded inside their daily view
4. **Escalates to the manager** if the same deal is still stagnant 3 days later

### العربية
ابنِ سير عمل n8n يعمل **وفق جدول يومي**، يفحص CRM بحثاً عن صفقات لم يكن فيها **أي نشاط لعدد N من الأيام** (قابل للضبط حسب مرحلة خط الصفقات)، ويقوم تلقائياً بـ:
1. إرسال **تنبيه Slack للمندوب** مع السياق والإجراء المقترح
2. إرسال **بريد إلكتروني إعادة تفاعل مخصص للعميل المحتمل**
3. **إنشاء مهمة متابعة** في CRM حتى يراها المندوب في عرضه اليومي
4. **التصعيد للمدير** إذا ظلت الصفقة ذاتها راكدة بعد 3 أيام أخرى

---

## Workflow Architecture | هيكل سير العمل

```
[Schedule Trigger — Daily 8 AM]
          ↓
[Fetch Open Deals from CRM]
          ↓
[Filter: Last Activity > Threshold]
          ↓
[Split by Stage — Different Thresholds]
          ↓
     ┌────────────────────────┐
     │  Stage: Prospecting    │  → Threshold: 5 days
     │  Stage: Proposal Sent  │  → Threshold: 3 days
     │  Stage: Negotiation    │  → Threshold: 2 days
     └────────────┬───────────┘
                  ↓
          [Merge All Stagnant Deals]
                  ↓
     ┌────────────────────────┐
     │  Already alerted       │  → Skip (dedup check)
     │  First alert           │  → Slack + Email + Task
     │  Second alert (+3 days)│  → Escalate to Manager
     └────────────┬───────────┘
                  ↓
     [Update Deal: last_stagnation_alert_at]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Schedule Trigger

**English:** Runs every morning at 8 AM in the sales team's timezone.

- Node: **Schedule Trigger**
- Mode: `Cron`
- Cron expression: `0 8 * * 1-5` (Mon–Fri at 08:00)
- Timezone: Set to your team's timezone (e.g., `Asia/Riyadh`, `Europe/London`)

**العربية:** يعمل كل صباح الساعة 8 صباحاً من الاثنين إلى الجمعة. اضبط المنطقة الزمنية على منطقة فريق المبيعات. يمكنك تغيير الوقت حسب حاجتك — بعض الفرق تفضل 7 صباحاً حتى يرى المندوبون التنبيهات قبل بدء اجتماعاتهم.

---

### Node 2 — Fetch Open Deals from CRM

**English:** Pull all open (non-closed) deals from your CRM. Examples:

**HubSpot:**
- Node: **HubSpot**
- Resource: `Deal`
- Operation: `Get Many`
- Filters: `dealstage` not in `['closedwon', 'closedlost']`
- Properties to retrieve: `dealname`, `amount`, `dealstage`, `hubspot_owner_id`, `notes_last_updated`, `hs_lastmodifieddate`, `last_stagnation_alert_at` (custom property), `closedate`, `associated_contacts`

**Pipedrive:**
- Node: **Pipedrive**
- Resource: `Deal`
- Operation: `Get Many`
- Filters: `status=open`
- Include: `last_activity_date`, `owner_id`, `stage_id`, `person_id`, `value`

**Salesforce (HTTP Request):**
```
GET /services/data/v57.0/query?q=
  SELECT Id, Name, StageName, Amount, OwnerId, LastActivityDate,
         Last_Stagnation_Alert__c, CloseDate
  FROM Opportunity
  WHERE IsClosed = false
```

**العربية:** اجلب كل الصفقات المفتوحة من CRM. تأكد من جلب حقل **آخر نشاط** (`last_activity_date` أو `hs_lastmodifieddate`) وحقل مخصص `last_stagnation_alert_at` الذي ستنشئه لتتبع آخر مرة أرسلت فيها تنبيهاً لهذه الصفقة (لتجنب إرسال تنبيهات متكررة كل يوم لنفس الصفقة الراكدة).

---

### Node 3 — Compute Days Since Last Activity (Code Node)

**English:** Calculate how many days have passed since the last activity on each deal:

```javascript
const now = new Date();

return items.map(item => {
  const deal = item.json;

  // Use whichever date field your CRM provides
  const lastActivityRaw = deal.last_activity_date
    || deal.hs_lastmodifieddate
    || deal.LastActivityDate
    || deal.updatedAt;

  const lastActivity = new Date(lastActivityRaw);
  const daysSinceActivity = Math.floor(
    (now - lastActivity) / (1000 * 60 * 60 * 24)
  );

  // Days since we last sent a stagnation alert (0 if never alerted)
  const lastAlertRaw = deal.last_stagnation_alert_at || null;
  const daysSinceAlert = lastAlertRaw
    ? Math.floor((now - new Date(lastAlertRaw)) / (1000 * 60 * 60 * 24))
    : 999;

  return {
    json: {
      ...deal,
      daysSinceActivity,
      daysSinceAlert,
      computedAt: now.toISOString()
    }
  };
});
```

**العربية:** احسب عدد الأيام منذ آخر نشاط على كل صفقة. احسب أيضاً عدد الأيام منذ آخر تنبيه أرسلناه — هذا يمنعنا من إزعاج المندوب بتنبيهات يومية متكررة لنفس الصفقة.

---

### Node 4 — Filter: Stage-Based Thresholds (Code Node)

**English:** Different pipeline stages need different inactivity thresholds. A stagnant negotiation is more urgent than a stagnant prospect:

```javascript
// Stagnation thresholds in days per stage
const THRESHOLDS = {
  // HubSpot default stage names
  'appointmentscheduled':  7,
  'qualifiedtobuy':        5,
  'presentationscheduled': 5,
  'decisionmakerboughtin': 4,
  'contractsent':          3,
  'closedwon':             null, // skip
  'closedlost':            null, // skip
  // Pipedrive / custom stage fallback
  'prospecting':           7,
  'qualification':         5,
  'proposal':              3,
  'negotiation':           2,
  'default':               5   // fallback for unknown stages
};

return items.filter(item => {
  const stage = (item.json.dealstage || item.json.stage_id || '').toLowerCase();
  const threshold = THRESHOLDS[stage] ?? THRESHOLDS['default'];

  if (threshold === null) return false; // closed deals — skip

  // Only include deals that are stagnant AND either:
  // (a) never alerted before, or (b) last alert was > 3 days ago
  return item.json.daysSinceActivity >= threshold
    && item.json.daysSinceAlert >= 3;
});
```

**العربية:** استخدم عتبات مختلفة حسب مرحلة الصفقة. صفقة في مرحلة التفاوض راكدة منذ يومين أكثر إلحاحاً من صفقة في مرحلة الاستطلاع راكدة منذ 5 أيام. اضبط هذه الأرقام حسب دورة المبيعات الخاصة بك.

**Tip:** If your average sales cycle is 90 days, double all thresholds. If it's 7 days, halve them.

---

### Node 5 — Determine Alert Type (Switch Node)

**English:** Route each stagnant deal to the right response type:

- **Output 0 — First Alert:** `{{ $json.daysSinceAlert === 999 }}` (never alerted before)
- **Output 1 — Second Alert / Escalate:** `{{ $json.daysSinceAlert >= 3 && $json.daysSinceAlert < 999 }}`

**العربية:** هذا التقسيم يُحدد هل هذه أول مرة نُنبّه عن هذه الصفقة (Output 0)، أم أننا سبق وأنبهنا عنها قبل 3 أيام أو أكثر ولا يزال لا يوجد نشاط فيجب التصعيد للمدير (Output 1).

---

### Node 6 — Fetch Rep & Contact Details

**English:** Before sending messages, fetch the rep's Slack ID and the prospect's email. This is typically a lookup in HubSpot/Pipedrive:

**For HubSpot — Get Deal's Associated Contact:**
- Node: **HubSpot**
- Resource: `Deal`
- Operation: `Get`
- Deal ID: `{{ $json.hs_object_id }}`
- Additional Fields: Include associations → `contacts`

Then use the returned contact ID to get the email:
- Node: **HubSpot**
- Resource: `Contact`
- Operation: `Get`
- Contact ID: `{{ $json.associations.contacts.results[0].id }}`

**For rep's Slack ID:** Use the **Slack** node → `User: Get` by email matching `{{ $json.owner_email }}`.

**العربية:** اجلب بريد الاتصال المحتمل ومعرف Slack للمندوب قبل إرسال أي رسائل. في HubSpot، استخدم الارتباطات (associations) للحصول على جهة الاتصال المرتبطة بالصفقة.

---

### Node 7 — Send Slack Alert to Rep

**English:**
- Node: **Slack**
- Operation: `Send Message`
- Channel: `{{ $json.rep_slack_id }}` (DM to rep)
- Use Block Kit for a rich, actionable message:

```json
{
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "⚠️ Deal Going Cold — Action Needed" }
    },
    {
      "type": "section",
      "fields": [
        { "type": "mrkdwn", "text": "*Deal:*\n{{ $json.dealname }}" },
        { "type": "mrkdwn", "text": "*Value:*\n${{ $json.amount }}" },
        { "type": "mrkdwn", "text": "*Stage:*\n{{ $json.dealstage }}" },
        { "type": "mrkdwn", "text": "*Days Inactive:*\n{{ $json.daysSinceActivity }} days" }
      ]
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Contact:* {{ $json.contact_name }} ({{ $json.contact_email }})\n*Suggested Action:* Send a quick check-in — ask if priorities have shifted."
      }
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "text": { "type": "plain_text", "text": "View in CRM" },
          "url": "https://app.hubspot.com/contacts/deals/{{ $json.hs_object_id }}",
          "style": "primary"
        }
      ]
    }
  ]
}
```

**العربية:** أرسل رسالة Slack غنية للمندوب تحتوي على اسم الصفقة، قيمتها، عدد أيام الخمول، واسم الاتصال. الرسالة تتضمن زر مباشر لفتح الصفقة في CRM. استخدم Block Kit بدلاً من النص العادي — الرسائل المنسقة تُقرأ أسرع وتحفز على الاستجابة.

---

### Node 8 — Send Re-engagement Email to Prospect

**English:**
- Node: **Gmail** or **SMTP** or **SendGrid**
- Operation: `Send Email`
- To: `{{ $json.contact_email }}`
- From: `{{ $json.rep_email }}` (send on behalf of the rep)
- Subject: `Quick check-in on {{ $json.company_name }}`
- Body (HTML):

```html
Hi {{ $json.contact_first_name }},

I wanted to follow up on our recent conversations about
{{ $json.dealname }}.

I know things get busy — I just wanted to make sure
{{ $json.company_name }} still has this on the radar,
and see if there's anything I can do to move things forward
or answer any outstanding questions.

Would 15 minutes this week work for a quick call?

Best,
{{ $json.rep_name }}
{{ $json.rep_title }}
{{ $json.rep_phone }}
```

**Tip:** Use `{{ $json.rep_email }}` as the `Reply-To` header so replies land in the rep's inbox, not a shared automation inbox.

**العربية:** أرسل بريداً إلكترونياً للمتابعة يبدو أنه من المندوب شخصياً، وليس من أداة أتمتة. البريد الإلكتروني قصير، لطيف، ويطلب فقط 15 دقيقة. تجنب اللغة البيعية الواضحة. استخدم `Reply-To` حتى يذهب الرد مباشرة إلى صندوق المندوب.

**نصيحة:** إذا كان لديك Lemlist أو Instantly أو Outreach متصلاً، استخدم HTTP Request لتشغيل تسلسل متابعة كامل بدلاً من بريد منفرد.

---

### Node 9 — Create Follow-up Task in CRM

**English:**

**HubSpot — Create Task:**
- Node: **HubSpot**
- Resource: `Task`
- Operation: `Create`
- Subject: `Follow up — deal inactive {{ $json.daysSinceActivity }} days`
- Body: `Automated stagnation alert. Last activity: {{ $json.last_activity_date }}. Re-engagement email sent to {{ $json.contact_email }}.`
- Owner ID: `{{ $json.hubspot_owner_id }}`
- Due date: `{{ $today + 1 day }}` → use expression: `{{ new Date(Date.now() + 86400000).toISOString() }}`
- Associated deal: `{{ $json.hs_object_id }}`
- Status: `NOT_STARTED`
- Priority: `HIGH` (for Negotiation stage), `MEDIUM` (others)

**Pipedrive — Create Activity:**
- Node: **Pipedrive**
- Resource: `Activity`
- Operation: `Create`
- Subject: `Re-engagement follow-up`
- Type: `call`
- Due date: tomorrow
- Deal ID: `{{ $json.id }}`
- User ID: `{{ $json.owner_id }}`

**العربية:** أنشئ مهمة في CRM مرتبطة بالصفقة وبالمندوب المسؤول. هذا يضمن أن التنبيه لا يُنسى — فحتى لو أغلق المندوب Slack، سيرى المهمة في قائمة مهامه اليومية في CRM. اجعل تاريخ الاستحقاق غداً وليس اليوم حتى لا يُشعر المندوب بالضغط الفوري.

---

### Node 10 — Escalate to Manager (Second Alert Branch Only)

**English:** If this is a second alert (the deal was flagged 3+ days ago and still has no activity), notify the sales manager directly:

- Node: **Slack**
- Channel: `@sales_manager_slack_id` or `#sales-management`
- Message:

```
🚨 *Escalation: Stagnant Deal Needs Attention*

*Deal:* {{ $json.dealname }}
*Rep:* {{ $json.rep_name }}
*Value:* ${{ $json.amount }}
*Stage:* {{ $json.dealstage }}
*Days Inactive:* {{ $json.daysSinceActivity }} days
*First alert was:* {{ $json.daysSinceAlert }} days ago — no action taken yet.

Please check in with {{ $json.rep_name }} or reassign this deal.
<https://app.hubspot.com/contacts/deals/{{ $json.hs_object_id }}|Open Deal →>
```

**العربية:** إذا أرسلنا تنبيهاً قبل 3 أيام وما زالت الصفقة راكدة، فهذا يعني أن المندوب لم يتصرف. في هذه الحالة، نُصعّد للمدير مباشرة. الرسالة تحتوي على كل المعلومات التي يحتاجها المدير: اسم الصفقة، قيمتها، اسم المندوب، وعدد أيام الخمول.

---

### Node 11 — Update Deal: Mark as Alerted

**English:** After sending all alerts, update the deal in CRM to record the alert timestamp. This prevents the deal from triggering a new alert cycle tomorrow:

**HubSpot:**
- Node: **HubSpot**
- Resource: `Deal`
- Operation: `Update`
- Deal ID: `{{ $json.hs_object_id }}`
- Properties:
  - `last_stagnation_alert_at`: `{{ new Date().toISOString() }}`
  - `stagnation_alert_count`: `{{ ($json.stagnation_alert_count || 0) + 1 }}`

> **Setup required:** Create a custom property `last_stagnation_alert_at` (Date type) and `stagnation_alert_count` (Number type) in HubSpot Settings → Properties → Deal.

**Pipedrive:**  
Use a custom field on the Deal object. Create it in Pipedrive settings, then update via the **Pipedrive** node → `Deal: Update`.

**العربية:** بعد إرسال التنبيه، قم بتحديث حقل `last_stagnation_alert_at` في الصفقة. هذا الحقل هو ما يمنعنا من إرسال تنبيه لنفس الصفقة في كل يوم — فقط نُنبّه كل 3 أيام إذا بقيت راكدة. تأكد من إنشاء هذا الحقل المخصص في CRM قبل تشغيل سير العمل.

---

### Node 12 — Send Daily Digest to Manager

**English:** At the end of the workflow run, compile a summary and send it to the manager as a single Slack message (instead of individual notifications):

Add a **Code** node before the manager Slack message to aggregate all stagnant deals, then send one digest:

```javascript
// Aggregate all stagnant deals into a summary
const deals = items.map(i => i.json);

const summary = deals.map(d =>
  `• *${d.dealname}* ($${d.amount}) — ${d.daysSinceActivity}d inactive — Rep: ${d.rep_name} — Stage: ${d.dealstage}`
).join('\n');

return [{
  json: {
    stagnant_count: deals.length,
    total_value_at_risk: deals.reduce((sum, d) => sum + (d.amount || 0), 0),
    digest_text: summary
  }
}];
```

Then **Slack** node:
```
📊 *Daily Pipeline Health Report*
{{ $json.stagnant_count }} deals stagnant today — ${{ $json.total_value_at_risk.toLocaleString() }} at risk.

{{ $json.digest_text }}
```

**العربية:** بدلاً من إزعاج المدير برسائل فردية طوال اليوم، اجمع كل الصفقات الراكدة في ملخص واحد يُرسل صباحاً. الملخص يحتوي على عدد الصفقات الراكدة وإجمالي قيمتها المعرضة للخطر — معلومتان يريد المدير رؤيتهما على الفور.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Deal Stagnation Alert & Re-engagement",
  "nodes": [
    { "name": "Schedule Trigger (8 AM Daily)",   "type": "n8n-nodes-base.scheduleTrigger" },
    { "name": "Fetch Open Deals from CRM",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Compute Days Since Last Activity", "type": "n8n-nodes-base.code" },
    { "name": "Filter Stagnant Deals by Stage",   "type": "n8n-nodes-base.code" },
    { "name": "Determine Alert Type",             "type": "n8n-nodes-base.switch" },
    { "name": "Fetch Rep & Contact Details",      "type": "n8n-nodes-base.hubspot" },
    { "name": "Slack Alert to Rep",               "type": "n8n-nodes-base.slack" },
    { "name": "Re-engagement Email to Prospect",  "type": "n8n-nodes-base.gmail" },
    { "name": "Create Follow-up Task in CRM",     "type": "n8n-nodes-base.hubspot" },
    { "name": "Escalate to Manager (2nd Alert)",  "type": "n8n-nodes-base.slack" },
    { "name": "Update Deal: Mark as Alerted",     "type": "n8n-nodes-base.hubspot" },
    { "name": "Aggregate Digest Summary",         "type": "n8n-nodes-base.code" },
    { "name": "Send Daily Digest to Manager",     "type": "n8n-nodes-base.slack" }
  ]
}
```

---

## CRM Custom Fields to Create First | الحقول المخصصة التي يجب إنشاؤها أولاً

Before running this workflow, create these custom fields in your CRM:

| Field Name | Type | Purpose |
|---|---|---|
| `last_stagnation_alert_at` | Date/DateTime | Tracks when we last sent an alert for this deal |
| `stagnation_alert_count` | Number | Counts how many alerts have been sent total |
| `last_reengagement_email_at` | Date/DateTime | Tracks when we last emailed the prospect |

**العربية:** أنشئ هذه الحقول المخصصة في CRM قبل تشغيل سير العمل. في HubSpot: اذهب إلى Settings → Properties → Deal Properties → Create Property. هذه الحقول ضرورية لمنع التنبيهات المكررة وتتبع فاعلية سير العمل.

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English
1. **Start Conservative:** Begin with thresholds 2x your normal cadence. It's better to miss a few stagnant deals than to bombard reps with alerts and train them to ignore the system.
2. **Exclude Specific Stages:** Some stages like "Contract Review" naturally have long pauses (waiting on legal). Add those stage names to an exclusion list in the filter node.
3. **Working Days Only:** The `0 8 * * 1-5` cron expression already skips weekends. Also exclude public holidays by checking a Google Calendar or a list in a **Set** node.
4. **Respect Rep Capacity:** If a rep has 8 stagnant deals, don't send 8 individual Slack messages. Group them into one Slack message per rep using a **Code** node that aggregates by `owner_id` before messaging.
5. **Log Everything:** Add a final Google Sheets append to log every alert sent: timestamp, deal name, rep name, alert type (first/escalation), and days stagnant. Review this log monthly to tune thresholds.
6. **A/B Test Email Templates:** Use two different re-engagement email templates and route alternate deals to each. Track which template gets more replies by having reps report back in a form.
7. **Integrate with Calendar:** After sending a Slack alert, optionally check the rep's Google Calendar via the **Google Calendar** node — if they already have a meeting booked with this prospect in the next 2 days, skip the alert entirely.
8. **Don't Auto-email High-value Deals:** For deals above a certain value (e.g., $50,000+), skip the automated prospect email and instead create a high-priority task that requires the rep or manager to personally craft the message.

### العربية
1. **ابدأ بعتبات متحفظة:** ابدأ بعتبات أعلى من المعتاد لتجنب إغراق المندوبين بالتنبيهات وتعليمهم تجاهلها.
2. **استبعد مراحل معينة:** بعض المراحل مثل "مراجعة العقد" طبيعي أن تستغرق وقتاً طويلاً. أضفها لقائمة الاستثناءات.
3. **أيام العمل فقط:** تعبير cron `0 8 * * 1-5` يتجاهل عطل نهاية الأسبوع تلقائياً. أضف أيضاً الأعياد الوطنية.
4. **احترم طاقة المندوب:** اجمع التنبيهات المتعددة للمندوب الواحد في رسالة Slack واحدة بدلاً من رسائل متفرقة.
5. **سجّل كل شيء:** أضف Google Sheets في نهاية سير العمل لتسجيل كل تنبيه يُرسل. راجع هذا السجل شهرياً لضبط العتبات.
6. **لا ترسل بريداً آلياً للصفقات الكبيرة:** للصفقات فوق مبلغ معين (مثلاً 50,000$)، تجنب البريد الآلي وأنشئ مهمة أولوية عالية تطلب من المندوب كتابة رسالة شخصية.
7. **تكامل مع التقويم:** تحقق من تقويم المندوب قبل إرسال التنبيه — إذا كان لديه اجتماع مع العميل خلال يومين، تجاهل التنبيه.

---

## Expected Results | النتائج المتوقعة

| Metric | Before Automation | After Automation |
|---|---|---|
| Deals lost to stagnation | ~30% of pipeline | < 10% |
| Average deal cycle length | Untracked | Measurable & tracked |
| Rep awareness of cold deals | Reactive (end of month) | Proactive (real-time) |
| Manager pipeline visibility | Weekly meeting only | Daily digest |
| Re-engagement email send rate | ~20% (manual, forgotten) | 100% (automated) |
| Revenue saved per quarter | — | Estimated 15–25% pipeline recovery |

---

## Variant: Lightweight Version (10-Node Workflow) | نسخة مبسطة

If you want a quicker start, here's the minimal viable version:

```
[Schedule] → [Fetch Deals] → [Filter Stagnant] → [Slack to Rep] → [Create CRM Task]
```

Skip enrichment, skip manager escalation, skip email — just a daily Slack alert with a CRM task. You can layer the other pieces in over time.

**العربية:** إذا أردت البدء سريعاً، ابنِ النسخة المبسطة أولاً: جلب الصفقات، تصفية الراكدة، إرسال Slack، إنشاء مهمة في CRM. بعد أسبوع أو أسبوعين من التشغيل وضبط العتبات، أضف طبقة البريد الإلكتروني، ثم طبقة التصعيد.

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score leads 1–100 so stagnation urgency is weighted by lead quality
- **Win/Loss Analysis Automation** — When a deal is closed-lost, auto-send an internal post-mortem form and log the reason
- **Proposal Auto-send** — When a deal reaches "Proposal" stage, auto-generate and attach a PDF proposal template
- **Contract Trigger Automation** — When a deal moves to "Closed-Won", automatically trigger contract generation, onboarding tasks, and welcome email sequences

---

*Built with n8n | Last updated: 2026-05-29*
