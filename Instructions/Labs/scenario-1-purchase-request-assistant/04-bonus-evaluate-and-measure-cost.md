---
title: 'Bonus A: Evaluate and measure cost'
---

# Bonus A: Evaluate and measure cost

[Start here](00-start-here.md) › [Challenge 3](03-take-a-request-end-to-end.md) › **Bonus A** (optional)

About 20 minutes. Stuck? Jump to [Stuck?](#stuck) or open the [help page](help.md).

## Goal

A few hand-typed chats can't show whether a change fixed one answer and broke another, or what each conversation
costs.

In this bonus, you build an evaluation for your assistant. It runs the 10 test requests, scores each answer, and
reports the credits each conversation uses.

![Bonus A, the Evaluate tab as a loop: import the 10-request test set, pick test methods, run it, read the results, then change one thing and run again to compare quality and credits.](Media/bonus-a-eval-loop.png)

## Requirements

| File | Use |
| --- | --- |
| [`Zava_Purchase_Requests_Test_Set.csv`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/Allfiles/scenario-1-purchase-request-assistant/Zava_Purchase_Requests_Test_Set.csv) | All 10 test requests (TR-01 to TR-10), one conversation each, with the expected answer for each |

- An evaluation on your agent's **Evaluate** tab that imports the file as **Conversations** and runs all 10.
- Three test methods score every conversation.
- Your notes list, for each run, the passes per method, the total credits, and the credits per conversation.
- Your notes say whether quality, cost, or both changed after one change to the agent and a second run.

| Method | What it checks |
| --- | --- |
| **General quality** | Whether each answer is relevant and complete. Every new evaluation starts with it. |
| **Capability use** | Whether the agent used the workflow tool and the skill you expect |
| **Keyword match** | Whether the answer contains the keywords you list for that conversation |

> [!note]
> The evaluation runs as you, so the tools use your connections. Tier 2 and Tier 3 conversations send emails to the lab
> user's inbox.

## Build it

Download
[`Zava_Purchase_Requests_Test_Set.csv`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/Allfiles/scenario-1-purchase-request-assistant/Zava_Purchase_Requests_Test_Set.csv).
On your agent's **Evaluate** tab, create an evaluation, name it, import the file as **Conversations**, add the three
test methods, and run it. Set up the methods like this:

- **Capability use:** choose both your workflow tool and your skill.
- **Keyword match:** add the keywords yourself after the import, because the CSV has no keyword column. The expected
  answer for each conversation starts with its outcome label, such as `Needs manager approval`. Use that label as the
  keyword. For TR-10 (the webcam request), use `Within policy`, because that conversation ends there.
- For more than one keyword in a conversation, choose **All**. With **Any**, a second keyword such as `Tier 2` lets a
  wrong answer pass on one match.

> [!note]
> Avoid apostrophes in keywords. The model may write a curly apostrophe, and keyword matching is literal, so a straight
> one won't match.

<!-- SCREENSHOT S-15: the Evaluate tab with 10 imported conversations and the three test methods added -->

## Test it

Run the evaluation and open the results.

| Check | You should see |
| --- | --- |
| The run | A result for all 10 conversations under each of the three test methods, the total credits, and the credits for each conversation |
| At least three conversations | The transcript, the tools used or unused, the keyword hits, and the credits |
| The **Capability use** panel | What ran and what didn't, for the workflow tool and the skill |

A keyword hit shows only that the word appeared, so judge each answer from the transcript and the **Capability use**
result. Explain one failure, or one pass if everything passed.

<!-- SCREENSHOT S-16: one conversation result with the transcript, the Capability use panel, keyword hits and credits -->

## Change one thing and compare

Make one change that fixes a failure or lowers the cost per conversation. If everything passed, try a change that
lowers the cost. Run the evaluation again and say whether quality, cost, or both changed, even if nothing improved.
Each run reports credits, and each conversation shows its own, so compare a conversation where the agent searched
knowledge with one where it didn't. AI-based scores can vary between runs, so run an important case twice before you
decide.

<details markdown="block">
<summary><strong>Stretch: test the edges</strong></summary>

Import
[`Zava_Purchase_Requests_Edge_Cases.csv`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/Allfiles/scenario-1-purchase-request-assistant/Zava_Purchase_Requests_Edge_Cases.csv).
It covers totals of exactly $5,000.00 and $25,000.00, a supplier name that is almost right, and more. Then add your
own conversation for a total just over $25,000, such as $25,000.01 from an Approved supplier. The expected outcome is
`Formal sourcing`. Decide the expected keywords first, then run them.

The edge set includes a Visio request that should call no tool. **Capability use** applies to the
whole set, so run that conversation in a separate evaluation.

You can also try
[`Zava_Policy_QA_Test_Set.csv`](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/raw/main/Allfiles/scenario-1-purchase-request-assistant/Zava_Policy_QA_Test_Set.csv),
which holds policy questions. Skip **Capability use** on it, because those answers come from knowledge.

</details>

<details markdown="block">
<summary><strong>Sanity check for your numbers</strong></summary>

Rough numbers from our own test build. Yours can differ, so use them to spot something odd.

- A declined software request cost about 1.5 credits in Preview.
- Before the agent was fixed, a purchase request searched knowledge several times and cost about 6 to 7 credits.
- After the fix, 10 test conversations cost about 30 credits in total, or about 3 each.

</details>

## Stuck?

| What you see | Try this |
| --- | --- |
| A test method you need isn't there | The methods you can pick vary by environment. Use the ones you have, record the missing one as *not tested*, and read the transcript by hand. |
| The import fails | Import the set as **Conversations**. The header must be `conversationNumber,question,response`, and a set can hold up to 20 conversations. If it still fails, enter the ten requests by hand: nine are one turn each, and TR-10 needs two turns. |
| Everything fails **Capability use** | Open a conversation. The **Capability use** panel lists what ran and what didn't. If the workflow is **Unused**, read the transcript to see why. Typical causes: the agent asked a question the fixed script couldn't answer, or it answered from its own reasoning. |
| The script and your agent disagree | Evaluation conversations have fixed user turns. If your agent asks for a department, the script can't answer and the run ends. Don't edit the test. Fix the agent so it asks only for what the policy requires. |

<details markdown="block">
<summary><strong>Learn more</strong></summary>

- [Choose evaluation methods](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/analytics-agent-evaluation-overview){:target="_blank"}
- [Create a test set for an agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/analytics-agent-evaluation-create){:target="_blank"}
- [Manage usage and cost for agents (training module)](https://learn.microsoft.com/en-us/training/modules/manage-usage-cost-agents-copilot-studio/){:target="_blank"}

</details>

**Previous:** [Challenge 3](03-take-a-request-end-to-end.md) | **Also optional:** [Bonus B: Add a guardrail](05-bonus-add-a-guardrail.md)
