---
title: 'Glossary'
---

# Glossary

[Start here](00-start-here.md) › **Glossary**

Plain-language meanings for the words this lab uses, with links to the official documentation where there is some.

## The three layers

- **Agent.** The part that talks to people. Here, `Zava Purchase Assistant` answers policy questions and takes purchase
  requests. [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/build-new-agent){:target="_blank"}
- **Skill.** Short, plain-language instructions an agent follows for one kind of task. Here, `purchase-request-intake`
  tells the agent how to handle a purchase request.
  [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-create){:target="_blank"}
- **Workflow.** A defined sequence of steps. Fixed comparisons and calculations apply the same rules each run. An AI
  step such as Classify can vary. Here, `Zava Purchase Check` applies Zava's fixed rules. Some step names still say
  "flow", as in **When an agent calls the flow**.
  [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/flow-agent){:target="_blank"}
- **Tool.** Something an agent can call to get a job done. A published workflow can be added to an agent as a tool.
  [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-workflow){:target="_blank"}

## Building

- **Copilot Code.** A tab in the Microsoft Copilot app where you describe what you want and it builds Copilot Studio
  drafts. It asks your approval before it changes your environment.
  [Learn more](https://learn.microsoft.com/en-us/copilot/code/get-started){:target="_blank"}
- **Copilot Cowork.** A tab in the Microsoft Copilot app that carries out tasks across Microsoft 365. With the Copilot
  Studio skill, it also builds Copilot Studio agents and workflows from a description.
  [Learn more](https://learn.microsoft.com/en-us/copilot/cowork/cowork-create-manage-artifacts){:target="_blank"}
- **Copilot Studio skill.** What lets Code or Cowork create and manage Copilot Studio agents and workflows from a
  description. The skill you build in Challenge 3 belongs to your agent.
  [Learn more](https://learn.microsoft.com/en-us/copilot/cowork/cowork-create-manage-artifacts){:target="_blank"}
- **Copilot Studio.** Where your agent, workflow, and skill live. You use it to look at, test, and fix what Code or
  Cowork builds.
- **Microsoft Copilot harness.** The Copilot Studio authoring experience this lab uses. New agents open with **Build**,
  **Preview**, **Evaluate**, and **Monitor** tabs.
- **Tenant and environment.** The tenant is the organization your lab account belongs to. The environment is the space
  inside it, in Copilot Studio, that holds agents, workflows, and connections. Your lab provides the environment name.
- **Designer and Review list.** The designer is the canvas that shows a workflow's steps. Its **Review** list shows
  problems that can block publishing, such as a step that uses a value before it's set.
- **Draft and published.** A draft is your working copy. You can test a draft agent in Preview without publishing it.
  In this lab, publish the workflow before you test it or let an agent call it. Don't publish the agent to a channel
  (somewhere other people use it, such as Teams).
- **Approval card.** The **Approve an action from Host?** card Code shows before it changes your environment.
- **Connection.** A saved sign-in that lets a workflow use another service, such as Excel or Outlook. When an agent
  calls a workflow, each action uses the signed-in user's connections.
  [Excel](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/){:target="_blank"},
  [Outlook](https://learn.microsoft.com/en-us/connectors/office365/){:target="_blank"},
  [Users](https://learn.microsoft.com/en-us/connectors/office365users/){:target="_blank"}

## Knowing what it does

- **Knowledge.** The files an agent answers from. Here: the policy and the company one-pager.
  [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/knowledge-add-existing-copilot){:target="_blank"}
- **Preview.** The tab where you chat with your draft agent.
  [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/preview-overview){:target="_blank"}
- **Debug mode and activity trace.** A switch in Preview that shows what the agent did: which skill ran, which tool it
  called, and whether it searched knowledge.
  [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-activity-trace){:target="_blank"}
- **Evaluation.** A saved set of test conversations you run against your agent to score it. The conversations are the
  **test set**. The checks that score them are the **test methods**.
  [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/analytics-agent-evaluation-overview){:target="_blank"}
- **Test methods.** **General quality** asks whether an answer is relevant and complete. **Capability use** asks whether
  the agent used the tool and skill you expect. **Keyword match** asks whether the answer contains the words you list.
- **Hook.** A rule that runs a workflow when an event happens. A **Pre tool use** hook runs before a tool
  and can stop the call. [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/hooks-overview){:target="_blank"}
- **Classify.** A workflow step that asks an AI model to put an input into one of your categories.
  [Learn more](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/classify-node-workflow){:target="_blank"}

## Cost

- **Copilot Credits.** The unit Copilot Studio uses to measure what agents and workflows consume. Preview shows a
  running estimate, and Evaluate shows credits per run and per conversation.
- **FinOps.** Managing the cost of what you build. Here, that means seeing where the credits go and choosing
  lower-cost designs. Fixed rules in a workflow, for example, avoid extra model turns.
- **Model turn.** One round of the AI thinking. Extra model turns and knowledge searches are costs you control.
  [Plan cost and credit consumption for workflows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/workflows-credit-consumption){:target="_blank"}

## The scenario

- **Outcome.** The one result the workflow returns: `Incomplete`, `Not allowed`, `Within policy`,
  `Needs manager approval`, `Needs Department Director and IT Procurement approval`, or `Formal sourcing`.
- **Tier.** The spend band a request falls into. In Tiers 1 to 3, the higher the tier, the more approval it needs.
  Tier 4 sends the requester to IT Procurement for formal sourcing. The four bands are in
  [Challenge 2](02-put-the-rules-in-a-workflow.md#the-six-outcomes).
- **Supplier status.** The supplier list shows `Approved`, `Suspended`, or `Inactive`. The workflow also returns
  `Not found` for a name that isn't on the list, and `Not checked` when an earlier check ended the run. Only `Approved`
  suppliers are eligible.
- **IT Service Portal.** Where Zava employees send purchasing policy questions and out-of-scope requests, such as
  software, SaaS subscriptions, licenses, IT services, and contractors.
- **SQ and TR.** The IDs in the starter sheet, [`Zava_Starter_Questions_and_Test_Requests`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/ResourceFiles/Zava_Starter_Questions_and_Test_Requests.docx):
  SQ-1 to SQ-3 are the starter questions, and TR-01 to TR-10 are the test requests.

**Back to:** [Start here](00-start-here.md)
