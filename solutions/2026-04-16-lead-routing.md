# Automated Lead Routing with n8n
# توجيه العملاء المحتملين تلقائياً باستخدام n8n

**Date:** 2026-04-16  
**Category:** Lead Management | إدارة العملاء المحتملين  
**Difficulty:** Intermediate | متوسط

---

## The Problem | المشكلة

### English
When leads come in from multiple sources (web forms, LinkedIn, ads, cold email replies), they pile up in a shared inbox or CRM queue. Sales managers manually assign them — which is slow, inconsistent, and unfair to both reps and prospects. High-value leads sit uncontacted for hours while the wrong rep gets assigned based on who happened to be free, not who is best suited.

### العربية
عندما تأتي العملاء المحتملون من مصادر متعددة (نماذج الويب، لينكدإن، الإعلانات، ردود البريد الإلكتروني الباردة)، يتراكمون في صندوق بريد مشترك أو قائمة انتظار في نظام إدارة علاقات العملاء. يقوم مديرو المبيعات بتعيينهم يدوياً — وهو أمر بطيء وغير متسق وغير عادل لكل من المندوبين والعملاء المحتملين. تظل العملاء ذوو القيمة العالية دون تواصل لساعات بينما يُعيَّن المندوب الخاطئ بناءً على من كان متاحاً، وليس من هو الأنسب.

---

## The Solution | الحل

### English
Build an n8n workflow that **automatically routes every new lead** to the right sales rep the moment they enter your system. Routing logic is based on:
- **Geography** (country / region)
- **Company size** (SMB vs. Enterprise)
- **Industry vertical**
- **Lead source** (paid ad vs. organic vs. partner referral)
- **Round-robin fallback** when no specific rule matches

The workflow notifies the assigned rep via Slack, creates a task in the CRM, and logs the assignment for reporting.

### العربية
قم ببناء سير عمل n8n يقوم **تلقائياً بتوجيه كل عميل محتمل جديد** إلى مندوب المبيعات المناسب فور دخوله إلى نظامك. يعتمد منطق التوجيه على:
- **الجغرافيا** (الدولة / المنطقة)
- **حجم الشركة** (الشركات الصغيرة والمتوسطة مقابل المؤسسات الكبيرة)
- **القطاع الصناعي**
- **مصدر العميل المحتمل** (إعلان مدفوع / عضوي / إحالة من شريك)
- **التوزيع الدوري (Round-Robin)** كخيار احتياطي عند عدم تطابق أي قاعدة محددة

يُخطر سير العمل المندوب المعيَّن عبر Slack، وينشئ مهمة في نظام CRM، ويسجل التعيين لأغراض التقارير.

---

## Workflow Architecture | هيكل سير العمل

```
[Trigger] → [Enrich Lead] → [Normalize Fields] → [Routing Switch] → [Assign Rep]
                                                        ↓
                                              ┌─────────────────┐
                                              │  Branch 1: Geo  │
                                              │  Branch 2: Size │
                                              │  Branch 3: Src  │
                                              │  Branch 4: RR   │
                                              └────────┬────────┘
                                                       ↓
                                              [Update CRM Record]
                                                       ↓
                                              [Slack Notification]
                                                       ↓
                                              [Log to Google Sheet]
```

---

## Node-by-Node Setup | إعداد كل عقدة

### Node 1 — Trigger
**English:** Choose the trigger based on your lead source:

| Lead Source | Trigger Node |
|---|---|
| HubSpot form / CRM | **HubSpot Trigger** → event: `contact.creation` |
| Typeform / Tally | **Webhook** (POST) — generate URL, paste in form settings |
| Facebook Lead Ads | **Facebook Lead Ads Trigger** |
| Pipedrive | **Pipedrive Trigger** → event: `person.added` |
| Generic web form | **Webhook** trigger on `POST /new-lead` |

**العربية:** اختر المحفز بناءً على مصدر العملاء المحتملين لديك. إذا كنت تستخدم Typeform، أنشئ عقدة **Webhook**، انسخ الرابط، والصقه في إعدادات Typeform تحت "Webhooks". إذا كنت تستخدم HubSpot، استخدم عقدة **HubSpot Trigger** مع حدث `contact.creation`.

---

### Node 2 — Enrich Lead (Optional but Recommended)
**English:** Use Clearbit, Hunter.io, or Apollo to enrich the lead with company size, industry, and LinkedIn URL before routing.

- Add an **HTTP Request** node
- Method: `GET`
- URL: `https://person.clearbit.com/v2/combined/find?email={{ $json.email }}`
- Auth: Bearer token (your Clearbit API key)
- This adds `company.employeesRange`, `company.industry`, `geo.country` to the data

