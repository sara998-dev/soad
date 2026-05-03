# Deal Stage Automation: Trigger Smart Actions as Deals Move Through Your Pipeline
# أتمتة مراحل الصفقة: تشغيل إجراءات ذكية عند انتقال الصفقات عبر مسار المبيعات

**Date:** 2026-05-03
**Category:** Pipeline Management | إدارة مسار المبيعات
**Difficulty:** Intermediate–Advanced | متوسط إلى متقدم

---

## The Problem | المشكلة

### English
Most sales teams track deals in a CRM but treat pipeline stages as passive labels. Moving a deal from "Contacted" to "Demo Scheduled" is just a color change — nothing else happens automatically. In reality, each stage transition should trigger a cascade of actions: confirmation emails to the prospect, internal Slack alerts, task creation for the rep, manager approvals for large deals, and celebration messages when a deal is won.

Without automation, reps forget follow-ups, managers lack real-time visibility, onboarding is delayed after a close, and post-loss feedback is never collected. The pipeline data that should drive the entire revenue operation sits idle.

### العربية
تتتبع معظم فرق المبيعات الصفقات في نظام CRM لكنها تعامل مراحل المسار كتسميات سلبية. نقل صفقة من "تم التواصل" إلى "تم جدولة العرض التوضيحي" مجرد تغيير لون — لا يحدث شيء آخر تلقائياً. في الواقع، كل انتقال بين المراحل يجب أن يطلق سلسلة من الإجراءات: رسائل تأكيد للعملاء المحتملين، تنبيهات Slack داخلية، إنشاء مهام للمندوب، موافقات المدير للصفقات الكبيرة، ورسائل احتفالية عند إغلاق صفقة ناجحة.

بدون الأتمتة، ينسى المندوبون المتابعة، ويفتقر المديرون إلى الرؤية الفورية، يتأخر الإعداد بعد الإغلاق، ولا يُجمع أبداً تعليق ما بعد الخسارة. بيانات المسار التي يجب أن تقود عملية الإيرادات بأكملها تظل خاملة.

---

## The Solution | الحل

### English
Build an n8n workflow that listens for **deal stage changes** in your CRM and fires the right set of actions for each transition automatically. Every stage gets its own branch with tailored logic:

| Stage Transition | Auto-Actions Triggered |
|---|---|
| → Demo Scheduled | Confirmation email + calendar prep + task |
| → Proposal Sent | 3-day follow-up reminder + Slack alert |
| → Negotiation | Manager notification + contract task |
| → Closed Won | Celebrate on Slack + kick off onboarding |
| → Closed Lost | Loss reason form + nurture sequence |

### العربية
ابنِ سير عمل n8n يستمع لـ **تغييرات مرحلة الصفقة** في نظام CRM الخاص بك ويُطلق المجموعة الصحيحة من الإجراءات لكل انتقال تلقائياً. كل مرحلة لها فرعها الخاص مع منطق مخصص:

| انتقال المرحلة | الإجراءات التلقائية المُطلَقة |
|---|---|
| → تم جدولة العرض | رسالة تأكيد + تحضير التقويم + مهمة |
| → تم إرسال الاقتراح | تذكير متابعة بعد 3 أيام + تنبيه Slack |
| → تفاوض | إشعار المدير + مهمة العقد |
| → مغلق رابح | احتفال على Slack + بدء الإعداد |
| → مغلق خاسر | نموذج سبب الخسارة + تسلسل رعاية |

---

## Workflow Architecture | هيكل سير العمل

```
[CRM Stage-Change Trigger]
          │
          ▼
[Get Full Deal + Contact Data]
          │
          ▼
  [Switch: Stage Name]
     │    │    │    │    │
     ▼    ▼    ▼    ▼    ▼
 Demo  Prop  Nego  Won  Lost
  │      │    │     │    │
 [A]    [B]  [C]  [D]  [E]
```

**Branch A — Demo Scheduled:**
`Send Confirmation Email → Create Prep Task → Log`

**Branch B — Proposal Sent:**
`Slack Alert → Schedule 3-Day Wait → Send Follow-Up Email → Log`

