# Automated Daily Sales Digest & Morning Briefing with n8n
# ملخص المبيعات اليومي التلقائي وإحاطة الصباح باستخدام n8n

**Date:** 2026-05-05  
**Category:** Sales Productivity | إنتاجية المبيعات  
**Difficulty:** Intermediate | متوسط

---

## The Problem | المشكلة

### English
Sales reps start each day scattered — logging into HubSpot to check their pipeline, opening their calendar to see what meetings they have, mentally noting which deals haven't been touched in a week, and trying to remember where they stand against quota. This "orientation tax" wastes 20–30 minutes every morning and often means cold deals stay cold because the rep simply forgot to follow up.

Managers face the same problem at scale: they have no quick way to see which reps are behind quota, which deals are stalling, or who needs coaching attention — without manually pulling reports.

### العربية
يبدأ مندوبو المبيعات كل يوم بشكل مشتت — يسجلون الدخول إلى HubSpot للتحقق من خط أنابيب صفقاتهم، ويفتحون التقويم لرؤية اجتماعاتهم، ويحاولون تذكر الصفقات التي لم يتواصلوا بشأنها منذ أسبوع، ثم يحسبون أين يقفون مقابل حصتهم. هذه "ضريبة التوجيه الصباحية" تهدر 20-30 دقيقة كل صباح، وكثيراً ما تعني أن الصفقات الباردة تظل باردة لأن المندوب نسى ببساطة المتابعة.

يواجه المديرون المشكلة ذاتها على نطاق أوسع: لا توجد طريقة سريعة لمعرفة أي المندوبين متأخرون عن حصتهم، وأي الصفقات تتعثر، ومن يحتاج إلى توجيه — دون سحب تقارير يدوية.

---

## The Solution | الحل

### English
Build an n8n workflow that runs **automatically every weekday morning at 7:45 AM**. It queries your CRM, calendar, and quota data, then sends **each sales rep a personalized Slack message** (or email) summarizing exactly what they need to know before their first call. A separate **manager digest** is sent to the team lead with an aggregated pipeline health view.

The digest includes:
- Deals closing this week (by probability)
- Deals not touched in 5+ days ("at-risk" list)
- Today's scheduled meetings
- Quota attainment progress (% to goal)
- One highlighted "deal to focus on today" (highest-score open deal)

### العربية
قم ببناء سير عمل n8n يعمل **تلقائياً كل يوم عمل في الساعة 7:45 صباحاً**. يستعلم عن نظام CRM والتقويم وبيانات الحصة، ثم يرسل **لكل مندوب مبيعات رسالة Slack شخصية** (أو بريداً إلكترونياً) تلخص ما يحتاج معرفته قبل أول مكالمة له. يُرسل أيضاً **ملخص للمدير** يتضمن نظرة إجمالية على صحة خط أنابيب الفريق.

يتضمن الملخص:
- الصفقات التي ستُغلق هذا الأسبوع (مرتبة حسب الاحتمالية)
- الصفقات التي لم تُلمس منذ 5+ أيام (قائمة "الصفقات المعرضة للخطر")
- الاجتماعات المجدولة اليوم
- تقدم تحقيق الحصة (% نحو الهدف)
- صفقة واحدة مميزة "للتركيز عليها اليوم" (أعلى صفقة مفتوحة في النقاط)

---

## Workflow Architecture | هيكل سير العمل

