# Week 3 build: Fin demo request to MQL to deal, in HubSpot

A step-by-step guide for someone new to HubSpot. It follows Oyinlola Akindele's Week 3 build-along (PaidHR), swapped to Fin's ICP and buying process. The rules behind every step are in `context/docs/crm-rules.md`. Build exactly what that file says.

**Passing bar** (from the Week 3 deck), and where this guide covers it:

| What the build proves | Where |
|---|---|
| A buyer-led pipeline | Part 2: Fin pipeline, with what must be true at each stage |
| A record meets your criteria | Part 4: the ICP check in Workflow 1 |
| It moves for a reason | Part 4: Workflow 1 changes Lead to MQL. Part 6: one fit test and one non-fit test |
| Someone owns it | Part 4: owner, call task due in 1 business day, notification |
| Context OS updated | `context/docs/crm-rules.md` (done) |

Workflow 2 (Part 5) and the reports (Part 7) are extensions. Do them if you have time.

**This is a mock portfolio build, not real work.** It runs on a HubSpot trial with mock data. Friends fill in the demo form with their name, email and a company name. Nothing here is Fin's or Intercom's real process.

**How it was built, in two rounds.**
1. **Hand round (Parts 1 to 6):** after a friend submits the form, you fill in three mock fit facts by hand (Employee band, HQ region, Current helpdesk). Workflow 1 waits until all three are filled, then HubSpot checks fit itself. The first 36 contacts were scored this way.
2. **Clay round (Part 8):** like the class build, HubSpot sends each demo request to Clay, Clay finds the company and writes the three facts back, and Workflow 1 scores it with no hand step.

**Time:** about 1.5 hours for Parts 1 to 6, plus about 2 hours for Part 8. **Cost:** HubSpot trial, plus about 2.4 Clay credits and 1 Clay action per demo request.

**Three rules the whole way** (from the build-along):
1. Create a property before anything writes to it.
2. Test on one record before you turn anything on.
3. Re-enrolment off, until you need to re-score (Part 8 turns it on for Workflow 1, on purpose).

**If a button isn't where this says,** HubSpot moves menus often. Use the search bar at the top of HubSpot and type the page name (for example "Properties" or "Workflows").

---

## Part 0: Before you start

1. Your HubSpot trial is on. Workflows need a **Professional** plan (Marketing Hub or Sales Hub Pro, or the Customer Platform trial). If **Automation → Workflows** is missing, your trial is the free plan.
2. Know where the gear icon is (top right). That's **Settings**. Most of Parts 1 and 2 happen there.

---

## Part 1: Properties (the facts your rules read)

A property is one field on a record. Dropdowns are what workflows branch on, so most of these are dropdowns.

### 1.1 Contact properties

Go to **Settings → Data Management → Properties**. Check the object at the top says **Contact properties**. Click **Create property** for each row below.

| Label | Field type | Options (type them exactly) |
|---|---|---|
| ICP fit | Dropdown select | Meets criteria · Doesn't meet criteria · Needs review |
| ICP reason | Single-line text | (none) |
| Employee band | Dropdown select | 1 to 15 · 16 to 50 · 51 to 200 · 201 to 1,000 · 1,001 to 5,000 · 5,001+ |
| HQ region | Dropdown select | US · UK · Ireland · EU · Australia · Other |
| Current helpdesk | Dropdown select | Zendesk · Freshdesk · HubSpot Service Hub · Salesforce Service Cloud · Intercom · Other · No helpdesk yet · Not sure |

For each one: in the **Rules** tab (or "Field rules"), make sure **Show in forms** is ticked for Employee band, HQ region and Current helpdesk. Otherwise they won't appear in the form builder.

Why these: staff count and region come from icp.md Layer 1. Helpdesk comes from Layer 2 and the exclusion list (Intercom means already a customer; Salesforce Service Cloud goes to the Salesforce channel).

### 1.2 Deal properties

Switch the object at the top to **Deal properties**. Create:

| Label | Field type | Options |
|---|---|---|
| Primary pain | Dropdown select | Volume growing faster than the team · Current bot has stalled · Need 24/7 or new languages · EU AI Act chatbot review · Cost to serve |
| Readiness confirmed | Single checkbox | (none) |
| Trial start date | Date picker | (none) |
| Fin lost reason | Dropdown select | Kept the helpdesk's own AI · Chose another AI vendor (Decagon, Sierra, Ada) · Price · Not ready (content or APIs) · No owner to run Fin · Went to Salesforce or Agentforce · Went quiet |