**Branch C — Negotiation:**
`Notify Manager (Slack DM) → Create Contract Review Task → Log`

**Branch D — Closed Won:**
`Celebrate #sales Channel → Create Onboarding Project → Send Welcome Email → Log`

**Branch E — Closed Lost:**
`Send Loss Reason Form → Tag for Nurture → Send Loss Alert → Log`

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — CRM Trigger

**English:** Choose the trigger that matches your CRM:

| CRM | Trigger Setup |
|---|---|
| **HubSpot** | HubSpot Trigger → Event: `deal.propertyChange` → Filter property: `dealstage` |
| **Pipedrive** | Pipedrive Trigger → Event: `deal.updated` |
| **Salesforce** | Webhook (via Salesforce Process Builder or Flow calling a POST to your n8n URL) |
| **Close CRM** | Webhook Trigger → Subscribe to `lead.status_changed` in Close settings |
| **Any CRM** | Webhook Trigger — configure CRM to POST on stage change |

**HubSpot-specific config:**
- In HubSpot, go to Settings → Integrations → Private Apps → Webhooks
- Subscribe to `deal.propertyChange` with `propertyName: dealstage`
- Paste your n8n Webhook URL as the target

**العربية:** اختر المحفز المناسب لنظام CRM الخاص بك. في HubSpot، اذهب إلى الإعدادات → التكاملات → التطبيقات الخاصة → Webhooks، واشترك في حدث `deal.propertyChange` مع تحديد `propertyName: dealstage`. الصق رابط Webhook الخاص بـ n8n كهدف للإرسال.

---

### Node 2 — Get Full Deal & Contact Data

**English:** The webhook payload from HubSpot only contains the changed property and deal ID. You need to fetch the full deal (deal name, amount, owner) and the associated contact (name, email, company) before branching.

Add two nodes in sequence:

**2a — Fetch Deal (HubSpot node):**
- Resource: `Deal`
- Operation: `Get`
- Deal ID: `{{ $json.objectId }}`
- Additional fields: `amount`, `dealname`, `closedate`, `hubspot_owner_id`, `dealstage`

**2b — Fetch Contact (HubSpot node):**
- Resource: `Contact`
- Operation: `Get By ID`
- Use the association from the deal's `associations.contacts.results[0].id`

**2c — Set Node (normalize):**
```json
{
  "deal_id":      "{{ $('Fetch Deal').item.json.id }}",
  "deal_name":    "{{ $('Fetch Deal').item.json.properties.dealname }}",
  "deal_amount":  "{{ $('Fetch Deal').item.json.properties.amount }}",
  "new_stage":    "{{ $json.propertyValue }}",
  "old_stage":    "{{ $json.propertyOldValue }}",
  "contact_name": "{{ $('Fetch Contact').item.json.properties.firstname }} {{ $('Fetch Contact').item.json.properties.lastname }}",
  "contact_email":"{{ $('Fetch Contact').item.json.properties.email }}",
  "rep_email":    "{{ $('Fetch Deal').item.json.properties.hubspot_owner_email }}"
}
```

**العربية:** حمولة Webhook من HubSpot تحتوي فقط على معرّف الصفقة والخاصية المتغيرة. تحتاج لجلب بيانات الصفقة الكاملة (الاسم، المبلغ، المالك) والتواصل المرتبط (الاسم، البريد الإلكتروني، الشركة) قبل التفرع. استخدم عقدتين HubSpot متتاليتين ثم عقدة **Set** لتوحيد الحقول.

---

### Node 3 — Switch: Stage Name

**English:** Use a **Switch** node in **Expression** mode. Map each stage to an output:

**Rule 1 — Demo Scheduled:**
```
{{ $json.new_stage === 'appointmentscheduled' }}  →  Output 0
```

**Rule 2 — Proposal Sent:**
```
{{ $json.new_stage === 'presentationscheduled' }}  →  Output 1
```

**Rule 3 — Negotiation:**
```
{{ $json.new_stage === 'decisionmakerboughtin' }}  →  Output 2
```

