# ISYE 371: Probabilistic Operations Research
## MDP Session 3: Infinite-Horizon MDPs — Policies, Iteration, and Discounting

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Recap from Session 2

We solved finite-horizon MDPs using **backward induction** (dynamic programming). The optimal policy was time-varying — the best action in state $s$ could differ between stages.

We also saw the **horizon effect**: maintenance is worthless near the end because there's no future to improve. But as the horizon grows, the early-stage policy stabilizes.

**Today's question:** What if the system runs indefinitely — no known endpoint? How do we find the best *long-run* strategy?

---

## 1  From Finite to Infinite Horizon

### 1.1  Why Infinite Horizon?

Many real systems don't have a known endpoint:
- A manufacturing line runs continuously
- Inventory is replenished week after week
- A ride-share driver works shift after shift
- A patient manages a chronic condition for years

For these systems, a finite-horizon solution with $N = 1{,}000$ stages would work, but:
- The policy would be time-varying (1,000 different rules)
- The solution depends on the arbitrary choice of $N$
- Near the end, the horizon effect distorts the policy

The infinite-horizon formulation avoids all these issues.

### 1.2  Stationary Policies

In a finite-horizon MDP, the optimal policy can change every stage. In an infinite-horizon MDP, something powerful happens:

> **Key Result:** For infinite-horizon MDPs (with discounting or average-reward criterion), there exists an **optimal stationary policy** — a single rule $\delta^*: S \to A$ that is optimal to use at *every* stage, regardless of the current time.

This is an enormous simplification! Instead of searching over time-varying policies, we only need to search over stationary policies.

**Recall from Session 1:** A stationary policy $\delta$ maps each state to a single action. The number of stationary policies is $|A|^{|S|}$:
- 3D Printer: $3^3 = 27$
- Ride-share driver: $2^3 = 8$
- Inventory ($S = \{0,1,2,3\}$): $4 \times 3 \times 2 \times 1 = 24$

### 1.3  Two Performance Criteria

How do we measure how "good" a policy is over an infinite horizon?

**Criterion 1: Expected Total Discounted Reward**

$$V^{\delta}(s) = E\left[\sum_{t=0}^{\infty} \gamma^t \cdot r(X_t, \delta(X_t)) \;\middle|\; X_0 = s\right]$$

where $\gamma \in (0, 1)$ is the **discount factor**. Future rewards are worth less than immediate rewards.

**Criterion 2: Long-Run Average Reward per Stage**

$$g^{\delta} = \lim_{N \to \infty} \frac{1}{N} E\left[\sum_{t=0}^{N-1} r(X_t, \delta(X_t))\right]$$

This is the steady-state expected reward, which we computed in Session 1 using $\bar{r} = \sum_s \pi_s \cdot r(s, \delta(s))$.

> **Which to use?** 
> - Discounted reward when the "time value" of rewards matters (finance, depreciation) or for technical convenience
> - Average reward when all periods are equally important (manufacturing, inventory)
> - Both criteria often yield the *same* optimal policy

---

## 2  The Discount Factor $\gamma$

### 2.1  What Does It Mean?

The discount factor $\gamma$ captures the idea that **a dollar today is worth more than a dollar tomorrow**:

| $\gamma$ | Interpretation |
|---|---|
| $\gamma = 0.99$ | Very patient; values future almost as much as present |
| $\gamma = 0.9$ | Moderate discounting; \$1 in 10 stages is worth \$0.35 today |
| $\gamma = 0.5$ | Impatient; future rewards fade quickly |
| $\gamma \to 1$ | Approaches the average-reward criterion |

**Example:** With $\gamma = 0.9$, a reward of \$100 received at stage $t$ is worth $100 \times 0.9^t$ today:

| Stage | 0 | 1 | 5 | 10 | 20 |
|---|---|---|---|---|---|
| Present value of \$100 | \$100 | \$90 | \$59 | \$35 | \$12 |

### 2.2  Why Discount?

Three reasons:
1. **Economic:** Money has a time value (interest rates, inflation)
2. **Practical:** Ensures the infinite sum $\sum \gamma^t r$ converges (bounded by $r_{\max} / (1 - \gamma)$)
3. **Modeling:** Captures the risk that the process might terminate at any stage (probability $1 - \gamma$ of termination)

---

## 3  Method 1: Exhaustive Enumeration

For small MDPs, we can simply try every stationary policy.

### Algorithm:
1. List all $|A|^{|S|}$ stationary policies
2. For each policy $\delta$:
   - Build the induced Markov chain $P^{\delta}$
   - Compute long-run average reward $g^{\delta} = \pi^{\delta} \cdot r^{\delta}$, or
   - Solve for discounted value $V^{\delta}$
