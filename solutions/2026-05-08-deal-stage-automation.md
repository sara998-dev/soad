# Deal Stage Change Automation with n8n
# أتمتة تغييرات مراحل الصفقات باستخدام n8n

**Date:** 2026-05-08  
**Category:** Pipeline Management | إدارة خط الأنابيب  
**Difficulty:** Intermediate–Advanced | متوسط إلى متقدم

---

## The Problem | المشكلة

### English
Every time a deal moves from one stage to another — from "Qualified" to "Proposal Sent", from "Negotiation" to "Closed Won" — a flurry of things should happen: the rep gets reminded to follow up, the manager gets notified, a welcome email goes to the customer, a task is created for onboarding, and the deal is logged for forecasting. In practice, none of this happens consistently. Reps forget, managers miss deals, customers get silence after signing, and the revenue data in reports is always stale.

### العربية
في كل مرة تنتقل صفقة من مرحلة إلى أخرى — من "مؤهلة" إلى "تم إرسال العرض"، أو من "تفاوض" إلى "صفقة رابحة" — يجب أن تحدث سلسلة من الإجراءات: يحصل المندوب على تذكير بالمتابعة، ويُخطر المدير، ويُرسل بريد ترحيبي للعميل، وتُنشأ مهمة لعملية الإعداد، وتُسجَّل الصفقة للتنبؤ بالإيرادات. في الواقع، لا شيء من هذا يحدث بشكل منتظم. ينسى المندوبون، يفوت المديرين الصفقات، يصمت العملاء بعد التوقيع، وبيانات الإيرادات في التقارير دائماً قديمة.

---

## The Solution | الحل

### English
Build an n8n workflow that **listens for deal stage changes in your CRM** and fires a tailored set of actions for each stage transition. Every stage change becomes a reliable, repeatable process:

- **Proposal Sent** → Send a templated proposal email + schedule follow-up reminder
- **Negotiation** → Alert manager in Slack + log discount approval request
- **Closed Won** → Send customer welcome email + create onboarding tasks + update revenue sheet
- **Closed Lost** → Log loss reason + trigger re-engagement campaign in 90 days + notify manager

### العربية
قم ببناء سير عمل n8n يـ**يستمع لتغييرات مراحل الصفقات في نظام CRM** ويُطلق مجموعة من الإجراءات المخصصة لكل انتقال بين المراحل. كل تغيير في المرحلة يصبح عملية موثوقة وقابلة للتكرار:

- **تم إرسال العرض** ← إرسال بريد إلكتروني للعرض + جدولة تذكير بالمتابعة
- **تفاوض** ← تنبيه المدير على Slack + تسجيل طلب موافقة على الخصم
- **صفقة رابحة** ← إرسال بريد ترحيبي للعميل + إنشاء مهام الإعداد + تحديث ورقة الإيرادات
- **صفقة خاسرة** ← تسجيل سبب الخسارة + إطلاق حملة إعادة تفاعل بعد 90 يوماً + إخطار المدير

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Trigger: Deal Updated]
          │
          ▼
[Filter: Stage Actually Changed?]
          │
          ▼
[Switch: Which Stage?]
     │         │         │          │
     ▼         ▼         ▼          ▼
[Proposal] [Negotiation] [Won]   [Lost]
     │         │         │          │
     ▼         ▼         ▼          ▼
[Stage-      [Slack   [Customer  [Loss
 specific     Alert +  Email +    Reason
 Actions]     Log]     Onboard]   Log +
                                  Re-eng]
     │         │         │          │
     └────────┬┘─────────┘──────────┘
              ▼
     [Merge All Branches]
              ▼
     [Update Deal in CRM: Last Action Timestamp]
              ▼
     [Append to Revenue Tracker Sheet]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — CRM Trigger

**English:** Configure the trigger based on your CRM:

