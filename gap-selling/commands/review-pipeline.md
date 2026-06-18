---
description: Run a Gap Selling pipeline review on a deal and flag data gaps.
argument-hint: "[deal name or CRM opportunity ID]"
---

# Review Pipeline

**Purpose:** Run a Gap Selling pipeline review on one or more deals. Use this command to verify that every key opportunity in your pipeline is grounded in real current state / future state / gap / intrinsic motivation data — not guesses — and that every deal has a concrete next yes in progress.

**When to use:**
- Before or during a weekly pipeline review meeting with a salesperson or sales manager
- When a deal feels stalled or the close date has slipped
- When you suspect CRM notes are thin, vague, or generic
- When a salesperson gives an "I think" answer about a customer's situation
- As a periodic pipeline quality audit to catch **Selling to Need** or **Feature Dumping** early

---

## Steps

1. **Identify the deals to review.** Ask the user which deal(s) to review. If they name a single deal, focus there. If they say "my pipeline," apply the rule from the book: target the biggest deals nearest to close that most impact the stated commit — do not review every opportunity. Ask for the deal name, stage, close date, and stated commit value for each deal in scope.

2. **Collect the raw CRM notes.** Ask the user to paste or describe what is currently in the CRM for the selected deal(s): discovery notes, next steps, deal value, close date, and any logged commitments. Read everything provided before proceeding.

3. **Administer the CRM Challenge.** For each deal, apply the CRM Challenge directly from the book:

   > Ask whether the notes, read aloud without the account name or buyer name, are specific enough that you could identify the opportunity. If the answer is no — return to the customer and gather more specific information before proceeding.

   Read the notes provided and determine: do the problems, impacts, and root causes described apply uniquely to this buyer, or could they describe any company in the pipeline? Flag every answer that is generic or could be a "one-size-fits-all" answer.

4. **Verify current state.** Ask the user (or assess from the notes) whether the following are documented with specifics — not approximations:
   - The buyer's critical **problems** (named, not implied)
   - The **root cause** of each problem (technical or systemic)
   - The **physical impact** of each problem (dollars, time, headcount, measurable outcomes)
   - The **business impact** (financial and operational consequences)
   - The buyer's **emotional state** (urgency, frustration, risk tolerance)

   For any element answered with "I think…" or left vague, flag it. Apply the rule: if the salesperson only *thinks* they know, they don't know — which means they cannot sell to it.

5. **Verify future state.** Confirm the salesperson can articulate:
   - The buyer's desired outcome in specific, quantified terms (not "better efficiency" — push for "reducing turnaround by 20% and increasing production by 50%")
   - The literal, physical impact of reaching that future state on the customer's organization
   - How the buyer would know they had arrived at the future state

   Refuse open-ended future-state descriptions. If the future state is vague, flag it for quantification using the Quantify Vague Answer workflow: stop and ask "Define that for me — what does [vague phrase] mean to you?"

6. **Verify the gap.** Confirm whether the salesperson has calculated the gap in concrete terms. The gap formula is:

   > **Future State − Current State = Gap**

   The gap must be expressed in dollars, time, or another measurable unit — and must be large enough to justify the cost of change. If the gap has not been calculated or cannot be stated in dollar terms, flag the deal as unqualified until the gap is established. See `../skills/gap-selling/references/patterns/gap-calculation.md` for the full calculation framework.

7. **Verify intrinsic motivation.** Ask: Can the salesperson name *why* the customer is buying — the emotional driver behind the desired future state, not just the business rationale? If the answer is "I think they want to grow faster" without a specific, personal motivation attached to a named stakeholder, flag it. Push back: "What did they say when you asked them why this matters to them personally?"

8. **Verify decision-making criteria.** Confirm the salesperson can list the customer's decision criteria — not guess at them. If they cannot list them, this is a discovery gap. Send them back to the customer to ask directly.

9. **Confirm the next yes.** Apply the next yes rule:

   > Every deal must have a current **next yes** — a specific commitment from the *customer* (not the salesperson) to do something that moves the deal forward. The customer makes this commitment because the salesperson has demonstrated that the value of the action outweighs its cost in time or effort.

   Ask: What is the next yes for this deal? Who committed to it? When? If the salesperson has no active next yes and is not actively working to secure one, the deal is stalled. For stalled deals, move to Step 10.

10. **Recover stalled deals.** If there is no next yes, work through the following with the user:
    - Identify every stakeholder and department whose agreement is required to close — not just the primary contact.
    - For each blocking party, ask: What is their current state, and why are they an obstacle?
    - Determine what concern or risk is preventing the blocking party from saying yes.
    - Define the specific evidence needed to address that concern (e.g., financial impact analysis, third-party research, security documentation).
    - Proactively name unconsidered stakeholders (IT, HR, legal, finance) who could surface late and stall the deal — and bring them in now.
    - Define the new next yes and the strategy to obtain it. Log it.

