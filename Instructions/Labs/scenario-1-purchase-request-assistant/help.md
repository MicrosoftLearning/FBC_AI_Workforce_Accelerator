---
title: 'Help: when you are stuck'
---

# Help: when you're stuck

[Start here](00-start-here.md) › **Help**

Each challenge page has its own **Stuck?** table. Start there. This page covers what can go wrong anywhere.

## Try these first

1. **Scroll up in the Code chat.** An **Approve an action from Host?** card may be waiting for you.
2. **Test in Preview.** It shows the activity trace and the credit estimate. If Code's own test of your agent doesn't
   return, switch to Preview.
3. **Open Copilot Studio and look.** Seeing what Code built often shows what's missing. Studio can be slow to load, so
   wait before you refresh.
4. **Run it again.** AI answers vary a little between runs. Run an important case twice. A policy question is safe to
   repeat. A Tier 2 or Tier 3 purchase request sends emails every time, so repeat those only when you need to.
5. **If Code goes off track,** tell it to stop and say what it needs from you.

## If Code can't finish a piece

You can build any piece directly in Copilot Studio. The requirements and the tests stay the same.

| Piece | If Code can't finish it |
| --- | --- |
| The agent (Challenge 1) | Use the example prompt on the Challenge 1 page, or create the agent in Copilot Studio. Add instructions on the **Build** tab and the two files under **Knowledge**. |
| The workflow (Challenge 2) | Use the example prompt on the Challenge 2 page. The last row of the [Challenge 2 Stuck? table](02-put-the-rules-in-a-workflow.md#stuck) says what to cut first. Before Challenge 3, make sure TR-03, TR-04, TR-05, TR-09, and TR-10 pass. |
| The tool (Challenge 3) | On the agent's **Build** tab, open **Tools** and add `Zava Purchase Check` as a workflow tool. Check that its description is clear. |
| The skill (Challenge 3) | Ask Code whether `purchase-request-intake` was saved on `Zava Purchase Assistant`, and to name it. If it wasn't, ask again with your six steps, or use the example skill on the Challenge 3 page. If Code says it can't create skills here, ask your coach. The challenge requires a saved skill. |

## Ask your coach when

- A knowledge source shows ready but never produces an answer. Files with an encrypting sensitivity label or a
  password can do this.
- The supplier lookup returns **403** or **404**.
- The **Connection Required** card keeps coming back after you connect.
- Copilot Studio opens a classic Topics canvas, and the **Build**, **Preview**, **Evaluate**, and **Monitor** tabs are
  missing.
- A feature this lab expects isn't there, such as **Evaluate**. If **Hooks** is missing, take Bonus B Option 2.
- You see an error about credits, quota, or access to your environment.

**Back to:** [Start here](00-start-here.md)
