# ISYE 371: Probabilistic Operations Research
## MDP Session 1: Introduction to Markov Decision Processes

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Where We've Been, Where We're Going

In the first half of this course, we studied two frameworks:

| Topic | What It Does | Limitation |
|---|---|---|
| Decision Analysis | Choose the best action under uncertainty | One-shot decisions — no evolving system |
| Markov Chains | Model how a system evolves over time | No decisions — we just watch the chain |

**The gap:** What if we have a system that evolves over time *and* we can make decisions at each step to influence its behavior?

> **Example:** Your 3D printer transitions between Optimal, Degraded, and Down states (Markov chain). But now you can *choose* at each step whether to do preventive maintenance, perform a major repair, or just keep printing. Your choice affects both the immediate cost and the future state of the printer. *How should you decide?*

This is a **Markov Decision Process (MDP)** — the natural marriage of Markov chains and decision analysis.

---

## 1  From Markov Chains to MDPs: The 3D Printer Revisited

### 1.1  The Markov Chain Version (What We Had Before)

Recall from Sessions 1–3: our 3D printer has states $S = \{\text{Optimal (O), Degraded (D), Down (X)}\}$ and a fixed transition matrix:

$$
P = \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.3 & 0.5 & 0.2 \\ 0.2 & 0.3 & 0.5 \end{pmatrix}
$$

We computed steady-state probabilities, long-run costs, and so on. But there was an implicit assumption: **we never intervene.** The printer just transitions on its own, and we passively observe.

### 1.2  Adding Decisions: The MDP Version

Now suppose the print farm manager can choose one of three **actions** after observing the printer's state:

| Action | Description | Cost |
|---|---|---|
| **Do Nothing (DN)** | Continue printing; no maintenance | \$0 |
| **Preventive Maintenance (PM)** | Clean nozzle, recalibrate, tighten belts | \$50 |
| **Major Repair (MR)** | Replace hot-end, full rebuild | \$200 |

Each action leads to a **different** set of transition probabilities:

**Action: Do Nothing (DN)**

$$
P^{DN} = \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.3 & 0.5 & 0.2 \\ 0.2 & 0.3 & 0.5 \end{pmatrix}
$$

*(This is the original Markov chain — no intervention.)*

**Action: Preventive Maintenance (PM)**

$$
P^{PM} = \begin{pmatrix} 0.9 & 0.1 & 0.0 \\ 0.6 & 0.3 & 0.1 \\ 0.4 & 0.4 & 0.2 \end{pmatrix}
$$

*(PM improves the odds of staying in or returning to Optimal.)*

**Action: Major Repair (MR)**

$$
P^{MR} = \begin{pmatrix} 0.95 & 0.05 & 0.0 \\ 0.85 & 0.10 & 0.05 \\ 0.70 & 0.20 & 0.10 \end{pmatrix}
$$

*(MR is expensive but dramatically improves transition probabilities.)*

Additionally, each state has a **revenue** that depends on print quality:

| State | Revenue per Job |
|---|---|
| Optimal (O) | \$100 |
| Degraded (D) | \$60 |
| Down (X) | \$0 (no production) |

> **The decision-making question:** At each time step, the manager observes the printer's current state and must choose an action. The action affects both the immediate cost *and* the probability distribution over future states. **What action should the manager choose in each state to maximize long-run net profit?**

### 1.3  Why This Is Harder Than What We've Seen

This question combines challenges from both previous topics:

- **Unlike Decision Analysis:** The problem doesn't end after one decision. Today's action affects tomorrow's state, which affects the next decision, and so on — there's a *chain of consequences*.
- **Unlike Markov Chains:** The transition probabilities aren't fixed. They depend on which action we choose, so we need to think about *strategy* — a rule that tells us what to do in every possible state.

> **💡 Key Insight:** In an MDP, we're not just modeling randomness — we're *optimizing within* the randomness. The chain still evolves stochastically, but we steer it toward desirable states through our decisions.

---

## 2  Formal Definition: The Five Components of an MDP

Let's formalize what we just saw. Every MDP has five components:

### 2.1  States ($S$)

The set of all possible conditions the system can be in. Same as in a Markov chain.

$$S = \{s_1, s_2, \ldots, s_M\}$$

*3D Printer:* $S = \{O, D, X\}$, so $M = 3$.

### 2.2  Actions ($A$)