### 1.3 Currency

**Settings → Account Management → Account defaults → Currency**. Make sure the company currency is **USD**. Fin bills "USD only" (company.md C7). Do this before you create any deal.

**Check:** 5 new contact properties and 4 new deal properties show in the property lists.

---

## Part 2: The Fin deal pipeline

A pipeline tracks one sale. Each stage is something the buyer has done, not something you did ("email sent" is an activity, not progress).

1. **Settings → Data Management → Objects → Deals → Pipelines** tab.
2. Click **Create pipeline**. Name it **Fin**.
3. Set these stages and win % in this order. Delete any extra default stages.

| Stage | Win % | Move here when the buyer... |
|---|---|---|
| Discovery held | 10% | Talked through volume, channels and the AI they use now |
| Readiness confirmed | 20% | Help center is current, APIs exist, someone will own Fin |
| Trial on real conversations | 50% | Is running Fin on their own helpdesk and measuring resolution rate |
| Business case and pricing | 70% | The economic buyer is reviewing resolution rate against cost to serve |
| Contracting | 90% | Agreed terms; order form out for signature |
| Closed won | 100% | Signed |
| Closed lost | 0% | Said no, or went quiet |

4. Save.
5. Optional but worth it: click **Edit stage properties** (or the stage's settings) and make these required when a deal enters the stage: **Primary pain** at Discovery held, **Readiness confirmed** at Readiness confirmed, **Trial start date** at Trial on real conversations, **Amount** at Business case and pricing, **Fin lost reason** at Closed lost.

Win % are starting guesses to tune later, not research facts. The stage order comes from how Fin customers bought: no migration first (company.md C12), then proof on real conversations (Vanta tested 400, customers.md K9).

**Check:** under Deals you can switch between the default pipeline and **Fin**.

---

## Part 3: Lifecycle stages, the demo form and the segments

### 3.1 Lifecycle stages

**Settings → Data Management → Objects → Contacts → Lifecycle stage**. Leave HubSpot's default stages as they are. You're not changing anything here; you're checking that Lead, Marketing qualified lead, Sales qualified lead, Opportunity and Customer exist. Their meaning for Fin is written in `crm-rules.md` section 3.

### 3.2 The demo form

1. **Marketing → Forms → Create form**. Choose **Embedded form**, then **Blank template**.
2. Name it **Fin Demo Request**.
3. Fields, each set to **Required**: First name, Last name, Email, Company name. (Mock build: the three fit facts are not on the form. You fill them in on each contact, see Part 6.) For the Clay round, add **Website** (Part 8).
4. In the form's **Options** (or Settings) tab, check **Set contact lifecycle stage** to **Lead**, if your version shows it. It's the default anyway.
5. **Do not block free email domains.** The class form did, but Workflow 1 sends personal emails to Needs review instead, so you can test with a Gmail address too.
6. Click **Publish** (or Update). Copy the **share link** (sometimes under "Share" as a standalone page). You'll submit test entries through it.

### 3.3 Segments (queues)

**CRM → Segments** (older accounts call this **Lists**) **→ Create segment → Contacts → Active**.

| Name | Filter |
|---|---|
| Fin · Needs review | ICP fit is any of Needs review |
| Fin · MQL no owner | Lifecycle stage is any of Marketing qualified lead AND Contact owner is unknown |

Both show 0 for now. That's right.

---

## Part 4: Workflow 1, Fin · Demo request → MQL

This is the handoff. The lifecycle moves because a rule says so, someone owns the lead, and there's a next step with a due date.

### 4.1 Create it and set the trigger

1. **Automation → Workflows → Create workflow → From scratch**.
2. Type: **Contact-based**. You can't change this later.
3. Name it **Fin · Demo request → MQL** (click the pencil by "Unnamed workflow").
4. Click **Set up triggers → When filter criteria is met**. Add five filters, all joined by AND:
   - **Form submission**: Contact has filled out **Fin Demo Request** (any page)
   - **Lifecycle stage** is any of **Lead**
   - **Employee band** is known
   - **HQ region** is known
   - **Current helpdesk** is known
5. Save the trigger. The contact enrols the moment the last of the three fit facts is filled in, so you don't need a delay step.

### 4.2 Branch on the ICP rule

Click **+** under the trigger → **Branch** → **Based on filter criteria** (it may be called "If/then branch with filters"). You'll add three branches. **Order matters:** a contact goes down the first branch it matches, so add them in this order.

| # | Branch name | Filter |
|---|---|---|
| 2 | Intercom or Salesforce | Current helpdesk is any of Intercom, Salesforce Service Cloud |
| 3 | Too small or out of region | Employee band is any of 1 to 15 **OR** HQ region is any of Other (use "OR" to add a second filter group) |
| 4 | Helpdesk unknown | Current helpdesk is any of Not sure |
| None met | (leave the default "None met" branch) | Everyone else: this is the fit path |

Numbering starts at 2 to match `crm-rules.md`. Check 1 (personal email) is off in the mock build because your friends will use personal emails. In a live build you'd add it first: Email domain is any of gmail.com, yahoo.com, hotmail.com, outlook.com, icloud.com → Needs review.

### 4.3 Actions in each branch

Under each branch, click **+** and add these actions. For **Set property value**, pick the property, then the value.

**Branch 2, Intercom or Salesforce**
- Set property value: ICP fit = Doesn't meet criteria
- Set property value: ICP reason = `Intercom or Salesforce helpdesk: expansion or Salesforce channel, not new business`
- Set property value: Lead status = Unqualified

**Branch 3, Too small or out of region**
- Set property value: ICP fit = Doesn't meet criteria
- Set property value: ICP reason = `15 or fewer staff (startup program) or outside target regions`
- Set property value: Lead status = Unqualified

**Branch 4, Helpdesk unknown**
- Set property value: ICP fit = Needs review
- Set property value: ICP reason = `Helpdesk unknown: confirm before routing`
- Edit record: Lead status → **Clear property value** (added in the Clay round, so a re-scored contact doesn't keep an old Unqualified)

**None met (the fit path).** Add in this order. The owner must be set before the task, or the task has no one to go to.
1. Set property value: ICP fit = Meets criteria
2. Set property value: ICP reason = `16+ staff, target region, helpdesk Fin runs on`
3. Set property value: Lifecycle stage = **Marketing qualified lead**
4. **Rotate record to owner**: pick yourself. Leave **Overwrite current owner** off, so a contact that already has an owner keeps them.
5. **Create task**: Type **Call**. Title: `Call` then insert the token First name (click "Contact tokens" / "Insert") then ` about their Fin demo`. Due: **1 business day**. Assigned to: **Contact owner**. Priority: High.
6. **Send internal notification** (in-app or email) to **Contact owner**. Message: `New Fin MQL: [First name] at [Company name]. Why: [ICP reason]`, using tokens for the brackets. Tick the option to include a link to the record if you see it.

Lifecycle stays Lead in branches 2 to 4. Needs review contacts have no owner on purpose: a person checks the **Fin · Needs review** segment and decides.

### 4.4 Settings, then turn it on

1. Open the workflow's **Settings** tab (or the trigger's **Re-enrollment** option). Re-enrollment: **off** for now (Part 8.5 turns it on).
2. Leave it **off** until you've done the first test in Part 6. HubSpot has a **Test** button at the top: pick a contact and step through it without changing real data. Use it once you've submitted a test entry.
3. Click **Review and publish**. If HubSpot asks whether to enrol contacts that already meet the trigger, choose **Yes** so your test entries go through.
4. Turn it on.

---

## Part 5 (extension): Workflow 2, Fin · SQL → deal

Joins lifecycle to the pipeline. A person decides the lead is real after a call; the system opens the deal so nothing gets lost.

1. **Create workflow → From scratch → Contact-based**. Name: **Fin · SQL → deal**.
2. Trigger: **When filter criteria is met**: Lifecycle stage is any of **Sales qualified lead**.
3. **+ → Create record → Deal**:
   - Deal name: the **contact's** Company name token (Contact → Company name, not the associated company's name), then ` · Fin AI Agent`. In the mock build every test email is on example.com, so all test contacts share one HubSpot company called "example.com"; the contact's own Company name field keeps deal names distinct
   - Pipeline: **Fin**. Deal stage: **Discovery held**
   - Amount: **leave blank**. Volume isn't known until discovery, and we don't invent numbers
   - Deal owner: **Contact owner**
   - Associations: the enrolled contact, and their associated company
