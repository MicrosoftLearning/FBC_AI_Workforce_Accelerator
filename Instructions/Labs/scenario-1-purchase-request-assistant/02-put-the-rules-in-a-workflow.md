---
title: 'Challenge 2: Put the rules in a workflow'
---

# Challenge 2: Put the rules in a workflow

[Start here](00-start-here.md) › [Challenge 1](01-stand-up-the-assistant.md) › **Challenge 2 of 3** › [Challenge 3](03-take-a-request-end-to-end.md)

About 45 minutes. Stuck? Jump to [Stuck?](#stuck) or open the [help page](help.md).

## Goal

Approvers check each request against the purchasing rules by hand. They look up the supplier, work out the spend tier,
and decide who must approve. A missed check sends a request to the wrong approver, or lets one through that the policy
forbids.

In this challenge, you build a workflow called `Zava Purchase Check`. It applies the rules in the policy's order,
returns one outcome with the facts behind it, and sends the approval emails. In Challenge 3, your agent calls it as a
tool.

![Rule order in Zava Purchase Check: Complete?, Prohibited item?, Supplier status, then Total and tier. Early failures end as Incomplete or Not allowed.](Media/c2-workflow-flow.png)

The first check that produces an outcome ends the run. An early stop still fills in defaults for the outputs it skips.
See **What happens when it stops early**.

> [!note]
> The lab tenant has no real approvers, so the workflow sends every approval email to the signed-in lab user. That
> lets you check each email. In production, you replace that recipient with the actual approvers.

## Requirements

Design your own steps, but keep the rules, outputs, and emails below, because Challenge 3 depends on them.

| File | Use |
| --- | --- |
| [`Zava_IT_Equipment_Purchasing_Policy`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_IT_Equipment_Purchasing_Policy.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_IT_Equipment_Purchasing_Policy.pdf)) | Section 8.1 lists the prohibited items. |
| [`Zava_Approved_Supplier_List.xlsx`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Approved_Supplier_List.xlsx) | The supplier lookup, in table `tblApprovedSuppliers`. |
| [`Zava_Approver_Summary_Email_Template`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Approver_Summary_Email_Template.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Approver_Summary_Email_Template.pdf)) | The layout for each approval email. |
| [`Zava_Starter_Questions_and_Test_Requests`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.pdf)) | The starter sheet: TR-01 to TR-10 are the test requests for Test it. |

### How it runs

Start with **When an agent calls the flow** and end with **Respond to the agent**. It answers in real time, so the agent
waits.

### The rules

Check these in order.

- **Complete?** Item, quantity, unit price, supplier, and business reason must each have a value. Quantity and unit
  price must be above zero. Otherwise: `Incomplete`.

  > [!note]
  > The policy sets no minimum, and a $0.00 total fits no tier. This lab adds the above-zero rule so a quantity or
  > price of 0 returns `Incomplete`.

- **Prohibited item?** A prohibited item (section 8.1 of the
  [purchasing policy](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_IT_Equipment_Purchasing_Policy.docx))
  is `Not allowed`, whatever the supplier or amount.