```
[Schedule Trigger: 7:45 AM Mon–Fri]
          ↓
[Fetch All Active Reps List]
          ↓
[Loop Over Reps]
          ↓
    ┌─────────────────────────────────┐
    │  For each rep, fetch in parallel:│
    │  ├─ [CRM: Open Deals]           │
    │  ├─ [CRM: Quota Progress]       │
    │  └─ [Calendar: Today's Events]  │
    └────────────┬────────────────────┘
                 ↓
    [Compute Digest Logic (Code Node)]
         ├─ Deals closing this week
         ├─ At-risk deals (>5 days no activity)
         ├─ Deal of the day (highest score)
         └─ Quota % calculation
                 ↓
    [Format Slack Message (Set Node)]
                 ↓
    [Send Slack DM to Rep]
                 ↓
[Aggregate All Reps → Manager Digest]
                 ↓
[Send Manager Summary to #sales-leads]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Schedule Trigger

**English:** Use the **Schedule** trigger node configured as follows:
- **Trigger interval:** Cron expression
- **Cron value:** `45 7 * * 1-5`  (7:45 AM, Monday through Friday)
- Timezone: Set to your team's local timezone (e.g., `Asia/Riyadh` for KSA, `Europe/London` for UK)

**العربية:** استخدم عقدة **Schedule** بإعدادات التالية:
- **قيمة Cron:** `45 7 * * 1-5` (الساعة 7:45 صباحاً من الاثنين إلى الجمعة)
- المنطقة الزمنية: عيّنها لمنطقة فريقك (مثل `Asia/Riyadh` للسعودية)

**Tip / نصيحة:** For teams spread across time zones, run the workflow multiple times with different cron schedules, filtered by `rep_timezone` field in your CRM.

---

### Node 2 — Fetch Active Reps List

**English:** Pull the list of sales reps from your CRM or a Google Sheet that serves as your "source of truth" for team members. Using **Google Sheets** as an example:

- Node: **Google Sheets**
- Operation: `Read Rows`
- Spreadsheet: `Sales Team Config`
- Sheet: `Reps`
- Expected columns:

| rep_id | rep_name | rep_email | slack_user_id | crm_owner_id | monthly_quota | timezone |
|---|---|---|---|---|---|---|
| 1 | Ahmed Al-Farsi | ahmed@co.com | U04XXXXX | hs-001 | 50000 | Asia/Riyadh |
| 2 | Sara Mitchell | sara@co.com | U04YYYYY | hs-002 | 40000 | Europe/London |

**العربية:** اسحب قائمة المندوبين من CRM أو Google Sheets. استخدام Google Sheets كمصدر إعداد يتيح لك تعديل الفريق والحصص بدون لمس سير العمل. أضف حقل `slack_user_id` لكل مندوب — ستحتاجه لإرسال الرسائل المباشرة.

---

### Node 3 — Loop Over Reps (SplitInBatches Node)

**English:** Use the **Loop Over Items** node (formerly `SplitInBatches`) to process one rep at a time:
- **Batch Size:** `1`
- Connect the output back through the processing nodes, then reconnect the loop to continue to the next rep.

**العربية:** استخدم عقدة **Loop Over Items** لمعالجة كل مندوب على حدة. ضع حجم الدفعة `1` حتى يُعالَج كل مندوب بشكل مستقل مع بياناته الخاصة.

---

### Node 4 — Fetch Open Deals from CRM

**English:** For each rep, query their open deals. Example using **HubSpot** (HTTP Request to HubSpot API):

- Node: **HTTP Request**
- Method: `POST`
- URL: `https://api.hubapi.com/crm/v3/objects/deals/search`
- Auth: Bearer `{{ $credentials.hubspotApiKey }}`
- Body:
```json
{
  "filterGroups": [
    {
      "filters": [
        { "propertyName": "hubspot_owner_id", "operator": "EQ", "value": "{{ $json.crm_owner_id }}" },
        { "propertyName": "dealstage", "operator": "NOT_IN", "values": ["closedwon", "closedlost"] }
      ]
    }
  ],
  "properties": ["dealname", "amount", "dealstage", "closedate", "hs_last_logged_call_date", "hs_lastactivitydate", "hs_deal_stage_probability"],
  "limit": 50,
  "sorts": [{ "propertyName": "amount", "direction": "DESCENDING" }]
}
```

**For Pipedrive** — use the **Pipedrive** node:
- Resource: `Deal`
- Operation: `Get All`
- Filters: `owner_id = {{ $json.crm_owner_id }}`, `status = open`

**العربية:** لكل مندوب، استعلم عن صفقاته المفتوحة في نظام CRM. في HubSpot، استخدم Search API مع تصفية على `hubspot_owner_id`. احرص على جلب حقل `hs_lastactivitydate` — ستستخدمه لتحديد الصفقات التي لم تُلمس مؤخراً.

---

### Node 5 — Fetch Today's Calendar Events

**English:** Pull today's meetings from Google Calendar:

- Node: **Google Calendar**
- Operation: `Get All`
- Calendar: `Primary`
- Filters:
  - `timeMin`: `{{ new Date().toISOString().split('T')[0] }}T00:00:00Z`
  - `timeMax`: `{{ new Date().toISOString().split('T')[0] }}T23:59:59Z`
- Only return events where attendees includes the rep's email