The set of decisions available. In general, the available actions may depend on the current state — we write $A(s)$ for the actions available in state $s$.

*3D Printer:* $A = \{\text{DN, PM, MR}\}$ in every state.

### 2.3  Transition Probabilities ($p_{ij}(a)$)

For each action $a$, the probability of moving from state $i$ to state $j$:

$$p_{ij}(a) = P(X_{n+1} = j \mid X_n = i, \text{action } a)$$

This is the **controlled** version of the Markov property — the next state depends on the current state *and* the action chosen, but not on the history.

*3D Printer:* We specified $P^{DN}$, $P^{PM}$, $P^{MR}$ above — three separate transition matrices, one per action.

### 2.4  Rewards (or Costs) ($r(s, a)$)

The immediate payoff received when taking action $a$ in state $s$. This can represent profit, cost, utility, or any performance measure.

*3D Printer:* Net reward = revenue $-$ action cost:

| State | DN | PM | MR |
|---|---|---|---|
| O | $100 - 0 = \$100$ | $100 - 50 = \$50$ | $100 - 200 = -\$100$ |
| D | $60 - 0 = \$60$ | $60 - 50 = \$10$ | $60 - 200 = -\$140$ |
| X | $0 - 0 = \$0$ | $0 - 50 = -\$50$ | $0 - 200 = -\$200$ |

### 2.5  Decision Epochs

The time points at which decisions are made: $t = 0, 1, 2, \ldots$

If there's a known endpoint (e.g., "plan for the next 5 jobs"), we have a **finite-horizon** MDP. If the process continues indefinitely, we have an **infinite-horizon** MDP.

### 2.6  Putting It All Together

> **Definition (Markov Decision Process).** An MDP is a tuple $(S, A, P, R, T)$ where:
> - $S$ = finite state space
> - $A$ = finite action space (possibly state-dependent)
> - $P = \{p_{ij}(a)\}$ = transition probabilities indexed by action
> - $R = \{r(s, a)\}$ = immediate rewards indexed by state and action
> - $T$ = planning horizon (finite $N$ or infinite)

---

## 3  A Second Example: The Ride-Share Driver's Strategy

### 3.1  Setup

Recall the ride-share driver from our Markov chain sessions with demand states $S = \{\text{Surge (Su), Normal (N), Quiet (Q)}\}$.

Previously, the transition probabilities were fixed. Now suppose the driver can make a strategic **decision** after each trip:

| Action | Description |
|---|---|
| **Stay (S)** | Remain in the current zone |
| **Relocate (R)** | Drive to a different zone (costs time and fuel) |

**Transition probabilities under Stay:**

$$
P^{S} = \begin{pmatrix} 0.5 & 0.3 & 0.2 \\ 0.2 & 0.5 & 0.3 \\ 0.1 & 0.4 & 0.5 \end{pmatrix}
$$

*(Same as the original Markov chain — no intervention.)*

**Transition probabilities under Relocate:**

$$
P^{R} = \begin{pmatrix} 0.4 & 0.4 & 0.2 \\ 0.5 & 0.3 & 0.2 \\ 0.4 & 0.4 & 0.2 \end{pmatrix}
$$

*(Relocating improves chances of reaching Surge or Normal, especially from Quiet.)*

**Rewards:** Earnings per trip minus relocation cost.

| State | Stay | Relocate |
|---|---|---|
| Surge | \$25 | \$25 − \$8 = \$17 |
| Normal | \$15 | \$15 − \$8 = \$7 |
| Quiet | \$8 | \$8 − \$8 = \$0 |

> **Decision question:** Should the driver relocate when in a Quiet zone? What about Normal? Is relocating from Surge ever worthwhile?

### 3.2  Intuition Check

Before we formalize anything, let's reason:

- **Surge → Stay** seems obvious: high earnings, already in a good zone.
- **Quiet → Relocate** seems tempting: earnings are low, and relocating dramatically improves the chance of Surge (from 10% to 40%).
- **Normal → ???** This is the interesting case. The driver earns \$15 staying versus \$7 relocating, but relocating boosts the Surge probability from 20% to 50%.

The right answer depends on the *future* consequences — not just the immediate payoff. This is why MDPs require more sophisticated solution methods.

---

## 4  A Third Example: IT Help Desk Staffing (A Queueing MDP)

### 4.1  The Scenario

