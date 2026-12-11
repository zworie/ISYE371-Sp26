# ISYE 371: Probabilistic Operations Research
## MDP Session 2: Finite-Horizon MDPs and Dynamic Programming

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Recap from Session 1

We defined the five components of an MDP: states ($S$), actions ($A$), transition probabilities ($p_{ij}(a)$), rewards ($r(s,a)$), and the planning horizon ($T$). We saw that a **policy** $\delta$ maps states to actions, and that fixing a policy reduces the MDP to a Markov chain.

For small problems (like the 3D printer with 27 policies), we found the optimal policy by exhaustive enumeration. But we noted that real problems can have $10^{70}+$ policies. We need a smarter approach.

**Today's question:** If the system will run for exactly $N$ stages, how do we find the optimal policy *without* checking every possibility?

**Answer:** Dynamic programming — work backwards from the end.

---

## 1  Why Finite Horizons? A Motivating Scenario

### The 3D Printer: End-of-Semester Rush

It's the last 4 weeks of the semester. The engineering makerspace has exactly 4 print jobs remaining for senior design projects. After those 4 jobs, the printer will be retired. The manager wants to maximize total net reward across these 4 jobs.

**Same MDP as Session 1:**
- States: $S = \{O, D, X\}$ (Optimal, Degraded, Down)
- Actions: $A = \{\text{DN, PM, MR}\}$ (Do Nothing, Preventive Maintenance, Major Repair)
- Transition matrices: $P^{DN}$, $P^{PM}$, $P^{MR}$ (same as Session 1)
- Rewards: $r(s, a)$ (same as Session 1)
- **New:** Horizon $N = 4$ stages. The printer starts in state $O$.

### 1.1  Why Not Just Enumerate?

With 4 stages, the decision at each stage can depend on the current state. A policy for a finite-horizon MDP specifies an action for *each state at each stage*:

$$\delta = (\delta_1, \delta_2, \delta_3, \delta_4), \quad \text{where } \delta_t: S \to A$$

Number of possible policies: $(3^3)^4 = 27^4 = 531{,}441$.

Even for this tiny problem, enumeration is becoming impractical. And the number explodes with more states, actions, or stages.

---

## 2  The Key Idea: Backward Induction

Dynamic programming for MDPs is based on a beautifully simple idea:

> **Principle of Optimality (Bellman, 1957):** An optimal policy has the property that, regardless of the initial state and decision, the remaining decisions must constitute an optimal policy for the resulting state.

In plain English: **if you're making the best overall plan, then from any point onward, you must also be making the best plan for the remaining stages.**

This means we can solve the problem **backwards** — from the last stage to the first.

### 2.1  The Backward Induction Recipe

**Notation:**
- $V_t(s)$ = maximum expected total reward from stage $t$ onward, given that you're in state $s$ at stage $t$
- $\delta_t^*(s)$ = optimal action at stage $t$ in state $s$

**Step 1: Last stage ($t = N$).** At the final stage, there are no future consequences. Just pick the action with the best immediate reward:

$$V_N(s) = \max_{a \in A(s)} r(s, a)$$
$$\delta_N^*(s) = \arg\max_{a \in A(s)} r(s, a)$$

**Step 2: Work backwards ($t = N-1, N-2, \ldots, 1$).** At stage $t$, the reward for taking action $a$ in state $s$ is:

$$\text{immediate reward} + \text{expected future reward}$$
$$= r(s, a) + \sum_{j \in S} p_{sj}(a) \cdot V_{t+1}(j)$$

Choose the action that maximizes this total:

$$V_t(s) = \max_{a \in A(s)} \left[ r(s, a) + \sum_{j \in S} p_{sj}(a) \cdot V_{t+1}(j) \right]$$

$$\delta_t^*(s) = \arg\max_{a \in A(s)} \left[ r(s, a) + \sum_{j \in S} p_{sj}(a) \cdot V_{t+1}(j) \right]$$

> **💡 Intuition:** This is exactly like the backward induction you did on decision trees! Start at the leaves (last stage), compute values at each node, and work back to the root. The MDP version just has random transitions between stages instead of a fixed tree.