4. **+ → Create task**: `Estimate monthly outcomes and set Amount (outcomes × $0.99 × 12; floor about $594 a year)`, assigned to Contact owner, due in 3 business days. (Pricing: company.md C7; 50-outcome monthly floor: company.md C7, C12.)
5. **+ → Set property value**: Lifecycle stage = **Opportunity**.
6. Re-enrollment off. Publish, enrol existing contacts, turn on.

To test: open your fit test contact (now an MQL), set **Lifecycle stage** to **Sales qualified lead** by hand. That's you as the rep after a good discovery call. Within a minute or two, a deal should appear in the Fin pipeline.

---

## Part 6: Test, one that should qualify and one that shouldn't

The deck asks for one of each. Mock build: send the form's share link to friends. Each fills in their name, email and a company name (a made-up company is fine). Then, for each contact that arrives, open it in **CRM → Contacts** and fill in the three fit facts yourself, as Clay would in a live build. Plan the mock values so you get at least one of each result:

| Test | Employee band | HQ region | Current helpdesk | Expected result |
|---|---|---|---|---|
| A: should qualify | 51 to 200 | UK | Zendesk | ICP fit = Meets criteria, Lifecycle = MQL, owner = you, call task due tomorrow, notification |
| B: should not | 1 to 15 | US | Intercom | ICP fit = Doesn't meet criteria (the Intercom branch wins, it's first), Lead status = Unqualified, Lifecycle stays Lead, no task |
| C (optional) | 201 to 1,000 | EU | Not sure | ICP fit = Needs review, shows in the Fin · Needs review segment |

