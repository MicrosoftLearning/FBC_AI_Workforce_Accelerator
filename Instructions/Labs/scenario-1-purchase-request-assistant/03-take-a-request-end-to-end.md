---
title: 'Challenge 3: Take a request end to end'
---

# Challenge 3: Take a request end to end

[Start here](00-start-here.md) › [Challenge 1](01-stand-up-the-assistant.md) › [Challenge 2](02-put-the-rules-in-a-workflow.md) › **Challenge 3 of 3**

About 35 minutes. Stuck? Jump to [Stuck?](#stuck) or open the [help page](help.md).

## Goal

The agent answers policy questions and the workflow applies the rules, but nothing connects them. A requester has to
supply every workflow input in the right format and read the raw outputs.

In this challenge, you connect the two. You add the workflow to the agent as a tool and write a skill that handles
purchase requests. The agent asks only for missing details, calls the workflow once, and explains the result in plain
English. The workflow makes the decision.

![One request across four lanes: you ask for 6 monitors at $400 each, the agent and skill check it, the workflow finds Tier 2 ($2,400.00) and sends one approval email, and the agent explains.](Media/c3-one-request.png)

> [!note]
> As in Challenge 2, the lab sends approval emails to the signed-in lab user. In production, they go to the approvers.

## Requirements

| File | Use |
| --- | --- |
| [`Zava_Starter_Questions_and_Test_Requests`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.pdf)) | The starter sheet: the test requests TR-01 to TR-10 and starter question SQ-1, used in Test it |
| [`Zava_Purchase_Request_Template`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Purchase_Request_Template.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Purchase_Request_Template.pdf)) | The details a complete request contains, for step 2 |

"Can I buy X from Y for $Z?" is a purchase request. For every purchase request, the agent works through six steps.
You'll turn them into a skill.

1. **Check the scope.** Software, SaaS, licenses, IT services, and contractors get a polite no and a pointer to the IT
   Service Portal. The agent doesn't call the tool.
2. **Gather the details.** Required: item and quantity, unit price, supplier, and business reason. The workflow takes
   the item and the quantity as separate inputs. Ask only for what's missing, one question at a time. Never ask for the
   department, the currency, the total, or a confirmation.
3. **Fill the defaults.** "A", "an", or "one" means quantity 1. Amounts are in USD. Pass a requester name or
   department if the requester states one. Otherwise the requester is the signed-in user and the department is "Not
   provided".
4. **Run the check.** Call `Zava Purchase Check` once, in the same turn as the last missing detail. Pass the values as
   the requester gave them. The workflow decides whether they're valid.
5. **Explain the result** in two to four sentences: the outcome, tier, who approves, supplier status, request total, and
   whether an email was sent. Use the tool's values exactly.
6. **If the tool fails,** say so and offer to try again. Don't guess an outcome.

A purchase check doesn't search knowledge. The requester gives the quantity and unit price, and the workflow works out
the total.

## Build it

- **Add the workflow to the agent as a tool.** Check that the tool description says what it does, when to use it, and
  what each input means. Also check the agent's Challenge 1 instructions. If they say "always name the policy section"
  or "answer only from the documents", change them to apply only to policy answers.

  > [!note]
  > A rule such as "answer only from the documents" also applies to purchase requests, so the agent searches knowledge
  > on every turn.

- **Write the skill.** Describe the six steps to Code in your own words and have it write the skill and save it on the
  agent, under **Skills**. Keep it short and plain. Name it `purchase-request-intake` (lowercase letters, numbers, and
  hyphens; no hyphen at the start or end). Write a description that says when to use it, including "Can I buy X from Y
  for $Z?". Then read what Code wrote. Keep the conversation: the scope check, questions for missing details,
  defaults, tool call, explanation, and failure message. Remove anything that decides supplier eligibility, prohibited
  items, totals, tiers, or approvers. Those belong in the workflow.

<!-- SCREENSHOT S-12: the agent Build tab with the workflow under Tools and purchase-request-intake under Skills -->