---

## 3  Worked Example: 3D Printer, 4-Job Horizon

Let's work through the 3D printer example with $N = 4$ stages.

**Recall the rewards:**

| State | DN | PM | MR |
|---|---|---|---|
| O | \$100 | \$50 | $-$\$100 |
| D | \$60 | \$10 | $-$\$140 |
| X | \$0 | $-$\$50 | $-$\$200 |

**Recall the transition matrices:** $P^{DN}$, $P^{PM}$, $P^{MR}$ from Session 1.

### Stage 4 (Last Job)

No future to worry about. Just maximize the immediate reward:

$$V_4(O) = \max(100, 50, -100) = 100 \quad \Rightarrow \quad \delta_4^*(O) = \text{DN}$$
$$V_4(D) = \max(60, 10, -140) = 60 \quad \Rightarrow \quad \delta_4^*(D) = \text{DN}$$
$$V_4(X) = \max(0, -50, -200) = 0 \quad \Rightarrow \quad \delta_4^*(X) = \text{DN}$$

This makes intuitive sense: at the very last job, maintenance is pointless because there's no future to improve.

### Stage 3

Now future consequences matter. For each state-action pair, compute:

$$Q_3(s, a) = r(s, a) + \sum_j p_{sj}(a) \cdot V_4(j)$$

**State O, Action DN:**
$$Q_3(O, \text{DN}) = 100 + [0.7(100) + 0.2(60) + 0.1(0)] = 100 + 82 = 182$$

**State O, Action PM:**
$$Q_3(O, \text{PM}) = 50 + [0.9(100) + 0.1(60) + 0.0(0)] = 50 + 96 = 146$$

**State O, Action MR:**
$$Q_3(O, \text{MR}) = -100 + [0.95(100) + 0.05(60) + 0.0(0)] = -100 + 98 = -2$$

$$V_3(O) = \max(182, 146, -2) = 182 \quad \Rightarrow \quad \delta_3^*(O) = \text{DN}$$

**State D, Action DN:**
$$Q_3(D, \text{DN}) = 60 + [0.3(100) + 0.5(60) + 0.2(0)] = 60 + 60 = 120$$

**State D, Action PM:**
$$Q_3(D, \text{PM}) = 10 + [0.6(100) + 0.3(60) + 0.1(0)] = 10 + 78 = 88$$

**State D, Action MR:**
$$Q_3(D, \text{MR}) = -140 + [0.85(100) + 0.10(60) + 0.05(0)] = -140 + 91 = -49$$

$$V_3(D) = \max(120, 88, -49) = 120 \quad \Rightarrow \quad \delta_3^*(D) = \text{DN}$$

**State X, Action DN:**
$$Q_3(X, \text{DN}) = 0 + [0.2(100) + 0.3(60) + 0.5(0)] = 0 + 38 = 38$$

**State X, Action PM:**
$$Q_3(X, \text{PM}) = -50 + [0.4(100) + 0.4(60) + 0.2(0)] = -50 + 64 = 14$$

**State X, Action MR:**
$$Q_3(X, \text{MR}) = -200 + [0.70(100) + 0.20(60) + 0.10(0)] = -200 + 82 = -118$$

$$V_3(X) = \max(38, 14, -118) = 38 \quad \Rightarrow \quad \delta_3^*(X) = \text{DN}$$

### Stage 2

Using $V_3(O) = 182$, $V_3(D) = 120$, $V_3(X) = 38$:

**State O, Action DN:**
$$Q_2(O, \text{DN}) = 100 + [0.7(182) + 0.2(120) + 0.1(38)] = 100 + 155.2 = 255.2$$

**State O, Action PM:**
$$Q_2(O, \text{PM}) = 50 + [0.9(182) + 0.1(120) + 0.0(38)] = 50 + 175.8 = 225.8$$

**State O, Action MR:**
$$Q_2(O, \text{MR}) = -100 + [0.95(182) + 0.05(120) + 0.0(38)] = -100 + 178.9 = 78.9$$

$$V_2(O) = 255.2 \quad \Rightarrow \quad \delta_2^*(O) = \text{DN}$$