Your friends' names and emails are real personal data. Keep them in HubSpot, out of the public GitHub repo, and blur emails in any Build Log screenshot.

Then check:
1. Open each contact (**CRM → Contacts**, search the email). Look at ICP fit, ICP reason, Lifecycle stage, Lead status, Contact owner and the **Tasks** card on the right.
2. Open the workflow → **History** (or "Enrollment history"). Each test should show which branch it took.
3. **Fin · MQL no owner** should still be 0.
4. If you built Workflow 2: set test A to Sales qualified lead and check the deal.

Take screenshots of: test A's contact record (fit, stage, owner, task), test B's record, the workflow canvas, the workflow history, and the Fin pipeline. Those are your Build Log evidence.

---

## Part 7 (extension): Reports and a dashboard

**Reporting → Reports → Create report → Custom report builder**. A report should answer a question.

| Report | Build | Question it answers |
|---|---|---|
| Demo requests by ICP fit | Contacts, filter: filled out Fin Demo Request; group by ICP fit | Is the rule letting the right people through? |
| Demo requests by lifecycle stage | Same contacts, group by Lifecycle stage | How many became MQLs, and how many stayed Leads? |
| Fin deals by stage | Deals, filter: Pipeline is Fin; group by Deal stage; show Amount | What's in the pipeline, and where? |

Save all three to a new dashboard named **Fin · Week 3**.

---

## Part 8: Clay fills the three fit facts (built 2026-11-25)

The class build sent each record to Clay. This part does the same, so the hand step in Part 6 goes away. Columns, run conditions and costs are in `crm-rules.md` section 8.

**8.1 Connect HubSpot in Clay.** Clay → Settings → Connections → HubSpot. Sign in to the trial portal.

**8.2 Clay table with a webhook source.** New workbook **Fin · Demo request ICP check**, table **Demo Request**, source **Webhook**. Copy the webhook URL. Turn on **Auto-run**.

**8.3 HubSpot sends each demo request to Clay.** New contact workflow **Fin · Demo request → Clay**: trigger **Form submission: Fin Demo Request** (event trigger); action **Send a webhook**, POST to the Clay URL, body with `email`, `website`, `hs_object_id`. Test it: Clay replies "OK" with status 200 (HubSpot says "invalid JSON"; that is harmless). In Clay, click the first cell and add Email, Website and Hs Object Id as columns.

**8.4 Clay columns, in this order.** Check each on one row before the next.
1. **Enrich company** (Company Profile waterfall), input **Website**. From its result add **Country** and **Employee Count** as columns.
2. **Employee Band**, a Formula column. Clay formulas don't allow self-calling functions, so wrap the column in an array:
   `[Employee Count].map(n => !n ? "" : n <= 15 ? "1 to 15" : n <= 50 ? "16 to 50" : n <= 200 ? "51 to 200" : n <= 1000 ? "201 to 1,000" : n <= 5000 ? "1,001 to 5,000" : "5,001+")[0]`