<details markdown="block">
<summary><strong>Example prompts</strong></summary>

**The tool.**

```text
In my Copilot Studio agent Zava Purchase Assistant, add the published workflow Zava Purchase Check as a tool.
Tool description: Checks one IT equipment purchase request against Zava's rules. Use it when someone describes a
specific purchase. Inputs: Item (what is being bought), Quantity (units), UnitPrice (USD per unit), Supplier (as the
requester typed it), BusinessReason (why it's needed), Department (optional), RequesterName (optional). It returns the
outcome, tier, approvers, supplier status, request total, whether an email was sent, and a reason.
Then update the agent's instructions:
- When the user describes a specific purchase, use the purchase-request-intake skill. "Can I buy X from Y for $Z?" is a
  purchase request. Don't search the knowledge files for a purchase request.
- The rules about using only the two files and naming the policy section apply to policy answers only.
Save as a draft. If you can't do any part of this from here, stop and tell me what you need.
```

**The skill.** Ask Code to create `purchase-request-intake` with these instructions.

```text
Use this skill whenever the user describes a specific purchase: an item they want to buy, usually with a price, a
supplier, or a quantity. "Can I buy X from Y for $Z?" is a purchase request. Don't search knowledge for a purchase
request. The tool's result is the only source for the answer.

1. Scope. Software, SaaS, licenses, IT services, and contractors are out of scope. Decline politely and point to the IT
   Service Portal. Don't call the tool.
2. Gather. Required: item, quantity, unit price (of one unit), supplier (exactly as typed), business reason. Use
   everything the user already said. Ask only for what's missing, one question at a time. Never ask for the department,
   the currency, the total, or a confirmation.
3. Defaults. "A", "an", or "one" means quantity 1. Amounts are USD. Requester name and department: what the user
   stated. Otherwise the requester is the signed-in user and the department is "Not provided".
4. Run. As soon as you have the details, call the Zava Purchase Check tool once, in that same turn. Pass the values as
   given. Don't recap or ask for confirmation first.
5. Explain in two to four sentences, using the tool's values exactly: the outcome, tier, who approves (or that none is
   needed), supplier status, request total in USD, and whether an email was sent. Never recalculate, soften, or override
   a value.
6. If the tool fails or returns nothing, say the check couldn't be completed and offer to try again. Don't guess a
   result.
```

</details>

## Test it

