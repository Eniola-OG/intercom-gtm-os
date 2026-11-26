# CRM rules: lifecycle, ownership and pipeline (HubSpot)

The rules HubSpot runs for Fin's inbound demo requests and deals. Write the rule here first, then build it. If a rule changes, change it here, then in HubSpot.
- Built 2026-11-24 for the Treford Week 3 build (Oyinlola Akindele's session on revenue pipeline and lifecycle management).
- Build steps: `output/hubspot-week3/fin-hubspot-build-guide.md`.
- ICP rules come from `context/icp/icp.md` and `context/icp/exclusion-list.md`. Citations look like `company.md C7`.
- **Starting values** (win %, the 1-business-day task) are settings to tune in the weekly loop. They are not research facts.
- CRM choice: HubSpot for the bootcamp build. `gtm-system.md` step 10 still lists Salesforce as the proposed long-term CRM.

> **Mock build (portfolio, not live).** This is a Treford portfolio build on a HubSpot trial, not real Fin or Intercom work. Test contacts are friends filling in the demo form with mock company details. The form asks first name, last name, email, company name and website. The three fit facts (Employee band, HQ region, Current helpdesk) are filled by Clay (section 8). The first 36 contacts (2026-11-24) were scored before Clay was connected, with the three facts entered by hand; they are kept as the hand-test evidence. Workflow 1 waits until all three facts are filled. The personal-email check is off in the mock build, because testers use personal emails; in a live build it would be check 1 below.

## 1. Four questions every record must answer

| Question | Property that answers it |
|---|---|
| Who is this? | Email (one contact per email), Company (matched on domain) |
| What stage? | Lifecycle stage (relationship) and Lead status (work right now) |
| Who owns it? | Contact owner. Every MQL has a named owner |
| What's next? | An open task with a due date |

## 2. ICP fit rule for a demo request

Checked by Workflow 1 once Employee band, HQ region and Current helpdesk are all filled (by Clay, section 8, or by a person during review). The checks run in this order and the first match wins.

| Order | If | ICP fit | ICP reason (written to the contact) | Source |
|---|---|---|---|---|
| 1 (live build only; off in the mock) | Email domain is a free provider (gmail.com, yahoo.com, hotmail.com, outlook.com, icloud.com) | Needs review | Personal email: confirm the company | Deck: business email is part of MQL |
| 2 | Current helpdesk is Intercom or Salesforce Service Cloud | Doesn't meet criteria | Intercom or Salesforce helpdesk: expansion or Salesforce channel, not new business | exclusion-list.md section 1 |
| 3 | Employee band is 1 to 15, or HQ region is Other | Doesn't meet criteria | 15 or fewer staff (startup program) or outside target regions | icp.md Not a fit; company.md C13; icp.md Layer 1 Region |
| 4 | Current helpdesk is "Not sure" | Needs review | Helpdesk unknown: confirm before routing | icp.md Layer 2 |
| 5 | Everything else | Meets criteria | 16+ staff, target region, helpdesk Fin runs on | icp.md Layers 1 and 2; company.md C7, C12 |

Target regions: US, UK, Ireland, EU, Australia (icp.md Layer 1). "No helpdesk yet" counts as a fit: that is an Intercom helpdesk plus Fin sale (INFERRED).

Not checked by the form (needs Clay later): total funding over $10M (company.md C13), staffing and outsourcing companies, competitors' domains (exclusion-list.md section 1).

## 3. Lifecycle stages

HubSpot's default stages, with Fin's entry rules.

| Stage | Enters when | Set by |
|---|---|---|
| Lead | A new person arrives in HubSpot: demo form, import or Clay | HubSpot (form default) |
| Marketing qualified lead | Asked for a demo AND ICP fit is Meets criteria | Workflow 1 |
| Sales qualified lead | Sales confirms on a call: real support volume, a named champion, and a next step | The owner, by hand |
| Opportunity | A deal is open in the Fin pipeline | Workflow 2 |
| Customer | The deal is Closed won | The owner, or a later workflow |

Lifecycle only moves forward. Workflow 1 only enrols contacts whose stage is Lead. Re-enrollment is on (it re-runs when Employee band, HQ region or Current helpdesk becomes known again), so a contact can be scored again after a review. HubSpot only re-enrols when a condition turns from false to true, so after changing an already-filled value, re-score the contact with the workflow's **Enroll** button.

## 4. Lead status (what's happening today)

HubSpot defaults: New, Attempted to contact, Connected, Bad timing, Unqualified. Workflow 1 sets Unqualified when ICP fit is Doesn't meet criteria, and clears Lead status when ICP fit is Needs review (so a re-scored contact doesn't keep an old Unqualified). The owner changes it after that.

## 5. Ownership and speed