3. Pick the policy with the best performance

### 3.1  3D Printer: Exhaustive Enumeration (Average Reward)

We did this in Session 1! With 27 policies, we evaluated each one by computing the steady-state distribution $\pi^{\delta}$ and the average reward $g^{\delta}$.

*(Results are in the Session 1 Colab notebook. Refer back for the full ranking.)*

### 3.2  Limitation

Enumeration works only for tiny problems. For 50 states and 5 actions: $5^{50} \approx 10^{35}$ policies. We need smarter methods.

---

## 4  Method 2: Policy Iteration

Policy iteration is an elegant algorithm that **starts with any policy and iteratively improves it** until it reaches the optimum.

### 4.1  The Algorithm (Average Reward Version)

**Step 0: Initialize.** Choose any stationary policy $\delta^{(0)}$.

**Step 1: Policy Evaluation.** Given the current policy $\delta^{(k)}$, solve for the average reward $g^{(k)}$ and relative values $v(s)$:

$$g^{(k)} + v(s) = r(s, \delta^{(k)}(s)) + \sum_j p_{sj}(\delta^{(k)}(s)) \cdot v(j), \quad \text{for all } s \in S$$

This is a system of $|S|$ equations in $|S| + 1$ unknowns ($g$ and $v(s)$ for each $s$). We fix one value (e.g., $v(s_M) = 0$) to get a unique solution.

**What is $v(s)$?** The **relative value** $v(s)$ measures how much better (or worse) it is to start in state $s$ compared to average. Think of it as the "head start" or "handicap" of being in state $s$.

**Step 2: Policy Improvement.** For each state $s$, find the action that maximizes:

$$\delta^{(k+1)}(s) = \arg\max_{a \in A(s)} \left[ r(s, a) + \sum_j p_{sj}(a) \cdot v^{(k)}(j) \right]$$

**Step 3: Check convergence.** If $\delta^{(k+1)} = \delta^{(k)}$, stop — you've found the optimal policy. Otherwise, return to Step 1.

### 4.2  Why Does It Work?