| CRM | Trigger Node | Event |
|---|---|---|
| HubSpot | **HubSpot Trigger** | `deal.propertyChange` (property: `dealstage`) |
| Pipedrive | **Pipedrive Trigger** | `deal.updated` |
| Salesforce | **Salesforce Trigger** | `Opportunity: Updated` |
| Any CRM | **Webhook** | Set up a webhook in CRM on deal update |

For HubSpot, the trigger payload includes `properties.dealstage.value` (new stage) and `properties.dealstage.previousValue` (old stage).

**العربية:** اختر المحفز المناسب لنظام CRM لديك. في HubSpot، استخدم **HubSpot Trigger** مع حدث `deal.propertyChange` وحدد الخاصية `dealstage`. البيانات الواردة ستتضمن قيمة المرحلة الجديدة والسابقة.

---

### Node 2 — Filter: Did the Stage Actually Change?

**English:** Sometimes CRM updates fire even when only other fields changed. Add an **IF** node to confirm the stage genuinely changed before doing anything:

```
Condition:
{{ $json.properties.dealstage.value }} is NOT equal to
{{ $json.properties.dealstage.previousValue }}
```

- **True** → Continue to Switch
- **False** → Stop (no-op)

**العربية:** أنظمة CRM كثيراً ما تُرسل حدث التحديث حتى عند تغيير حقول أخرى غير المرحلة. عقدة **IF** هنا تتأكد أن المرحلة تغيرت فعلاً قبل تشغيل أي إجراء، مما يمنع التنبيهات الزائفة والمهام غير الضرورية.

---

### Node 3 — Normalize & Enrich Deal Data (Set Node)

**English:** Extract a clean, consistent set of fields from the CRM payload for use downstream:

```json
{
  "deal_id":          "{{ $json.objectId }}",
  "deal_name":        "{{ $json.properties.dealname.value }}",
  "deal_amount":      "{{ $json.properties.amount.value ?? 0 }}",
  "contact_email":    "{{ $json.properties.email.value }}",
  "contact_name":     "{{ $json.properties.firstname.value + ' ' + $json.properties.lastname.value }}",
  "company_name":     "{{ $json.properties.company.value }}",
  "assigned_rep":     "{{ $json.properties.hubspot_owner_id.value }}",
  "new_stage":        "{{ $json.properties.dealstage.value }}",
  "previous_stage":   "{{ $json.properties.dealstage.previousValue }}",
  "close_date":       "{{ $json.properties.closedate.value }}",
  "pipeline":         "{{ $json.properties.pipeline.value }}"
}
```

**العربية:** استخدم عقدة **Set** لتوحيد البيانات. مهما كان مصدر الحدث أو بنية البيانات في CRM، ستعمل العقد التالية مع حقول نظيفة وموحدة دائماً.

---

### Node 4 — Switch: Route by New Stage

