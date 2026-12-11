# ISYE 371: Probabilistic Operations Research
## Final Exam Preparation Guide — Spring 2026

**Northern Illinois University — Department of Industrial & Systems Engineering**

*This guide was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

> **Public edition.** The Spring 2026 practice exams, exams and their keys are not part of this public edition. For practice, use the homework sets and the practice problems at the end of each lecture note.

---

**Exam Format:** 110 min, computer lab, open everything (notes, internet, AI). Two problems, designed for ~90 minutes of working time.

---

## Topic Coverage

| Topic | Weight | What to Expect |
|:------|:------:|:---------------|
| Markov Decision Processes (MDPs) | ~50% | One full problem |
| Queuing Systems | ~50% | One full problem |

---

## 1. Markov Decision Processes (MDPs)

### 1.1 What You Must Know

- **Five MDP components**: States $S$, Actions $A$, Transition probabilities $p_{ij}(a)$, Rewards $r(s,a)$, Decision horizon
- **Policy**: A rule $\delta: S \to A$ mapping each state to an action. A stationary policy uses the same rule at every stage.
- **Policy evaluation**: Given a stationary policy $\delta$, the induced Markov chain has transition matrix $P^\delta$ where row $i$ is taken from $P^{\delta(i)}$. The steady-state distribution $\pi$ and average reward $g = \sum_s \pi(s) \cdot r(s, \delta(s))$ characterize long-run performance.
- **Number of stationary policies**: $|A|^{|S|}$ (e.g., 3 actions, 3 states → $3^3 = 27$ policies)

### 1.2 Solution Methods

**Exhaustive Enumeration (small problems):**
- Evaluate every stationary policy → pick the one with highest $g$
- Only feasible when $|A|^{|S|}$ is small

**Finite-Horizon (Backward Induction):**
$$V_t(s) = \max_a \left[ r(s,a) + \sum_j p_{sj}(a) \cdot V_{t+1}(j) \right]$$
- Solve from the last stage backward
- Terminal stage: $V_N(s) = \max_a\, r(s,a)$ (immediate reward only)
- **Key insight**: The optimal policy can change across stages (time-varying). Near the end, short-term actions dominate; early on, long-term investments pay off.

**Infinite-Horizon:**
- Stationary optimal policy exists (one rule for all time)
- **Policy iteration**: Evaluate → Improve → repeat until stable
- **Value iteration** (with discount $\gamma < 1$): Iterate the Bellman equation until convergence

### 1.3 Key Concepts to Interpret

- **Why does the optimal action differ between finite and infinite horizon?** The horizon effect — near the end, there's no future to invest in, so maintenance/improvement actions lose value.
- **Why does a policy that looks expensive per-stage sometimes win?** Because it shifts the steady-state distribution toward high-revenue states. Evaluate total $g$, not per-state costs.
- **When does "Do Nothing" dominate?** When maintenance costs are too high relative to the transition improvement they buy, OR when the horizon is too short.
- **How do you read a steady-state distribution?** $\pi(s)$ is the long-run fraction of time spent in state $s$. A good policy pushes $\pi$ toward high-reward states.

### 1.4 Exam Strategy for MDP

- **Read the scenario first.** Identify states, actions, and what makes this a decision problem (not just a Markov chain).
- **Set up the reward table and transition matrices** before computing anything.
- **Use Python for policy evaluation** — solving $\pi P = \pi$ by hand for a $3 \times 3$ matrix is error-prone and slow. Pre-load your notebook with the steady-state solver from class.
- **Interpretation questions carry significant weight.** Don't skip them. Phrases like "explain to a non-technical manager" or "why does this make sense" are where strong students separate themselves.

---

## 2. Queuing Systems

### 2.1 What You Must Know

**Core metrics and their meaning:**

| Symbol | Name | Meaning |
|--------|------|---------|
| $\lambda$ | Arrival rate | Average customers per unit time |
| $\mu$ | Service rate | Average customers served per unit time (per server) |
| $\rho$ | Utilization | Fraction of server capacity used |
| $L$ | Expected number in system | Queue + being served |
| $L_q$ | Expected number in queue | Waiting only |
| $W$ | Expected time in system | Waiting + service |
| $W_q$ | Expected waiting time | Queue time only |
| $P_0$ | Prob system empty | Server(s) idle |

**Little's Law** (the most powerful relationship):
$$L = \lambda W, \qquad L_q = \lambda W_q$$

This is **universal** — works for any queuing system, any distribution, any discipline.

### 2.2 Model-Specific Formulas

**M/M/1** ($\rho = \lambda/\mu < 1$):

$$P_n = (1-\rho)\rho^n, \quad L = \frac{\rho}{1-\rho}, \quad W = \frac{1}{\mu - \lambda}, \quad L_q = \frac{\rho^2}{1-\rho}, \quad W_q = \frac{\rho}{\mu - \lambda}$$

