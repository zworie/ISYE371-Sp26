# ISYE 371: Probabilistic Operations Research
## Lecture Notes: Inventory Management, from Deterministic to Probabilistic Models

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was drafted with the assistance of Google Gemini; this public edition was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Topic: From Deterministic to Probabilistic Inventory Models

## Part 1: The Deterministic Model (EOQ)

### 1.1 Introduction

The **Economic Order Quantity (EOQ)** model is the fundamental building block of inventory theory. It answers the question: *\"How much should we order?\"*

### 1.2 Assumptions

To construct this model, we assume a \"Perfect World\":

1.  **Demand (**$D$**)** is constant, known, and continuous (rate per year).

2.  **Lead Time (**$L$**)** is constant and known.

3.  **Stockouts** are not allowed (demand must be met).

4.  **Costs** are constant:

    - **K**: Ordering/Setup cost (per order).

    - **h**: Holding cost (per unit, per year).

    - **c**: Unit purchase cost.

### 1.3 Derivation of the EOQ Formula

We aim to minimize the **Total Annual Cost (TAC)**. The TAC is the sum of three components:

$$
\text{TAC} = \text{Purchase Cost} + \text{Ordering Cost} + \text{Holding Cost}
$$

Let **Q** be the order quantity.

1.  **Purchase Cost:** $D \times c$ (This is constant regardless of **Q**, so it will not affect the minimization).

2.  **Ordering Cost:** Number of orders per year is $D/Q$. Total cost is $\frac{D}{Q}K$.

3.  **Holding Cost:** Average inventory is $Q/2$. Total cost is $\frac{Q}{2}h$.

The relevant cost function **TC(Q)** is:

$$
TC(Q) = \frac{D}{Q}K + \frac{Q}{2}h
$$

To find the minimum, we take the derivative with respect to **Q** and set it to zero:

$$
\frac{dTC}{dQ} = -\frac{DK}{Q^2} + \frac{h}{2} = 0
$$

Rearranging the terms:

$$
\frac{h}{2} = \frac{DK}{Q^2}
$$

$$
Q^2 = \frac{2DK}{h}
$$

$$
Q^* = \sqrt{\frac{2DK}{h}}
$$

### 1.4 Example: \"The Daily Grind\" (Deterministic)

Consider a cafe with the following parameters:

- **D** = 15,000 bags/year

- **K** = \$15 per order

- **h** = \$2.50 per bag/year

- **L** = 7 days (approx 0.019 years)

**Step A: Calculate Optimal Order Quantity**

$$
Q^* = \sqrt{\frac{2(15,000)(15)}{2.50}} = \sqrt{180,000} \approx 424 \text{ bags}
$$

Step B: Calculate Reorder Point (R)

In a deterministic world, we reorder exactly when the inventory level equals the demand during lead time.

Daily Demand (d) = $15,000/365 \approx 41.1$ bags/day.

$$
R = d \times L = 41.1 \times 7 \approx 288 \text{ bags}
$$

**Conclusion:** We order **424** bags whenever inventory drops to **288**.

## Part 2: The Transition to Reality

### 2.1 The Problem with Averages

The EOQ model relies on the assumption that **D** and **L** are constant. In reality, they are random variables.

If we use the deterministic reorder point **R = 288**, we are effectively covering the **mean** demand during lead time.

- If demand during lead time is distributed normally, demand will exceed the mean 50% of the time.

- **Result:** Implementing the deterministic solution in a stochastic world results in a **50% stockout risk per cycle**.

### 2.2 Visualization

(Refer to Scenario A in the [inventory simulation notebook](ISYE371_Inventory_Simulation.ipynb) and the [Simulation Companion](ISYE371_Inventory_Simulation_Companion.md).)

The \"Perfect Sawtooth\" pattern breaks down. Late deliveries or demand spikes cause the inventory to dip below zero (stockouts), leading to lost sales and customer dissatisfaction.

## Part 3: The Probabilistic (Q,r) Model

### 3.1 Extensions

We extend the model to handle uncertainty by introducing **Safety Stock**.

- Let $x_L$ be the demand during lead time.

- $x_L$ is a random variable following a Normal Distribution: $x_L \sim N(\mu_L, \sigma_L)$.

### 3.2 Definition: Service Level

We define the Cycle Service Level (**α**) as the probability of *not* running out of stock during the lead time.

$$
\text{Service Level } (\alpha) = P(\text{Demand during lead time} \le \text{Reorder Point})
$$