**State D, Action DN:**
$$Q_2(D, \text{DN}) = 60 + [0.3(182) + 0.5(120) + 0.2(38)] = 60 + 122.2 = 182.2$$

**State D, Action PM:**
$$Q_2(D, \text{PM}) = 10 + [0.6(182) + 0.3(120) + 0.1(38)] = 10 + 149 = 159.0$$

**State D, Action MR:**
$$Q_2(D, \text{MR}) = -140 + [0.85(182) + 0.10(120) + 0.05(38)] = -140 + 168.6 = 28.6$$

$$V_2(D) = 182.2 \quad \Rightarrow \quad \delta_2^*(D) = \text{DN}$$

**State X, Action DN:**
$$Q_2(X, \text{DN}) = 0 + [0.2(182) + 0.3(120) + 0.5(38)] = 0 + 91.4 = 91.4$$

**State X, Action PM:**
$$Q_2(X, \text{PM}) = -50 + [0.4(182) + 0.4(120) + 0.2(38)] = -50 + 128.4 = 78.4$$

**State X, Action MR:**
$$Q_2(X, \text{MR}) = -200 + [0.70(182) + 0.20(120) + 0.10(38)] = -200 + 155.2 = -44.8$$

$$V_2(X) = 91.4 \quad \Rightarrow \quad \delta_2^*(X) = \text{DN}$$

### Stage 1

Using $V_2(O) = 255.2$, $V_2(D) = 182.2$, $V_2(X) = 91.4$:

**State O, Action DN:**
$$Q_1(O, \text{DN}) = 100 + [0.7(255.2) + 0.2(182.2) + 0.1(91.4)] = 100 + 224.22 = 324.22$$

**State O, Action PM:**
$$Q_1(O, \text{PM}) = 50 + [0.9(255.2) + 0.1(182.2) + 0.0(91.4)] = 50 + 247.9 = 297.9$$

**State O, Action MR:**
$$Q_1(O, \text{MR}) = -100 + [0.95(255.2) + 0.05(182.2) + 0.0(91.4)] = -100 + 251.55 = 151.55$$

$$V_1(O) = 324.22 \quad \Rightarrow \quad \delta_1^*(O) = \text{DN}$$

> **We also compute for D and X** (in case the starting state were different):

$$V_1(D) = \max(245.94, 226.92, 99.71) = 245.94 \quad \Rightarrow \quad \delta_1^*(D) = \text{DN}$$

$$V_1(X) = \max(151.40, 143.24, 24.22) = 151.40 \quad \Rightarrow \quad \delta_1^*(X) = \text{DN}$$

### 3.1  Summary of the Optimal Policy

| Stage | $\delta^*(O)$ | $\delta^*(D)$ | $\delta^*(X)$ |
|---|---|---|---|
| 1 | DN | DN | DN |
| 2 | DN | DN | DN |
| 3 | DN | DN | DN |
| 4 | DN | DN | DN |

**Optimal expected total reward starting from Optimal:** $V_1(O) = \$324.22$.

**Interpretation:** With only 4 jobs remaining, maintenance *never* pays off. The maintenance cost is high relative to the limited future benefit. The printer will be retired soon, so there aren't enough remaining jobs to recoup the investment.

> **💡 Key Insight:** The finite horizon creates a "horizon effect." Near the end, maintenance becomes less valuable because there's less future to improve. This is a fundamental difference from infinite-horizon MDPs (next session), where the future is always long enough to justify investment.

### 3.2  What If the Horizon Were Longer?

This is where the Colab notebook becomes essential. As the horizon grows:
- Maintenance starts becoming worthwhile in earlier stages
- The policy in the early stages stabilizes (converges to what the infinite-horizon solution would give)
- Only the final few stages still use "Do Nothing"

We'll verify this computationally.

---

## 4  The Bellman Equation: The Engine of Dynamic Programming

### 4.1  Formal Statement

The recursion we just used has a name: the **Bellman equation** (also called the "optimality equation"):

$$V_t(s) = \max_{a \in A(s)} \left[ r(s, a) + \sum_{j \in S} p_{sj}(a) \cdot V_{t+1}(j) \right]$$