**Rule 4 — Closed Won:**
```
{{ $json.new_stage === 'closedwon' }}  →  Output 3
```

**Rule 5 — Closed Lost:**
```
{{ $json.new_stage === 'closedlost' }}  →  Output 4
```

> **Tip:** HubSpot uses internal stage IDs (like `appointmentscheduled`). To find yours, check the HubSpot Deal Properties API or use n8n's built-in HubSpot node to list pipeline stages.

**العربية:** عقدة **Switch** هي قلب سير العمل. يستخدم HubSpot معرّفات داخلية للمراحل مثل `appointmentscheduled` و`closedwon`. للعثور على معرّفات مراحلك الخاصة، استعلم عن خصائص الصفقة في HubSpot API أو استخدم عقدة HubSpot في n8n لعرض مراحل المسار.

---

### Branch A — Demo Scheduled | فرع A: تم جدولة العرض التوضيحي

#### A1 — Send Confirmation Email to Prospect

**English:** Use the **Gmail** or **SMTP** node:
- To: `{{ $json.contact_email }}`
- Subject: `You're confirmed: Demo with [Company] on {{ $json.demo_date }}`
- Body (HTML):

```html
<p>Hi {{ $json.contact_name }},</p>
<p>Your demo is confirmed! Here's what to expect:</p>
<ul>
  <li>📅 Date: <strong>{{ $json.demo_date }}</strong></li>
  <li>⏱ Duration: 30 minutes</li>
  <li>🔗 Join link: {{ $json.meeting_link }}</li>
</ul>
<p>We'll cover how [Product] can help with [their main pain point].</p>
<p>Reply to this email with any questions beforehand.</p>
```

**العربية:** أرسل بريداً إلكترونياً تأكيدياً للعميل المحتمل باستخدام عقدة **Gmail** أو **SMTP**. الرسالة تتضمن تاريخ ووقت العرض التوضيحي، المدة، ورابط الاجتماع. هذا يُقلل من معدل عدم الحضور بشكل ملحوظ.

#### A2 — Create Prep Task for Rep

**English:** Use the **HubSpot** node:
- Resource: `Task`
- Operation: `Create`
- Subject: `Prepare for demo: {{ $json.deal_name }}`
- Body: `Research prospect's LinkedIn, review their website, prepare custom demo flow`
- Due date: `{{ DateTime.fromISO($json.demo_date).minus({ hours: 2 }).toISO() }}`
- Owner: `{{ $json.rep_email }}`

**العربية:** أنشئ مهمة تحضير للمندوب في CRM. تستحق المهمة قبل ساعتين من موعد العرض التوضيحي. هذا يضمن أن المندوب يراجع ملف العميل المحتمل ويُخصص العرض قبل الاجتماع مباشرةً.

---

### Branch B — Proposal Sent | فرع B: تم إرسال الاقتراح

#### B1 — Immediate Slack Alert to Rep's Channel

**English:** Use the **Slack** node:
- Channel: `#deals-in-progress`
- Message:
```
📋 Proposal sent for *{{ $json.deal_name }}*
💰 Value: ${{ $json.deal_amount }}
👤 Contact: {{ $json.contact_name }} ({{ $json.contact_email }})
🧑‍💼 Rep: {{ $json.rep_email }}
⏰ Auto follow-up scheduled in 3 days if no reply.
```

#### B2 — Wait 3 Days (n8n Wait Node)

**English:** Use the **Wait** node:
- Resume: `After time interval`
- Amount: `3`
- Unit: `Days`

> **Important:** Make sure your n8n instance is always-on (self-hosted or n8n Cloud) — the Wait node requires the workflow to be able to resume after the interval.

**العربية:** عقدة **Wait** تُوقف تنفيذ سير العمل مؤقتاً لمدة 3 أيام ثم تستأنف تلقائياً. هذا يتطلب أن يكون n8n يعمل باستمرار. إذا كنت على n8n Cloud، فهذا يعمل بشكل افتراضي. إذا كنت تستضيفه بنفسك، تأكد من أن الخدمة تعمل دائماً.

#### B3 — Check If Deal Stage Changed (HubSpot Lookup)