**العربية:** اسحب اجتماعات اليوم من Google Calendar. استخدم `timeMin` و `timeMax` لتصفية أحداث اليوم الحالي فقط. إذا كان فريقك يستخدم Outlook، استبدل عقدة Google Calendar بـ **Microsoft Outlook** Node مع نفس منطق التصفية.

---

### Node 6 — Digest Computation (Code Node)

**English:** This is where the intelligence lives. Use a **Code** node to process the raw CRM and calendar data into a structured digest:

```javascript
const rep = $('Loop Over Items').first().json;
const deals = $('Fetch Open Deals').all().map(d => d.json);
const events = $('Fetch Calendar Events').all().map(e => e.json);

const today = new Date();
const endOfWeek = new Date(today);
endOfWeek.setDate(today.getDate() + (5 - today.getDay())); // Friday

const fiveDaysAgo = new Date(today);
fiveDaysAgo.setDate(today.getDate() - 5);

// Deals closing this week
const closingThisWeek = deals.filter(d => {
  const closeDate = new Date(d.properties.closedate);
  return closeDate >= today && closeDate <= endOfWeek;
}).sort((a, b) => 
  (b.properties.hs_deal_stage_probability || 0) - (a.properties.hs_deal_stage_probability || 0)
);

// At-risk deals: no activity in 5+ days
const atRisk = deals.filter(d => {
  const lastActivity = new Date(d.properties.hs_lastactivitydate || d.properties.hs_last_logged_call_date || 0);
  return lastActivity < fiveDaysAgo;
});

// Deal of the day: highest value with >40% probability
const dealOfDay = deals
  .filter(d => (d.properties.hs_deal_stage_probability || 0) >= 40)
  .sort((a, b) => parseFloat(b.properties.amount || 0) - parseFloat(a.properties.amount || 0))[0];

// Total pipeline value
const pipelineValue = deals.reduce((sum, d) => sum + parseFloat(d.properties.amount || 0), 0);

// Quota attainment — pulled from a separate quota_closed field or Google Sheet
// For now, simulate from rep config
const quotaProgress = rep.quota_closed_mtd || 0;
const quotaTarget = parseFloat(rep.monthly_quota || 1);
const quotaPct = Math.round((quotaProgress / quotaTarget) * 100);

// Format today's meetings
const meetings = events.map(e => ({
  title: e.summary,
  time: new Date(e.start.dateTime || e.start.date).toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit' })
}));

return [{
  json: {
    rep_name: rep.rep_name,
    slack_user_id: rep.slack_user_id,
    closing_this_week: closingThisWeek,
    at_risk_deals: atRisk,
    deal_of_day: dealOfDay || null,
    pipeline_value: pipelineValue,
    meetings_today: meetings,
    quota_pct: quotaPct,
    quota_target: quotaTarget,
    quota_closed: quotaProgress
  }
}];
```

**العربية:** عقدة **Code** هي مركز الذكاء في سير العمل. تحسب:
- الصفقات التي ستُغلق هذا الأسبوع (مرتبة بالاحتمالية)
- الصفقات المعرضة للخطر (لا نشاط منذ 5+ أيام)
- صفقة اليوم (أعلى قيمة مع احتمالية >40%)
- إجمالي قيمة خط الأنابيب
- نسبة تحقيق الحصة الشهرية

---

### Node 7 — Format Slack Message (Set Node)

**English:** Build the Slack message using Block Kit for rich formatting:

- Node: **Set**
- Set field `slack_blocks` to:

```javascript
// In expression mode:
const d = $json;
const closingList = d.closing_this_week.length > 0
  ? d.closing_this_week.slice(0, 3).map(deal =>
      `• *${deal.properties.dealname}* — $${Number(deal.properties.amount).toLocaleString()} (${deal.properties.hs_deal_stage_probability}% prob) — closes ${new Date(deal.properties.closedate).toLocaleDateString('en-US', {month:'short', day:'numeric'})}`
    ).join('\n')
  : '_No deals closing this week_';

const atRiskList = d.at_risk_deals.length > 0
  ? d.at_risk_deals.slice(0, 3).map(deal =>
      `• *${deal.properties.dealname}* — $${Number(deal.properties.amount).toLocaleString()} — last touch: ${new Date(deal.properties.hs_lastactivitydate).toLocaleDateString()}`
    ).join('\n')
  : '_All deals have recent activity ✓_';

const meetingList = d.meetings_today.length > 0
  ? d.meetings_today.map(m => `• ${m.time} — ${m.title}`).join('\n')
  : '_No meetings scheduled today_';

const quotaBar = '█'.repeat(Math.floor(d.quota_pct / 10)) + '░'.repeat(10 - Math.floor(d.quota_pct / 10));
const quotaEmoji = d.quota_pct >= 100 ? '🏆' : d.quota_pct >= 70 ? '🔥' : d.quota_pct >= 40 ? '📈' : '⚠️';

return `Good morning, ${d.rep_name}! Here's your sales briefing ☀️