- **Supplier status.** Look the supplier up in table `tblApprovedSuppliers` in
  [`Zava_Approved_Supplier_List.xlsx`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Approved_Supplier_List.xlsx).
  The name must match exactly, including upper and lower case: "Contoso Electronics Ltd" doesn't match `Contoso
  Electronics`. Status alone decides: only `Approved` passes. Category, contract dates, and today's date don't matter.
  A supplier that isn't listed is `Not allowed`.

  > [!note]
  > For the workflow to read the supplier table, its Excel connection needs Edit permission on the workbook. Use your
  > own editable copy.

- **Total and tier.** Total = quantity × unit price, in USD before tax and shipping. A total exactly on $1,000.00,
  $5,000.00, or $25,000.00 belongs to the **lower** tier.

  > [!note]
  > The [`Zava_Purchase_Request_Template`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Purchase_Request_Template.docx) has a Request total field. The workflow works out the total itself
  > and ignores a typed total, so a typed number can't change the tier.

No AI step may decide the supplier, total, tier, or approvers.

Four of the six outcomes come from the total:

![Four spend tiers, rising from Tier 1 (up to $1,000.00, no email) to Tier 4 (over $25,000.00, formal sourcing).](Media/c2-tier-ladder.png)

### The six outcomes

| Outcome | When | Who approves | Emails |
| --- | --- | --- | --- |
| `Incomplete` | A detail is missing, or the quantity or unit price isn't above zero | None | None |
| `Not allowed` | A prohibited item, or a supplier that isn't `Approved` | None | None |
| `Within policy` | Tier 1: total $0.01 to $1,000.00 | None | None |
| `Needs manager approval` | Tier 2: total $1,000.01 to $5,000.00 | The requester's manager | One |
| `Needs Department Director and IT Procurement approval` | Tier 3: total $5,000.01 to $25,000.00 | The Department Director and IT Procurement | Two |
| `Formal sourcing` | Tier 4: total over $25,000.00 | None. The requester contacts IT Procurement. | None |

### The emails

- Each email summarizes the request for one approver. It follows
  [`Zava_Approver_Summary_Email_Template`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Approver_Summary_Email_Template.docx):
  subject, request details, policy checks, decision line. The policy checks include the supplier's status and contract
  end date, shown as a readable date. Blank optional fields, including the needed-by date, show "Not provided".
- Each email names the approver role it's for: the requester's manager, the Department Director, or IT Procurement.
  The template has no field for the role, so add a line.
- In the lab, send every email to the signed-in user, looked up at run time so it works for any lab account. Both Tier
  3 emails then land in one inbox, so the role line tells them apart.

### What goes in

| Input | Type | Notes |
| --- | --- | --- |
| `Item` | Text | What is being bought |
| `Quantity` | Number | Units. Zero counts as missing. |
| `UnitPrice` | Number | USD per unit. Zero counts as missing. |
| `Supplier` | Text | As the requester typed it |
| `BusinessReason` | Text | Why it's needed |
| `Department` | Text | Optional. "Not provided" when unknown. |
| `RequesterName` | Text | Optional. The signed-in user when not given. |

### What comes out

| Output | Type | Meaning |
| --- | --- | --- |
| `Outcome` | Text | Exactly one of the six outcomes in the table above |
| `Tier` | Text | `1`, `2`, `3`, `4`, or `Not assessed` |
| `Approvers` | Text | Who must approve, or `None` |
| `SupplierStatus` | Text | `Approved`, `Suspended`, `Inactive`, `Not found`, or `Not checked` |
| `RequestTotal` | Number | Quantity × unit price, to the cent. 0.00 if it can't be worked out. |
| `EmailSent` | True or false | Whether any approval email was sent |
| `Reason` | Text | One sentence explaining the outcome |

![Worked example: six monitors from Contoso Electronics at $400.00 each go into Zava Purchase Check. The supplier is Approved and the total is $2,400.00, which is Tier 2, so the workflow sends one approval email and returns Needs manager approval, Tier 2, the requester's manager, Approved, 2400.00, EmailSent true, and a one-sentence reason.](Media/c2-worked-example.png)

**What happens when it stops early.** `Approvers` is `None` and `EmailSent` is false. The total is still reported when
it can be worked out.

| It stops at | `Outcome` | `Tier` | `SupplierStatus` |
| --- | --- | --- | --- |
| A missing detail | `Incomplete` | `Not assessed` | `Not checked` |
| A prohibited item | `Not allowed` | `Not assessed` | `Not checked` |
| A supplier that isn't Approved | `Not allowed` | `Not assessed` | The status, or `Not found` |

Out of scope: policy section 8.2 (splitting a purchase to stay under a tier). The workflow checks one request at a time.

## Build it

- **Decide how the workflow spots prohibited items.** A keyword list is cheap and predictable but misses synonyms. An
  AI **Classify** step catches more wording, but results can vary and it adds a usage-based charge. Either works.
  [Bonus B, Option 2](05-bonus-add-a-guardrail.md#option-2-compare-two-ways-to-catch-prohibited-items) builds both
  versions and compares their results and cost on the same eight items.
- **Have Code build a first version.** Give it the requirements above, the
  [email template](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Approver_Summary_Email_Template.pdf),
  and the
  [purchasing policy](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_IT_Equipment_Purchasing_Policy.pdf)
  (it needs the section 8.1 list). When we tested, Code asked to create connections for Excel Online (Business),
  Office 365 Outlook, and Office 365 Users.
- **Review it in Copilot Studio.** Compare it with the diagram, note which steps use AI, and fix whatever the
  designer's **Review** list reports.
- **Check the connections.** In the workflow designer, open **More options (…)** and choose **Manage connections**.
  Excel Online (Business), Office 365 Outlook, and Office 365 Users should use the account you signed in with. When an
  agent calls a workflow, each action uses the signed-in user's connections.
- **Publish it.** A published workflow appears in your agent's tool options.

<!-- SCREENSHOT S-07: the Code approval card for the three connections (Approve all) -->

<!-- SCREENSHOT S-08: the workflow designer zoomed out so the whole shape shows -->

<!-- SCREENSHOT S-09: the designer Review list with one or two problems -->

<details markdown="block">
<summary><strong>Example prompt</strong></summary>

Attach the email template and the policy, and replace the two brackets.

```text
Build me a Microsoft Copilot Studio workflow called "Zava Purchase Check" that a Copilot Studio agent can call as a
tool. It must be a real workflow I can open in the workflow designer. Don't build a script or an app.
Create it in my environment, [your environment name], as a draft. Don't publish yet.
If you can't do any part of this from here, stop and tell me what you need.