| Rule | Setting |
|---|---|
| Who owns an MQL | A named owner, set by Workflow 1 (rotate to owner; keep an existing owner) |
| First action | A call task, due in 1 business day (starting value), assigned to the contact owner |
| Notification | In-app notification with the ICP reason. Mock build: sent to Eniola by name, because this HubSpot version only offers named users as recipients; with one owner the result is the same. With a team, send it to the contact owner |
| Needs review | No owner yet. A person works the Needs review segment: checks the company (for the helpdesk, its help center and page source; for the region, where it is really based), corrects Current helpdesk or HQ region on the contact, then re-scores it with Workflow 1's **Enroll** button |

## 6. Deal pipeline: Fin

One deal is one Fin sale. Stages follow how Fin's buyers move: no migration, prove it on real conversations, then the business case (icp.md Layer 5; customers.md K8, K9). Currency: USD, because Fin bills "USD only" (company.md C7).

| Stage | Move here when the buyer... | Required property | Win % (starting value) |
|---|---|---|---|
| Discovery held | Talked through volume, channels and the AI they use now | Primary pain | 10% |
| Readiness confirmed | Help center is current, APIs exist, and someone will own Fin (icp.md Layer 5; signals.md G10) | Readiness confirmed (checkbox) | 20% (HubSpot offers 10% steps) |
| Trial on real conversations | Is running Fin on their own helpdesk and measuring resolution rate. Vanta tested Fin on 400 conversations (customers.md K9) | Trial start date | 50% |
| Business case and pricing | The economic buyer is reviewing resolution rate against cost to serve | Amount | 70% |
| Contracting | Agreed terms; order form out for signature | Close date | 90% |
| Closed won | Signed | Close date | 100% |
| Closed lost | Said no, or went quiet | Fin lost reason | 0% |

**Amount:** estimated monthly outcomes × $0.99 × 12 (company.md C7). The floor is 50 outcomes a month (company.md C7, C12), so about $594 a year. No amount is set when the deal is created, because volume is unknown until discovery. Never invent one.

**Fin lost reason** (dropdown): Kept the helpdesk's own AI · Chose another AI vendor (Decagon, Sierra, Ada) · Price · Not ready (content or APIs) · No owner to run Fin · Went to Salesforce or Agentforce · Went quiet. Built from icp.md Layer 2 and Layer 5 and competitors.md.

**Primary pain** (dropdown): Volume growing faster than the team · Current bot has stalled · Need 24/7 or new languages · EU AI Act chatbot review · Cost to serve. Built from icp.md Layer 3.

## 7. Queues (active segments)

| Segment | Filter | Who acts |
|---|---|---|
| Fin · Needs review | ICP fit is Needs review | Whoever owns inbound triage |
| Fin · MQL no owner | Lifecycle stage is MQL AND Contact owner is unknown | Should always be 0. If not, check Workflow 1 |

## 8. Clay enrichment (how the three fit facts get filled)

Built 2026-11-25. HubSpot sends each demo request to Clay; Clay finds the company and writes the three fit facts back; Workflow 1 then scores the contact.

```
Demo form → HubSpot contact (Lead)
  → workflow "Fin · Demo request → Clay": Send a webhook (email, website, hs_object_id)
  → Clay table "Demo Request" (workbook "Fin · Demo request ICP check")
      Enrich company (waterfall, input Website) → Country, Employee Count
      Employee Band (formula) · HQ Region (formula) · Current Helpdesk (Claygent)
      Updated Hubspot Contact (HubSpot "Update object", by Hs Object Id)
  → Workflow 1 scores the contact
```

| Clay column | What it does | Run condition | Cost (Clay's estimate) |
|---|---|---|---|
| Enrich company | Finds the company from Website | Auto-run | about 0.5 credit a row |
| Employee Band | Employee count to the HubSpot band text (1 to 15 … 5,001+) | Formula | free |
| HQ Region | Country code to US, UK, Ireland, EU (the 26 other EU members), Australia, else Other | Formula | free |
| Current Helpdesk | Claygent looks for public evidence (help center, "Powered by", job posts). Answers one of the 8 HubSpot options; "Not sure" if no clear evidence | Website contains a dot AND Employee Band is filled (company was found) | about 1.9 credits a row |
| Updated Hubspot Contact | Writes employee_band, hq_region, current_helpdesk; skips blank values | Hs Object Id AND all three values filled | 1 action a row |

Values Clay writes must match the HubSpot dropdown options exactly, including "Hubspot Service Hub" with a lowercase s.

**Known gaps (mock build):**
- If Clay can't find the company, nothing is written and the contact waits in HubSpot unscored. Check for Leads with a demo request and no ICP fit.
- Claygent often can't confirm a helpdesk (4 of 5 real companies tested came back "Not sure"; only Vanta, on Intercom, was confirmed), so many real requests land in Needs review. That is the intended safe default, but it puts load on the reviewer.
- Clay's country is the data source's, not always the real HQ: Paystack (based in Lagos) came back as US. The reviewer corrects it.
- HubSpot fills a contact's Website from the email domain when none is given, so mock contacts arrive as `example.com` and personal-email contacts with no website at all. Neither can be enriched.