NIU's IT help desk serves students and faculty who submit support tickets. At the end of each hour, the help desk manager checks the ticket queue and decides how many agents to assign for the next hour. This is a **queueing system** — requests arrive randomly, agents serve them, and the queue length fluctuates. The twist: the manager can *control* the service capacity by adjusting staffing.

> **💡 Preview:** Queueing systems are a major topic later in this course. Here we'll see that a queue with controllable staffing is naturally an MDP — the concepts you're learning now will give you a powerful lens for analyzing queues.

### 4.2  MDP Formulation

**States:** Number of tickets in the queue at decision time: $S = \{0, 1, 2, 3^+\}$

(We cap the state at $3^+$ = "3 or more" to keep the model small. Real queueing MDPs can have much larger state spaces.)

**Actions:**

| Action | Description | Staffing Cost per Hour |
|---|---|---|
| **1 Agent** | Single agent handles tickets | \$15 |
| **2 Agents** | Two agents work in parallel | \$30 |

**Random arrivals and service:** During each hour, independently:
- A new ticket arrives with probability $\lambda = 0.6$
- If the queue is nonempty, a ticket is resolved with probability $\mu(a)$, where $\mu(\text{1 Agent}) = 0.5$ and $\mu(\text{2 Agents}) = 0.8$

**Transition probabilities under 1 Agent** ($\mu = 0.5$):

For state $0$: only an arrival can occur (nothing to serve).

For states $1$ and $2$: arrivals and service happen independently, so:
- Queue grows by 1: arrival but no service → probability $\lambda(1 - \mu) = 0.6 \times 0.5 = 0.30$
- Queue stays the same: both happen or neither → probability $\lambda\mu + (1-\lambda)(1-\mu) = 0.30 + 0.20 = 0.50$
- Queue shrinks by 1: service but no arrival → probability $(1-\lambda)\mu = 0.4 \times 0.5 = 0.20$

$$
P^{1\text{Ag}} = \begin{pmatrix} 0.4 & 0.6 & 0 & 0 \\ 0.2 & 0.5 & 0.3 & 0 \\ 0 & 0.2 & 0.5 & 0.3 \\ 0 & 0 & 0.2 & 0.8 \end{pmatrix}
$$

Notice state $3^+$ is "sticky" — with 1 agent, there's an 80% chance of staying at $3^+$. The queue is building up faster than the agent can clear it.

**Transition probabilities under 2 Agents** ($\mu = 0.8$):

$$
P^{2\text{Ag}} = \begin{pmatrix} 0.4 & 0.6 & 0 & 0 \\ 0.32 & 0.56 & 0.12 & 0 \\ 0 & 0.32 & 0.56 & 0.12 \\ 0 & 0 & 0.32 & 0.68 \end{pmatrix}
$$

With 2 agents, the $3^+$ sticky probability drops from 0.80 to 0.68 — much better at draining the queue.

**Rewards (negative costs):** Each waiting customer costs \$20/hour in user dissatisfaction, lost productivity, and SLA penalties.

$$r(s, a) = -\big[\underbrace{20 \cdot s}_{\text{waiting cost}} + \underbrace{\text{staffing cost}(a)}_{\$15 \text{ or } \$30}\big]$$

| Queue Length | 1 Agent | 2 Agents |
|---|---|---|
| 0 | $-15$ | $-30$ |
| 1 | $-35$ | $-50$ |
| 2 | $-55$ | $-70$ |
| $3^+$ | $-75$ | $-90$ |

In every individual state, 1 Agent has a less negative (better) immediate reward. But 2 Agents keeps the queue shorter in the *future*, which avoids accumulating those \$20/customer waiting penalties.

### 4.3  The Decision Question

> At each hour, the manager observes the queue length and decides: 1 agent or 2? Using 1 agent is cheaper *right now* but risks letting the queue grow. Using 2 agents is expensive but prevents congestion. **What is the optimal staffing policy?**

### 4.4  Intuition Check

- **Queue = 0:** Nobody's waiting. Paying for 2 agents seems wasteful → probably **1 Agent**.
- **Queue = $3^+$:** Tickets are piling up, SLA penalties are mounting. We need firepower → probably **2 Agents**.
- **Queue = 1 or 2:** The interesting middle ground. Is the queue likely to grow or shrink? That depends on $\lambda$ vs. $\mu$, and 1 agent has $\mu = 0.5 < \lambda = 0.6$ — arrivals outpace service! So even at queue = 1, the system is unstable with 1 agent. This suggests switching to 2 agents early.