**العربية:** أضف عقدة **HTTP Request** للاستعلام عن Clearbit أو Apollo باستخدام البريد الإلكتروني للعميل المحتمل. ستحصل على بيانات الشركة مثل عدد الموظفين والصناعة والدولة، مما يجعل قرارات التوجيه أكثر دقة.

**Tip:** Wrap this node with error handling (`continueOnFail: true`) so enrichment failure doesn't block the whole workflow.

---

### Node 3 — Normalize Fields (Set Node)
**English:** Use a **Set** node to normalize the data into clean, consistent fields regardless of source:

```json
{
  "lead_email":    "{{ $json.email ?? $json.data.email }}",
  "lead_name":     "{{ $json.name ?? $json.firstname + ' ' + $json.lastname }}",
  "company_name":  "{{ $json.company ?? $json.properties.company.value }}",
  "employee_count":"{{ $json.clearbit.company.metrics.employees ?? 0 }}",
  "industry":      "{{ $json.clearbit.company.category.industry ?? 'Unknown' }}",
  "country":       "{{ $json.clearbit.geo.country ?? $json.country ?? 'Unknown' }}",
  "lead_source":   "{{ $json.utm_source ?? $json.source ?? 'Direct' }}"
}
```

**العربية:** استخدم عقدة **Set** لتوحيد حقول البيانات. بما أن العملاء المحتملين يأتون من مصادر مختلفة بأسماء حقول مختلفة، توحيدها هنا يجعل منطق التوجيه بسيطاً وموثوقاً.

---

### Node 4 — Routing Switch (Switch Node)
**English:** This is the heart of the workflow. Use a **Switch** node with multiple routing rules. Configure it in **expression mode**:

**Rule 1 — Enterprise (>500 employees):**
```
{{ $json.employee_count > 500 }}  →  Output 0
```

**Rule 2 — MENA Region:**
```
{{ ['SA','AE','EG','KW','QA','BH','OM','JO'].includes($json.country) }}  →  Output 1
```

**Rule 3 — SaaS / Tech Industry:**
```
{{ $json.industry.toLowerCase().includes('software') || $json.industry.toLowerCase().includes('saas') }}  →  Output 2
```

**Rule 4 — Paid Ads Lead:**
```
{{ ['google','facebook','linkedin'].includes($json.lead_source.toLowerCase()) }}  →  Output 3
```

**Rule 5 — Fallback (Round-Robin):**  
Leave as default output → Output 4

**العربية:** عقدة **Switch** هي قلب سير العمل. أضف قواعد متعددة بالترتيب من الأولوية الأعلى إلى الأدنى. المؤسسات الكبيرة تذهب للمندوبين ذوي الخبرة، والعملاء من منطقة الشرق الأوسط يذهبون للمندوبين الناطقين بالعربية، إلخ.

---

### Node 5 — Assign Rep (Per Branch)

**English:** After each Switch output, add a **Set** node to assign the rep:

**Branch 0 — Enterprise:**
```json
{
  "assigned_rep_email": "enterprise@company.com",
  "assigned_rep_name":  "Sarah (Enterprise AE)",
  "assignment_reason":  "Enterprise: >500 employees"
}
```

**Branch 1 — MENA:**
```json
{
  "assigned_rep_email": "mena@company.com",
  "assigned_rep_name":  "Ahmed (MENA AE)",
  "assignment_reason":  "Region: MENA"
}
```

**Branch 2 — SaaS:**
```json
{
  "assigned_rep_email": "saas@company.com",
  "assigned_rep_name":  "Jordan (SaaS AE)",
  "assignment_reason":  "Industry: SaaS/Tech"
}
```

**Branch 4 — Round-Robin Fallback:**  
Use a **Code** node with this logic:

```javascript
// Store last assigned index in a static variable
// Use n8n's $workflow.staticData for persistence
const data = $workflow.staticData;
const reps = [
  { name: "Rep A", email: "repa@company.com" },
  { name: "Rep B", email: "repb@company.com" },
  { name: "Rep C", email: "repc@company.com" }
];

if (!data.lastIndex) data.lastIndex = 0;
const rep = reps[data.lastIndex % reps.length];
data.lastIndex++;

return [{
  json: {
    ...items[0].json,
    assigned_rep_name: rep.name,
    assigned_rep_email: rep.email,
    assignment_reason: "Round-Robin Fallback"
  }
}];
```

**العربية:** في فرع Round-Robin، استخدم عقدة **Code** مع `$workflow.staticData` لتتبع آخر مندوب تم التعيين له. هذه الطريقة تضمن التوزيع المتساوي للعملاء بين المندوبين عند عدم تطابق أي قاعدة محددة. البيانات الثابتة (`staticData`) تستمر بين تشغيلات سير العمل المختلفة.