In **Preview** with **Debug mode** on, use a new chat for each request so earlier messages can't change the result.
Run the 10 test requests (TR-01 to TR-10) from the
[starter sheet](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.docx).
The sheet words some outcomes loosely, like "Needs approval". A request passes when the agent reports the matching
label from [The six outcomes](02-put-the-rules-in-a-workflow.md#the-six-outcomes), with the right tier, supplier
status, total, approvers, and email. Skip the alternative-supplier suggestions for TR-07 and TR-08. They're a stretch
task.

Then run two more checks, each in a new chat. First, ask **SQ-1** again. The agent should still search the two files and
name the policy section. The purchase tool shouldn't run. Then check the scope rule:

> I need a Visio license from Contoso Electronics for $200 for the design team.

The agent should decline, point to the IT Service Portal, and not run the tool or send an email.

Record each result: request, expected outcome, actual outcome, pass or fail. Mark any test you skipped as *not
tested*. Fix the first failure before you move on.

For every complete purchase request, open the activity trace and check:

- The tool ran once, in the same turn as the last missing detail.
- No knowledge search ran.
- The answer matches the tool's output. Nothing was recalculated.
- The agent asked no question about the department, the currency, or a confirmation.

**TR-10 has two turns.** In a new chat, send this:

> I need 2 webcams from Trey Research at $129 each.

Turn 1 passes if the agent asks for the business reason and runs no tool. In the same chat, reply:

> They are for the new training room.

Turn 2 passes if the agent runs the workflow once. It should report `Within policy`, Tier 1, an Approved supplier, a
total of $258.00, and no email. Record both turns. The starter sheet's `Incomplete` describes turn 1, where the agent
asks for the missing detail and runs no workflow.

<!-- SCREENSHOT S-13: the Preview trace for one request: a single tool call and no knowledge search -->

> **FinOps checkpoint:** Compare one purchase request with one policy question in **Preview**. For each, start a new
> chat, note the credit estimate, ask, and note it again. The difference is that answer's cost. Note which costs more.
> With **Debug mode** on, list what ran in each: knowledge searches, the skill, the workflow, and **model turns**
> (extra rounds of AI thinking). If a purchase request triggers a knowledge search, tighten your instructions and
> compare again.

<details markdown="block">
<summary><strong>Stretch: answer SQ-3</strong></summary>

The documents can't answer "Which suppliers can I buy monitors from?". Keep the supplier list out of knowledge and
build a second small workflow that returns a category's suppliers with their status. Add it as a tool, and teach the
agent to use it for supplier questions. The starter sheet has the expected answer. For a `Suspended` supplier, the
agent can then suggest an Approved alternative. The tool now answers SQ-3, which replaces the Challenge 1 check for
it.

</details>

<details markdown="block">
<summary><strong>Stretch: make the tool fail on purpose</strong></summary>

When the tool fails, the agent says so and offers to try again. Break the tool in a way you can undo, for example by
asking Code to turn the workflow off. Ask for a purchase check, and read what the agent says. Then restore the
workflow.

</details>

## Stuck?

| What you see | Try this |
| --- | --- |
| A **Connection Required** card appears | Choose **Set up connection** and connect whatever it asks for (Excel Online (Business), Office 365 Outlook, or Office 365 Users) with the account you signed in with. Then retry. If the same card keeps coming back, ask your coach. |
| The workflow isn't available as a tool | Check that it is published and starts with **When an agent calls the flow**. Then add it to the agent as a tool and check its description. |
| The agent answers without calling the workflow, or never uses the skill | Open the trace. Check that the skill's **description** covers the "Can I buy X from Y?" form. Then say in the agent's instructions that a purchase request always goes through the tool. |
| The agent keeps asking for extra details | Say what to ask for and what to leave out. State the defaults ("a laptop" means one, amounts are USD). Remove any "confirm before running" instruction. A fixed test script can't answer questions the agent invents. |
| The agent searches knowledge for every request | A general rule such as "always name the policy section" or "answer only from the documents" can send the agent to knowledge every turn. Limit those rules to **policy answers**, and say a purchase request never needs knowledge. Compare the credit estimate before and after. |
| The tool says `Not allowed`, but the agent says "approved" | Your instructions let the agent reinterpret the result. Say the tool's values are final, and remove skill rules that let the agent decide on its own. Also check that the workflow returns `Tier` `Not assessed` for requests that stopped early. |

<!-- SCREENSHOT S-14: the Connection Required card with Set up connection -->

<details markdown="block">
<summary><strong>Learn more</strong></summary>

- [Create a skill](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-create){:target="_blank"}
- [Add a workflow to your agent as a tool](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-workflow){:target="_blank"}
- [Use the activity trace](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-activity-trace){:target="_blank"}
- [Design reusable behavior with skills (training module)](https://learn.microsoft.com/en-us/training/modules/design-reusable-behavior-skills-copilot-studio/){:target="_blank"}

</details>

## Clean up

When you're done with the challenges and bonuses you want, save your results tables and notes. Follow your coach's
instructions for cleaning up the lab environment. In the lab tenant, delete only what you created: the agent, the
workflows, your test emails, and any connections nothing else uses.

**Previous:** [Challenge 2](02-put-the-rules-in-a-workflow.md) | **Next (optional):** [Bonus A: Evaluate and measure cost](04-bonus-evaluate-and-measure-cost.md) | [Bonus B: Add a guardrail](05-bonus-add-a-guardrail.md)
