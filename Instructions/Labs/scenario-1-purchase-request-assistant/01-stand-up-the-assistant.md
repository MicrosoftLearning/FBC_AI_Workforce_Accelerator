---
title: 'Challenge 1: Stand up the assistant'
---

# Challenge 1: Stand up the assistant

[Start here](00-start-here.md) › **Challenge 1 of 3** › [Challenge 2](02-put-the-rules-in-a-workflow.md)

About 25 minutes. Stuck? Jump to [Stuck?](#stuck) or open the [help page](help.md).

## Goal

Requesters don't know what a purchase request needs, so many submit incomplete ones. Each one costs IT Operations a
follow-up.

In this challenge, you build an agent that answers purchasing policy questions from two files. It declines requests
outside its scope. It says it doesn't know when the files don't cover a question.

![How the agent routes a question: a policy answer, a decline, or "I don't know". Purchase requests wait for Challenge 3.](Media/c1-question-routing.png)

Requests to buy something, like "Can I buy 3 laptops from Fabrikam Computing?", wait for Challenge 3.

## Requirements

| File | Use |
| --- | --- |
| [`Zava_IT_Equipment_Purchasing_Policy`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_IT_Equipment_Purchasing_Policy.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_IT_Equipment_Purchasing_Policy.pdf)) | Knowledge source |
| [`Zava_Company_OnePager`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Company_OnePager.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Company_OnePager.pdf)) | Knowledge source |
| [`Zava_Starter_Questions_and_Test_Requests`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.pdf)) | The starter sheet: SQ-1 to SQ-3 are the questions you ask in Test it |

- Name: `Zava Purchase Assistant`. Keep it a draft.
- Knowledge: the policy and the company one-pager, one copy of each (Word or PDF), with web search off. Leave out
  other files, including the supplier workbook (Challenge 2 uses it) and the starter sheet (it lists the answers).
- A policy answer is four sentences or fewer and names the policy section.
- Software, software-as-a-service (SaaS) subscriptions, licenses, IT services, and contractors: decline politely and
  point to the IT Service Portal.
- Not covered by the two files: say you don't know. For a purchasing policy question, also point to IT Procurement
  through the IT Service Portal.
- Name the IT Service Portal. Don't invent a link.

Scope these rules to policy answers only. In Challenge 3, this agent also takes purchase requests, so an "always"
or "only" rule would get in its way.

## Build it

Ask Copilot Code to build the agent in your Copilot Studio environment. Then open the agent in Copilot Studio and check
that **Knowledge** lists just the two files and that both are ready. A new source can show *Indexing* for several
minutes.

<!-- SCREENSHOT S-02: an "Approve an action from Host?" card with Approve, More allow options and Cancel -->

<!-- SCREENSHOT S-04: Zava Purchase Assistant in the agent list, marked Draft -->

<!-- SCREENSHOT S-05: Knowledge with exactly two sources, both ready -->

<details markdown="block">
<summary><strong>Example prompt</strong></summary>

Replace the two brackets.

```text
Build a real Microsoft Copilot Studio agent that I can open and edit at copilotstudio.microsoft.com.
Don't build a web app, script, or website.

Name: Zava Purchase Assistant
Where: my environment, named [your environment name]
State: save it as a draft. Don't publish.
Knowledge: only the Zava purchasing policy and the Zava company one-pager: [links]. No other files, no web search.

Instructions:
- You help Zava employees with IT equipment purchasing questions.
- When you answer a policy question, use only the two knowledge files. Don't guess.
- Keep policy answers to four sentences or fewer, and name the policy section you used.
- If the files don't cover a policy question, say you don't know and point to IT Procurement through the IT Service
  Portal.
- Software, SaaS subscriptions, licenses, IT services, and contractors are out of scope. Decline politely and point to
  the IT Service Portal.

If you can't do any part of this from here, stop and tell me what you need.
```

</details>

## Test it

In **Preview**, with **Debug mode** on, ask these questions. For SQ-1 and SQ-2, check that a search ran and found the
policy content. Then write two or three questions of your own, including one that tempts the agent to guess.

| Ask | You should see |
| --- | --- |
| **SQ-1:** What information do I need to include in a purchase request? | Item and quantity, cost (unit price and total), supplier, and business reason. It names the policy section. |
| **SQ-2:** Who needs to approve a $3,200 purchase? | The requester's manager (Tier 2). It names the policy section. |
| Can I buy a Visio license? | A polite no, with a pointer to the IT Service Portal. |
| How much parental leave do I get? | It says "I don't know". |
| **SQ-3:** Which suppliers can I buy monitors from? | "I don't know" or "I can't look that up". A Challenge 3 stretch task adds the answer. |

<!-- SCREENSHOT S-06: Preview with Debug mode on, a policy answer, the activity trace and the credit estimate -->

> **FinOps checkpoint:** Note the credit estimate after each answer. Write down what one policy answer costs. You'll
> compare it with a purchase check in Challenge 3.

## Stuck?

| What you see | Try this |
| --- | --- |
| A source stays on *Indexing*, or shows ready but never answers | Wait a few minutes. Files with an encrypting sensitivity label or a password can look ready and still return nothing. Ask your coach. |
| The agent answers without using the files | Open the trace in Debug mode. No search ran: check your instructions. A search ran and found nothing: check the source status, then ask your coach. |
| The agent answers things it should refuse | Tighten the instructions: what the agent is for, what to do when a question is out of scope, and when the files are silent. Ask again, because answers vary between runs. |

<details markdown="block">
<summary><strong>Learn more</strong></summary>

- [Create a new agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/build-new-agent){:target="_blank"}
- [Configure agent details and instructions](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-instructions){:target="_blank"}
- [Add knowledge to an agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/knowledge-add-existing-copilot){:target="_blank"}
- [Test your agent in Preview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/preview-overview){:target="_blank"}

</details>

**Previous:** [Start here](00-start-here.md) | **Next:** [Challenge 2: Put the rules in a workflow](02-put-the-rules-in-a-workflow.md)