3. **HQ Region**, a Formula column on Country: US, GB or UK, IE, AU, the 26 other EU codes → EU, else Other (full formula in Clay).
4. **Current Helpdesk**, Use AI → **Web research (Claygent)**, model Auto. The prompt asks for public evidence only and one of the 8 dropdown values, "Not sure" when unclear. Output field **Helpdesk** (Text). Run condition, typed in the **code box**, not the description box (Clay rewrites the formula from the description if you click Regenerate): `{{Website}}?.includes(".") && {{Employee Band}}`.
5. **Updated Hubspot Contact**, HubSpot **Update object**: object type Contact, Object ID = Hs Object Id. Map **Employee band**, **HQ region**, **Current helpdesk** (Current Helpdesk → Helpdesk). These are dropdowns in HubSpot: click the gear and switch each to **Text with tokens** before typing `/`, or you can only pick fixed values. Run condition: `{{Hs Object Id}} && {{Employee Band}} && {{HQ Region}} && {{Current Helpdesk}}`.

**8.5 Let Workflow 1 re-score.** Workflow 1 → trigger → **Settings** → **Re-enroll** on, ticking Employee band, HQ region and Current helpdesk. When asked, choose **Save and don't enroll existing contacts**. Add the Lead status clear to branch 4 (Part 4.3).

**8.6 Turn on and test.** Turn on **Fin · Demo request → Clay**. Results from 2026-11-25:

| Contact | Website | Clay result | Workflow 1 | After human review |
|---|---|---|---|---|
| New friend submission | a UK engineering firm | 5,001+, UK, Not sure | Needs review, with no hand step | (not reviewed) |
| Mock contact | discord.com | 5,001+, US, Not sure | Needs review | Help center source showed Zendesk → set Zendesk → Enroll → **MQL**, owner, call task due next business day |
| Mock contact | kraken.com | 1,001 to 5,000, US, Not sure | Needs review | (not reviewed) |
| Mock contact | paystack.com | 201 to 1,000, **US**, Not sure | Needs review | Paystack is based in Lagos → set HQ region Other → Enroll → **Doesn't meet** (outside target regions) |

To test a mock contact, type a real website into its Clay row (Website cell). To re-score a contact whose fields were already filled, use Workflow 1's **Enroll** button.

**Watch the credits.** The first run sent all 37 existing contacts to Clay. HubSpot had set the mock contacts' Website to `example.com` (from the email domain); the company lookup found nothing, but Claygent still ran on 31 rows (about 60 credits) because its condition only checked for a dot. Hence the `&& {{Employee Band}}` in step 4.

**Still open:** funding over $10M (company.md C13) and staffing or outsourcing companies (exclusion-list.md) are not checked. Outbound into HubSpot (W3 "Ready for Outreach" people as Leads) is not built.

---

## Part 9: Submit

1. Build Log (due Fri 27 Nov, 11:59 PM WAT): workflow name, the rule (link `context/docs/crm-rules.md` on GitHub), screenshots from Part 6, one line on what qualified and why.
2. Optional, from the class: add Oyinlola as a viewer in your HubSpot (**Settings → Users & Teams → Invite user**) so she can see the build.
3. Stuck? Post in the cohort community with the workflow name, the test record and a screenshot of its history.

---

## If something goes wrong

| What you see | Do this |
|---|---|
| A field is missing in the form builder | The property's "Show in forms" rule is off (Part 1.1) |
| Nobody enrolled | The form was submitted before the workflow was on. Turn it off and on, choosing "enrol existing contacts" |
| Test B became an MQL | The branches are in the wrong order, or branch 2 or 3's filter is wrong. The fit path must be "None met" |
| The task has no owner | Rotate record to owner must come before Create task |
| A contact went through twice | Re-enrollment is on. That's expected after Part 8. Before Part 8, turn it off |
| Clay wrote the fields but ICP fit didn't change | Re-enrollment is off, or the values changed from one known value to another. Use Workflow 1's **Enroll** button |
| A Clay formula shows "Failed to parse formula" | Self-calling functions aren't allowed. Use the `[column].map(x => ...)[0]` form in Part 8.4 |
| A Clay column only runs on one row | The run condition was written by Clay's AI (for example `includes("vanta.com")`). Fix it in the code box |
| Workflows menu is missing | Your trial is on the free plan. Start a Pro trial |
| The deal has no company | The contact had no associated company. HubSpot links companies by email domain; example.com may create an "example.com" company, which is fine for a test |
| Amounts show in another currency | Set USD before creating deals (Part 1.3) |
