---
description: Handle a sales objection by identifying its type, holding it against the buyer's future state, and redirecting to outcome value.
argument-hint: "[objection type: general | dark | stalled | too-expensive | no-budget | cant-afford]"
---

# Handle Objection

**Purpose:** Use this command when a prospect raises any objection — going dark, stalling, or a price concern. It applies the Gap Selling **"I'm Confused" Tactic** to redirect the conversation from the objection itself to the buyer's desired future state, so you are always solving for outcomes, never defending features or price.

**When to use:**
- A prospect stops responding after expressing strong interest (goes dark)
- A deal stalls with repeated delays despite continued engagement
- A buyer says "It's too expensive," "We don't have the budget," or "We can't afford it"
- A prospect raises a general concern that appears to threaten deal progress

---

## Steps

### 1. Identify the objection type

Determine which of the four situations you are facing:

| Situation | Type |
|---|---|
| Prospect has gone silent | **Dark Prospect** |
| Meetings keep rescheduling, no forward movement | **Stalled Deal** |
| "It's too expensive" | **Price — Too Expensive** |
| "We don't have the budget" | **Price — Budget Issue** |
| "We can't afford it" | **Price — Affordability Issue** |
| Any other stated concern | **General Objection** |

### 2. Pull your discovery data

Read your notes from the original discovery conversation. Identify and write down:
- The prospect's **current state**: the specific problems, operational pain, and financial impact they described.
- The prospect's **future state**: the specific outcomes and goals they said they wanted to achieve, with numbers if available.
- The **gap**: the concrete dollar or operational distance between where they are now and where they want to be.

If this data is incomplete, stop. Do not attempt to handle the objection without it. Run `/run-discovery` first.

### 3. Route to the correct workflow

---

#### Dark Prospect — Re-engage

1. Do not send a generic "just checking in" message.
2. Open your outreach with: **"I'm confused. You said…"**
3. Restate the exact current-state pain the prospect described (the problem and its impact).
4. Restate the future state they said they wanted to achieve.
5. Point out explicitly: by going silent, they are sacrificing the future state they told you they wanted.
6. Close with a direct clarifying question — choose one:
   - "Has something changed?"
   - "Were you able to solve your problem another way?"
   - "Have you decided not to pursue [stated goal]?"
7. Stop. Listen carefully to the response and determine next steps from their answer.

---

#### Stalled Deal — Jumpstart

1. Agree to whatever postponement is being requested. Do not confront the delay directly.
2. Immediately follow with: **"But I'm a little confused."**
3. Restate the specific financial or operational impact the prospect told you they suffer each month without a solution.
4. Restate their stated goal with its original metric (e.g., "increase revenue by 20%").
5. Connect the delay explicitly to the growing cost of inaction: every month of delay is another month of that impact.
6. Ask a direct accountability question: "Is that OK?" or "How will that affect your ability to hit [stated goal]?"
7. Let the prospect either defend the delay or recommit to moving forward. Do not fill the silence.

---

#### Price Objection — Distinguish Type First

Before saying anything else, determine which price objection is actually being raised:

- **Too expensive** → The buyer questions whether the price is worth it.
- **Budget issue** → The organization has money but did not allocate it for this purchase.
- **Affordability issue** → The organization literally does not have the money available.

**If it is a true affordability issue:** walk away from the sale. Do not attempt to reframe, negotiate, or discount. The Gap Selling methodology requires you to act in the buyer's best interest — if they cannot pay, continuing wastes both parties' time.

**If it is "too expensive" or a budget issue**, proceed:

1. Open with: **"I'm confused."**
2. Restate the specific desired outcome the prospect said they want (with numbers from discovery).
3. Frame the price explicitly against the value of that outcome. Example structure:
   > "You said you want to [future state outcome]. Our solution costs $X. You told me [not having a solution] costs you $Y every month. That means in [Z months] you've already spent more in lost [revenue/time/efficiency] than the price of the solution — and that loss continues indefinitely."
4. For budget issues, also quantify the cost of waiting to reallocate: "Every month without a budget decision costs you $[monthly impact]."
5. After delivering the reframe, **stop talking immediately.**
6. Listen. Make the buyer articulate why their desired outcome is not worth the price. Do not rescue them from that question.
7. Respond only after hearing their full answer.

---

#### General Objection — Hold Against Future State

1. Do not ask the prospect to clarify why the objection is important to them.
2. Hold the objection against the customer's stated future state: would resolving this concern actually get them closer to their desired outcome?
3. **If the objection is not aligned with their future state**, open with: **"I'm confused."**
4. Restate the customer's primary desired outcome with specific data from your discovery.
5. Demonstrate why the objection is minor or irrelevant relative to what they are trying to achieve. Make the math visible (e.g., "You're concerned about [X], but your goal is [Y], which is 30× larger than [X]").
6. Ask directly: "How does this concern justify sacrificing everything you're trying to achieve?"
7. Listen. The response will either reveal the objection was not real (they move past it) or surface new substantive information you must address seriously.

**If the objection IS aligned with their future state:** treat it as a legitimate concern. Address it directly without the "I'm confused" frame — resolving it moves them closer to their desired outcome.

---

## Verify

Confirm the objection has been handled by checking all of the following:

- [ ] You identified the objection type before responding.
- [ ] You used the prospect's own current-state and future-state language — not generic product language.
- [ ] You opened with "I'm confused" (or "But I'm a little confused") in any dark/stall/misaligned-objection scenario.
- [ ] For price objections, you distinguished budget from affordability before deciding whether to continue.
- [ ] You reframed price against outcome value, not against product features or competitor pricing.
- [ ] You stopped talking after delivering the reframe and waited for the prospect's response.
- [ ] If affordability was genuine, you walked away or have a plan to do so.
- [ ] The prospect either re-engaged, recommitted, defended their position with new information, or the deal was disqualified — there is no ambiguous middle state remaining.

---

## Notes

- **Buyers buy change, not products.** Every objection response must anchor to the outcome the buyer said they want — never to the product's capabilities or your price sheet. The moment you defend price or features, you have left Gap Selling.
- The **"I'm Confused" Tactic** works because it implies you may be the one in error, which challenges the prospect without triggering defensiveness. Use the exact phrase — paraphrases lose the effect.
- **Selling to Need** (simply showing a prospect you can solve their problem) is the most common reason objections feel unanswerable. If you never built the future state and calculated the gap in discovery, you have no leverage here. Run `/calculate-gap` to reconstruct it before proceeding.
- For pipeline decisions about whether to continue pursuing a stalled deal at all, run `/review-pipeline`.
- For deep background on the budget vs. affordability distinction and gap calculation math, see `../skills/gap-selling/references/patterns/gap-calculation.md`.
- For the full objection-handling reference including the "going dark" and price objection frameworks, see `../skills/gap-selling/references/patterns/objection-handling.md`.
- For discovery data required to power these responses, see `../skills/gap-selling/references/patterns/discovery-process.md`.
- Return to the methodology router at `../skills/gap-selling/SKILL.md` for related commands and reference files.
