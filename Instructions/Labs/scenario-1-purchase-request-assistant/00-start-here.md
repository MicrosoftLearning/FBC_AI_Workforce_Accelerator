---
lab:
    title: 'Scenario 1: Build the Zava Purchase Request Assistant in Copilot Studio'
    description: 'Use Copilot Code to build an agent, a workflow, and a skill that answer purchasing policy questions and take a purchase request from first message to approval email. Then evaluate the assistant and measure what it costs.'
    duration: 120 # Duration in minutes.
    level: 300
    islab: true
    status: 'in-development'
    targetDate: '2099-01-01' # Replace with the planned release date.
    primarytopics:
        - 'Microsoft Copilot Studio'
        - 'Copilot Code'
---

# Scenario 1: Build the Zava Purchase Request Assistant

**Time:** about 2 hours | **You build with:** Copilot Code | **You build in:** Copilot Studio

## Goal

You work in IT operations at Zava. Lately, equipment purchase requests have been piling up, and many arrive incomplete
or are filed incorrectly. Each one means a follow-up, a resubmission, and a delay for everyone involved.

In this lab, you'll use Copilot Studio to build a purchase request assistant. It answers policy questions, checks
requests against Zava's purchasing rules, and emails approvers a summary when a request is ready to go.

Example conversation with the finished agent:

> **You:** I need 3 wireless mice from Litware at $29 each for the new analysts.
>
> **Assistant:** Within policy (Tier 1). Litware is an Approved supplier and the total is $87.00, so no approval is
> needed and no email was sent.

## What you'll do

Each challenge lists a goal, requirements, and tests. Each has a **Stuck?** table, and the core challenges add an
example prompt and a **FinOps checkpoint** that measures the credits your build uses. The [help page](help.md) covers
problems that can occur anywhere, and the [glossary](glossary.md) defines terms. A coach can help at any point.

1. [**Challenge 1: Stand up the assistant.**](01-stand-up-the-assistant.md) Build an agent that answers policy
   questions from two files.
2. [**Challenge 2: Put the rules in a workflow.**](02-put-the-rules-in-a-workflow.md) Build a workflow that applies
   Zava's purchasing rules and emails the right approvers.
3. [**Challenge 3: Take a request end to end.**](03-take-a-request-end-to-end.md) Connect the two with a skill, so one
   message gets a decision.

Two optional bonuses, in either order:

- [**Bonus A: Evaluate and measure cost.**](04-bonus-evaluate-and-measure-cost.md) Score your 10 test requests on the
  **Evaluate** tab, change one thing, and compare quality and credits.
- [**Bonus B: Add a guardrail.**](05-bonus-add-a-guardrail.md) Block bad requests with a hook, or compare two ways to
  catch prohibited items.

## Design overview

Three pieces, one job each:

| Piece | Its job | You build it in |
| --- | --- | --- |
| **Agent** | Talks to people and answers policy questions | Challenge 1 |
| **Skill** | Collects the details of a request and explains the result | Challenge 3 |
| **Workflow** | Applies the fixed rules and sends the approval emails | Challenge 2 |

Fixed rules, like supplier status and spend limits, live in the workflow. Each has one right answer, so a workflow
step applies it the same way on every run, with no model reasoning.

![The whole solution: you ask the agent, which reads two policy files, follows a skill, calls a workflow that checks suppliers and sends approval emails, then explains the result in chat. Evaluation and a hook are bonus parts.](Media/hero-solution.png)

## Tools

- **Copilot Code or Copilot Cowork** builds. Both are tabs in the Microsoft Copilot app
  (`https://copilot.cloud.microsoft`). Describe what you want and either one creates drafts in your Copilot Studio
  environment. The lab examples use Code, which asks for your approval before it changes your environment.
- **The Copilot Studio skill** lets Code or Cowork create and manage Copilot Studio agents and workflows from a
  description.
  [Reference](https://learn.microsoft.com/en-us/copilot/cowork/cowork-create-manage-artifacts){:target="_blank"}
- **Copilot Studio** (`https://copilotstudio.microsoft.com`) is where you test what gets built. **Preview** chats with
  your draft agent and shows the activity trace and a credit estimate. **Evaluate** runs scripted test conversations.

<!-- SCREENSHOT S-01: the Microsoft Copilot app with the Code tab selected and an empty session -->

## Files

Your lab provides:

- Your lab account
- The name of your Copilot Studio environment
- A link to the **Zava purchasing** scenario site, which has the files below
- Your own editable copy of the supplier workbook

Everything in the files is fictional.
<!-- TBD (lab owners): final site name, URL, and library name. The file links below point at the GitHub repo for review; replace them with the lab site links. -->

| File | What it is |
| --- | --- |
| [`Zava_Company_OnePager`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Company_OnePager.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Company_OnePager.pdf)) | The company one-pager |
| [`Zava_IT_Equipment_Purchasing_Policy`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_IT_Equipment_Purchasing_Policy.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_IT_Equipment_Purchasing_Policy.pdf)) | The purchasing policy |
| [`Zava_Approved_Supplier_List.xlsx`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Approved_Supplier_List.xlsx) | The approved supplier list |
| [`Zava_Approver_Summary_Email_Template`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Approver_Summary_Email_Template.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Approver_Summary_Email_Template.pdf)) | The approval email layout |
| [`Zava_Starter_Questions_and_Test_Requests`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.pdf)) | The starter sheet: 3 starter questions (SQ-1 to SQ-3) and 10 test requests (TR-01 to TR-10), with expected results |
| [`Zava_Purchase_Request_Template`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Purchase_Request_Template.docx) ([PDF](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Purchase_Request_Template.pdf)) | What a complete request contains |

Bonus A uses three small test files. The links are on that page.

**Next:** [Challenge 1: Stand up the assistant](01-stand-up-the-assistant.md)