**M/M/s** ($\rho = \lambda/(s\mu) < 1$, offered load $a = \lambda/\mu$):

$$P_0 = \left[\sum_{n=0}^{s-1} \frac{a^n}{n!} + \frac{a^s}{s!(1-\rho)}\right]^{-1}$$

Erlang C (probability of waiting): $C(s, a) = \frac{a^s}{s!(1-\rho)} \cdot P_0$

$$L_q = C(s,a) \cdot \frac{\rho}{1-\rho}, \quad W_q = \frac{L_q}{\lambda}, \quad W = W_q + \frac{1}{\mu}, \quad L = \lambda W$$

Conditional wait: $P(W_q > t) = C(s,a) \cdot e^{-s\mu(1-\rho)t}$

**M/M/1/K** (finite capacity $K$, $\rho = \lambda/\mu$, and $\rho \neq 1$):

$$P_n = \frac{(1-\rho)\rho^n}{1 - \rho^{K+1}}, \quad n = 0, 1, \ldots, K$$

Blocking probability: $P_K$. Effective arrival rate: $\lambda_{\text{eff}} = \lambda(1 - P_K)$.

Always stable (even if $\rho \geq 1$) because the finite buffer rejects excess arrivals.

### 2.3 Key Concepts to Interpret

- **Stability condition**: $\rho < 1$ for M/M/1 and M/M/s. If $\rho \geq 1$, the queue grows without bound.
- **The congestion cliff**: As $\rho \to 1$, metrics explode nonlinearly. Going from $\rho = 0.8$ to $\rho = 0.9$ is much worse than $0.5$ to $0.6$.
- **Pooling effect**: One M/M/$s$ queue outperforms $s$ independent M/M/1 queues (same total capacity) because idle servers can absorb temporary surges.
- **Finite capacity trade-off**: M/M/1/K never blows up, but you **lose** customers. Design question: how big should $K$ be to keep blocking below a target?
- **Cost trade-off**: $TC = c_s \cdot s + c_w \cdot L$. More servers reduce waiting cost but increase server cost. Find the minimum.

### 2.4 Common Mistakes

- Using $\rho = \lambda/\mu$ for M/M/s (correct: $\rho = \lambda/(s\mu)$)
- Forgetting to check stability before computing metrics
- In M/M/1/K, using $\lambda$ instead of $\lambda_{\text{eff}}$ in Little's Law
- Confusing $L$ (in system) with $L_q$ (in queue only)

### 2.5 Exam Strategy for Queuing

- **Start by identifying the model type** from the scenario description: How many servers? Is capacity finite? This determines which formulas to use.
- **Check stability immediately** — compute $\rho$ and confirm $\rho < 1$ (or note instability if $\rho \geq 1$).
- **Use Python for M/M/s computations** — the Erlang C formula involves factorials that are tedious by hand. Pre-load `mms_metrics()` from the class notebooks.
- **Little's Law is your best friend** — once you have any one of $\{L, L_q, W, W_q\}$, you can derive the others.
- **Interpretation and design questions are high-value.** "Should the manager add a 4th server?" requires cost analysis, not just metric computation.

---

## 3. General Exam Tips

- **Have Python ready.** Before the exam starts, open a Colab notebook with NumPy, SciPy, and the reusable functions from class (steady-state solver, `mm1_metrics()`, `mms_metrics()`, `mm1k_metrics()`, backward induction code).
- **Read the full problem before computing.** Identify what's conceptual vs. computational. Budget your time: ~45 min per problem.
- **Show your setup, not just your answer.** Defining the reward table, identifying Kendall's notation, writing the Bellman equation — these demonstrate understanding even if a calculation goes wrong.
- **AI is a tool, not a substitute.** Use it to check calculations, debug code, or verify formulas. But you must interpret results in your own words and justify decisions in context.

---

## 4. Practice Checklist

Before the exam, make sure you can:

- [ ] Formulate an MDP from a word problem (identify all 5 components)
- [ ] Evaluate a given policy: build induced chain → find steady state → compute $g$
- [ ] Perform backward induction for a finite-horizon MDP (at least 3 stages)
- [ ] Explain why the optimal policy can differ between finite and infinite horizons
- [ ] Classify a queuing scenario using Kendall's notation
- [ ] Compute M/M/1 metrics from $\lambda$ and $\mu$
- [ ] Compute M/M/s metrics (including Erlang C) using Python
- [ ] Compute M/M/1/K metrics (blocking probability, effective arrival rate)
- [ ] Perform cost optimization to find the optimal number of servers
- [ ] Use Little's Law to derive metrics from partial information
- [ ] Interpret results for a non-technical audience

*Good luck!*
