# Case Study: Inventory Management at FreshHarvest Distribution

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

FreshHarvest Distribution is a regional food distributor based in DeKalb, Illinois, that supplies organic produce to grocery stores across the Midwest. One of their best-selling products is a premium organic salad kit with a **shelf life of exactly one week**. At the beginning of each week, the warehouse manager must decide how many cases to order from the supplier. Cases that are not sold by the end of the week are discarded (perishable goods cannot be carried over).

Angela Torres, the warehouse manager, faces the classic newsvendor-type challenge but with a twist: she makes this decision repeatedly, week after week, and she wants a long-term optimal ordering policy — not just a one-shot solution. Her boss, David Kim (VP of Supply Chain), has asked her to develop a **Markov Decision Process model** to determine the best ordering policy.

Angela provides the following information:

## Problem Parameters

- **Maximum warehouse capacity:** 4 cases (she cannot store more than 4 cases at any time)
- **Cost per case ordered:** $120
- **Selling price per case:** $200
- **Salvage value for unsold cases:** $0 (discarded at end of week)
- **Shortage penalty:** $50 per case of unmet demand (lost goodwill and emergency sourcing costs)
- **Fixed ordering cost:** $80 per order (charged whenever a non-zero order is placed)

Weekly demand follows this probability distribution (based on two years of historical sales data):

| Demand (cases) | 0    | 1    | 2    | 3    | 4    |
|:-------------- |:---- |:---- |:---- |:---- |:---- |
| Probability     | 0.05 | 0.20 | 0.35 | 0.25 | 0.15 |

## State and Decision Structure

- **State:** Inventory on hand at the **beginning** of the week, **before** ordering. Since leftover inventory is discarded each week, the state at the start of each week is always **0 cases** (nothing carries over). However, Angela is considering a modified product with a **two-week shelf life**, which changes the problem fundamentally.

Angela says: "For the current perishable product, the decision each week is simply how many cases to order, starting from zero. But David wants me to also analyze what happens if we switch to a new packaging technology that extends shelf life to two weeks. In that case, unsold inventory carries over and the state space becomes more interesting."

---

## Part I: Single-Period Shelf Life (Warm-Up)

**(a)** With a one-week shelf life, the starting inventory is always 0. The only decision each week is how many cases $q$ to order, where $q \in \{0, 1, 2, 3, 4\}$. For each possible order quantity, compute the expected weekly profit:

$$E[\text{Profit}(q)] = E[\text{Revenue}] - \text{Order Cost} - \text{Fixed Cost} \cdot \mathbf{1}(q > 0) - E[\text{Shortage Penalty}]$$

Which order quantity maximizes expected weekly profit? Show all calculations.

**(b)** Create a table showing, for each order quantity, the probability distribution of weekly profit. Plot the probability mass function of profit for the top two order quantities. Discuss the trade-off between expected profit and profit variability.

---

## Part II: Two-Week Shelf Life (Full MDP)

With the new packaging, unsold cases survive one additional week. Now the problem becomes a true MDP.

- **State $s$:** Inventory on hand at the start of the week (before ordering), $s \in \{0, 1, 2, 3, 4\}$.
- **Action $q$:** Number of cases to order, where $q \in \{0, 1, \ldots, 4 - s\}$ (cannot exceed capacity).
- **Transition:** After ordering $q$ cases, available inventory is $s + q$. Demand $D$ is realized. Leftover inventory is $\max(0, s + q - D)$, which carries over to the next week (capped at 4). If $D > s + q$, there is a shortage of $D - (s+q)$ cases.

**(c)** For each state-action pair $(s, q)$, compute the **expected immediate reward** (profit minus costs). Present a table of expected rewards $r(s, q)$ for all feasible state-action pairs.

**(d)** For each state-action pair $(s, q)$, compute the **transition probabilities** $P(s' | s, q)$ for all reachable next states $s'$. Present these as a set of transition probability tables (one per state-action pair, or a combined table). Verify that all rows sum to 1.

**(e)** Using **policy enumeration**, consider the following three candidate policies and compute their long-run average weekly profit:

- **Policy A (Conservative):** Order up to 2 cases (i.e., order $q = \max(0, 2 - s)$)
- **Policy B (Moderate):** Order up to 3 cases (i.e., order $q = \max(0, 3 - s)$)
- **Policy C (Aggressive):** Order up to 4 cases (i.e., order $q = \max(0, 4 - s)$)

For each policy, construct the resulting Markov chain transition matrix, find the steady-state distribution, and compute the long-run average weekly profit.

**(f)** David Kim asks: "How sensitive is the optimal policy to the shortage penalty? If we could reduce our shortage penalty to $20 per case by establishing backup supplier agreements, would our ordering policy change?" Re-evaluate Policies A, B, and C for shortage penalties of $20, $50 (baseline), $80, and $120. For each penalty level, determine which of the three candidate policies performs best. Create a table showing how the best policy and average profit change. Plot the average profit of each policy as a function of the shortage penalty.

**(g)** Simulate FreshHarvest's operation over 52 weeks (one year) under both Policy B (Moderate) and Policy C (Aggressive). Use 500 simulation replications. For each replication, track:
   - Total annual profit
   - Number of weeks with shortages
   - Number of weeks with leftover inventory carried over

Report the mean and 95% confidence interval of annual profit under each policy. Create a histogram comparing annual profit distributions.

**(h)** Angela wants to present a recommendation to David. Write a brief executive summary (half a page) that explains the key findings in non-technical language. Address: What is the recommended ordering policy? How much better is it than the current approach? Is the new packaging technology worth the investment if it costs an additional $15 per case?

---

## Deliverables

1. A written report (PDF or Word) containing your analysis, formulations, and recommendations.
2. A Google Colab notebook with all computational work, clearly organized.