with boundary condition $V_{N+1}(s) = 0$ for all $s$ (or a specified terminal reward).

The function $V_t(s)$ is called the **value function** — it represents the maximum expected total reward achievable from state $s$ with $N - t + 1$ stages remaining.

### 4.2  Computational Complexity

**Enumeration:** Check all $(|A|^{|S|})^N$ policies. For our example: $27^4 \approx 530{,}000$.

**Dynamic programming:** At each of $N$ stages, for each of $|S|$ states, evaluate $|A|$ actions, each requiring a sum over $|S|$ next-states.

$$\text{DP complexity} = N \times |S| \times |A| \times |S| = N \cdot |S|^2 \cdot |A|$$

For our example: $4 \times 3 \times 3 \times 3 = 108$ calculations — a factor of **5,000× fewer** than enumeration.

For a realistic problem with 50 states, 5 actions, 100 stages: DP requires $100 \times 50^2 \times 5 = 1{,}250{,}000$ calculations. Enumeration would need $5^{50 \times 100}$ — a number with thousands of digits.

> **Dynamic programming doesn't just save time — it makes impossible problems possible.**

---

## 5  Second Example: Inventory Management Over 3 Weeks

### 5.1  Setup

The electronics retailer from Session 1, now with a specific horizon: plan for $N = 3$ weeks. Current inventory: $s_1 = 1$ unit.

**States:** $S = \{0, 1, 2, 3\}$ (inventory level)

**Actions:** $A(s) = \{0, 1, \ldots, 3 - s\}$

**Demand:** $P(D=0) = 0.2$, $P(D=1) = 0.4$, $P(D=2) = 0.3$, $P(D=3) = 0.1$

**Cost structure:**
- Ordering: \$30 per unit
- Holding: \$5 per unit remaining at end of week
- Shortage: \$70 per unit of unmet demand

**Expected cost** for state $s$, action $a$ (order $a$ units, so starting inventory = $s + a$):

$$c(s, a) = 30a + \sum_{d=0}^{\infty} \Big[ 5 \cdot \max(0, s+a-d) + 70 \cdot \max(0, d-s-a) \Big] \cdot P(D=d)$$

We want to **minimize** total expected cost. To use the max framework, define $r(s,a) = -c(s,a)$.

### 5.2  Computing the Costs

For the effective inventory level $q = s + a$:

| $q$ | E[Holding] | E[Shortage] | Order Cost | Total $c$ |
|---|---|---|---|---|
| 0 | $0$ | $70(0.4 \cdot 1 + 0.3 \cdot 2 + 0.1 \cdot 3) = 70(1.3) = 91$ | $30(q - s)$ | depends on $s$ |
| 1 | $5(0.2 \cdot 1) = 1$ | $70(0.3 \cdot 1 + 0.1 \cdot 2) = 35$ | $30(q - s)$ | depends on $s$ |
| 2 | $5(0.2 \cdot 2 + 0.4 \cdot 1) = 4$ | $70(0.1 \cdot 1) = 7$ | $30(q - s)$ | depends on $s$ |
| 3 | $5(0.2 \cdot 3 + 0.4 \cdot 2 + 0.3 \cdot 1) = 8.5$ | $0$ | $30(q - s)$ | depends on $s$ |

> **This example is solved computationally in the Colab notebook.** The hand calculations are tedious but the structure is the same: work backwards from week 3 to week 1, choosing the order quantity that minimizes expected total cost at each stage.

---

## 6  Connection to Decision Trees

The backward induction procedure for finite-horizon MDPs is structurally identical to solving a decision tree:

| Decision Tree | MDP Backward Induction |
|---|---|
| Terminal payoffs | $V_N(s)$ = last-stage rewards |
| Chance nodes | Transition probabilities $p_{sj}(a)$ |
| Decision nodes | $\max_a$ over actions |
| Expected value at chance nodes | $\sum_j p_{sj}(a) \cdot V_{t+1}(j)$ |
| Work right to left | Work stage $N$ to stage $1$ |