*📅 Today's Meetings*
${meetingList}

*🎯 Closing This Week*
${closingList}

*⚠️ At-Risk Deals (No Activity 5+ Days)*
${atRiskList}

*💡 Deal of the Day*
${d.deal_of_day ? `Focus on: *${d.deal_of_day.properties.dealname}* — $${Number(d.deal_of_day.properties.amount).toLocaleString()}` : '_No highlighted deal_'}

*📊 Monthly Quota*
${quotaEmoji} ${d.quota_pct}% to goal
\`${quotaBar}\` $${Number(d.quota_closed).toLocaleString()} / $${Number(d.quota_target).toLocaleString()}

_Pipeline value: $${Number(d.pipeline_value).toLocaleString()}_`;
```

**العربية:** استخدم عقدة **Set** لبناء نص رسالة Slack. الرسالة تتضمن مقياس تقدم الحصة بتنسيق بصري (أشرطة `█`), وقائمة الاجتماعات، والصفقات المخاطرة، وصفقة اليوم. الإيموجي يُستخدم بذكاء: 🏆 إذا حقق الهدف، 🔥 إذا كان في المسار، ⚠️ إذا كان متأخراً.

---

### Node 8 — Send Slack DM to Rep

**English:**
- Node: **Slack**
- Operation: `Send Message`
- Send to: `{{ $json.slack_user_id }}` (use the Slack User ID, not @handle, to guarantee DM delivery)
- Message: `{{ $json.formatted_message }}`
- **Post as Bot:** Yes — name it "Sales Coach" or "Pipeline Bot"

**العربية:** أرسل رسالة Slack مباشرة للمندوب باستخدام `slack_user_id` وليس اسم المستخدم. استخدام الـ ID يضمن وصول الرسالة حتى لو غيّر المندوب اسم مستخدمه. سمّ البوت "مساعد المبيعات" أو "محلل خط الأنابيب" لإضفاء طابع احترافي.

---

### Node 9 — Aggregate for Manager Digest (Merge / Code Node)

**English:** After the loop completes, collect all reps' digest data using a **Code** node outside the loop:

```javascript
// This runs once after all reps are processed
const allRepsData = $input.all().map(item => item.json);

const totalPipeline = allRepsData.reduce((s, r) => s + r.pipeline_value, 0);
const totalAtRisk = allRepsData.reduce((s, r) => s + r.at_risk_deals.length, 0);

const repSummaries = allRepsData.map(r => {
  const quotaEmoji = r.quota_pct >= 100 ? '✅' : r.quota_pct >= 70 ? '🟡' : '🔴';
  return `${quotaEmoji} *${r.rep_name}* — ${r.quota_pct}% to quota | ${r.at_risk_deals.length} at-risk deals | $${Number(r.pipeline_value).toLocaleString()} pipeline`;
}).join('\n');

return [{
  json: {
    manager_message: `📋 *Daily Sales Team Briefing — ${new Date().toLocaleDateString('en-US', {weekday:'long', month:'long', day:'numeric'})}*\n\n${repSummaries}\n\n*Team Pipeline Total:* $${Number(totalPipeline).toLocaleString()}\n*Total At-Risk Deals:* ${totalAtRisk}`,
    total_pipeline: totalPipeline,
    total_at_risk: totalAtRisk
  }
}];
```

**العربية:** بعد انتهاء الحلقة، اجمع بيانات جميع المندوبين في ملخص واحد للمدير. يُظهر الملخص:
- حالة كل مندوب مقابل حصته (✅ 🟡 🔴)
- عدد الصفقات المعرضة للخطر لكل مندوب
- إجمالي قيمة خط أنابيب الفريق

---

### Node 10 — Send Manager Digest to Slack Channel

**English:**
- Node: **Slack**
- Operation: `Send Message`
- Channel: `#sales-leads` (or `#sales-management`)
- Message: `{{ $json.manager_message }}`

