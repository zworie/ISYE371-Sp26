# Case Study: Predictive Maintenance at PrecisionCast Foundry

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

PrecisionCast is a foundry in Rockford, Illinois, that produces high-tolerance metal castings for the aerospace industry. Their crown jewel is a computer-controlled CNC milling machine — the Titan X500 — worth $2.4 million. The machine's condition directly affects product quality, scrap rates, and delivery schedules.

Tom Reeves, the plant maintenance manager, has been tracking the Titan X500's condition using an embedded sensor system that classifies the machine into one of three states at the beginning of each week:

- **State 0 — Excellent:** The machine operates within all tolerances. Product quality is at its highest.
- **State 1 — Fair:** Minor vibration anomalies detected. The machine still produces acceptable parts, but scrap rates are elevated.
- **State 2 — Poor:** Significant degradation detected. Parts frequently fail quality inspection. The machine is at risk of catastrophic failure.

Tom explains to the plant manager, Rita Chen: "Every Monday morning, we check the machine's condition. Based on what we see, we have to decide what to do. We can either let it keep running, perform preventive maintenance, or do a full overhaul. Each option has different costs and different effects on how the machine transitions to next week's state."

Rita responds: "We need a policy — a clear rule for what action to take in each state — that minimizes our long-run average weekly cost. Can your team figure this out?"

## Action Options and Transition Probabilities

At each decision epoch (Monday morning), the maintenance team can choose from the following actions depending on the current state:

### Action 1: Do Nothing (operate as-is)
Cost: $0 (but degradation continues naturally)

| From \ To   | Excellent | Fair | Poor |
|:----------- |:--------- |:---- |:---- |
| **Excellent** | 0.70    | 0.25 | 0.05 |
| **Fair**      | 0.00    | 0.50 | 0.50 |
| **Poor**      | 0.00    | 0.00 | 1.00 |

### Action 2: Preventive Maintenance
Cost: $2,000 (can only be performed in states Fair or Poor)

| From \ To   | Excellent | Fair | Poor |
|:----------- |:--------- |:---- |:---- |
| **Fair**      | 0.60    | 0.35 | 0.05 |
| **Poor**      | 0.30    | 0.50 | 0.20 |

### Action 3: Full Overhaul
Cost: $8,000 (can only be performed in state Poor; restores machine to Excellent with certainty)

| From \ To   | Excellent | Fair | Poor |
|:----------- |:--------- |:---- |:---- |
| **Poor**      | 1.00    | 0.00 | 0.00 |

Additionally, operating in each state incurs a **weekly quality cost** due to scrap and rework:

| State | Weekly Quality Cost |
|:----- |:------------------- |
| Excellent | $500 |
| Fair | $3,000 |
| Poor | $9,000 |

The **total weekly cost** for a given state-action pair is the sum of the action cost and the quality cost.

---

## Questions

**(a)** Enumerate all feasible state-action pairs. For each pair, compute the total weekly cost (action cost + quality cost). Present this in a clearly organized table.

**(b)** For the "Do Nothing" policy (Action 1 in all states), set up the transition matrix and find the steady-state probabilities. Compute the long-run average weekly cost under this policy.

**(c)** Consider the following candidate policy: "Do Nothing in Excellent, Preventive Maintenance in Fair, Full Overhaul in Poor." Set up the transition matrix under this policy and find the steady-state probabilities. Compute the long-run average weekly cost. Compare it to the "Do Nothing" policy from part (b).

**(d)** Enumerate **all possible deterministic stationary policies** (i.e., all feasible combinations of one action per state). There should be a manageable number since the action sets differ by state. For each policy, compute the transition matrix, steady-state distribution, and long-run average weekly cost. Present your results in a summary table. Which policy is optimal?

**(e)** Tom is concerned about the risk of catastrophic failure. If the machine is in **Poor** condition and fails catastrophically (which happens with probability 0.15 each week when no maintenance is performed), the emergency repair cost is $25,000 and the machine is down for two weeks. Modify the "Do Nothing" transition probabilities for the Poor state to include a **Catastrophic Failure** state (a 4th state that transitions back to Excellent after the emergency repair). Re-enumerate the feasible policies for the expanded state space and find the new optimal policy. Does the optimal policy change compared to part (d)?

**(f)** Rita wants to understand the value of the sensor system. Suppose without sensors, the maintenance team cannot distinguish between Excellent and Fair — they can only tell when the machine is in Poor condition. Under this **partial observability**, what is the best policy the team can implement? Compute the long-run average cost and compare it to the fully observable optimal policy. What is the annual value of the sensor system?

**(g)** Simulate the machine's operation over 200 weeks under three policies: (i) Do Nothing, (ii) your optimal policy from part (d), and (iii) "Always Overhaul when Poor, otherwise Do Nothing." Track the cumulative cost over time for each policy. Plot the three cumulative cost curves on the same graph. Discuss the results.

---

## Deliverables

1. A written report (PDF or Word) containing your analysis, formulations, results, and recommendations for Tom and Rita.
2. A Google Colab notebook with all computational work, clearly organized with markdown headers.