**English:** Use a **Switch** node to branch based on `{{ $json.new_stage }}`. Configure exact string matches for each stage ID (check your CRM's stage IDs in settings):

| Output | Condition | Stage Label |
|---|---|---|
| 0 | `new_stage === 'appointmentscheduled'` | Qualified / Meeting Booked |
| 1 | `new_stage === 'presentationscheduled'` | Proposal Sent |
| 2 | `new_stage === 'decisionmakerboughtin'` | Negotiation |
| 3 | `new_stage === 'closedwon'` | Closed Won |
| 4 | `new_stage === 'closedlost'` | Closed Lost |

> **Tip:** In HubSpot, find your exact stage IDs under Settings → Sales → Deals → Pipeline. They are internal keys, not the display labels.

**العربية:** عقدة **Switch** تُوجّه سير العمل بناءً على المرحلة الجديدة للصفقة. تأكد من استخدام المعرّفات الداخلية للمراحل (IDs) وليس الأسماء المعروضة، لأن الأسماء قد تتغير بينما المعرّفات ثابتة.

---

### Node 5A — Branch: Proposal Sent

**English:** When a deal enters "Proposal Sent" stage, do three things:

**Step 1 — Send Proposal Confirmation Email (Gmail / SMTP node):**
```
To:      {{ $json.contact_email }}
Subject: Your proposal from {{ $json.company_name }} — {{ $json.deal_name }}
Body:
Hi {{ $json.contact_name }},

Thank you for your time. As discussed, I've attached our proposal for {{ $json.deal_name }}.

The proposal covers:
• [Key deliverable 1]
• [Key deliverable 2]
• Investment: {{ $json.deal_amount | currency }}

I'll follow up on [DATE+3 days]. In the meantime, feel free to reach out anytime.

Best,
[Rep Name]
```

**Step 2 — Create Follow-up Task in CRM (HubSpot / Pipedrive node):**
- Task type: `CALL`
- Due date: `{{ new Date(Date.now() + 3 * 86400000).toISOString() }}` (3 days from now)
- Subject: `Follow up on proposal — {{ $json.deal_name }}`
- Associated deal: `{{ $json.deal_id }}`

**Step 3 — Slack DM to Rep:**
```
📄 Proposal sent for *{{ $json.deal_name }}* ({{ $json.company_name }})
💰 Deal value: {{ $json.deal_amount }}
📅 Follow-up task created for 3 days from now.
👉 <https://app.hubspot.com/deals/{{ $json.deal_id }}|View Deal>
```

**العربية:** عند الوصول لمرحلة "تم إرسال العرض":
1. أرسل بريداً إلكترونياً للعميل يؤكد إرسال العرض مع التفاصيل الرئيسية
2. أنشئ مهمة متابعة في CRM بعد 3 أيام تلقائياً
3. أرسل رسالة على Slack للمندوب لتأكيد الإجراء وإبقائه على اطلاع

---

### Node 5B — Branch: Negotiation

**English:** When a deal enters "Negotiation", the deal likely involves discount discussions or exec involvement. Trigger:

**Step 1 — Slack Alert to Sales Manager (channel: `#deals-in-negotiation`):**
```
🔴 NEGOTIATION ALERT

Deal *{{ $json.deal_name }}* has entered Negotiation stage.

• Company: {{ $json.company_name }}
• Amount: {{ $json.deal_amount }}
• Rep: {{ $json.assigned_rep }}
• Close Date: {{ $json.close_date }}

This deal may need discount approval or executive involvement.
👉 <https://app.hubspot.com/deals/{{ $json.deal_id }}|Review Deal>
```

**Step 2 — Log to "Deals in Negotiation" Google Sheet:**

| Column | Value |
|---|---|
| Date Entered Negotiation | `{{ new Date().toISOString() }}` |
| Deal Name | `{{ $json.deal_name }}` |
| Company | `{{ $json.company_name }}` |
| Amount | `{{ $json.deal_amount }}` |
| Rep | `{{ $json.assigned_rep }}` |
| Close Date | `{{ $json.close_date }}` |
| Status | `Active` |

**Step 3 — Create Manager Approval Task:**
- Assign to: Sales Manager
- Subject: `Review & approve discount for {{ $json.deal_name }}`
- Due: `{{ new Date(Date.now() + 86400000).toISOString() }}` (1 day)

**العربية:** عند دخول الصفقة مرحلة التفاوض:
1. أرسل تنبيهاً فورياً للمدير على Slack في القناة المخصصة للصفقات الكبيرة
2. سجّل الصفقة في Google Sheet للمتابعة اليدوية من المدير
3. أنشئ مهمة للمدير للمراجعة والموافقة على أي خصم مقترح خلال يوم

---

### Node 5C — Branch: Closed Won 🎉

**English:** The most important trigger. When a deal is marked Closed Won:

**Step 1 — Send Customer Welcome Email:**
```
Subject: Welcome to [Company Name], {{ $json.contact_name }}!
Body:
Hi {{ $json.contact_name }},

We're thrilled to welcome {{ $json.company_name }} to the [Company] family! 🎉

Here's what happens next:
1. Our onboarding team will contact you within 24 hours
2. You'll receive your account setup details by email
3. Your dedicated success manager is [Name] at [email]

We can't wait to help you achieve [key outcome].

Warmly,
[CEO/Founder Name]
[Company Name]
```

**Step 2 — Create Onboarding Tasks in Project Tool (via HTTP Request to Asana / ClickUp / Notion API):**
```json
{
  "tasks": [
    { "name": "Send welcome kit to {{ contact_name }}", "due": "+1 day" },
    { "name": "Schedule kickoff call with {{ company_name }}", "due": "+2 days" },
    { "name": "Provision account access", "due": "+1 day" },
    { "name": "30-day check-in call", "due": "+30 days" },
    { "name": "90-day success review", "due": "+90 days" }
  ]
}
```

**Step 3 — Post to `#wins` Slack Channel:**
```
🏆 CLOSED WON! 🏆

*{{ $json.deal_name }}* — {{ $json.company_name }}
💰 *{{ $json.deal_amount }}*
🙌 Rep: {{ $json.assigned_rep }}
📅 Closed: {{ new Date().toLocaleDateString() }}

Let's celebrate! 🎉
```

**Step 4 — Update Revenue Tracker Sheet:**

| Column | Value |
|---|---|
| Close Date | `{{ new Date().toISOString() }}` |
| Deal Name | `{{ $json.deal_name }}` |
| Company | `{{ $json.company_name }}` |
| Amount | `{{ $json.deal_amount }}` |
| Rep | `{{ $json.assigned_rep }}` |
| Pipeline | `{{ $json.pipeline }}` |
| Previous Stage | `{{ $json.previous_stage }}` |
| Quarter | (formula in sheet: `=ROUNDUP(MONTH(A2)/3,0)`) |

**العربية:** عند إغلاق الصفقة بشكل رابح:
1. أرسل بريداً ترحيبياً للعميل فوراً من اسم المؤسس أو المدير التنفيذي
2. أنشئ مهام الإعداد تلقائياً في أداة إدارة المشاريع (Asana أو ClickUp)
3. احتفل بنشر الفوز في قناة `#wins` على Slack لرفع معنويات الفريق
4. سجّل الإيراد في ورقة التتبع الشهرية للتوقعات المالية

---

### Node 5D — Branch: Closed Lost

**English:** Losing a deal is data. Automate the process to capture why and plan the recovery:

**Step 1 — Log Loss Reason to "Lost Deals" Sheet:**
The CRM should have a "Loss Reason" field — make it required before allowing Closed Lost. Log it:

| Column | Value |
|---|---|
| Date Lost | `{{ new Date().toISOString() }}` |
| Deal Name | `{{ $json.deal_name }}` |
| Company | `{{ $json.company_name }}` |
| Amount | `{{ $json.deal_amount }}` |
| Rep | `{{ $json.assigned_rep }}` |
| Loss Reason | `{{ $json.properties.hs_closed_lost_reason.value }}` |
| Competitor Won | `{{ $json.properties.competitor.value ?? 'Unknown' }}` |
| Previous Stage | `{{ $json.previous_stage }}` |

**Step 2 — Notify Manager via Slack:**
```
😔 Lost Deal: *{{ $json.deal_name }}* ({{ $json.company_name }})
💸 Amount: {{ $json.deal_amount }}
❓ Reason: {{ $json.loss_reason }}
🔁 Re-engagement scheduled for 90 days.
```

**Step 3 — Schedule Re-engagement (Wait Node → Email):**

Use n8n's **Wait** node:
- Wait: `90 days`
- Then send a **re-engagement email** to the contact:

```
Subject: Checking in — things may have changed since we last spoke
Body:
Hi {{ $json.contact_name }},

It's been a few months since we last connected about {{ $json.deal_name }}.

A lot has changed on our end — [new feature / new pricing / case study].

Would it make sense to reconnect for a quick 15-minute call?

[Calendar link]

No pressure either way.

Best,
[Rep Name]
```

**العربية:** عند خسارة صفقة:
1. سجّل سبب الخسارة تلقائياً في ورقة مخصصة لتحليل أنماط الخسارة لاحقاً
2. أخطر المدير فوراً على Slack مع تفاصيل الصفقة والمنافس الذي فاز (إن وجد)
3. استخدم عقدة **Wait** لجدولة بريد إعادة التفاعل بعد 90 يوماً تلقائياً — كثير من الصفقات الخاسرة تعود بعد 3-6 أشهر عندما تتغير ظروف العميل

---

### Node 6 — Merge All Branches

**English:** Connect all 5 branch outputs into a **Merge** node (mode: **Append**). This reunifies the data stream for the final two shared steps.

**العربية:** وحّد كل الفروع في عقدة **Merge** واحدة لتجنب إعادة بناء العقد المشتركة لكل فرع.

---

### Node 7 — Update Deal in CRM: Last Automated Action

**English:** Stamp the deal record so your team knows the automation ran:

- Node: **HubSpot** → `Deal: Update`
- Deal ID: `{{ $json.deal_id }}`
- Properties:
  - `last_automation_action` → `Stage change: {{ $json.previous_stage }} → {{ $json.new_stage }}`
  - `last_automation_run_at` → `{{ new Date().toISOString() }}`

**العربية:** حدّث سجل الصفقة في CRM بختم زمني لآخر إجراء آلي. هذا يساعد المندوبين على معرفة أن الأتمتة عملت، ويسهّل التدقيق لاحقاً.

---

### Node 8 — Append to Master Revenue Tracker (All Transitions)

**English:** Log every stage transition (not just Closed Won) to a master sheet for pipeline velocity reporting:

- Node: **Google Sheets** → `Append Row`
- Sheet: `Pipeline Velocity Log`

| Column | Value |
|---|---|
| Timestamp | `{{ new Date().toISOString() }}` |
| Deal ID | `{{ $json.deal_id }}` |
| Deal Name | `{{ $json.deal_name }}` |
| From Stage | `{{ $json.previous_stage }}` |
| To Stage | `{{ $json.new_stage }}` |
| Amount | `{{ $json.deal_amount }}` |
| Rep | `{{ $json.assigned_rep }}` |
| Company | `{{ $json.company_name }}` |

> **Why this matters:** With this log, you can calculate **average days between stages** and identify bottlenecks. Where does your pipeline stall most? Proposal → Negotiation? Negotiation → Close? This data answers that.

**العربية:** سجّل كل انتقال بين المراحل في سجل رئيسي. هذه البيانات تتيح لك قياس **سرعة خط الأنابيب** — كم يوماً يقضي متوسط الصفقة في كل مرحلة؟ أين تتأخر الصفقات أكثر ما يكون؟ هذا التحليل يكشف أين تحتاج الفريق لتدريب أو موارد إضافية.

---

## Handling the 90-Day Re-engagement Wait | التعامل مع انتظار 90 يوماً

### English
n8n's **Wait** node pauses a workflow execution for a set duration. For 90-day waits:

1. Make sure your n8n instance uses a **persistent database** (PostgreSQL recommended, not SQLite) so paused executions survive restarts.
2. Alternatively, use a **Schedule Trigger** approach: log the re-engagement date to Google Sheets, then run a daily Schedule workflow that queries the sheet for contacts whose re-engagement date is today and sends the email.

**Recommended approach for production:**

```
[Closed Lost Branch]
       │
       ▼
[Google Sheets: Append row]
  - contact_email
  - contact_name
  - deal_name
  - reengagement_date: {{ new Date(Date.now() + 90*86400000).toISOString() }}
  - status: "pending"

[Separate Workflow: Daily 9AM Schedule]
       │
       ▼
[Google Sheets: Read rows where reengagement_date = today AND status = pending]
       │
       ▼
[Send Re-engagement Email]
       │
       ▼
[Google Sheets: Update status to "sent"]
```

### العربية
عقدة **Wait** في n8n تُوقف تنفيذ سير العمل مؤقتاً لمدة محددة. لانتظار 90 يوماً:

1. تأكد أن n8n يستخدم قاعدة بيانات **PostgreSQL** وليس SQLite حتى تصمد التنفيذات الموقوفة عند إعادة تشغيل الخادم.
2. **النهج الموصى به في الإنتاج:** سجّل تاريخ إعادة التفاعل في Google Sheets عند خسارة الصفقة، ثم شغّل سير عمل يومي منفصل كل صباح يقرأ الجدول ويرسل البريد الإلكتروني للجهات التي حان موعدها اليوم. هذا النهج أكثر موثوقية ويمكن التدقيق فيه بسهولة.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Deal Stage Change Automation",
  "nodes": [
    { "name": "HubSpot Deal Trigger",       "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Filter: Stage Changed?",     "type": "n8n-nodes-base.if" },
    { "name": "Normalize Deal Fields",      "type": "n8n-nodes-base.set" },
    { "name": "Switch: Which Stage?",       "type": "n8n-nodes-base.switch" },
    { "name": "Proposal: Send Email",       "type": "n8n-nodes-base.gmail" },
    { "name": "Proposal: Create Task",      "type": "n8n-nodes-base.hubspot" },
    { "name": "Proposal: Slack DM Rep",     "type": "n8n-nodes-base.slack" },
    { "name": "Negotiation: Slack Manager", "type": "n8n-nodes-base.slack" },
    { "name": "Negotiation: Log Sheet",     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Negotiation: Manager Task",  "type": "n8n-nodes-base.hubspot" },
    { "name": "Won: Customer Email",        "type": "n8n-nodes-base.gmail" },
    { "name": "Won: Onboarding Tasks",      "type": "n8n-nodes-base.httpRequest" },
    { "name": "Won: Celebrate in Slack",    "type": "n8n-nodes-base.slack" },
    { "name": "Won: Revenue Sheet",         "type": "n8n-nodes-base.googleSheets" },
    { "name": "Lost: Log Reason",           "type": "n8n-nodes-base.googleSheets" },
    { "name": "Lost: Notify Manager",       "type": "n8n-nodes-base.slack" },
    { "name": "Lost: Schedule Re-eng.",     "type": "n8n-nodes-base.googleSheets" },
    { "name": "Merge All Branches",         "type": "n8n-nodes-base.merge" },
    { "name": "Update Deal: Last Action",   "type": "n8n-nodes-base.hubspot" },
    { "name": "Log Pipeline Velocity",      "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Use Stage IDs, Not Labels:** CRM stage labels can be renamed by users. Always use the internal ID (e.g. `closedwon`) in your Switch conditions — it never changes.

2. **Make Loss Reason Mandatory First:** Before deploying the Closed Lost branch, configure your CRM to require a loss reason field before a deal can be marked lost. Otherwise your loss analysis sheet will be full of blanks.

3. **Idempotency Guard:** CRM webhooks can fire twice for the same event. Add a deduplication check using n8n's **Code** node and `$workflow.staticData` to track recently processed deal IDs (last 5 minutes):
   ```javascript
   const seen = $workflow.staticData.seenDeals || {};
   const key = `${items[0].json.deal_id}_${items[0].json.new_stage}`;
   if (seen[key] && Date.now() - seen[key] < 300000) {
     return []; // Skip duplicate
   }
   seen[key] = Date.now();
   $workflow.staticData.seenDeals = seen;
   return items;
   ```

4. **Test with a Sandbox Pipeline:** Create a "Test Pipeline" in your CRM with the same stages. Use it to fire test deals through the workflow before going live.

5. **Personalize the Won Email:** The customer welcome email is the first thing they receive after paying. Make it personal — send from the CEO's email, not a generic `no-reply@`. Use SMTP with the CEO's Gmail via n8n's **Gmail** or **Email (SMTP)** node.

6. **Velocity Reporting in Looker Studio:** Connect the "Pipeline Velocity Log" Google Sheet to Looker Studio. Build a chart showing average days-per-stage per rep. This becomes your most valuable sales coaching tool.

7. **Multi-pipeline Support:** If you have multiple pipelines (e.g., New Business vs. Renewal), add an **IF** node after the Trigger to split by `{{ $json.pipeline }}` before the stage Switch. Each pipeline can have different automation logic.

8. **Slack Emoji Reactions for Wins:** Use the Slack API's `reactions.add` endpoint via **HTTP Request** to react to previous messages in `#wins` — creates a fun, visible scoreboard effect without flooding the channel.

### العربية

1. **استخدم معرّفات المراحل وليس التسميات:** يمكن للمستخدمين إعادة تسمية مراحل CRM في أي وقت. استخدم المعرّفات الداخلية دائماً في شروط Switch — فهي لا تتغير أبداً.

2. **اجعل حقل سبب الخسارة إلزامياً أولاً:** قبل نشر فرع "صفقة خاسرة"، اضبط CRM ليطلب سبب الخسارة قبل السماح بتغيير المرحلة. وإلا ستكون ورقة تحليل الخسائر فارغة وغير مفيدة.

3. **حماية من التكرار:** أحياناً ترسل أنظمة CRM نفس الحدث مرتين. أضف عقدة **Code** في البداية تتحقق من معرّف الصفقة ومرحلتها الجديدة مقارنةً بالمعالجات الأخيرة خلال آخر 5 دقائق لتجنب تنفيذ الإجراءات مرتين.

4. **اختبر على Pipeline تجريبي:** أنشئ "Pipeline تجريبي" في CRM بنفس المراحل لاختبار سير العمل قبل الانتقال للإنتاج الفعلي.

5. **شخصن بريد الفوز:** البريد الترحيبي للعميل هو أول ما يتلقاه بعد الدفع. أرسله من بريد المؤسس أو المدير التنفيذي شخصياً — هذا يخلق انطباعاً أولاً قوياً جداً.

6. **تقارير سرعة خط الأنابيب في Looker Studio:** ربط جدول "Pipeline Velocity Log" بـ Looker Studio وبناء مخطط يُظهر متوسط الأيام لكل مرحلة لكل مندوب — هذا أقوى أداة لتدريب فريق المبيعات.

7. **دعم خطوط أنابيب متعددة:** إذا كان لديك pipelines متعددة (مثل عملاء جدد مقابل تجديد العقود)، أضف عقدة **IF** بعد المحفز للتوجيه حسب `pipeline` قبل عقدة Switch الرئيسية. لكل pipeline منطق أتمتة مختلف.

---

## Expected Results | النتائج المتوقعة

| Metric | Before Automation | After Automation |
|---|---|---|
| Time to send proposal follow-up email | Often forgotten | Instant (< 30 sec) |
| Customer welcome email after close | 1–3 hours (manual) | < 1 minute |
| Onboarding task creation | Manual, ~30 min | Automatic |
| Manager awareness of deals in negotiation | Day-late Slack updates | Real-time alert |
| Win celebration visibility | Random shoutouts | Automatic `#wins` post |
| Loss reason capture rate | ~40% (people skip it) | 100% (logged from CRM field) |
| Re-engagement outreach | Never happens | 100% automated at 90 days |
| Pipeline velocity insight | Monthly manual report | Real-time Google Sheet |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score inbound leads 1–100 before they enter the pipeline so reps prioritize high-probability deals
- **Automated Follow-up Sequences** — Multi-touch drip email sequence triggered when a deal stalls in a stage for more than X days
- **Quota & Forecast Dashboard** — Auto-update a Google Sheet with each rep's closed amount vs. quota in real time
- **Customer Health Score Alerts** — Post-sale workflow that monitors product usage data and alerts CSMs when health drops

---

*Built with n8n | Last updated: 2026-05-08*
