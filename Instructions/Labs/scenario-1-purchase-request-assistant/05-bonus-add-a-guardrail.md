---
title: 'Bonus B: Add a guardrail'
---

# Bonus B: Add a guardrail

[Start here](00-start-here.md) › [Challenge 3](03-take-a-request-end-to-end.md) › **Bonus B** (optional)

About 20 minutes. Stuck? Jump to [Stuck?](#stuck) or open the [help page](help.md).

## Goal

A bad request still reaches the workflow. A zero quantity runs the whole workflow and spends credits to return
Incomplete. A prohibited item described in unusual words gets past a keyword list.

In this bonus, you add a check outside the agent's reasoning. Pick one option. Each has a **FinOps checkpoint**
that measures what the check costs.

| | Option 1: Block bad requests with a hook | Option 2: Compare two ways to catch prohibited items |
| --- | --- | --- |
| **You build** | A hook that stops a bad call before the workflow runs | Two versions of the prohibited-item rule, tested on the same eight items |
| **Pick it if** | You want to see a guardrail stop a call | You want to compare cost against quality |
| **Needs** | The Hooks feature in your environment | The **Classify** step in the workflow designer |

## Option 1: Block bad requests with a hook

A **hook** runs a workflow when an event happens. A **Pre tool use** hook runs before a tool and can stop the call.

![Bonus B: a hook checks the agent's call to Zava Purchase Check before it runs. Valid requests go through; bad ones, such as a zero quantity, are denied with a reason.](Media/bonus-b-hook.png)

### You're done when

- [ ] The hook exists, is scoped to `Zava Purchase Check` only, and uses the failure mode **Stop**.
- [ ] For a request with a quantity of 0, the hook's own workflow run shows a `deny` decision and its reason.
- [ ] The purchase workflow doesn't run for that request, and the agent tells the user what is wrong.
- [ ] A normal request still goes through.
- [ ] You can say what the hook adds to the cost of every tool call.

### Requirements

The hook runs before `Zava Purchase Check`, and only that tool. Its own small workflow, named
`Zava Purchase Guardrail`, denies the call with a reason when:

- The quantity isn't above zero.
- The unit price isn't above zero.
- The supplier or the business reason is blank.

Deny is how the hook rejects a bad request. The failure mode **Stop** handles a separate problem. If the hook errors
or times out, the agent ends the turn and the tool call doesn't go ahead.

A hook has these settings:

- An event, which is **Pre tool use** here
- A name
- The tool it applies to. If you leave this empty, the hook covers every tool, so pick `Zava Purchase Check`.
- A workflow whose inputs and outputs match the event
- A failure mode

The hook receives the tool name and the parameters the agent wants to send. To block the call, its workflow returns
`permissionDecision` set to `deny`, with a `permissionDecisionReason`. To allow it, leave `permissionDecision` empty.

### Build it

Ask Code to add the hook. If Code can't, open the agent's top menu (**…**) in Copilot Studio and choose **Hooks**. If
**Hooks** isn't in the menu, the feature may not be enabled for you yet. Take Option 2.

In the hook dialog, you can create a starter workflow with the right fields. Keep its field names, build your checks
on top, and publish it before you select it for the hook. Save the agent afterwards.

<!-- SCREENSHOT S-17: the agent three-dots menu with Hooks, and the hook dialog (Pre tool use, tool, workflow, Stop) -->

### Test it

Test in **Preview**. Make the agent call the tool with a quantity of 0, for example by telling it to run the purchase
check with those exact values. If the agent refuses first, the hook never runs, so check the activity trace for the tool
call. Then open the hook's workflow run and look for `deny` and its reason. Finally, send a normal request.

<!-- SCREENSHOT S-18: the hook workflow run showing the deny decision and its reason -->

> **FinOps checkpoint:** A hook runs on every call of the tool it covers, including valid ones. Each call adds
> workflow steps, and each step costs credits (see Challenge 2). Open the hook's workflow run and count the steps.
> Note what that adds to a normal purchase request.

## Option 2: Compare two ways to catch prohibited items

Policy section 8.1 lists prohibited items. Build the rule two ways and decide which one you'd trust.

### You're done when

- [ ] You have an eight-row comparison table with the outcome and the cost for each approach.
- [ ] You wrote a recommendation: which approach you'd ship, and why.
- [ ] You named who owns the decision when the two approaches disagree. Policy section 12 says who owns the policy.
- [ ] You can say what the **Classify** step adds to the cost.

### Requirements

Build two versions of the prohibited-item rule. One is a **keyword or phrase list**. The other is an AI **Classify**
step, which asks an AI model to put an item into one of your categories. Build them in one separate test workflow named
`Zava Prohibited Item Compare`, so they don't send emails or change `Zava Purchase Check`. Give it two text inputs:
`Item`, and `Approach`, which is `Keywords` or `Classify` and picks the version that runs. Publish it so you can test it
directly.

Run each of these eight items through both versions, one run per version. They are the eight rows of your comparison
table, which records the outcome and the cost of each approach:

- a gaming console
- a VR headset
- a smart speaker
- a smartwatch
- a gift card
- "a TV for the break room"
- "a gaming laptop"
- "a phone case for my own use"

Some items have no single right answer, such as "a gaming laptop". Note that in your table.

### Build it and decide

Ask Code to build both versions. For the **Classify** version, give each category a clear description and add examples
for the borderline items.

Work out each approach's cost from its own runs. Count the steps that ran and multiply by the per-step cost from
Challenge 2. Then add any extra **Classify** charge your environment reports.

> **FinOps checkpoint:** A **Classify** step is an AI step. It adds a usage-based charge on top of the per-step charge.
> Look at your table and note what the extra charge buys you.

## Stuck?

| What you see | Try this |
| --- | --- |
| The hook's workflow list is empty | The list shows only workflows that match the event. Create a starter workflow with the right fields from the hook dialog. Keep its field names, and publish it before you select it for the hook. |
| The hook never fires | A hook on the draft agent doesn't run for other users until you publish the agent. Test in **Preview**. If it still doesn't fire, check that the agent is saved and the hook's workflow is published. |
| The agent refuses before calling the tool | The hook only runs when the agent attempts the call. Ask for the purchase check with the exact values, and look for the tool call in the activity trace. |
| Normal requests are blocked too | Read the reason in the hook's workflow run. A check that is too strict is the usual cause. |
| **Classify** puts items in the wrong category | Give each category a clearer description, and add examples for the borderline items. |
| Some items fall through | Wire the **Other** branch to a sensible fallback. |
| The results aren't consistent | The default **Decision** model returns a confidence score. Decide what your workflow does with a low score. |

<details markdown="block">
<summary><strong>Learn more</strong></summary>

- [Hooks](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/hooks-overview){:target="_blank"}
- [Add a classify node to a workflow](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/classify-node-workflow){:target="_blank"}
- [Plan cost and credit consumption for workflows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/workflows-credit-consumption){:target="_blank"}

</details>

**Previous:** [Challenge 3](03-take-a-request-end-to-end.md) | **Also optional:** [Bonus A: Prove it and count the cost](04-bonus-prove-it-and-count-the-cost.md)