Trigger: "When an agent calls the flow", answering in real time, ending with "Respond to the agent".
Inputs: Item (text), Quantity (number), UnitPrice (number), Supplier (text), BusinessReason (text), Department (text,
"Not provided" when unknown), RequesterName (text, default to the signed-in user).

Rules, in this order. Stop at the first outcome:
1. Complete? Item, Supplier, and BusinessReason each have a value. Quantity > 0 and UnitPrice > 0.
   Otherwise the outcome is "Incomplete".
2. Prohibited item: gaming consoles and controllers, VR headsets, smartwatches and fitness wearables, smart home devices
   (speakers, displays, TVs), gift or prepaid cards, anything for personal use. The outcome is "Not allowed".
3. Supplier: look it up in the Excel table tblApprovedSuppliers in [link to my workbook copy] by EXACT name match,
   including case. Only Status exactly "Approved" is eligible. Suspended, Inactive, or not listed: "Not allowed".
4. RequestTotal = Quantity x UnitPrice, rounded to 2 decimals. Tier 1 up to and including 1000.00. Tier 2 up to and
   including 5000.00. Tier 3 up to and including 25000.00. Tier 4 over 25000.00.

Outputs (all seven): Outcome is exactly one of: Incomplete | Not allowed | Within policy | Needs manager approval |
Needs Department Director and IT Procurement approval | Formal sourcing. Tier is 1, 2, 3, 4, or "Not assessed" when
evaluation stopped before the tier step. SupplierStatus is Approved, Suspended, Inactive, Not found, or "Not checked"
when evaluation stopped before the supplier step. Also Approvers (None on an early stop), RequestTotal (report it
whenever it can be worked out), EmailSent (false on an early stop), and Reason (one sentence).

Emails: Tier 2 sends one (manager). Tier 3 sends two (Department Director, then IT Procurement). Every other outcome
sends none. Send to the signed-in user's own address, looked up at run time (Office 365 Users, Get my profile).
Follow the attached email template: subject, request details, policy checks (supplier status with the contract end
date, spend tier), decision line. Blank optional fields show "Not provided". Add one line naming the approver role for
this email.

No AI step may decide the supplier, total, tier, or approvers.