Each iteration is guaranteed to **strictly improve** the policy (or confirm it's already optimal). Since there are only finitely many stationary policies, the algorithm must terminate.

> **💡 Intuition:** Policy evaluation tells us "how good is the current strategy?" Policy improvement says "given what we know, can we do better in any state?" If yes, switch. If no, we're done.

### 4.3  Worked Example: 3D Printer

**Iteration 0:** Start with $\delta^{(0)} = (\text{DN, DN, DN})$ (never maintain).

**Policy Evaluation:** We need to solve:

$$g + v(O) = 100 + 0.7 v(O) + 0.2 v(D) + 0.1 v(X)$$
$$g + v(D) = 60 + 0.3 v(O) + 0.5 v(D) + 0.2 v(X)$$
$$g + v(X) = 0 + 0.2 v(O) + 0.3 v(D) + 0.5 v(X)$$

Setting $v(X) = 0$ and solving (details in Colab):

$$g^{(0)} = 65.37, \quad v(O) = 180.49, \quad v(D) = 97.56, \quad v(X) = 0$$

**Policy Improvement:** For each state, check all actions:

**State O:**
- DN: $100 + 0.7(180.49) + 0.2(97.56) + 0.1(0) = 245.85$
- PM: $50 + 0.9(180.49) + 0.1(97.56) + 0.0(0) = 222.20$
- MR: $-100 + 0.95(180.49) + 0.05(97.56) + 0.0(0) = 76.34$

Best: **DN** ✓ (no change)

**State D:**
- DN: $60 + 0.3(180.49) + 0.5(97.56) + 0.2(0) = 162.93$
- PM: $10 + 0.6(180.49) + 0.3(97.56) + 0.1(0) = 147.56$
- MR: $-140 + 0.85(180.49) + 0.10(97.56) + 0.05(0) = 23.17$

Best: **DN** ✓ (no change)

**State X:**
- DN: $0 + 0.2(180.49) + 0.3(97.56) + 0.5(0) = 65.37$
- PM: $-50 + 0.4(180.49) + 0.4(97.56) + 0.2(0) = 61.22$
- MR: $-200 + 0.70(180.49) + 0.20(97.56) + 0.10(0) = -54.15$

Best: **DN** ✓ (no change)

**Convergence!** $\delta^{(1)} = \delta^{(0)}$. The "Never Maintain" policy is optimal under the average-reward criterion.

> **Why?** With these particular costs and transition probabilities, the maintenance costs are too high relative to the improvement they provide. The Colab notebook will let you experiment with different cost parameters.

### 4.4  Policy Iteration for Discounted Reward

The discounted version is similar. Policy evaluation solves:

$$V^{\delta}(s) = r(s, \delta(s)) + \gamma \sum_j p_{sj}(\delta(s)) \cdot V^{\delta}(j), \quad \forall s$$

This is a system of $|S|$ equations in $|S|$ unknowns (no extra variable $g$), so it always has a unique solution.

Policy improvement:
$$\delta^{(k+1)}(s) = \arg\max_{a} \left[ r(s, a) + \gamma \sum_j p_{sj}(a) \cdot V^{(k)}(j) \right]$$

---

## 5  Method 3: Value Iteration

Value iteration takes a different approach: **directly iterate the value function** without explicitly constructing policies.

### 5.1  The Algorithm (Discounted Version)

**Step 0:** Initialize $V^{(0)}(s) = 0$ for all $s$.

**Step 1:** Update:
$$V^{(k+1)}(s) = \max_{a \in A(s)} \left[ r(s, a) + \gamma \sum_j p_{sj}(a) \cdot V^{(k)}(j) \right], \quad \forall s$$

**Step 2:** Check convergence: if $\max_s |V^{(k+1)}(s) - V^{(k)}(s)| < \epsilon$, stop.

**Step 3:** Extract the policy:
$$\delta^*(s) = \arg\max_{a} \left[ r(s, a) + \gamma \sum_j p_{sj}(a) \cdot V^{(k)}(j) \right]$$

### 5.2  Intuition

Value iteration is like "simulating" backward induction for an increasingly long horizon:
- $V^{(0)}$ = value with 0 stages remaining (= 0)
- $V^{(1)}$ = value with 1 stage remaining (= best immediate reward)
- $V^{(k)}$ = value with $k$ stages remaining

As $k \to \infty$, $V^{(k)}$ converges to the true infinite-horizon value function.

### 5.3  Worked Example: 3D Printer ($\gamma = 0.9$)

**Iteration 0:** $V^{(0)} = (0, 0, 0)$

**Iteration 1:**
$$V^{(1)}(O) = \max(100, 50, -100) = 100 \quad (\text{DN})$$
$$V^{(1)}(D) = \max(60, 10, -140) = 60 \quad (\text{DN})$$
$$V^{(1)}(X) = \max(0, -50, -200) = 0 \quad (\text{DN})$$

**Iteration 2:** (using $\gamma = 0.9$)
$$V^{(2)}(O) = \max_a [r(O,a) + 0.9 \sum_j P^a_{Oj} V^{(1)}(j)]$$

DN: $100 + 0.9[0.7(100) + 0.2(60) + 0.1(0)] = 100 + 73.8 = 173.8$
PM: $50 + 0.9[0.9(100) + 0.1(60)] = 50 + 86.4 = 136.4$
MR: $-100 + 0.9[0.95(100) + 0.05(60)] = -100 + 88.2 = -11.8$

$$V^{(2)}(O) = 173.8 \quad (\text{DN})$$

*(Continuing iterations converges quickly — see the Colab notebook for the full trace.)*

### 5.4  Convergence

Value iteration converges geometrically with rate $\gamma$:
$$\|V^{(k)} - V^*\| \leq \frac{\gamma^k}{1 - \gamma} \|V^{(1)} - V^{(0)}\|$$

For $\gamma = 0.9$, after 50 iterations the error is bounded by $0.9^{50}/(1-0.9) \approx 0.0052$ — very accurate.

---

## 6  Comparing the Three Methods

| Method | Idea | Pros | Cons |
|---|---|---|---|
| **Exhaustive Enumeration** | Try all policies | Simple, guaranteed optimal | Only for tiny problems |
| **Policy Iteration** | Evaluate → Improve → Repeat | Few iterations (often 3–5) | Each iteration solves a linear system |
| **Value Iteration** | Iterate the Bellman equation | Simple to implement, no linear systems | Many iterations for high $\gamma$ |

**In practice:**
- Policy iteration typically converges in very few iterations (often 2–5)
- Value iteration may need many iterations but each is cheap
- For moderate-size problems, policy iteration is usually faster
- For very large problems, value iteration is preferred because it avoids solving linear systems

---

## 7  The Ride-Share Driver: Full Solution

Let's apply all three methods to the ride-share driver MDP.

**Setup (from Session 1):** States $\{Su, N, Q\}$, Actions $\{S, R\}$ (Stay, Relocate).

### 7.1  Exhaustive Enumeration

With $2^3 = 8$ policies, we compute the average reward for each:

*(Full results in the Colab notebook. The optimal policy is: Stay in Surge, Stay in Normal, Relocate from Quiet.)*

### 7.2  Policy Iteration

Start with $\delta^{(0)} = (S, S, S)$ (always stay):
1. Evaluate: compute $g^{(0)}$ and $v(s)$
2. Improve: check each state — find that Quiet should switch to Relocate
3. New policy: $\delta^{(1)} = (S, S, R)$
4. Evaluate and improve: no further changes → optimal!

Converges in **2 iterations**.

### 7.3  Value Iteration ($\gamma = 0.95$)

Starting from $V^{(0)} = (0, 0, 0)$, iterate until convergence. Typically 30–50 iterations for this discount factor. Produces the same optimal policy.

*(All three methods verified in the Colab notebook.)*

---

## 8  Summary

| Concept | What It Means |
|---|---|
| **Infinite horizon** | No known endpoint; system runs indefinitely |
| **Stationary policy** | Same action rule at every stage |
| **Discount factor $\gamma$** | Future rewards discounted; ensures convergence |
| **Average reward $g$** | Long-run expected reward per stage |
| **Value function $V(s)$** | Total discounted expected reward from state $s$ |
| **Relative value $v(s)$** | How much better/worse than average is state $s$ |
| **Policy iteration** | Evaluate → Improve → converges fast |
| **Value iteration** | Iterate Bellman equation → converges surely |

### The Big Picture

| Session | What We Learned |
|---|---|
| Session 1 | MDP components, policies, policy evaluation |
| Session 2 | Finite horizon → backward induction (DP) |
| **Session 3** | **Infinite horizon → stationary policies, PI, VI** |
| Session 4 (next) | LP formulation, connection to Reinforcement Learning |

---

## Practice Problems

**Problem 1: Policy Iteration by Hand.** For the 2-state MDP ($G, B$ with actions $a_1, a_2$):

$$P^{a_1} = \begin{pmatrix} 0.8 & 0.2 \\ 0.4 & 0.6 \end{pmatrix}, \quad P^{a_2} = \begin{pmatrix} 0.6 & 0.4 \\ 0.7 & 0.3 \end{pmatrix}$$

$r(G, a_1) = 10$, $r(G, a_2) = 6$, $r(B, a_1) = 2$, $r(B, a_2) = 5$.

Starting from policy $\delta^{(0)} = (a_1, a_1)$: (a) Perform policy evaluation (solve for $g$ and $v$, setting $v(B) = 0$). (b) Perform policy improvement. (c) Continue until convergence. How many iterations?

**Problem 2: Value Iteration.** For the same 2-state MDP with $\gamma = 0.9$: (a) Perform 5 iterations of value iteration starting from $V^{(0)} = (0, 0)$. (b) What policy does iteration 5 suggest? (c) Verify convergence in the Colab notebook. How many iterations until $\max_s |V^{(k+1)}(s) - V^{(k)}(s)| < 0.01$?

**Problem 3: Discount Factor Sensitivity.** Using the 3D printer MDP: (a) Find the optimal policy (value iteration) for $\gamma = 0.5, 0.7, 0.9, 0.95, 0.99$. (b) At what discount factor does maintenance first appear in the optimal policy? (c) Explain intuitively why a higher $\gamma$ makes maintenance more attractive.

**Problem 4: Average Reward vs. Discounted.** For the ride-share driver MDP: (a) Find the optimal policy under the average-reward criterion using policy iteration. (b) Find the optimal policy under the discounted criterion with $\gamma = 0.9$. (c) Are they the same? (d) Experiment with $\gamma = 0.5$. Does the optimal policy change?

**Problem 5: Build Your Own MDP.** Think of a system from your engineering experience (or senior design project). (a) Define the five MDP components. (b) Is the horizon naturally finite or infinite? (c) What performance criterion makes sense? (d) If the state and action spaces are small enough, solve it in the Colab notebook.

*All computational verification in the companion Colab notebook.*

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Infinite-horizon MDPs: exhaustive enumeration, policy iteration, value iteration and discounting: Hillier & Lieberman, Ch. 19 (Markov Decision Processes); Taha, Ch. 17 (Markovian Decision Process).

**Specific results, examples and tools.**

- Policy iteration is due to Howard (1960); value iteration follows Bellman (1957). A graduate-level treatment is Puterman (1994).
- The notebook uses NumPy (Harris et al., 2020) and Matplotlib (Hunter, 2007).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