Add a conditional: only post if `total_at_risk > 0` or it's a Monday (weekly kickoff), to avoid channel noise on quiet days.

**العربية:** أرسل ملخص المدير إلى قناة `#قيادة-المبيعات` على Slack. أضف شرطاً: أرسل الملخص فقط إذا كان هناك صفقات معرضة للخطر، أو إذا كان اليوم الاثنين (بداية الأسبوع). هذا يمنع إرهاق القناة برسائل متكررة في الأيام الهادئة.

---

## Full Workflow Node List | قائمة عقد سير العمل الكاملة

```json
{
  "name": "Daily Sales Digest",
  "nodes": [
    { "name": "Schedule Trigger",         "type": "n8n-nodes-base.scheduleTrigger",
      "cron": "45 7 * * 1-5" },
    { "name": "Fetch Reps from Sheet",    "type": "n8n-nodes-base.googleSheets" },
    { "name": "Loop Over Reps",           "type": "n8n-nodes-base.splitInBatches",
      "batchSize": 1 },
    { "name": "Fetch Open Deals (CRM)",   "type": "n8n-nodes-base.httpRequest" },
    { "name": "Fetch Calendar Events",    "type": "n8n-nodes-base.googleCalendar" },
    { "name": "Compute Digest Logic",     "type": "n8n-nodes-base.code" },
    { "name": "Format Slack Message",     "type": "n8n-nodes-base.set" },
    { "name": "Send Slack DM to Rep",     "type": "n8n-nodes-base.slack" },
    { "name": "Collect All Rep Data",     "type": "n8n-nodes-base.code" },
    { "name": "Build Manager Digest",     "type": "n8n-nodes-base.code" },
    { "name": "Post Manager Summary",     "type": "n8n-nodes-base.slack" }
  ]
}
```

---

## Advanced Enhancements | تحسينات متقدمة

### English

**1. AI-Powered Deal Coaching Tip**  
Add an **AI Agent** or **OpenAI** node after the digest computation. Feed it the rep's top at-risk deal and ask it to generate a one-sentence action recommendation:
```
Given this deal: [deal name, stage, last activity, prospect industry],
suggest ONE specific action the rep should take today to advance it.
Keep it under 15 words.
```
Append this tip to the rep's Slack message as *🤖 AI Tip of the Day*.

**2. Weekly Win/Loss Flash**  
Every Monday, add a branch that also fetches deals closed in the last 7 days (won + lost) and includes a "Last Week's Scorecard" section in the digest.

**3. Rep-Specific Quiet Hours**  
Before sending, check the rep's `timezone` field. If it's before 7 AM or after 8 PM in their local time, delay the message using n8n's **Wait** node.

**4. Email Fallback**  
If a rep's `slack_user_id` is blank, route through an **IF** node and send via **Gmail** / **Outlook** instead.

**5. Drill-Down Button in Slack**  
Use Slack's interactive blocks with a button that triggers a secondary n8n webhook, returning a full deal table for the rep — without them ever leaving Slack.

### العربية

**1. نصيحة مدعومة بالذكاء الاصطناعي**  
أضف عقدة **OpenAI** بعد حساب الملخص. أعطها بيانات أكثر صفقة مخاطرة واطلب منها توليد نصيحة عمل واحدة بـ 15 كلمة أو أقل. أضف هذه النصيحة لرسالة Slack كـ *🤖 نصيحة الذكاء الاصطناعي اليوم*.

**2. ملخص نهاية الأسبوع (الاثنين)**  
كل اثنين، أضف فرعاً إضافياً يجلب الصفقات المغلقة (ربحاً وخسارة) خلال الأسبوع الماضي ويضيف قسم "نتائج الأسبوع الماضي" للملخص.

**3. احترام أوقات المندوب**  
قبل الإرسال، تحقق من `timezone` للمندوب. إذا كانت الساعة قبل السابعة صباحاً أو بعد الثامنة مساءً بتوقيته المحلي، أخّر الرسالة باستخدام عقدة **Wait**.

**4. بديل البريد الإلكتروني**  
إذا كان `slack_user_id` للمندوب فارغاً، أرسل الملخص عبر **Gmail** أو **Outlook** بدلاً من Slack.

