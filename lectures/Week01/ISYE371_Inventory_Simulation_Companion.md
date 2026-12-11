# ISYE 371: Probabilistic Operations Research
## Simulation Companion: Understanding Inventory Dynamics

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This guide was drafted with the assistance of Google Gemini; this public edition was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## 1. Introduction

This document serves as a guide to the Python simulation code used in our Inventory Management module ([ISYE371_Inventory_Simulation.ipynb](ISYE371_Inventory_Simulation.ipynb)). The simulation compares two distinct strategies for managing inventory in a volatile environment:

1.  **Deterministic EOQ Policy:** Optimizes for a \"perfect world\" (ignoring variability).

2.  **Probabilistic (Q,r) Policy:** Optimizes for the \"real world\" (using Safety Stock to buffer against risk).

## 2. Key Simulation Parameters

You will find these variables at the top of the code. They define the \"world\" our coffee shop operates in.

| **Parameter** | **Variable Name** | **Value in Code** | **Meaning** |
|------------------|------------------|------------------|------------------|
| **Volatility** | STD_DEV_DAILY_DEMAND | 30.0 | **The Risk Factor.** Daily demand fluctuates wildly (Mean ≈ 41, $\sigma$ = 30). This represents high uncertainty. |
| **Lead Time** | LEAD_TIME | 7 | **The Exposure Time.** It takes 7 days for an order to arrive. Anything can happen in this week. |
| **Shortage Penalty** | SHORTAGE_COST | \$25.00 | **The Stakes.** Losing a sale is expensive (lost profit + reputation). |
| **Holding Cost** | HOLDING_COST | \$2.50 | **The Cost of Safety.** It costs much less to hold a unit than to lose a sale (1:10 ratio). |

## 3. How the Simulation Works (The Logic)

The code runs a for loop representing 365 days. Every day, three things happen in strict sequence:

### Step 1: Order Arrival

- **Logic:** The system checks if any truck sent 7 days ago has arrived today.

- **Action:** If yes, the current_inventory increases by $Q$.

### Step 2: Reorder Decision

- **Logic:** The system checks the **Inventory Position**.

  - $\text{Inventory Position} = \text{On Hand} + \text{On Order}$

- **Rule:** If $\text{Inventory Position} \le \text{Reorder Point } (r)$, we place a new order for $Q$ units immediately.

- **Note:** The EOQ model uses $r = 288$ (Average Demand $\times$ Lead Time). The (Q,r) model uses $r = 451$ (Average + Safety Stock).

### Step 3: Customer Demand

- **Logic:** A random number is generated for today\'s demand using a Normal Distribution.

- **Action:** We subtract this demand from inventory. If inventory drops below zero, we record positive **Stockout Units**.

## 4. Understanding the Metrics

The simulation outputs two different \"Service Level\" metrics. It is crucial to understand the difference.

### A. Cycle Service Level (Type 1) $\alpha$

- **Definition:** The probability of **not** having a stockout during a replenishment cycle.

- **Question:** \"Did we survive the lead time without hitting zero?\" (Binary: Yes or No).

- **In the Simulation:** If you order 38 times a year, and you hit zero stock in 20 of those cycles, your Cycle Service Level is $\approx 47\%$.

### B. Fill Rate (Type 2) $\beta$

- **Definition:** The percentage of total customer demand that was satisfied immediately from stock.

- **Question:** \"Of the 15,000 customers who walked in, what percentage got their coffee?\"

- **The Formula:**

  $$\text{Fill Rate} = 1 - \frac{\text{Total Lost Sales}}{\text{Total Annual Demand}}$$

- **Observation:** Fill Rate is usually **higher** than Cycle Service Level. Why? Because most days are \"safe days\" (when you have plenty of stock). These easy wins boost the percentage.

### C. Total Cost

- **The Bottom Line:**

  $$\text{Total Cost} = \text{Ordering Cost} + \text{Holding Cost} + \text{Shortage Cost}$$

- **Why EOQ Fails:** In the simulation, the EOQ model saves a few hundred dollars in Holding Cost but loses *thousands* of dollars in Shortage Costs because it hits the expensive \$25.00 penalty too often.

## 5. Student Exercises

To deepen your understanding, try modifying the Python code:

### Experiment A: \"The Calm World\"

Change STD_DEV_DAILY_DEMAND from 30.0 to 5.0.

- **Hypothesis:** What happens to the difference between EOQ and (Q,r)?

- **Expected Result:** The EOQ model should perform much better. When volatility is low, averages are reliable, and \"Safety Stock\" becomes unnecessary waste.

### Experiment B: \"The Low Stakes World\"

Change SHORTAGE_COST from 25.00 to 0.50.

- **Hypothesis:** Does it still make sense to hold 163 units of Safety Stock?

- **Expected Result:** The Total Cost of the (Q,r) model might actually become *higher* than EOQ. If customers don\'t care when you run out, insurance is a waste of money.

### Experiment C: \"New Year, New Luck\"

Change the random seed: np.random.seed(101) $\rightarrow$ np.random.seed(YOUR_STUDENT_ID).

- **Observation:** Does the EOQ model ever get \"lucky\" and survive a year without major stockouts? (It is possible, though unlikely in this scenario).

---

## Sources and References

This guide was written by the instructor for ISYE 371 (Spring 2026) with the assistance of Google Gemini, as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Simulation of EOQ and (Q, r) inventory policies: Hillier & Lieberman, §18.6 (A Stochastic Continuous-Review Model) and Ch. 20 (Simulation); Taha, Ch. 13 (Inventory Modeling).

**Specific results, examples and tools.**

- The simulation notebook uses NumPy (Harris et al., 2020), pandas (McKinney, 2010) and Matplotlib (Hunter, 2007).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
