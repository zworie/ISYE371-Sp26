# Case Study: Drug Development Pipeline at NovaBridge Pharmaceuticals

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

NovaBridge Pharmaceuticals is a mid-sized biotech company headquartered in Evanston, Illinois, focused on developing treatments for autoimmune diseases. The company's R&D team has identified a promising compound, **NB-407**, that shows potential for treating rheumatoid arthritis. Dr. Elena Park, VP of Research, must present a strategy recommendation to the Board of Directors regarding NB-407's development path.

Dr. Park convenes a meeting with her leadership team. "We're at a critical juncture," she begins. "NB-407 has shown promising results in our preclinical studies, but we now face a series of investment decisions, each with significant uncertainty. The board wants a rigorous analysis before committing further resources."

Carlos Mendez, the CFO, adds: "We need to understand not just the expected returns, but the full risk profile. Our cash reserves are limited, and a failed Phase III trial could put the company in serious financial difficulty."

## Decision Structure and Data

NovaBridge faces a sequence of decisions and uncertain outcomes:

### Decision 1: Pursue NB-407 or Abandon?

If NovaBridge abandons NB-407 now, they can license the preclinical data to a larger pharmaceutical company for **$3 million**.

If they proceed, they enter **Phase I clinical trials** at a cost of **$5 million**. Phase I trials test safety on a small group of healthy volunteers.

### Uncertainty 1: Phase I Outcome
- **Success** (safe, proceed to Phase II): probability **0.75**
- **Failure** (safety concerns, compound abandoned): probability **0.25**

If Phase I fails, the project is terminated with no salvage value (the $5M is lost).

### Decision 2 (if Phase I succeeds): Proceed to Phase II or License?

If NovaBridge licenses after Phase I success, they receive **$10 million** from a partner.

If they proceed to **Phase II trials** (efficacy testing on patients), the cost is **$18 million**.

### Uncertainty 2: Phase II Outcome
- **Strong efficacy** (clear positive results): probability **0.40**
- **Moderate efficacy** (mixed but promising results): probability **0.35**
- **Failure** (no significant efficacy): probability **0.25**

If Phase II fails, NovaBridge can still license remaining intellectual property for **$2 million**.

### Decision 3 (if Phase II shows Strong or Moderate efficacy): Proceed to Phase III or License?

If NovaBridge licenses after Phase II:
- After **strong** efficacy results: license fee = **$50 million**
- After **moderate** efficacy results: license fee = **$20 million**

If they proceed to **Phase III trials** (large-scale confirmatory trial), the cost is **$80 million**.

### Uncertainty 3: Phase III Outcome (depends on Phase II results)

**If Phase II showed Strong efficacy:**
- FDA Approval: probability **0.70** → Market revenue (see below)
- FDA Rejection: probability **0.30** → License remaining IP for **$8 million**

**If Phase II showed Moderate efficacy:**
- FDA Approval: probability **0.40** → Market revenue (see below)
- FDA Rejection: probability **0.60** → License remaining IP for **$5 million**

### Uncertainty 4: Market Reception (if FDA approves)

| Market Outcome | Probability | Revenue (10-year NPV) |
|:-------------- |:----------- |:--------------------- |
| Blockbuster | 0.20 | $800 million |
| Strong | 0.40 | $350 million |
| Moderate | 0.30 | $120 million |
| Weak | 0.10 | $40 million |

**Note:** All costs and revenues should be treated as net present values. Market revenue probabilities are the same regardless of whether Phase II showed strong or moderate efficacy.

---

## Questions

**(a)** Organize all cost, revenue, and probability data into a structured reference table. Clearly identify all decision nodes, chance nodes, and terminal payoffs.

**(b)** Draw a complete decision tree for this problem. Clearly distinguish between decision nodes (squares) and chance nodes (circles). Label all branches with their probabilities and all terminal nodes with their net payoffs (revenue minus all accumulated costs along the path). You may use Graphviz, draw.io, or hand-drawn diagrams.

**(c)** Using the **rollback method** (Bayes' decision rule), solve the decision tree by working backwards from the terminal nodes. Compute the expected monetary value (EMV) at each node. What is NovaBridge's optimal policy? State it as a complete contingent plan: "If X happens, do Y; if Z happens, do W..."

**(d)** Compute the **Expected Value of Perfect Information (EVPI)** for each uncertain event:
   1. EVPI for Phase I outcome
   2. EVPI for Phase II outcome
   3. EVPI for Phase III outcome (conditional on reaching Phase III)
   4. EVPI for Market Reception (conditional on FDA approval)

Which piece of information is most valuable? Discuss what this implies for NovaBridge's information-gathering strategy.

**(e)** **Sensitivity analysis on Phase II success probability.** The probability of strong efficacy in Phase II (currently 0.40) is uncertain. Let this probability vary from 0.10 to 0.70 (with the failure probability held at 0.25, and moderate efficacy adjusting to make probabilities sum to 1). Plot the EMV of "Proceed with development" as a function of the strong efficacy probability. At what probability does the optimal initial decision change from "Proceed" to "Abandon/License"?

**(f)** **Two-way sensitivity analysis.** Simultaneously vary the Phase II strong efficacy probability (0.10 to 0.70) and the Phase III approval probability given strong efficacy (0.40 to 0.90). Create a heatmap showing the EMV of the optimal strategy across this parameter space. Identify the region where "License after Phase I" becomes optimal.

**(g)** NovaBridge has the option to conduct a **preliminary biomarker study** before deciding whether to enter Phase I. The study costs **$1.5 million** and produces either a **Favorable** or **Unfavorable** signal about NB-407's likely efficacy.

The biomarker study has the following reliability:
- P(Favorable signal | Phase II will show Strong efficacy) = 0.85
- P(Favorable signal | Phase II will show Moderate efficacy) = 0.50
- P(Favorable signal | Phase II will Fail) = 0.15

Using Bayes' theorem, compute the posterior probabilities of Phase II outcomes given a Favorable signal and given an Unfavorable signal. Extend the decision tree to include the biomarker study decision at the very beginning. What is the optimal policy with the biomarker study option? What is the EVSI (Expected Value of Sample Information) of the biomarker study?

---

## Deliverables

1. A written report (PDF or Word) containing your complete analysis and strategic recommendation for the Board of Directors.
2. A Google Colab notebook with all computational work, clearly organized.