**5. زر التعمق في Slack**  
استخدم Slack Interactive Blocks مع زر يُطلق webhook ثانوياً في n8n، يُرجع جدول الصفقات الكاملة للمندوب — دون مغادرة Slack.

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Don't run on weekends:** The cron `45 7 * * 1-5` handles this natively. Double-check that your n8n server timezone matches your team's timezone.
2. **Use a real Slack Bot Token (not webhook URL):** Bot tokens support sending DMs. Incoming webhooks only post to specific channels. Use the `xoxb-` token type.
3. **Cache quota data:** If your quota source (e.g., Salesforce Opportunities report) is slow, run a separate nightly workflow that writes quota numbers to a Google Sheet, then read from that Sheet in the morning digest. Avoids 6AM API timeouts.
4. **Respect data volume:** Limit CRM queries to `50` open deals per rep. If a rep has 200+ open deals, the digest becomes noise. Include a "you have 200 open deals — please clean up" warning instead.
5. **Add a snooze mechanism:** Let reps DM the bot `snooze 3d` to pause their digest for 3 days (e.g., when traveling). Use a Google Sheet to store snooze states and filter them at the start of the loop.
6. **Test with a single rep first:** Before going live, set the reps sheet to contain only your test account. Run the workflow manually and verify every section looks right.
7. **Monitor latency:** With 10+ reps, the loop can take a few minutes. Use n8n's execution logs to spot bottlenecks — usually the CRM API call. Add a 1-second wait between iterations if you're hitting rate limits.

### العربية

1. **لا تُشغّل الأسبوع:** الـ cron `45 7 * * 1-5` يتولى ذلك تلقائياً. تأكد أن المنطقة الزمنية لخادم n8n تطابق منطقة فريقك.
2. **استخدم Slack Bot Token الحقيقي:** Bot tokens تدعم إرسال الرسائل المباشرة. Incoming webhooks تعمل فقط مع القنوات. استخدم النوع `xoxb-`.
3. **خزّن بيانات الحصة:** إذا كان مصدر بيانات الحصة بطيئاً، شغّل سير عمل منفصلاً ليلاً يكتب أرقام الحصة في Google Sheet، ثم اقرأ منه في ملخص الصباح.
4. **احترم حجم البيانات:** قيّد استعلامات CRM بـ 50 صفقة مفتوحة لكل مندوب. إذا كان لديه 200+ صفقة، سيُصبح الملخص ضجيجاً لا فائدة منه. أضف رسالة تنبيه لتنظيف خط الأنابيب بدلاً من ذلك.
5. **أضف آلية التأجيل:** دع المندوبين يرسلون للبوت `snooze 3d` لتأجيل ملخصهم لثلاثة أيام. خزّن حالات التأجيل في Google Sheet وافحصها في بداية الحلقة.
6. **اختبر بمندوب واحد أولاً:** قبل الإطلاق، ضع في جدول المندوبين حسابك التجريبي فقط. شغّل سير العمل يدوياً وتحقق من كل قسم.
7. **راقب وقت التنفيذ:** مع 10+ مندوبين، قد تستغرق الحلقة بضع دقائق. استخدم سجلات التنفيذ في n8n لتحديد الاختناقات — عادةً طلبات CRM API. أضف انتظاراً لمدة ثانية بين كل تكرار لتجنب تجاوز حدود المعدل.

---

## Expected Results | النتائج المتوقعة

| Metric | Before Automation | After Automation |
|---|---|---|
| Morning orientation time | 20–30 min/rep/day | < 60 seconds |
| At-risk deals caught weekly | ~30% (spotted by accident) | 100% (systematic alert) |
| Manager visibility on pipeline | Requires manual report | Instant daily summary |
| Rep follow-up on cold deals | ~50% (memory-based) | ~85%+ (prompted by digest) |
| Team quota awareness | Low (checked monthly) | High (daily reinforcement) |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Deal Stage Change Alerts** — Slack notification triggered when a deal moves forward or backward in pipeline stages
- **Automated Follow-up Email Sequences** — Triggered when a deal sits in a stage for too long
- **Win/Loss Analysis Automation** — Auto-collect deal data on close, summarize patterns monthly using AI
- **Meeting Prep Briefing** — 30 minutes before each sales call, send the rep a quick brief about the prospect from LinkedIn, CRM history, and recent news

---

*Built with n8n | Last updated: 2026-05-05*
