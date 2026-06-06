---
description: Craft a high-value prospecting message using intrigue, buyer-first framing, and the Offer−Ask=Value formula
argument-hint: "[channel: email | cold-call | social] [buyer role or industry]"
---

# Craft Prospecting Message

**Purpose.** Write a cold email, cold call opener, or social outreach message that triggers the buyer's attention through intrigue, leads with their problem, and delivers net positive value before asking for anything. Use this command before sending any first-touch or early-touch outreach to a new prospect.

## When to use

- You are writing a cold email, cold call script, or LinkedIn message from scratch.
- Your existing draft opens with your name, company, or product — a violation of the buyer-first rule.
- Your message has received low reply rates and you need to diagnose why.
- You are building a touch within a prospecting cadence and need a standalone high-value message for that touch.

## Steps

1. **Gather context.** Ask the user for:
   - The target buyer's role, industry, and company size (if known).
   - The specific problem the user's product or service solves.
   - The outreach channel: email, cold call, or social.
   - Any prior research on the buyer — competitors, recent news, known failure patterns.
   If any of these are missing, ask before proceeding.

2. **Identify the buyer's problem.** Using the information provided, name the specific problem the buyer is likely experiencing. Do not reference the user's product yet. Ground the problem in industry patterns, competitor dynamics, or common operational failure points the buyer would recognize.

3. **Find the intriguing angle.** Select one of the three methods that trigger the 'oh-shit' circuit — the error-related negativity signal that fires when the brain encounters something that doesn't match its predictions:
   - **Surprise:** a counterintuitive statistic or finding the buyer would not expect.
   - **Mystery:** a question or statement that creates an open loop the buyer needs to close.
   - **Knowledge gap:** proof that you know something about the buyer's industry, competitors, or operations that they do not. Frame it as: "Are you aware that [surprising fact about their world]?" Position the user as the expert who holds desirable information only a conversation can unlock.
   Choose the angle with the strongest factual basis from the research provided. If the user has no research yet, instruct them to find one concrete data point (a statistic, a competitor move, a published failure rate) before drafting.

4. **Draft a subject line or call opener.** The subject line or first spoken sentence must challenge or educate the buyer — never a generic greeting, never the user's name or company. The opener must activate curiosity immediately. Write two or three candidate subject lines and label them by intrigue type (surprise / mystery / knowledge gap).

5. **Draft the message body.** Follow this structure exactly:
   - **Open with the buyer's problem and its quantified impact.** Put a number on the potential impact to make it concrete and credible. Do not open with the user's name, company, or product.
   - **Deliver the intriguing angle** chosen in Step 3.
   - **State the ask** — one specific, small action (e.g., a 15-minute call). Keep it minimal.
   - **State the offer** — the concrete value the buyer receives in exchange for that ask (insight, benchmark data, a specific analysis, a relevant finding).
   - Do not introduce the product until the buyer has confirmed the relevant problem exists.

6. **Apply the Offer – Ask = Value formula.** Evaluate the draft:
   - **Offer:** What is the buyer getting?
   - **Ask:** What does it cost the buyer in time and effort?
   - **Value = Offer − Ask.** The result must be net positive for the buyer to respond. If the result is neutral or negative, either increase the offer (add more concrete value) or reduce the ask (shorten the time request, remove friction). Revise until the equation is clearly positive.

7. **Score with the Email Response Probability Scorecard.** Evaluate the message against each element and mark Pass / Needs Work:
   | Element | Check | Status |
   |---|---|---|
   | Reasonable ask | The action requested is small and easy to say yes to | |
   | Valuable offer | The buyer receives something concrete and useful | |
   | Intrigue — challenge | The message challenges a belief or assumption the buyer holds | |
   | Intrigue — educates | The message teaches the buyer something about their world | |
   | Subject line strength | The subject line creates curiosity without being misleading | |
   | Relevance | The problem and impact are specific to this buyer's world | |

8. **Revise any Needs Work element** before producing the final draft. Do not output the final message until all scorecard elements pass.

9. **Output the final message.** Produce:
   - The chosen subject line (email) or call opener (phone/social).
   - The full message body.
   - A one-line Offer – Ask = Value summary showing how the equation resolves.

## Verify

The command succeeds when:
- The message opens with the buyer's problem and a quantified impact — no seller name, company, or product in the first sentence.
- At least one of the three intrigue methods (surprise, mystery, knowledge gap) is demonstrably present.
- The Offer – Ask = Value formula resolves to a net positive, stated explicitly.
- All six Email Response Probability Scorecard elements are marked Pass.
- The product is not introduced anywhere in the message (this is first-touch outreach; the problem must be confirmed before the product appears).

## Notes

- **Anti-pattern to avoid: Feature Dumping.** Leading with product capabilities before the buyer has confirmed their problem is **Feature Dumping** — it signals you are selling at the buyer rather than solving their problem, destroying credibility before a conversation begins.
- **Anti-pattern to avoid: Selling to Need.** If the message opens with what the user offers rather than what the buyer is struggling with, it commits **Selling to Need** — it assumes the buyer already wants what you sell, which collapses the gap and removes any reason to engage.
- The knowledge gap intrigue type is particularly powerful because it positions the seller as a credible expert, not a vendor. See [`../skills/gap-selling/references/core/credibility-over-likability.md`](../skills/gap-selling/references/core/credibility-over-likability.md) for why credibility outperforms likability in buyer engagement.
- Prospecting messages are the first yes in the Gap Selling sequence. The ask in this message is not for a sale — it is for a discovery conversation. See [`../skills/gap-selling/references/topics/prospecting.md`](../skills/gap-selling/references/topics/prospecting.md) for the full prospecting framework and ICP construction.
- For multi-touch cadences that incorporate this message as one touch, run `/build-prospecting-cadence` after finalizing this message.
- For the Problem Identification Chart that should inform the buyer problem chosen in Step 2, see [`../skills/gap-selling/references/topics/problem-identification-chart.md`](../skills/gap-selling/references/topics/problem-identification-chart.md).
- Router: [`../skills/gap-selling/SKILL.md`](../skills/gap-selling/SKILL.md)