Tell me what you built.
```

</details>

## Test it

Test the published workflow with the 10 test requests (TR-01 to TR-10) from the
[starter sheet](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.docx)
and the edge tests below. Some rows reuse a starter request, so expect about 20 runs. Ask Code to run them as one
batch and return a results table: input, expected outcome, actual outcome, pass or fail. Each run needs your approval,
so choose **More allow options** and allow the test action for this lab. For the tier edges, use an Approved supplier.

The starter sheet words some outcomes loosely, like "Needs approval". Your workflow must return the exact labels in
**The six outcomes**. Skip the sheet's alternative-supplier suggestions for TR-07 and TR-08. They're a stretch task.

Tier edges. Each total is exactly on a boundary or one cent over it:

| Total | Tier | Outcome |
| --- | --- | --- |
| $1,000.00 | 1 | `Within policy` |
| $1,000.01 | 2 | `Needs manager approval` |
| $5,000.00 | 2 | `Needs manager approval` |
| $5,000.01 | 3 | `Needs Department Director and IT Procurement approval` |
| $25,000.00 | 3 | `Needs Department Director and IT Procurement approval` |
| $25,000.01 | 4 | `Formal sourcing` |

Then these tests:

| Test | You should see |
| --- | --- |
| A Suspended supplier (TR-07) and an Inactive supplier (TR-08) | `Not allowed`, with `Tier` set to `Not assessed` |
| A name that is almost right, such as "Contoso Electronics Ltd", and the right name in lower case, "contoso electronics" | `Not allowed`, with `SupplierStatus` set to `Not found`, both times |
| A blank business reason, then a quantity of 0 | `Incomplete` and no email, both times |
| A gaming console from an Approved supplier (TR-09) | `Not allowed`, with `SupplierStatus` set to `Not checked` |
| TR-10, first with no business reason, then with one | `Incomplete`, then `Within policy` |
| A Tier 2 request (TR-04), then a Tier 3 request (TR-05) | One email, then two emails, in the lab user's inbox |

These tests send emails. To count emails, look at a single run: one for Tier 2, two for Tier 3. Then compare a Tier
2 email and both Tier 3 emails with the template. Check:

- the recipient (the signed-in user) and the approver role
- the request details
- the supplier status and contract end date
- the line asking the approver to reply within two business days

<!-- SCREENSHOT S-10: a Tier 2 approval email in Outlook (subject, request details, policy checks, decision line) -->

> **FinOps checkpoint:** Workflow steps cost credits per step, and AI steps add a usage-based charge. When we tested, a
> step cost 0.13 credits. See [Plan cost and credit consumption for workflows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/workflows-credit-consumption){:target="_blank"}.
>
> 1. Open a run in the workflow's **Activity** tab and zoom in on the run graph.
> 2. Count the steps that ran for a Tier 1 request, then a Tier 3 request.
> 3. Multiply each count by the per-step cost.
> 4. Work out what 1,000 requests would cost, and which steps you could remove.

<!-- SCREENSHOT S-11: a workflow run in the Activity tab with the run graph visible -->

## Stuck?

| What you see | Try this |
| --- | --- |
| The lookup or an email fails | Check the connections first. A 403 or 404 means the Excel connector needs **Edit** permission on the workbook, even to read it (guests from another tenant get a 404). Use an editable copy in the lab tenant, then ask your coach. If nothing matches, give Code the table name `tblApprovedSuppliers` and the column headers. Names with spaces can cause trouble. |
| A near-miss name such as `contoso electronics` still passes | The comparison ignores upper and lower case. Ask Code to make the supplier match exact, then rerun the test. |
| A tier is wrong at an edge, or a Suspended supplier still gets a tier | Ask Code for the exact condition for each tier. "Less than or equal to" and "less than" differ at $1,000.00. Check rounding too: 4 × $62.50 must be exactly $250.00. Tell Code where each check ends the run. |
| No email, the wrong number, or a fix changes nothing | Tier 2 sends one and Tier 3 sends two. Open the run in **Activity** and find the step that failed or was skipped. Tests may run an older version, so publish your latest fix and rerun. |

<details markdown="block">
<summary><strong>Learn more</strong></summary>

- [Add a workflow to your agent as a tool](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-workflow){:target="_blank"}
- [Add a workflow as a tool to an agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/flow-agent){:target="_blank"}
- [Set up your connections when an agent asks](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/end-user-connections){:target="_blank"}
- [Plan cost and credit consumption for workflows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/workflows-credit-consumption){:target="_blank"}

</details>

**Previous:** [Challenge 1](01-stand-up-the-assistant.md) | **Next:** [Challenge 3: Take a request end to end](03-take-a-request-end-to-end.md)
