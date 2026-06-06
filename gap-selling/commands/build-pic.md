---
description: Build a Problem Identification Chart mapping problems, impact, and root causes
argument-hint: "[product or service name]"
---

# Build a Problem Identification Chart (PIC)

## Purpose

Build a complete Problem Identification Chart (PIC) — a three-column reference document listing every problem your product solves, the business impact of each problem, and its root causes. Complete this before writing a single prospecting email or making a single call.

## When to use

- Before beginning any prospecting or outreach for a product or service
- When entering a new market or selling a new product where discovery assumptions haven't been mapped
- When existing prospecting messages aren't generating responses (the PIC may be shallow or missing key problems)
- Before running `/run-discovery` so you have a problem map to guide questioning

## Steps

1. **Identify the product or service.** Ask the user: "What product or service are we building the PIC for?" If they passed it as an argument, use that. Confirm before proceeding.

2. **Create the three-column structure.** Output a markdown table with three columns: `Problems`, `Impact`, and `Root Cause`. Leave it empty — you will fill it row by row.

3. **Populate the Problems column.** Think through every real problem this product or service can solve. Draw on the product description the user provided. List concrete, observable problems — not product features. Examples from the book: low close rates, missed deadlines, communication gaps, inability to move inventory. Aim for at least 5–8 distinct problems. Write each problem in plain language a buyer would use, not internal product terminology.

4. **Populate the Impact column.** For each problem, write the business impact that problem creates for a customer if it exists and goes unsolved. Impact must be expressed in business terms — revenue loss, cost increase, competitive exposure, customer churn, slower growth. Examples from the book: high cost of sales, slow revenue growth, fewer customers, increased vulnerability to competition. Do not describe product benefits here — describe the pain of the problem.

5. **Populate the Root Cause column.** For each problem, identify why the problem exists — the underlying cause, not the symptom. Note: problems can have many impacts, but they typically have a finite number of root causes. If multiple problems share the same root cause, say so explicitly in the table — this is a signal of high-leverage discovery territory.

6. **Review for depth.** Scan every row. Flag any Impact cell that is vague or unquantified (e.g., "slows things down") and replace it with a measurable business consequence (e.g., "extends sales cycle by 30–60 days, reducing annual revenue"). Flag any Root Cause cell that restates the problem rather than explaining why it exists — rewrite those.

7. **Output the completed PIC.** Render the final three-column markdown table. Below the table, add a short paragraph called **Discovery Focus** that identifies the top 2–3 problems most likely to surface in discovery based on the breadth and severity of their impact, and notes the shared root causes (if any) worth probing first.

8. **Save or hand off.** Tell the user: "This PIC is your discovery map. Reference it during `/run-discovery` to ensure you cover all relevant problem areas. It also feeds your ICP construction and prospecting message targeting."

## Verify

The PIC is complete and usable when:

- Every row has an entry in all three columns — no blanks
- Every Impact entry describes a business consequence (revenue, cost, risk, speed), not a product feature or vague descriptor
- Every Root Cause entry explains *why* the problem exists, not what the problem is
- The table contains at least 5 distinct problems
- The Discovery Focus paragraph identifies high-leverage root causes worth probing early

If any row fails these checks, revise it before declaring the PIC complete.

## Notes

- The PIC is the foundation of the entire Gap Selling methodology. The book states it directly: complete the PIC before writing a single email or making a single call. Skipping it leads to **Feature Dumping** — pitching product capabilities without connecting them to real buyer problems — which breaks the discovery process before it starts because you have no problem map to guide questions.
- The PIC feeds four downstream activities: prospecting message targeting, ICP construction, discovery question selection, and demo sequencing. A shallow PIC produces shallow work across all four.
- Root causes are especially important: they determine which discovery questions to ask and whether demand creation is possible. If you can identify a root cause the buyer hasn't noticed, you can surface a problem they didn't know they had — this is the gap selling approach to demand creation.
- For deeper guidance on how the PIC connects to discovery questioning, see `../skills/gap-selling/references/topics/problem-identification-chart.md` and `../skills/gap-selling/references/patterns/discovery-process.md`.
- For how the PIC drives prospecting message construction, see `../skills/gap-selling/references/topics/prospecting.md` and the `craft-prospecting-message.md` command.
- For the full framework connecting current state, future state, and the gap, see `../skills/gap-selling/references/core/gap-framework.md`.
- See `../skills/gap-selling/SKILL.md` for the full methodology routing table.