**English:** Before sending the follow-up, verify the deal hasn't already moved forward (you don't want to follow up if the prospect already replied and the rep moved the deal):
- HubSpot node → Get Deal → Check `dealstage`
- Add an **IF** node: `{{ $json.properties.dealstage === 'presentationscheduled' }}`
  - **True:** Send follow-up email (prospect still hasn't responded)
  - **False:** Stop — deal already progressed, no follow-up needed

#### B4 — Send Follow-Up Email

**English:**
- To: `{{ $json.contact_email }}`
- Subject: `Quick check-in: {{ $json.deal_name }} proposal`
- Body:
```
Hi {{ $json.contact_name }},

I wanted to follow up on the proposal I sent a few days ago.
Do you have any questions, or is there anything I can clarify?

Happy to jump on a quick call — here's my calendar link: [Calendly URL]

Best,
{{ $json.rep_name }}
```

**العربية:** قبل إرسال متابعة التغيير، تحقق مما إذا كانت الصفقة قد تقدمت بالفعل — لا تريد متابعة عميل محتمل رد بالفعل وقام المندوب بتحديث المرحلة. استخدم عقدة **IF** للتحقق من المرحلة الحالية أولاً، وأرسل المتابعة فقط إذا لم تتغير المرحلة.

---

### Branch C — Negotiation | فرع C: التفاوض

#### C1 — Notify Sales Manager

**English:** Use the **Slack** node to send a DM to the sales manager:
- Channel: `@sales-manager`
- Message:
```
🤝 Deal entered Negotiation stage!

*Deal:* {{ $json.deal_name }}
*Value:* ${{ $json.deal_amount }}
*Contact:* {{ $json.contact_name }}
*Rep:* {{ $json.rep_email }}

This deal may need contract review or pricing approval.
[View Deal in HubSpot](https://app.hubspot.com/contacts/deals/{{ $json.deal_id }})
```

**العربية:** أرسل رسالة مباشرة لمدير المبيعات على Slack عندما تدخل صفقة مرحلة التفاوض. يتضمن الإشعار اسم الصفقة، القيمة، جهة الاتصال، المندوب المسؤول، ورابطاً مباشراً للصفقة في HubSpot.

#### C2 — Create Contract Review Task

**English:** For high-value deals (e.g., > $10,000), auto-create a task for the legal/finance team:
- Add an **IF** node: `{{ $json.deal_amount > 10000 }}`
- **True:** Create a task (HubSpot or Asana/Notion via HTTP Request):
  - Title: `Contract review needed: {{ $json.deal_name }}`
  - Assignee: `legal-team@company.com`
  - Due: 2 business days
  - Notes: `Deal in negotiation. Value: ${{ $json.deal_amount }}. Rep: {{ $json.rep_email }}`

**العربية:** للصفقات ذات القيمة العالية (أكثر من $10,000)، أنشئ تلقائياً مهمة لفريق القانون أو المالية. استخدم عقدة **IF** للتحقق من قيمة الصفقة أولاً — لا تريد إنشاء مهام مراجعة عقود للصفقات الصغيرة.

---

### Branch D — Closed Won | فرع D: مغلق رابح

#### D1 — Celebrate on Slack (#sales Channel)

**English:** Nothing motivates a team like public wins. Use the **Slack** node:
- Channel: `#sales`
- Message:
```
🎉 DEAL CLOSED! 🎉

*{{ $json.rep_name }}* just closed *{{ $json.deal_name }}*!
💰 Value: ${{ $json.deal_amount }}
👤 Client: {{ $json.contact_name }} at {{ $json.contact_company }}

Give them some love 👇
```

**العربية:** أرسل رسالة احتفالية على قناة `#sales` في Slack عند إغلاق كل صفقة ناجحة. لا شيء يرفع الروح المعنوية للفريق مثل الاحتفال العلني بالانتصارات. تأكد من ذكر اسم المندوب لتكريمه.

#### D2 — Send Welcome Email to New Client

**English:**
- To: `{{ $json.contact_email }}`
- Subject: `Welcome to [Company]! Here's what happens next`
- Body:
```html
<p>Hi {{ $json.contact_name }},</p>
<p>We're thrilled to have you on board! 🎉</p>
<p>Here's what to expect in the next few days:</p>
<ol>
  <li>Your onboarding specialist will reach out within 24 hours</li>
  <li>You'll receive a setup guide via email</li>
  <li>We'll schedule your kickoff call</li>
</ol>
<p>In the meantime, feel free to reply to this email with any questions.</p>
```

#### D3 — Create Onboarding Project

**English:** Use an **HTTP Request** to create a project in your project management tool:

For **Asana** (REST API):
```json
POST https://app.asana.com/api/1.0/projects
Authorization: Bearer {{ $credentials.asanaToken }}

{
  "data": {
    "name": "Onboarding: {{ $json.contact_company }}",
    "team": "YOUR_TEAM_GID",
    "template_gid": "YOUR_ONBOARDING_TEMPLATE_GID",
    "notes": "Client: {{ $json.contact_name }}\nEmail: {{ $json.contact_email }}\nDeal: {{ $json.deal_name }}\nValue: ${{ $json.deal_amount }}"
  }
}
```

For **Notion** database, use the Notion node → Create Page in your "Onboarding" database.

**العربية:** أنشئ تلقائياً مشروع إعداد في أداة إدارة المشاريع (Asana أو Notion أو ClickUp). استخدم قالباً موجوداً مسبقاً لتوحيد عملية الإعداد. هذا يضمن أن كل عميل جديد يحصل على نفس تجربة الإعداد المتسقة والاحترافية.

---

### Branch E — Closed Lost | فرع E: مغلق خاسر

#### E1 — Send Loss Reason Form to Rep

**English:** Capturing loss reasons is gold for improving your sales process. Use a **Gmail** node to email the rep:
- To: `{{ $json.rep_email }}`
- Subject: `Loss Report: {{ $json.deal_name }}`
- Body with a **Typeform or Google Form link** pre-filled with the deal ID:
```
Hi {{ $json.rep_name }},

Please complete this 2-minute loss report for {{ $json.deal_name }}:
[Loss Report Form](https://forms.gle/YOUR_FORM?prefill_deal={{ $json.deal_id }}&prefill_name={{ $json.deal_name }})

Understanding why we lost helps the whole team. Takes only 2 minutes.
```

**العربية:** بيانات سبب الخسارة ذهب للفريق — فهم سبب خسارة الصفقات يُحسّن العملية برمتها. أرسل للمندوب رابطاً لنموذج تقرير الخسارة (Typeform أو Google Form) مُملوءاً مسبقاً بمعلومات الصفقة لتسهيل الأمر.

#### E2 — Tag Contact for Nurture Sequence

**English:** A lost deal today may be a won deal in 6 months. Update the contact in HubSpot:
- HubSpot node → Contact → Update
- Set `hs_lead_status` to `IN_PROGRESS` (re-engage nurture list)
- Set a custom property `lost_deal_reason_requested_at` to today's date
- Add the contact to a **HubSpot Sequence** for a 6-month nurture campaign

**العربية:** الصفقة الخاسرة اليوم قد تكون صفقة رابحة بعد 6 أشهر. ضع العميل في قائمة الرعاية طويلة الأمد (Nurture Sequence). حدّث حالة العميل في HubSpot وأضفه تلقائياً لتسلسل المتابعة على المدى البعيد.

#### E3 — Internal Loss Alert

**English:** Use the **Slack** node → `#sales-ops` channel:
```
📉 Deal Lost: *{{ $json.deal_name }}*
💰 Value: ${{ $json.deal_amount }}
👤 Contact: {{ $json.contact_name }}
🧑‍💼 Rep: {{ $json.rep_email }}

Loss reason form sent. Contact tagged for 6-month nurture.
[View Deal](https://app.hubspot.com/contacts/deals/{{ $json.deal_id }})
```

**العربية:** أرسل تنبيه خسارة لقناة `#sales-ops` على Slack. هذا يُبقي الفريق الإداري على علم بالصفقات الخاسرة دون الحاجة إلى تقارير يدوية. المعلومات تُساعد في تحديد الأنماط: هل نخسر في مرحلة معينة؟ ضد منافس معين؟

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

```json
{
  "name": "Deal Stage Automation",
  "nodes": [
    { "name": "HubSpot Stage-Change Trigger", "type": "n8n-nodes-base.hubspotTrigger" },
    { "name": "Fetch Full Deal",              "type": "n8n-nodes-base.hubspot" },
    { "name": "Fetch Associated Contact",     "type": "n8n-nodes-base.hubspot" },
    { "name": "Normalize Fields",             "type": "n8n-nodes-base.set" },
    { "name": "Switch: Stage",                "type": "n8n-nodes-base.switch" },
    { "name": "Send Demo Confirmation Email", "type": "n8n-nodes-base.gmail" },
    { "name": "Create Demo Prep Task",        "type": "n8n-nodes-base.hubspot" },
    { "name": "Proposal Slack Alert",         "type": "n8n-nodes-base.slack" },
    { "name": "Wait 3 Days",                  "type": "n8n-nodes-base.wait" },
    { "name": "Check Deal Stage Still Same",  "type": "n8n-nodes-base.hubspot" },
    { "name": "IF Stage Unchanged",           "type": "n8n-nodes-base.if" },
    { "name": "Send Follow-Up Email",         "type": "n8n-nodes-base.gmail" },
    { "name": "Notify Manager (Negotiation)", "type": "n8n-nodes-base.slack" },
    { "name": "IF High-Value Deal",           "type": "n8n-nodes-base.if" },
    { "name": "Create Contract Review Task",  "type": "n8n-nodes-base.hubspot" },
    { "name": "Celebrate on Slack",           "type": "n8n-nodes-base.slack" },
    { "name": "Send Welcome Email",           "type": "n8n-nodes-base.gmail" },
    { "name": "Create Onboarding Project",    "type": "n8n-nodes-base.httpRequest" },
    { "name": "Send Loss Form to Rep",        "type": "n8n-nodes-base.gmail" },
    { "name": "Tag Contact for Nurture",      "type": "n8n-nodes-base.hubspot" },
    { "name": "Loss Alert to #sales-ops",     "type": "n8n-nodes-base.slack" },
    { "name": "Log All to Google Sheets",     "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Universal Logging Node | عقدة التسجيل الشامل

**English:** After each branch completes, merge all outputs into a single **Google Sheets** append node to maintain a full audit trail:

| Column | Value |
|---|---|
| Timestamp | `{{ new Date().toISOString() }}` |
| Deal ID | `{{ $json.deal_id }}` |
| Deal Name | `{{ $json.deal_name }}` |
| Deal Amount | `{{ $json.deal_amount }}` |
| Old Stage | `{{ $json.old_stage }}` |
| New Stage | `{{ $json.new_stage }}` |
| Contact Name | `{{ $json.contact_name }}` |
| Contact Email | `{{ $json.contact_email }}` |
| Rep Email | `{{ $json.rep_email }}` |
| Actions Taken | `{{ $json.actions_taken }}` |

**العربية:** بعد اكتمال كل فرع، اجمع جميع المخرجات في عقدة **Google Sheets** واحدة لإلحاق الصف. هذا يُنشئ سجلاً تدقيقياً كاملاً لكل انتقال مرحلة. يمكن ربطه بـ Looker Studio لإنشاء لوحة تحكم مسار المبيعات.

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English

1. **Guard Against Duplicate Triggers:** CRM webhooks can fire twice. Add a **Redis** node (or n8n's static data) to store the last processed event ID and skip duplicates.
   ```javascript
   const key = `deal_${$json.deal_id}_${$json.new_stage}`;
   if ($workflow.staticData[key]) return []; // skip
   $workflow.staticData[key] = Date.now();
   ```

2. **Handle Backward Stage Moves:** Reps sometimes move deals backward (e.g., from Proposal back to Demo Scheduled). Add an extra check so backward moves don't re-trigger confirmation emails.
   ```
   {{ $json.new_stage !== $json.old_stage && STAGE_ORDER[$json.new_stage] > STAGE_ORDER[$json.old_stage] }}
   ```

3. **Personalize Emails with CRM Data:** Before sending emails, fetch the rep's full name, phone number, and Calendly URL from the CRM or a lookup table — never send generic emails with placeholder text.

4. **Test Each Branch Independently:** Use the **Manual Trigger** with hardcoded test payloads for each stage. Don't wait for real deal movements during development.

5. **Throttle Slack Notifications:** If you have a high-volume pipeline, group multiple stage changes into a digest. Use the **Aggregate** node + a **Schedule** trigger to send one summary message every hour instead of pinging Slack for every deal.

6. **Closed Won → Billing Integration:** Extend the "Closed Won" branch to also create an invoice in Stripe or QuickBooks automatically using their respective n8n nodes or HTTP Request to their APIs.

7. **Monitor the Wait Node Backlog:** The Wait node creates pending executions. Check your n8n executions list periodically to ensure the backlog isn't growing too large. For high-volume teams, use a scheduled workflow to manage follow-ups instead.

### العربية

1. **احرص على عدم تكرار المحفزات:** يمكن أن ترسل Webhooks الخاصة بـ CRM إشعاراً مزدوجاً. استخدم `staticData` لتخزين معرّف الحدث الأخير وتجاهل التكرارات.

2. **التعامل مع التراجع في المراحل:** يقوم المندوبون أحياناً بنقل الصفقات للخلف. أضف تحققاً إضافياً حتى لا تُعيد الأتمتة إرسال رسائل التأكيد عند التراجع.

3. **خصّص رسائل البريد الإلكتروني ببيانات CRM:** قبل إرسال الرسائل، اجلب الاسم الكامل للمندوب، رقم هاتفه، ورابط Calendly الخاص به من CRM — لا ترسل رسائل عامة ببيانات ناقصة.

4. **اختبر كل فرع باستقلالية:** استخدم **Manual Trigger** مع بيانات اختبار مُحددة لكل مرحلة. لا تنتظر حركات صفقات حقيقية أثناء التطوير.

5. **تحكم في تدفق إشعارات Slack:** إذا كان لديك مسار مبيعات ذو حجم كبير، جمّع تغييرات المراحل المتعددة في ملخص. أرسل رسالة واحدة موجزة كل ساعة بدلاً من إزعاج Slack بكل صفقة.

6. **مغلق رابح → تكامل الفوترة:** مدّد فرع "المغلق الرابح" ليُنشئ فاتورة تلقائياً في Stripe أو QuickBooks باستخدام عقدات n8n المخصصة أو HTTP Request.

7. **راقب تراكم عقدة Wait:** تُنشئ عقدة Wait تنفيذات معلّقة. تحقق من قائمة تنفيذات n8n بانتظام لضمان عدم تراكم كبير. للفرق ذات الحجم الكبير، استخدم سير عمل مجدول لإدارة المتابعات بدلاً منها.

---

## Expected Results | النتائج المتوقعة

| Metric | Before Automation | After Automation |
|---|---|---|
| Demo no-show rate | 25–35% | 10–15% (with confirmation emails) |
| Proposal follow-up rate | ~40% (reps forget) | 100% (auto-sent after 3 days) |
| Time to start onboarding | 1–3 days (manual handoff) | < 1 hour (auto-triggered) |
| Loss reason capture rate | 10–20% (reps skip forms) | 70%+ (automated prompt) |
| Manager visibility on large deals | End-of-week report | Real-time Slack alerts |
| Rep time on admin tasks | 45–90 min/day | < 10 min/day |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring Before Routing** — Score leads 1–100 using firmographic + behavioral data
- **Sales Activity Digest** — Daily Slack summary of all deal movements, new leads, and tasks due
- **Proposal Auto-Generation** — Use AI + template engine to draft proposals when a deal reaches "Proposal Sent"
- **Revenue Forecasting Sync** — Push closed-won data to a Google Sheet/BI tool nightly for forecasting

---

*Built with n8n | Last updated: 2026-05-03*