11. **Score against the Healthy Pipeline Checklist.** For each deal reviewed, confirm all six criteria:
    - [ ] Close date is accurate (within 30 days)
    - [ ] Quarterly commit is accurate (within 15% on either side)
    - [ ] Next yes is clear and logged
    - [ ] Deal strategy is concrete and specific
    - [ ] Pipeline coverage is adequate relative to the stated commit and average close rate
    - [ ] Evidence exists in the CRM for all of the above

    Flag any criterion that is not met.

12. **Compile the review output.** Produce a structured report for each deal reviewed (see Verify section below).

---

## Verify

The pipeline review succeeded when you can produce the following output for each deal:

**Deal Review Report**

```
Deal: [name]
Stage / Close Date: [stage] / [date]
Commit Value: [amount]

CURRENT STATE
  Problems:         [specific, named — or MISSING]
  Root Cause:       [specific — or MISSING]
  Physical Impact:  [quantified — or MISSING]
  Business Impact:  [quantified — or MISSING]
  Emotional State:  [named — or MISSING]

FUTURE STATE
  Desired Outcome:  [specific, quantified — or MISSING]
  Physical Impact:  [specific — or MISSING]

GAP
  Calculation:      [Future State value − Current State value = $X — or NOT CALCULATED]
  Gap Justifies Cost? [Yes / No / Unknown]

INTRINSIC MOTIVATION
  Why buying:       [specific, personal — or "I think" ANSWER — flag for follow-up]

DECISION CRITERIA
  Criteria listed:  [Yes — list them / No — MISSING]

NEXT YES
  Committed action: [specific customer commitment — or STALLED]
  Strategy to obtain: [defined / not defined]

CRM CHALLENGE RESULT
  Notes are deal-specific: [Yes / No — flag if no]
  "I think" answers flagged: [list them]

HEALTHY PIPELINE CHECKLIST
  Close date accurate:       [✓ / ✗]
  Commit accurate (±15%):    [✓ / ✗]
  Next yes logged:           [✓ / ✗]
  Deal strategy defined:     [✓ / ✗]
  Pipeline coverage adequate:[✓ / ✗]
  Evidence in CRM:           [✓ / ✗]

VERDICT
  [Qualified and on track / Needs discovery depth / Stalled — no next yes / Unqualified — no gap]

NEXT STEPS
  1. [specific action with owner]
  2. [specific action with owner]
```

If every field is populated with specific, quantified, deal-unique data and all six checklist items are checked, the pipeline entry is trustworthy. Any MISSING or flagged item is a concrete action item before the next review.

---

## Notes

- **"I think" answers are deal killers.** Never accept them as final. A salesperson who only thinks they know the answer has either not asked the question or did not understand the answer — and cannot sell to it. Always send them back to ask directly.
- **Watch for the Gap Flip.** If a new risk (legal liability, budget freeze, org change) has emerged since discovery, reassess whether the original gap still exists. A gap flip — where a new future-state risk eliminates the buyer's compelling reason to change — effectively kills the deal. Recalculate the gap before forecasting the close.
- **Influence vs. pitching.** A salesperson who cannot answer the current state / future state / gap / intrinsic motivation questions with specifics is pitching, not selling. Credibility and influence are earned through thorough discovery — not relationship management.
- **Related reference files:**
  - `../skills/gap-selling/references/patterns/pipeline-management.md` — the next yes, decision criteria mapping, and healthy pipeline checklist in full detail
  - `../skills/gap-selling/references/patterns/discovery-process.md` — the four-step discovery framework and four question types
  - `../skills/gap-selling/references/patterns/gap-calculation.md` — how to calculate and evaluate the gap in dollar terms
  - `../skills/gap-selling/references/core/intrinsic-motivation.md` — how to uncover and verify intrinsic motivation
  - `../skills/gap-selling/references/topics/problem-identification-chart.md` — the PIC as the foundation for discovery depth
  - `../skills/gap-selling/references/topics/sales-leadership.md` — running gap-selling pipeline reviews as a coaching tool
  - `../skills/gap-selling/SKILL.md` — full methodology overview and routing table
- To run a full deal diagnostic beyond pipeline data, use the [deal-reviewer](../agents/deal-reviewer.md) agent.
- To plan next steps for a stalled deal end-to-end, use the [deal-planner](../agents/deal-planner.md) agent.