The MDP framework is more compact because many different paths through the tree lead to the same state — the value function collapses all of these into a single number $V_t(s)$. This is why DP is so much more efficient than enumerating all paths.

> **Recall** from the Decision Analysis lecture: we solved the Goferbroke problem by backward induction on a decision tree. That was a 2-stage MDP in disguise!

---

## 7  Time-Varying Policies

A key feature of finite-horizon MDPs: the optimal policy can change across stages. The optimal action in state $s$ at stage 1 may differ from the optimal action in state $s$ at stage 4. This is because the *number of remaining stages* affects the value of future-oriented actions like maintenance.

In our 3D printer example, the optimal policy happened to be the same at every stage (always DN). But consider: if we increase the horizon to $N = 20$, the early-stage policies will likely include maintenance because there are enough future stages to benefit.

> **In infinite-horizon MDPs** (next session), this time-dependence disappears. The optimal policy becomes **stationary** — the same rule applies regardless of the current stage. This is a major simplification.

---

## 8  Summary

| Concept | What It Means |
|---|---|
| **Finite-horizon MDP** | Known number of stages $N$ |
| **Value function $V_t(s)$** | Max expected total reward from stage $t$ onward |
| **Bellman equation** | $V_t(s) = \max_a [r(s,a) + \sum_j p_{sj}(a) V_{t+1}(j)]$ |
| **Backward induction** | Solve from stage $N$ back to stage $1$ |
| **Time-varying policy** | Optimal action can differ by stage |
| **Horizon effect** | Near-end stages favor exploitation over investment |
| **Complexity savings** | DP is $N \cdot |S|^2 \cdot |A|$ vs. exponential enumeration |

**Next session:** What if the horizon is infinite? We'll see how the policy becomes stationary and learn three powerful algorithms: exhaustive enumeration (for small problems), policy iteration, and value iteration.

---

## Practice Problems

**Problem 1: Hand Calculation.** Consider the 2-state MDP from Session 1's practice:

$$P^{a_1} = \begin{pmatrix} 0.8 & 0.2 \\ 0.4 & 0.6 \end{pmatrix}, \quad P^{a_2} = \begin{pmatrix} 0.6 & 0.4 \\ 0.7 & 0.3 \end{pmatrix}$$

Rewards: $r(G, a_1) = 10$, $r(G, a_2) = 6$, $r(B, a_1) = 2$, $r(B, a_2) = 5$.

Solve by backward induction for $N = 3$ stages. Starting state: $G$. (a) Find $V_3(G)$, $V_3(B)$ and optimal actions at stage 3. (b) Find $V_2(G)$, $V_2(B)$. (c) Find $V_1(G)$ and the full optimal policy. (d) What is the expected total reward?

**Problem 2: Horizon Effect.** Using the 3D printer MDP, use the Colab notebook to find the optimal policy for horizons $N = 4, 8, 12, 20, 50$. (a) At what horizon does maintenance first appear in the optimal policy? (b) Which state-stage combination first gets a maintenance action? (c) Describe the pattern: which stages use maintenance and which don't?

**Problem 3: Inventory Planning.** Use the Colab notebook to solve the inventory MDP ($S = \{0,1,2,3\}$, demand as given) for $N = 5$ weeks starting with 0 units. (a) What is the optimal ordering policy for each week? (b) What is the minimum expected total cost? (c) How does the policy in week 1 change if you increase the shortage penalty to \$150/unit?

**Problem 4: Conceptual.** Explain in your own words: (a) Why does dynamic programming avoid checking every possible policy? (b) Why might the optimal action in the same state differ between stage 1 and stage $N$? (c) When would you expect the finite-horizon optimal policy to match the infinite-horizon optimal policy?

*Verify all numerical answers using the Colab notebook.*

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Finite-horizon MDPs and backward induction: Hillier & Lieberman, Ch. 11 (Dynamic Programming) and Ch. 19 (Markov Decision Processes); Taha, Ch. 17 (Markovian Decision Process).

**Specific results, examples and tools.**

- Backward induction is Bellman's dynamic programming recursion (Bellman, 1957).
- The notebook uses NumPy (Harris et al., 2020).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