---

### Node 6 — Merge All Branches (Merge Node)
**English:** Add a **Merge** node set to **Append** mode. Connect all 5 branch outputs into it. This reunifies the data stream so the next nodes (CRM update, Slack, logging) only need to be built once.

**العربية:** أضف عقدة **Merge** في وضع **Append** لتوحيد كل الفروع مرة أخرى. هذا يعني أنك تبني عقدتي Slack و CRM مرة واحدة فقط بدلاً من خمس مرات.

---

### Node 7 — Update CRM Record

**English:** Update the lead record in your CRM with the assigned rep. Example for **HubSpot**:
- Node: **HubSpot**
- Resource: `Contact`
- Operation: `Update`
- Contact ID: `{{ $json.hs_object_id }}`
- Properties to set:
  - `hubspot_owner_id` → look up rep by email using a prior HubSpot node
  - `lead_routing_reason` → `{{ $json.assignment_reason }}`
  - `lead_routed_at` → `{{ new Date().toISOString() }}`

For **Pipedrive**, use the **Pipedrive** node → `Person: Update` → set `owner_id`.

**العربية:** قم بتحديث سجل العميل المحتمل في نظام CRM الخاص بك. في HubSpot، عيّن `hubspot_owner_id` للمندوب المعيَّن. في Pipedrive، عيّن `owner_id`. أضف أيضاً حقل مخصص لسبب التوجيه حتى يعرف المدير لماذا تم التعيين بهذه الطريقة.

---

### Node 8 — Slack Notification

**English:** Send the assigned rep an instant Slack DM so they respond fast:

- Node: **Slack**
- Operation: `Send Message`
- Channel: `@{{ $json.assigned_rep_email }}` (Slack handles email-to-user lookup)
- Message:

```
🎯 New Lead Assigned to You!

*Name:* {{ $json.lead_name }}
*Company:* {{ $json.company_name }}
*Email:* {{ $json.lead_email }}
*Country:* {{ $json.country }}
*Industry:* {{ $json.industry }}
*Why you:* {{ $json.assignment_reason }}

⚡ Reach out within 5 minutes for best results!
[View in CRM](https://app.hubspot.com/contacts/{{ $json.hs_object_id }})
```

**العربية:** أرسل رسالة فورية على Slack للمندوب المعيَّن. الرسالة تتضمن اسم العميل المحتمل، شركته، بريده الإلكتروني، سبب التعيين، ورابطاً مباشراً لسجله في CRM. هذا يقلل وقت الاستجابة للعميل المحتمل بشكل كبير.

**Tip / نصيحة:** Add a second Slack message to the `#sales-team` channel for visibility:
```
📥 Lead routed: {{ $json.lead_name }} ({{ $json.company_name }}) → Assigned to {{ $json.assigned_rep_name }} [{{ $json.assignment_reason }}]
```

---

### Node 9 — Log to Google Sheets

**English:** Keep a running log for reporting and auditing:

- Node: **Google Sheets**
- Operation: `Append Row`
- Spreadsheet: `Lead Routing Log`
- Sheet: `Assignments`
- Columns:

| Column | Value |
|---|---|
| Timestamp | `{{ new Date().toISOString() }}` |
| Lead Name | `{{ $json.lead_name }}` |
| Company | `{{ $json.company_name }}` |
| Country | `{{ $json.country }}` |
| Industry | `{{ $json.industry }}` |
| Lead Source | `{{ $json.lead_source }}` |
| Assigned To | `{{ $json.assigned_rep_name }}` |
| Assignment Reason | `{{ $json.assignment_reason }}` |

**العربية:** سجّل كل عملية توجيه في Google Sheets. هذا يتيح لمدير المبيعات مراجعة التعيينات، قياس توزيع العملاء المحتملين بين المندوبين، وضبط القواعد بمرور الوقت بناءً على البيانات الفعلية.

---

## Complete Workflow JSON Skeleton | هيكل JSON لسير العمل

Below is the structural skeleton you can import into n8n as a starting point:

```json
{
  "name": "Lead Routing Automation",
  "nodes": [
    { "name": "Webhook Trigger",      "type": "n8n-nodes-base.webhook" },
    { "name": "Enrich via Clearbit",  "type": "n8n-nodes-base.httpRequest" },
    { "name": "Normalize Fields",     "type": "n8n-nodes-base.set" },
    { "name": "Routing Switch",       "type": "n8n-nodes-base.switch" },
    { "name": "Assign Enterprise Rep","type": "n8n-nodes-base.set" },
    { "name": "Assign MENA Rep",      "type": "n8n-nodes-base.set" },
    { "name": "Assign SaaS Rep",      "type": "n8n-nodes-base.set" },
    { "name": "Assign Paid Ads Rep",  "type": "n8n-nodes-base.set" },
    { "name": "Round-Robin Fallback", "type": "n8n-nodes-base.code" },
    { "name": "Merge Branches",       "type": "n8n-nodes-base.merge" },
    { "name": "Update CRM",           "type": "n8n-nodes-base.hubspot" },
    { "name": "Slack DM to Rep",      "type": "n8n-nodes-base.slack" },
    { "name": "Slack Channel Log",    "type": "n8n-nodes-base.slack" },
    { "name": "Log to Google Sheets", "type": "n8n-nodes-base.googleSheets" }
  ]
}
```

---

## Tips & Best Practices | نصائح وأفضل الممارسات

### English
1. **Priority Order Matters:** Put the most specific / highest-value rules first in the Switch node. Enterprise before region, region before industry.
2. **Test with Manual Trigger:** Use the **Manual Trigger** during development so you can inject test leads without needing a live form.
3. **Use `continueOnFail`:** On the enrichment node — if Clearbit is down, you still want leads to flow through.
4. **Add SLA Alerts:** Create a separate workflow triggered by a **Schedule** node that checks the CRM every 30 minutes for uncontacted leads and pings the manager if any are >1 hour old.
5. **Vacation Mode:** Add a **HubSpot / Salesforce** lookup before assignment to check if the target rep is marked as "out of office" — redirect to their backup.
6. **A/B Test Your Rules:** Log the `assignment_reason` in Google Sheets and connect to Looker Studio to see which rep closes which lead types fastest. Refine your rules monthly.
7. **Deduplication:** Before routing, add an HTTP Request to check if the lead already exists in your CRM (search by email). Only route if it's genuinely new.

### العربية
1. **ترتيب الأولوية مهم:** ضع القواعد الأكثر تحديداً وذات القيمة الأعلى أولاً في عقدة Switch. المؤسسات الكبيرة قبل المنطقة الجغرافية، والمنطقة قبل الصناعة.
2. **اختبر بـ Manual Trigger:** خلال التطوير، استخدم المحفز اليدوي حتى تتمكن من حقن عملاء محتملين اختباريين دون الحاجة إلى نموذج حقيقي.
3. **استخدم `continueOnFail`:** في عقدة الإثراء — إذا توقف Clearbit، تريد أن يستمر تدفق العملاء المحتملين.
4. **أضف تنبيهات SLA:** أنشئ سير عمل منفصلاً يُشغَّل بعقدة **Schedule** كل 30 دقيقة للتحقق من CRM بحثاً عن العملاء غير المتواصل معهم، وأرسل تنبيهاً للمدير إذا مر أكثر من ساعة.
5. **وضع الإجازة:** أضف فحصاً للـ CRM قبل التعيين للتأكد من أن المندوب المستهدف ليس في إجازة — وإذا كان كذلك، أعد التوجيه إلى نائبه.
6. **اختبر A/B لقواعدك:** سجّل `assignment_reason` في Google Sheets وربطه بـ Looker Studio لترى أي مندوب يغلق أنواع العملاء المحتملين بشكل أسرع. اضبط قواعدك شهرياً.
7. **إزالة التكرار:** قبل التوجيه، أضف HTTP Request للتحقق مما إذا كان العميل المحتمل موجوداً مسبقاً في CRM (البحث بالبريد الإلكتروني). وجّه فقط إذا كان جديداً فعلاً.

---

## Expected Results | النتائج المتوقعة

| Metric | Before Automation | After Automation |
|---|---|---|
| Time-to-assign | 2–4 hours (manual) | < 30 seconds |
| Assignment accuracy | ~60% (gut feeling) | 90%+ (rule-based) |
| Rep response time | Often >1 hour | Usually <10 minutes |
| Lead distribution fairness | Uneven | Measurable & balanced |
| Manager time on routing | ~1 hr/day | ~5 min/week (rule maintenance) |

---

## Related Workflows to Build Next | سير عمل مرتبطة للبناء لاحقاً

- **Lead Scoring** — Score leads 1–100 before routing so reps prioritize their queue
- **Automated Follow-up Sequences** — Trigger email sequences when a lead is assigned
- **Deal Stage Webhooks** — Notify Slack when a routed lead moves to "Negotiation"
- **CRM Data Quality Alerts** — Flag leads with missing fields before they enter the pipeline

---

*Built with n8n | Last updated: 2026-04-16*
