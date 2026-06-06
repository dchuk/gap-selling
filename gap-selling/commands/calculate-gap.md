---
description: Calculate the gap in dollar terms, assess cost-of-change, and decide to advance, widen, or walk away.
argument-hint: "[deal name or prospect description]"
---

# Calculate Gap

**Purpose:** Calculate the quantified distance between the buyer's current state and desired future state, evaluate whether that gap justifies the cost of change, and make a decisive call: advance the deal, widen the gap through additional discovery, or disqualify and refer.

Use this command immediately after completing discovery — never before. Running a gap calculation prematurely produces meaningless numbers and violates the rule against **no premature closing questions**.

## When to Use

- You have documented the buyer's current state and desired future state in concrete, measurable terms.
- You need to decide whether a deal is worth pursuing before investing more time.
- The initial gap feels small and you must determine whether to dig deeper or walk away.
- You are preparing to advance a deal and need to articulate the value in business terms.

## Steps

1. **Retrieve current state data.** Read or ask the user to supply all current-state metrics collected during discovery: revenue figures, close rates, average deal size, cycle times, error rates, headcount, or any other quantified facts. If any metric is qualitative only, convert it to a measurable proxy now. Do not proceed with vague descriptions.

2. **Retrieve future state data.** Read or ask the user to supply the buyer's desired future state expressed in the same metrics used for current state. If the future state was captured as aspirations rather than numbers, ask the user to translate: "What specific number does the buyer expect to reach?" Consult `../skills/gap-selling/references/core/future-state.md` if you need to reconstruct what a well-formed future state looks like.

3. **Calculate the gap.** Compute:

   ```
   Future State − Current State = The Gap
   ```

   Express the gap in business value terms — dollars, percentages, or measurable units. For example:

   - Current close rate 18%, desired close rate 28% → 10-point improvement
   - On $50M pipeline: 10pp × $50M = **$5M additional revenue per year**

   Never express the gap as an abstract description ("they want to improve efficiency"). Always quantify.

4. **Assess cost of change.** Ask the user: What will it cost the buyer to change? Include your solution's price, implementation time, internal disruption, and switching costs. State the ratio explicitly:

   ```
   Gap Value vs. Cost of Change = Justification Score
   ```

   A $5M gap for a $100K investment is clearly justified. A $50K gap for a $75K investment is not.

5. **Apply the decision rule — is this gap worth pursuing?**

   - **Yes** (advance the deal): Gap value clearly exceeds cost of change; future state is specific and measurable; buyer acknowledged the gap as real and significant.
   - **No — attempt to widen**: Gap appears marginal. Proceed to Step 6.
   - **No — exit**: Additional discovery has been exhausted, gap remains insufficient, or your solution is a demonstrable poor fit. Proceed to Step 7.

6. **Attempt to widen the gap.** If the gap is not yet large enough to justify change, generate three to five additional discovery questions targeting unexplored areas of the buyer's organization:

   - What downstream effects of the current problem have not been quantified yet?
   - Are there departments, teams, or processes affected beyond the initial scope?
   - What is the cost of *not* changing — compounding losses, competitive exposure, risk?

   Surface these questions, collect the buyer's answers, and return to Step 3 to recalculate. Consult `../skills/gap-selling/references/patterns/discovery-process.md` for probing and impact question patterns.

7. **Disqualify and refer when appropriate.** If the gap cannot be widened and the solution is not the right fit, tell the buyer directly: "Based on what we've uncovered, I don't think we're the right solution for you. Here is who I'd recommend you speak with instead." Connecting them to a better resource is the correct Gap Selling exit — it preserves credibility and is in the buyer's best interest.

8. **Document the gap calculation.** Produce a gap summary with these four fields:

   | Field | Value |
   |---|---|
   | Current State (quantified) | _e.g., 18% close rate on $50M pipeline_ |
   | Future State (quantified) | _e.g., 28% close rate on $50M pipeline_ |
   | The Gap (business value) | _e.g., $5M additional revenue/year_ |
   | Cost of Change | _e.g., $120K solution + 3-month implementation_ |
   | Decision | Advance / Widen / Exit |

## Verify

Confirm the command succeeded by checking all of the following:

- The gap is expressed as a specific, quantified number — not a qualitative description.
- The gap value is compared explicitly to the cost of change in the same units (dollars or measurable metrics).
- A clear decision is recorded: **Advance**, **Widen**, or **Exit**.
- If "Widen" was chosen, at least three additional discovery questions are documented.
- If "Exit" was chosen, a referral action is noted.

If any field in the gap summary is blank or qualitative, the calculation is incomplete — return to Step 1.

## Notes

- The gap calculation is meaningless without thorough discovery first. If discovery was not completed, run `/run-discovery` before this command.
- The formula **Future State − Current State = The Gap** is non-negotiable. Never invert it or estimate it directionally. See `../skills/gap-selling/references/patterns/gap-calculation.md` for the full framework including when the gap justifies deal advancement.
- Widening the gap is a discovery activity, not a persuasion activity. You are uncovering impacts that are already real — not manufacturing urgency. See `../skills/gap-selling/references/core/current-state.md` for the five elements (facts, problems, impact, root cause, emotional state) that fuel gap expansion.
- Intrinsic motivation — the buyer's emotional reason for wanting the future state — amplifies the gap's power. If the gap is quantitatively sufficient but the buyer still seems unmotivated, consult `../skills/gap-selling/references/core/intrinsic-motivation.md`.
- Skipping this step and pushing toward close without a justified gap is the anti-pattern **Selling to Need** — treating any expressed interest as a reason to sell. See `../skills/gap-selling/references/anti-patterns/common-selling-mistakes.md` for the full catalog.
- Return to `../skills/gap-selling/SKILL.md` to navigate to the next stage after gap calculation.
