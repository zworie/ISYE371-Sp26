# Case Study: Renewable Energy Investment at GreatLakes Power Cooperative

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

GreatLakes Power Cooperative (GLPC) is a rural electric cooperative serving 45,000 member-households across six counties in northern Illinois and southern Wisconsin. With its current coal-fired power plant aging and new federal carbon regulations looming, GLPC's Board of Directors must decide how to invest in the cooperative's energy future over the next 20 years.

Board Chair Patricia Walsh opens the strategic planning session: "We have three major options on the table, and we need to make a decision within the next two months. Each path carries significant uncertainty — about future energy prices, regulatory policy, and technology costs. We owe it to our member-owners to choose wisely."

GLPC's General Manager, James Okonkwo, has assembled the following data with help from engineering consultants and financial advisors.

## The Three Investment Options

### Option A: Solar Farm + Battery Storage
Build a 50 MW solar installation with 20 MWh battery storage on cooperative-owned farmland.

- **Capital cost:** $62 million
- **Annual operating cost:** $1.2 million
- **Useful life:** 25 years
- **Financing:** 70% through USDA Rural Utilities Service loan at 3.5% interest; 30% from reserves

### Option B: Natural Gas Combined Cycle Plant
Replace the coal plant with a modern, efficient natural gas plant.

- **Capital cost:** $45 million
- **Annual operating cost:** $8 million (heavily dependent on natural gas prices)
- **Useful life:** 30 years
- **Financing:** Conventional utility bond at 4.2% interest

### Option C: Hybrid Approach
Build a 25 MW solar installation (no battery) combined with a smaller natural gas peaker plant.

- **Capital cost:** $52 million
- **Annual operating cost:** $5.5 million
- **Useful life:** 25 years
- **Financing:** Mixed (USDA loan for solar, bonds for gas)

GLPC also has the option to **delay the decision by 2 years** at a cost of $4 million (to keep the aging coal plant running with required maintenance). After the delay, more information about regulations and gas prices will be available, and the same three options remain.

## Uncertain Factors

### Uncertainty 1: Federal Carbon Regulation (resolved in Year 1)

| Regulation Outcome | Probability | Impact |
|:------------------ |:----------- |:------ |
| **Strict carbon tax** ($50/ton) | 0.30 | Adds $6M/year to Option B operating cost; adds $3M/year to gas portion of Option C |
| **Moderate regulation** ($25/ton) | 0.45 | Adds $3M/year to Option B; adds $1.5M/year to Option C |
| **No new regulation** | 0.25 | No additional cost |

Option A (solar) is unaffected by carbon regulation.

### Uncertainty 2: Natural Gas Prices (affects annual operating costs)

| Gas Price Scenario | Probability | Option B Annual Cost Multiplier | Option C Annual Cost Multiplier |
|:------------------ |:----------- |:------------------------------- |:------------------------------- |
| **High prices** | 0.25 | 1.40 (=$11.2M/yr) | 1.30 (=$7.15M/yr) |
| **Medium prices** | 0.50 | 1.00 (=$8.0M/yr) | 1.00 (=$5.5M/yr) |
| **Low prices** | 0.25 | 0.70 (=$5.6M/yr) | 0.80 (=$4.4M/yr) |

Option A (solar) operating costs are not affected by gas prices.

### Uncertainty 3: Solar Technology Cost Reduction (relevant if delaying)

If GLPC delays 2 years, solar costs may decrease:

| Solar Cost Trend | Probability | Effect on Option A Capital Cost | Effect on Option C Capital Cost |
|:---------------- |:----------- |:------------------------------- |:------------------------------- |
| **Rapid decline** | 0.35 | Reduces by 20% (to $49.6M) | Reduces by 10% (to $46.8M) |
| **Moderate decline** | 0.45 | Reduces by 10% (to $55.8M) | Reduces by 5% (to $49.4M) |
| **No change** | 0.20 | Stays at $62M | Stays at $52M |

## Financial Evaluation

All options should be evaluated using a **20-year Net Present Value (NPV)** analysis with a discount rate of **5%**. Revenue is assumed to be the same across all options (GLPC will meet the same demand regardless). Therefore, the decision should minimize total NPV of costs (capital + operating + carbon costs).

For simplicity, assume:
- All capital costs are incurred at Year 0 (or Year 2 if delayed)
- Annual operating costs (including carbon costs and gas price effects) are constant over the evaluation period
- The present value of an annuity of $1/year for 20 years at 5% is approximately **$12.46**

---

## Questions

**(a)** For each of the three options (A, B, C), compute the **total 20-year NPV of costs** under each combination of carbon regulation and gas price scenario (that's 3 × 3 = 9 scenarios for Options B and C, and 3 scenarios for Option A since it's not affected by gas prices). Present your results in a clearly organized payoff table. Which option has the lowest cost under the most likely scenario (moderate regulation, medium gas prices)?

**(b)** Construct a **decision tree** for the "decide now" problem (ignoring the delay option for now). The tree should include:
   - Decision node: Choose Option A, B, or C
   - Chance node: Carbon regulation outcome
   - Chance node: Gas price scenario

Assume carbon regulation and gas prices are independent. Using the rollback method, compute the expected NPV of costs for each option. Which option minimizes expected cost?

**(c)** Apply the following **decision criteria** to the payoff table from part (a):
   1. **Maximin criterion** (minimize the maximum possible cost)
   2. **Minimax regret criterion** (minimize the maximum regret)
   3. **Hurwicz criterion** with optimism parameter $\alpha = 0.4$

Do all criteria agree on the best option? Discuss which criterion is most appropriate for a rural electric cooperative and why.

**(d)** Compute the **Expected Value of Perfect Information (EVPI)** for:
   1. Carbon regulation outcome
   2. Natural gas price scenario
   3. Both carbon regulation and gas prices simultaneously

Interpret each EVPI in practical terms. How much should GLPC be willing to pay for a perfect crystal ball about future regulations? About gas prices?

**(e)** Now incorporate the **delay option** into the decision tree. If GLPC delays 2 years:
   - They incur the $4M delay cost immediately
   - After 2 years, they observe the carbon regulation outcome (it is resolved with certainty)
   - They also observe the solar cost trend
   - Gas prices remain uncertain at the time of the delayed decision
   - The delayed project then runs for 18 years (not 20) from the time of construction

Extend the decision tree to include the delay branch. Solve using rollback. Is delaying the decision worth the $4M cost? Under what conditions is delay optimal?

**(f)** James Okonkwo can commission a **regulatory forecast study** from a Washington consulting firm for $500,000. The study will predict the carbon regulation outcome as "Strict likely," "Moderate likely," or "No regulation likely." The study's reliability is:

| | Study says "Strict likely" | Study says "Moderate likely" | Study says "No regulation likely" |
|:--- |:--- |:--- |:--- |
| **Actual: Strict** | 0.70 | 0.20 | 0.10 |
| **Actual: Moderate** | 0.15 | 0.65 | 0.20 |
| **Actual: None** | 0.05 | 0.25 | 0.70 |

Compute the EVSI (Expected Value of Sample Information) for this study. Should GLPC commission the study? Compute posterior probabilities of each regulation outcome given each possible study result.

---

## Deliverables

1. A written report (PDF or Word) presenting your analysis and a clear strategic recommendation for the GLPC Board.
2. A Google Colab notebook with all computational work, clearly organized.
3. A one-page executive summary suitable for presentation to the cooperative's member-owners.