$$
\alpha = P(x_L \le r)
$$

### 3.3 Derivation of Safety Stock

We define the Reorder Point (**r**) as the Expected Demand plus a buffer (Safety Stock):

$$
r = \mu_L + ss
$$

Using the Standard Normal distribution (**Z**):

$$
P\left(Z \le \frac{r - \mu_L}{\sigma_L}\right) = \alpha
$$

Let $z_\alpha$ be the \"Z-score\" corresponding to probability **α**.

$$
\frac{r - \mu_L}{\sigma_L} = z_\alpha
$$

$$
r - \mu_L = z_\alpha \sigma_L
$$

$$
ss = z_\alpha \sigma_L
$$

Thus, the formula for the Reorder Point is:

$$
r = \mu_L + z_\alpha \sigma_L
$$

### 3.4 Example: \"The Daily Grind\" (Target Service Level)

We adopt a policy to achieve a **98% Service Level**.

- Daily Demand Std Dev ($\sigma_D$) = 30 bags.

- Lead Time (**L**) = 7 days.

Step A: Calculate Risk over Lead Time

The variance adds up over time.

$$
\sigma_L = \sigma_D \sqrt{L} = 30 \sqrt{7} \approx 79.4 \text{ bags}
$$

Step B: Determine Z-Score

For α = 0.98, we look up the Standard Normal Table:

$$
z_{0.98} \approx 2.05
$$

**Step C: Calculate Reorder Point**

$$
r = 288 + (2.05)(79.4) = 288 + 163 = 451 \text{ bags}
$$

We carry **163 units** of Safety Stock.

## Part 4: Optimal Safety Stock (Cost Minimization)

### 4.1 The Economic Trade-off

In Part 3, we arbitrarily chose 98%. But is 98% the right number?

Economics tells us the optimal service level exists where the marginal cost of holding safety stock equals the marginal savings from avoided stockouts.

### 4.2 Notation

- **h**: Holding cost per unit per year.

- **Cs**: Shortage cost (penalty) per unit lost.

- **D/Q**: The number of order cycles per year (number of times we are exposed to risk).

- **E(z)**: Expected shortage units (based on loss function).

### 4.3 Total Relevant Cost

We want to minimize **TC(r)**:

$$
TC(r) = \text{Holding Cost of SS} + \text{Annual Shortage Cost}
$$

$$
TC(r) = h(r - \mu_L) + \frac{D}{Q} C_s \int_{r}^{\infty} (x - r) f(x) dx
$$

### 4.4 The Optimization Result

By differentiating the cost function with respect to **r** and setting it to 0 (applying Leibniz Integral Rule), we derive the optimal probability of a stockout:

$$
P(\text{Stockout}) = \frac{hQ}{D C_s}
$$

This means the Optimal Service Level (**α**\*) is:

$$
\alpha^* = 1 - \frac{hQ}{D C_s}
$$

### 4.5 Example: \"The Daily Grind\" (Optimization)

Let\'s find the true optimal service level based on our costs.

- **h** = \$2.50

- **Q** = 424

- **D** = 15,000

- **Cs** = \$25.00 (Cost of lost sale)

**Step A: Calculate Optimal Probability of Stockout**

$$
P(\text{Stockout}) = \frac{(2.50)(424)}{(15,000)(25)} = \frac{1,060}{375,000} \approx 0.0028
$$

**Step B: Optimal Service Level**

$$
\alpha^* = 1 - 0.0028 = 0.9972 \quad (99.72\%)
$$

Step C: Determine Optimal Safety Stock

Find the Z-score for 0.9972.

$$
z \approx 2.77
$$

$$
r^* = 288 + (2.77)(79.4) = 288 + 220 = 508 \text{ bags}
$$

Conclusion:

Given the high cost of losing a customer ($C_s = \$25$), a 98% service level was actually too low. The math proves we should aim for 99.72% and hold 220 units of safety stock to maximize profit.

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Google Gemini, as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Deterministic EOQ, the probabilistic (Q, r) model with safety stock, and the optimal service level: Hillier & Lieberman, §18.3 (Deterministic Continuous-Review Models) and §18.6 (A Stochastic Continuous-Review Model); Taha, Ch. 13 (Inventory Modeling).

**Specific results, examples and tools.**

- The EOQ formula is usually traced to Harris (1913).
- The cafe data are constructed for teaching.

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