With $2^4 = 16$ possible policies, we can enumerate them all (in the Colab notebook). The optimal policy turns out to be **(1 Agent, 2 Agents, 2 Agents, 2 Agents)** — use 1 agent only when the queue is empty, and scale up immediately once a single ticket arrives. The long-run average cost is \$47.30/hour.

The worst policy? Using 2 agents when the queue is empty but only 1 agent when it's at 1 or 2 — exactly backwards. That costs \$59.93/hour.

> **🎯 Takeaway:** This example illustrates a fundamental queueing insight: **it's much cheaper to prevent congestion than to fight it.** The MDP framework quantifies exactly *when* to scale up staffing — a question that pure queueing analysis (without decisions) cannot answer.

### 4.5  Why This Is a Queueing System *and* an MDP

| Queueing Perspective | MDP Perspective |
|---|---|
| Arrival rate $\lambda$ | Part of transition probabilities |
| Service rate $\mu$ | Controlled by action (staffing decision) |
| Queue length | State $s$ |
| Staffing level | Action $a$ |
| Steady-state queue distribution $\pi$ | Depends on the policy chosen |
| Performance metrics (wait time, utilization) | Computed from $\pi$ under optimal policy |

When we study queueing systems later in the course, we'll analyze arrival processes, service distributions, and performance formulas in much greater depth. The MDP framework you're learning now will provide the *decision-making layer* on top of that analysis.

---

## 5  A Fourth Example: Inventory Management (The "Newsvendor" MDP)

### 5.1  Setup

A small electronics retailer stocks a specialty component. At the **beginning of each week**, the manager checks inventory and decides how many units to order.

**States:** Inventory level at the start of the week: $S = \{0, 1, 2, 3\}$

**Actions:** Number of units to order, constrained by warehouse capacity of 3:

$$A(s) = \{0, 1, \ldots, 3 - s\}$$

*(E.g., if $s = 2$, the manager can order 0 or 1 unit.)*

**Demand:** Weekly demand $D$ is random:

| $d$ | $P(D = d)$ |
|---|---|
| 0 | 0.2 |
| 1 | 0.4 |
| 2 | 0.3 |
| 3 | 0.1 |

**Transition:** Orders arrive instantly (beginning of week). Then demand is realized:
$$s' = \max(0, \; s + a - D)$$

**Costs:** Ordering cost = \$30 per unit. Holding cost = \$5 per unit remaining at end of week. Shortage cost = \$70 per unit of unmet demand.

**Reward (negative cost):** $r(s, a) = -\big[30a + 5 \cdot E[\max(0, s+a-D)] + 70 \cdot E[\max(0, D - s - a)]\big]$

> **Decision question:** How many units should the manager order in each inventory state to minimize long-run average cost per week?

### 5.2  Why This Is an MDP

Let's verify the five components:
- **States:** $S = \{0, 1, 2, 3\}$ ✓
- **Actions:** $A(s) = \{0, 1, \ldots, 3-s\}$ — state-dependent ✓
- **Transitions:** $p_{ij}(a) = P(D = s + a - j)$ for valid $j$, with adjustments for $j = 0$ ✓
- **Rewards:** Depend on state and action ✓
- **Horizon:** Ongoing weekly decisions — infinite horizon ✓

---

## 6  What Is a "Policy"? (Preview)

In decision analysis, the answer to a problem was a single action ("Drill for oil"). In an MDP, the answer is a **policy** — a complete rule that specifies what to do in every possible state.

> **Definition (Policy).** A policy $\delta$ is a function that maps each state to an action:
> $$\delta: S \to A, \quad \delta(s) \in A(s) \text{ for all } s \in S$$

**3D Printer example policies:**

| Policy | $\delta(O)$ | $\delta(D)$ | $\delta(X)$ |
|---|---|---|---|
| "Never maintain" | DN | DN | DN |
| "Always repair" | MR | MR | MR |
| "Fix only when broken" | DN | DN | MR |
| "Proactive maintenance" | DN | PM | MR |

Each policy turns the MDP back into an ordinary Markov chain with a fixed transition matrix. For example, under the "Proactive maintenance" policy:

$$P^{\delta} = \begin{pmatrix} p_{OO}(\text{DN}) & p_{OD}(\text{DN}) & p_{OX}(\text{DN}) \\ p_{DO}(\text{PM}) & p_{DD}(\text{PM}) & p_{DX}(\text{PM}) \\ p_{XO}(\text{MR}) & p_{XD}(\text{MR}) & p_{XX}(\text{MR}) \end{pmatrix} = \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.6 & 0.3 & 0.1 \\ 0.7 & 0.2 & 0.1 \end{pmatrix}
$$

We already know how to analyze Markov chains! So we can compute the steady-state distribution and long-run cost for *each* policy. The **optimal policy** is the one with the best long-run performance.

> **💡 Key Insight:** A policy reduces an MDP to a Markov chain. Solving an MDP means finding the policy that produces the *best* Markov chain.

### 6.1  How Many Policies Are There?

For the 3D printer: 3 states × 3 actions per state = $3^3 = 27$ possible policies.

For the IT help desk: 4 states × 2 actions per state = $2^4 = 16$ policies.

For the inventory problem: $|A(0)| \times |A(1)| \times |A(2)| \times |A(3)| = 4 \times 3 \times 2 \times 1 = 24$ policies.

These are small enough to enumerate. But in real-world problems, the number of policies grows explosively: a system with 100 states and 5 actions per state has $5^{100} \approx 10^{70}$ policies — more than atoms in the universe. We'll need smarter methods (dynamic programming, in Sessions 2–3).

---

## 7  Evaluating a Policy: Connecting Back to Markov Chains

Let's evaluate two policies for the 3D printer to build intuition.

### 7.1  Policy A: "Never Maintain" — $\delta_A = (\text{DN, DN, DN})$

This uses $P^{DN}$ everywhere. Solving $\pi P^{DN} = \pi$:

$$\pi_A = (0.463, 0.317, 0.220)$$

Long-run average net reward per job:

$$\bar{r}_A = \pi_O \cdot r(O, \text{DN}) + \pi_D \cdot r(D, \text{DN}) + \pi_X \cdot r(X, \text{DN})$$
$$= 0.463(100) + 0.317(60) + 0.220(0) = 46.3 + 19.0 + 0 = \$65.37 \text{ per job}$$

### 7.2  Policy B: "Proactive Maintenance" — $\delta_B = (\text{DN, PM, MR})$

Under this policy:

$$P^{\delta_B} = \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.6 & 0.3 & 0.1 \\ 0.7 & 0.2 & 0.1 \end{pmatrix}$$

Solving $\pi P^{\delta_B} = \pi$:

$$\pi_B = (0.678, 0.222, 0.100)$$

Long-run average net reward per job:

$$\bar{r}_B = 0.678(100) + 0.222(10) + 0.100(-200) = 67.8 + 2.2 - 20.0 = \$50.00 \text{ per job}$$

### 7.3  Comparing Policies

| Policy | $\pi_O$ | $\pi_D$ | $\pi_X$ | Avg. Reward/Job |
|---|---|---|---|---|
| A: Never Maintain | 0.463 | 0.317 | 0.220 | **\$65.37** |
| B: Proactive Maint. | 0.678 | 0.222 | 0.100 | \$50.00 |

Interesting! Policy B keeps the printer in Optimal condition much more often (66.7% vs. 46.3%), but the maintenance costs eat into the reward. Policy A wins — but is it the *best* among all 27 policies? We'll answer that in Sessions 2 and 3.

> **🎯 Takeaway:** More maintenance isn't always better. The optimal policy balances the cost of intervention against the benefit of better states. This is the core trade-off in MDPs.

---

## 8  MDP Applications in Engineering and Beyond

MDPs are everywhere once you know what to look for:

| Domain | States | Actions | Objective |
|---|---|---|---|
| **Manufacturing** | Machine condition | Maintain, replace, do nothing | Minimize downtime + cost |
| **Queueing / Service** | Queue length | Staffing level, routing | Minimize waiting + staffing cost |
| **Healthcare** | Patient health status | Treatment options | Maximize quality-adjusted life years |
| **Supply Chain** | Inventory level | Order quantity | Minimize holding + shortage cost |
| **Robotics** | Robot position/task | Move, grasp, wait | Complete task efficiently |
| **Energy** | Battery charge level | Charge, discharge, idle | Maximize revenue in energy market |
| **Finance** | Portfolio allocation | Buy, sell, hold | Maximize risk-adjusted return |
| **AI/Games** | Game state | Player moves | Maximize score (→ Reinforcement Learning!) |

> **Connection to AI:** Reinforcement Learning — the technology behind AlphaGo, ChatGPT's fine-tuning (RLHF), and self-driving cars — is essentially solving MDPs where the transition probabilities are *unknown* and must be learned from experience. We'll explore this connection in Session 4.

---

## 9  Summary and What's Coming

### Today's Key Concepts

| Concept | What It Means |
|---|---|
| **MDP** | Markov chain + decisions at each step |
| **Action** | Choice available to the decision maker |
| **Transition probabilities $p_{ij}(a)$** | How actions influence the next state |
| **Reward $r(s, a)$** | Immediate payoff from state-action pair |
| **Policy $\delta$** | Complete strategy: what to do in every state |
| **Policy evaluation** | Fix a policy → get a Markov chain → compute steady-state metrics |

### Road Map for the Next Three Sessions

| Session | Topic | Key Idea |
|---|---|---|
| **Session 2** | Finite-Horizon MDP | Dynamic programming: work backwards from the end |
| **Session 3** | Infinite-Horizon MDP | Stationary policies, policy iteration, value iteration |
| **Session 4** | Advanced Topics | Linear programming for MDPs, bridge to Reinforcement Learning |

---

## Practice Problems

**Problem 1: Understanding the Components.** A hospital manages patient bed assignments. Patients can be in states: Emergency (E), Acute (A), Stable (S), Discharged (D). Each day, the hospital can choose: Standard Care (SC), Intensive Treatment (IT), or Early Discharge Protocol (ED). (a) What is the state space? (b) Which state might be absorbing? (c) How many possible stationary policies exist if all 3 actions are available in states E, A, S, but only "remain discharged" is available in D? (d) If a policy is chosen, what familiar mathematical object does the MDP reduce to?

**Problem 2: Policy Evaluation.** Consider a simplified 2-state MDP with $S = \{G, B\}$ (Good, Bad) and $A = \{a_1, a_2\}$.

Transition matrices:

$$P^{a_1} = \begin{pmatrix} 0.8 & 0.2 \\ 0.4 & 0.6 \end{pmatrix}, \quad P^{a_2} = \begin{pmatrix} 0.6 & 0.4 \\ 0.7 & 0.3 \end{pmatrix}$$

Rewards: $r(G, a_1) = 10$, $r(G, a_2) = 6$, $r(B, a_1) = 2$, $r(B, a_2) = 5$.

(a) List all four possible policies.
(b) For each policy, write the induced transition matrix.
(c) Compute the steady-state distribution for each policy.
(d) Compute the long-run average reward for each policy.
(e) Which policy is optimal?

**Problem 3: Formulating an MDP.** A solar panel cleaning company inspects panels weekly. After inspection, each panel is classified as Clean (C), Dusty (D), or Heavily Soiled (H). The company can choose: Skip (no cleaning), Light Wash, or Deep Clean. Clean panels generate \$50/week in energy, Dusty panels \$30/week, and Heavily Soiled panels \$10/week. Light Wash costs \$15, Deep Clean costs \$40. (a) Define all five MDP components. (b) Write out reasonable transition matrices for each action (make up plausible numbers). (c) How many stationary policies exist?

**Problem 4: Counting Policies.** A warehouse has 5 inventory levels (0–4) and 3 possible order quantities at each level. A hospital has 4 patient acuity levels with 2 treatment options per level. A traffic system has 6 intersection states with 4 signal timing plans per state. For each, compute the total number of possible stationary policies. Which problem is feasible to solve by exhaustive enumeration?

**Problem 5: Help Desk Variant.** The NIU IT help desk MDP from Section 4 currently has a waiting cost of \$20 per customer per hour. (a) If the waiting cost drops to \$5 (minor inconvenience tickets only), what do you predict happens to the optimal policy? Why? (b) If the waiting cost rises to \$50 (critical system outages), what changes? (c) Use the Colab notebook to verify your predictions by enumerating all 16 policies under each cost scenario. (d) At what waiting cost does the optimal policy switch from "always use 1 agent" to something else?

*Solutions will be verified computationally in the Colab notebook.*

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Markov decision processes: model components, policies and policy evaluation: Hillier & Lieberman, §§19.1–19.2 (A Prototype Example; A Model for Markov Decision Processes); Taha, Ch. 17 (Markovian Decision Process).

**Specific results, examples and tools.**

- The notebook uses NumPy (Harris et al., 2020) and Matplotlib (Hunter, 2007).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
