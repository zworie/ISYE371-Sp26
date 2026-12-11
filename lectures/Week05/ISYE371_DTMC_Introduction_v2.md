# ISYE 371: Probabilistic Operations Research
## Introduction to Discrete-Time Markov Chains

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## 1  From Random Variables to Random Stories

### A Ride-Share Driver's Shift

A ride-share driver in Chicago checks her app status after each completed trip. The app classifies her zone as **Surge (S)** (high demand, bonus pricing), **Normal (N)** (steady requests), or **Quiet (Q)** (long waits between rides). Over ten consecutive trips, her log looks like this:

| Trip  | 1      | 2      | 3      | 4      | 5     | 6     | 7     | 8      | 9      | 10     |
|-------|--------|--------|--------|--------|-------|-------|-------|--------|--------|--------|
| State | Surge  | Surge  | Normal | Normal | Quiet | Quiet | Quiet | Normal | Normal | Surge  |

What drives the changes? A concert ends downtown (Surge), rush hour fades (Normal → Quiet), a sports event starts nearby (Quiet → Surge). The trajectory is not deterministic: a different driver in the same area might experience a completely different sequence due to random passenger requests and traffic. Each trip produces a *new random outcome*, and the sequence tells a story that unfolds over time.

This is not a single random variable — it is a **stochastic process**.

### A Patient in the Clinic

A hospital tracks patients with Type 2 diabetes on a monthly basis. Each visit, the patient is classified as **Well-Controlled**, **Moderately Controlled**, **Poorly Controlled**, or **Hospitalized**. Over six months, Patient #1042's record reads:

| Month | Jan             | Feb             | Mar              | Apr              | May             | Jun             |
|-------|-----------------|-----------------|------------------|------------------|-----------------|-----------------|
| State | Well-Controlled | Well-Controlled | Moderately Ctrl. | Moderately Ctrl. | Well-Controlled | Well-Controlled |

Unlike a machine that only degrades, this patient can *improve* — moving from Moderately Controlled back to Well-Controlled after medication adjustment. Another patient might deteriorate steadily toward hospitalization. The randomness comes from treatment response variability, lifestyle factors, and comorbidities. Again, each month produces a new random state, and the sequence matters.

### A Shift on the 3D Print Farm

You manage a small print farm of FDM 3D printers. After every print job, you inspect each printer and classify its condition: **Optimal**, **Degraded**, or **Down**. Over ten consecutive jobs, Printer #3's log looks like this:

| Job   | 1       | 2       | 3        | 4        | 5        | 6    | 7    | 8    | 9    | 10   |
|-------|---------|---------|----------|----------|----------|------|------|------|------|------|
| State | Optimal | Optimal | Degraded | Degraded | Degraded | Down | Down | Down | Down | Down |

What caused the degradation? Nozzle wear, filament debris in the extruder gears, belt loosening — any of these could shift the printer from Optimal to Degraded. Once Down, major maintenance is needed (hot-end replacement, recalibration). The trajectory is not deterministic: a different printer under the same conditions might stay Optimal for seven jobs before degrading. Each job produces a *new random outcome*, and the sequence tells a story that unfolds over time.

### Inventory at the Warehouse

A regional distributor of automotive parts reviews stock of a critical SKU every Friday. The inventory level after replenishment could be 0, 1, 2, 3, or 4 pallets. Over six weeks:

| Week  | 1 | 2 | 3 | 4 | 5 | 6 |
|-------|---|---|---|---|---|---|
| Inventory (pallets) | 4 | 2 | 1 | 4 | 3 | 2 |

The jump from 1 to 4 in Week 4 signals a replenishment triggered by low stock. Demand is random, driven by repair shop orders and seasonal patterns. The sequence of inventory levels — rising and falling with demand and reorder decisions — is another stochastic process.

### A Sales Rep's Weekly Pipeline

A B2B sales representative tracks each prospective client through pipeline stages: **Prospect**, **Qualified Lead**, **Proposal Sent**, **Won**, or **Lost**. Each week, the client may advance, stall, or fall out:

| Week  | 1        | 2              | 3              | 4             | 5   |
|-------|----------|----------------|----------------|---------------|-----|
| State | Prospect | Qualified Lead | Qualified Lead | Proposal Sent | Won |

Another client might go Prospect → Prospect → Lost. The randomness comes from buyer behavior, competitor actions, and timing. The sequence of stages for each client is a stochastic process. Sales managers use models like this to forecast revenue and allocate effort across the pipeline.

### The Concept

> **Stochastic Process.**
> A collection of random variables $\{X_n : n = 0, 1, 2, \ldots\}$, where $X_n$ represents the state of a system at time step $n$, taking values in a **state space** $S$.

Two dimensions classify any stochastic process:

|                | Discrete                                                                    | Continuous                       |
|----------------|-----------------------------------------------------------------------------|----------------------------------|
| **Time**       | Every trip, every job, every month, every week                              | Any instant $t \in [0, \infty)$  |
| **State space**| {Surge, Normal, Quiet}, {Optimal, Degraded, Down}, {0, 1, 2, 3, 4}        | Temperature, blood glucose level |

**This course focuses on discrete time, discrete state space** — the most widely applied and most tractable class.

> **Analogy.** Your probability course taught you to analyze a single photograph. A stochastic process is the entire movie — each frame is a random variable, and the sequence of frames tells the story.

---

## 2  What Makes a Process "Memoryless"?

### The Forgetful LED Indicator

A circuit board has an LED indicator that blinks each second. Each second, there is a $p = 0.02$ probability the LED fails (burns out), independent of all previous seconds. The LED's lifetime (in seconds) follows a Geometric($p = 0.02$) distribution.

The LED has been running for 500 seconds. How likely is it to survive at least 100 more?

$$P(X > 600 \mid X > 500) = P(X > 100) = 0.98^{100} \approx 0.133$$

The answer is identical to that for a brand-new LED. The LED doesn't "remember" its age.

**Why is this physically reasonable?** The geometric distribution models a sequence of **independent Bernoulli trials** — each second, the LED independently faces the same $p = 0.02$ chance of failure, regardless of how many seconds have elapsed. This corresponds to a **constant hazard rate**: the instantaneous risk of failure is the same at second 1 and second 5000. Physically, this is a reasonable approximation for failure modes driven by random external shocks (voltage spikes, power surges) rather than gradual wear. The key is the *independence* of trials — each second is a fresh coin flip. That independence is precisely what produces the memoryless property.

> **Note.** Most mechanical components do *not* have constant hazard rates — they wear out, making the memoryless assumption unrealistic. But electronic components subject to random shocks, or systems where degradation is captured in the state definition itself, often approximate it well. The geometric distribution is the **only** discrete distribution with the memoryless property.

Can we extend this idea from a single random variable to an entire process? The following examples illustrate the same principle — **the event that changes the system's state is independent of the system's history** — across a variety of settings.

### Roulette Bankroll

A gambler walks into a casino with \$50 and bets \$1 on red each spin. Each spin of the roulette wheel is physically independent of all previous spins — the ball has no memory. The gambler's bankroll after the next spin depends only on the current bankroll (\$50) and the outcome of the next independent spin, not on whether she has been winning or losing all evening. The *external event* (where the ball lands) is completely independent of the *system's history* (the sequence of past bankrolls), and that independence is what makes the process memoryless.

### Chicago Weather — Warm or Cold

Classify each day in Chicago as **Warm** (high above 50°F) or **Cold** (high at or below 50°F). Large-scale weather is driven by pressure systems and fronts that move through the region — events whose arrival and departure are governed by continental-scale atmospheric dynamics, not by Chicago's local temperature history. Tomorrow's classification depends heavily on today's (persistence), but given today's state, knowing yesterday's or last week's adds little. The *external forcing* (synoptic weather patterns) refreshes on a timescale that makes one-step dependence a strong approximation.

### Customer Arrivals at a Coffee Shop

A small coffee shop tracks the number of customers in the shop at the end of each 5-minute window: 0, 1, 2, 3, and so on. Customers decide independently whether to walk in — each person's decision depends on their own schedule, not on how many people arrived five minutes ago. Given the current number of customers in the shop, the next window's count is determined by a fresh, independent draw from the arrival process (plus any departures). The *external event* (a person deciding to get coffee) is independent of the shop's recent history.

### Website Server Status

A web server is monitored every minute and classified as **Up (U)** or **Down (D)**. The server crashes due to random external events — sudden traffic spikes, malicious requests, cosmic-ray bit flips — that arrive independently of the server's past history. If the server is currently Up, its probability of crashing in the next minute is the same whether it has been up for 10 minutes or 10 hours. The *external shocks* that cause state transitions are independent of how long the system has been in its current state, and that is what produces the Markov property.

### Two Warehouses, Two Demand Patterns

A distributor stocks a single product. Inventory is reviewed weekly and can be 0, 1, 2, 3, or 4 pallets. Two warehouses serve different customer bases.

**Warehouse A** serves walk-in retail customers. Each week's demand is independent — it depends on foot traffic, weather, and promotions *that week*, not on what happened last week. If the warehouse currently has 3 pallets, the probability distribution of next week's inventory depends only on the current level (3) and the demand distribution. Whether the warehouse was at 1 last week and just got restocked, or has been at 3 for four weeks straight, doesn't matter.

**Why is this reasonable?** Retail customers don't coordinate with each other and don't know the warehouse's recent history. Each week is essentially a fresh draw from the same demand process. The reorder policy is also a function of the current level alone (e.g., "order if inventory drops to 1 or below"). So the current inventory level is all the information you need.

**Warehouse B** serves a single large manufacturer whose orders depend on its own production schedule. After placing a large order one week, the manufacturer typically needs less the following week (production buffer is full), but after two consecutive low-demand weeks, a surge is likely. The probability of a large order next week depends not just on the current inventory, but on the *pattern* of recent orders — one quiet week versus two quiet weeks in a row carry very different implications.

Warehouse A satisfies the Markov property. Warehouse B does not — the demand process has multi-step memory that the current inventory level alone cannot capture.

> **The common thread.** Across all examples above — LED, roulette, weather, coffee shop, server, warehouse — the Markov property holds when the *event that triggers a state change is independent of the system's past*. The roulette wheel doesn't know your bankroll history. Weather fronts don't care how many cold days Chicago has had. Customers walk in without consulting the shop's recent foot traffic log. When the external shock is independent of the system's trajectory, the current state is all you need.

### The Markov Property

> **Markov Property.**
> $$P(X_{n+1} = j \mid X_n = i, X_{n-1} = i_{n-1}, \ldots, X_0 = i_0) = P(X_{n+1} = j \mid X_n = i)$$
>
> The next state depends **only on the current state**, not on the path that led here.

> *Given the present, the future is independent of the past.*

**Modeling tip:** A non-Markov process can sometimes be *converted* into a Markov one by enriching the state space. For Warehouse B, define states as (Inventory Level, Consecutive Low-Demand Weeks) — e.g., (3 pallets, 2 consecutive low weeks) — and the Markov property is restored, at the cost of a larger state space. This is a common and important modeling technique.

---

## 3  Discrete-Time Markov Chains

We now have all the ingredients.

> **Discrete-Time Markov Chain (DTMC).**
> A stochastic process $\{X_n\}$ with:
>
> | Requirement              | Meaning                                        |
> |--------------------------|------------------------------------------------|
> | Discrete time            | $n = 0, 1, 2, \ldots$                          |
> | Discrete state space     | $X_n \in S = \{s_1, s_2, \ldots, s_m\}$       |
> | Markov property          | Future depends only on present                 |
>
> If $P(X_{n+1} = j \mid X_n = i)$ does not depend on $n$, the chain is **time-homogeneous**. We assume this throughout the course.

---

## 4  Describing a Markov Chain

A DTMC is fully specified by three things: **(1) state space**, **(2) transition probability matrix**, and **(3) initial distribution**. Let's build each through examples.

### 4.1  Example — Transition Probabilities

#### Weather and Construction Scheduling

A construction project manager in the Chicago suburbs classifies each day as **Good (G)** or **Bad (B)** for outdoor work (based on precipitation, temperature, and wind). Outdoor concrete pouring, steel erection, and site grading proceed only on Good days. The manager needs to estimate project duration accounting for weather disruptions.

From five years of historical weather records, the manager observes:

- After a Good day, the next day is Good with probability 0.8
- After a Bad day, the next day is Good with probability 0.4

**Why is the Markov assumption reasonable here?** Weather exhibits strong *persistence* — atmospheric pressure systems typically span multiple days. Tomorrow's weather is heavily influenced by today's conditions. While a more sophisticated meteorological model would use many variables, for scheduling purposes the single-state characterization (Good/Bad) with one-step dependence captures the dominant pattern: the tendency of weather to "stick."

These are **one-step transition probabilities**:

$$p_{ij} = P(X_{n+1} = j \mid X_n = i)$$

We organize them into a **transition probability matrix** $\mathbf{P}$:

|               | → Good | → Bad |
|---------------|:------:|:-----:|
| **From Good** | 0.8    | 0.2   |
| **From Bad**  | 0.4    | 0.6   |

**Reading the matrix:** Row = "where you are." Column = "where you go." Entry $(i,j)$ = probability of going from $i$ to $j$ in one step.

Notice the **persistence**: good days tend to follow good days (0.8), bad days tend to follow bad days (0.6). This is much more realistic than assuming independent weather each day (which would be the special case where both rows are identical).

#### Key Properties of Any Transition Matrix

| Property                    | Why                                                    |
|-----------------------------|--------------------------------------------------------|
| $p_{ij} \geq 0$            | Probabilities are non-negative                         |
| Each row sums to 1          | From any state, you must go *somewhere*                |
| $\mathbf{P}$ is $m \times m$ | One row and column per state                         |
| $p_{ii}$ on the diagonal    | Probability of *staying* in state $i$                  |

A matrix with non-negative entries and row sums of 1 is called a **row-stochastic matrix**.

### 4.2  Example — Absorbing States

#### Employee Career Trajectory

A large company tracks each employee's career stage annually. HR classifies every employee into one of four states: **Junior (J)** — entry-level, first 1–3 years; **Senior (S)** — experienced individual contributor; **Manager (M)** — leading a team; **Departed (X)** — left the company (resigned, laid off, or retired).

Based on 10 years of HR records covering 2,000 employees:

|       | → J  | → S  | → M  | → X      |
|-------|:----:|:----:|:----:|:--------:|
| **J** | 0.50 | 0.30 | 0.00 | 0.20     |
| **S** | 0.00 | 0.60 | 0.15 | 0.25     |
| **M** | 0.00 | 0.05 | 0.70 | 0.25     |
| **X** | 0.00 | 0.00 | 0.00 | **1.00** |

**Why Markov?** An employee's promotion or departure probability depends primarily on their current role — Juniors face different opportunities and risks than Managers. While tenure within a role matters, the role itself is the dominant predictor. HR systems are designed around role-based progression, making the current state a reasonable summary.

Key observations:

- Juniors cannot jump directly to Manager ($p_{JM} = 0$) — they must pass through Senior first
- Managers can be demoted to Senior ($p_{MS} = 0.05$) — a rare but possible transition (restructuring, voluntary step-down)
- $p_{XX} = 1.0$ → Departed is an **absorbing state**: once someone leaves, they don't come back in this model
- **Absorbing states** are identified by a diagonal entry of 1 (equivalently, the entire row is zero except the diagonal)

This type of model is used in workforce planning to forecast headcount, estimate promotion rates needed to maintain team sizes, and project turnover costs.

### 4.3  Example — Bidirectional Transitions

#### Chronic Disease Progression

A health system manages a population of patients with Type 2 diabetes. A care coordinator classifies each patient monthly into one of four states based on clinical measures (HbA1c levels, blood pressure, complication status): **Well-Controlled (W)**, **Moderate (M)**, **Severe (S)**, or **Hospitalized (H)**.

Unlike the career example, patients *can* improve — medication changes, lifestyle interventions, and acute care can move patients toward better states. Based on analysis of 5,000 patient-months in the system's EHR data:

|       | → W  | → M  | → S  | → H  |
|-------|:----:|:----:|:----:|:----:|
| **W** | 0.80 | 0.15 | 0.04 | 0.01 |
| **M** | 0.30 | 0.45 | 0.20 | 0.05 |
| **S** | 0.05 | 0.25 | 0.50 | 0.20 |
| **H** | 0.01 | 0.04 | 0.25 | 0.70 |

**Why Markov?** The clinical classification (based on HbA1c, blood pressure, complication status) is designed to capture the patient's current health trajectory. While a patient's full history matters clinically, the monthly classification system is calibrated so that, for population-level forecasting, the current state is a sufficient summary. This is a modeling simplification — and one that health systems routinely make when building staffing and cost projection models.

Transitions go both directions. No absorbing states. Health systems use models like this to forecast bed demand, project treatment costs, and evaluate whether a new intervention (e.g., a diabetes management program) shifts the transition probabilities favorably.

### 4.4  Example — Policy-Driven Transitions

#### (s, S) Inventory Policy

A regional distributor of brake rotors for an auto parts chain reviews inventory every Friday. Weekly demand $D$ follows the distribution:

| $d$        | 0   | 1   | 2   | 3   |
|------------|:---:|:---:|:---:|:---:|
| $P(D = d)$ | 0.2 | 0.4 | 0.3 | 0.1 |

The distributor uses an **(s, S) inventory policy**: if the inventory level at the end of the week drops to $s = 1$ or below, an order is placed to bring it up to $S = 4$ pallets. Assume the order arrives instantaneously (before the next week's demand). Let $X_n$ = inventory at the *start* of week $n+1$ (equivalently, end of week $n$ after any replenishment).

State space: $S = \{2, 3, 4\}$. Why not include 1 or 0? Because the (s, S) policy replenishes *immediately* whenever inventory drops to $s = 1$ or below — so the system never actually begins a week at level 1. Any demand realization that would bring inventory to 1 or 0 triggers a replenishment to 4 before the next week starts. The post-replenishment, pre-demand inventory is always 2, 3, or 4.

#### Deriving the transition matrix step by step

The key logic: at the end of each week, compute inventory after demand, then check whether replenishment is triggered. If the post-demand level is $\leq 1$, replenish to 4.

**From state 4** (replenishment triggered only if $D = 3$):

Starting inventory = 4. After demand $D$, inventory becomes $4 - D$.

- $D = 0$: end at $4 - 0 = 4$ (no reorder, since $4 > 1$), next state = 4. Probability = 0.2
- $D = 1$: end at $4 - 1 = 3$ (no reorder, since $3 > 1$), next state = 3. Probability = 0.4
- $D = 2$: end at $4 - 2 = 2$ (no reorder, since $2 > 1$), next state = 2. Probability = 0.3
- $D = 3$: end at $4 - 3 = 1$ (reorder triggered, since $1 \leq s = 1$, replenish to 4), next state = 4. Probability = 0.1

Row 4: $[0.3, \; 0.4, \; 0.2 + 0.1] = [0.3, \; 0.4, \; 0.3]$

**From state 3** (replenishment triggered if $D \geq 2$):

Starting inventory = 3. After demand $D$, inventory = $3 - D$.

- $D = 0$: end at 3 (no reorder), next state = 3. Probability = 0.2
- $D = 1$: end at 2 (no reorder), next state = 2. Probability = 0.4
- $D = 2$: end at 1 (reorder to 4), next state = 4. Probability = 0.3
- $D = 3$: end at 0 (reorder to 4), next state = 4. Probability = 0.1

Row 3: $[0.4, \; 0.2, \; 0.3 + 0.1] = [0.4, \; 0.2, \; 0.4]$

**From state 2** (replenishment triggered if $D \geq 1$):

Starting inventory = 2.

- $D = 0$: end at 2 (no reorder), next state = 2. Probability = 0.2
- $D = 1$: end at 1 (reorder to 4), next state = 4. Probability = 0.4
- $D = 2$: end at 0 (reorder to 4), next state = 4. Probability = 0.3
- $D = 3$: end at $-1$, capped at 0 (reorder to 4), next state = 4. Probability = 0.1

Row 2: $[0.2, \; 0.0, \; 0.4 + 0.3 + 0.1] = [0.2, \; 0.0, \; 0.8]$

#### The complete transition matrix

|       | → 2 | → 3 | → 4 |
|-------|:---:|:---:|:---:|
| **2** | 0.2 | 0.0 | 0.8 |
| **3** | 0.4 | 0.2 | 0.4 |
| **4** | 0.3 | 0.4 | 0.3 |

**Why Markov?** The reorder decision depends only on the current inventory level, and demand is independent across weeks. So the current state (inventory level) is all the information needed to determine the probability distribution of next week's state.

**Observations:** State 2 has the most dramatic transition structure — an 80% chance of jumping to 4 (because any nonzero demand triggers replenishment). State 4 is the most "stable" in the sense that it has the most balanced row. Notice that state 1 never appears in the state space: the (s, S) policy ensures that any inventory level at or below $s = 1$ is immediately replenished to $S = 4$, so the system always enters the next week at level 2, 3, or 4.

### 4.5  Example — Dependent Outcomes

#### Customer Service Call Resolution

A telecom company's call center tracks each customer interaction. After each call, the customer is classified as: **Satisfied (S)** — issue resolved, positive feedback; or **Unresolved (U)** — needs follow-up, callback scheduled.

When a customer's last interaction was Satisfied, the company's goodwill and the customer's familiarity with the product mean that their *next* call (for a new issue) is more likely to also end satisfied — they trust the process, explain problems clearly, and agents can reference prior solutions. But when the last call was Unresolved, frustration carries over: the customer is impatient, the agent must deal with a backlog, and the chance of another unsatisfactory outcome increases. From analysis of 50,000 sequential customer interactions:

|       | → S  | → U  |
|-------|:----:|:----:|
| **S** | 0.85 | 0.15 |
| **U** | 0.55 | 0.45 |

**Why Markov?** The outcome of the *most recent* interaction captures the current state of the customer-agent relationship. A satisfied customer is in a cooperative mode; an unresolved customer is in a frustrated mode. The outcome two calls ago doesn't add much beyond what the last call already tells us about the current dynamic.

After a Satisfied call: only 15% chance of an Unresolved outcome next. After an Unresolved call: 45% chance of *another* Unresolved outcome — the "frustration inertia." This dependent structure is why customer experience teams track *sequences* of interactions rather than treating each call independently.

---

## 5  Initial Distribution

The transition matrix tells us how the system *moves*. But where does it *start*?

**Initial Distribution.** The row vector

$$\boldsymbol{\pi}_0 = [\pi_0(s_1), \; \pi_0(s_2), \; \ldots, \; \pi_0(s_m)]$$

where $\pi_0(s_i) = P(X_0 = s_i)$, specifies the probability of starting in each state.

#### Deterministic start

For the weather example: if we know today is Good, then $\boldsymbol{\pi}_0 = [1, \; 0]$. The starting state is known with certainty.

#### Random start

For the diabetes model: suppose a health system enrolls a new patient into its chronic disease management program. The patient's initial classification is not known in advance — it depends on the referral source and the patient's condition at intake. Based on the system's historical enrollment data, 40% of newly enrolled patients are Well-Controlled, 35% are Moderate, 15% are Severe, and 10% are Hospitalized at the time of enrollment. Then:

$$\boldsymbol{\pi}_0 = [0.40, \; 0.35, \; 0.15, \; 0.10]$$

This is a **non-deterministic initial distribution** — we are uncertain about the starting state. This arises naturally when modeling a randomly selected unit from a population, or when the system's starting condition is itself random (e.g., a new patient whose initial severity is unknown until the first assessment, or a randomly selected item whose current condition is uncertain).

**The punchline:** $\boldsymbol{\pi}_0$ and $\mathbf{P}$ together determine the entire probabilistic future:

$$\boldsymbol{\pi}_n = \boldsymbol{\pi}_0 \cdot \mathbf{P}^n$$

We will unpack this in the next session.

---

## 6  Transition Diagrams

A **transition diagram** is a directed graph that makes a Markov chain visual:

- **Nodes** = states
- **Arrows** = transitions with nonzero probability, labeled with $p_{ij}$
- **Self-loops** = probability of staying in the same state
- Arrows with $p_{ij} = 0$ are omitted

For the examples in this lecture, the transition diagrams are as follows.

**Weather (2-state):** Two nodes (Good, Bad). Four arrows: Good → Good (0.8), Good → Bad (0.2), Bad → Good (0.4), Bad → Bad (0.6). Both nodes have self-loops.

**Employee Career (4-state, absorbing):** Four nodes (Junior, Senior, Manager, Departed). Arrows flow generally upward (Junior → Senior → Manager) with each state also connecting to Departed. Departed has a self-loop of 1.0 and no outgoing arrows to other states — visually highlighting it as an absorbing state.

Transition diagrams are invaluable for building intuition, spotting absorbing states, checking that the model is sensible, and communicating with non-technical stakeholders.

#### Recommended interactive tools

For visualizing and experimenting with transition diagrams, I recommend the following resources:

- **Setosa "Markov Chains Explained Visually"** — [setosa.io/ev/markov-chains](https://setosa.io/ev/markov-chains/). An interactive playground where you edit the transition matrix and immediately see the diagram and simulated behavior. Excellent for developing intuition.

- **Online Markov Chain Simulator** — [markov.yoriz.co.uk](http://markov.yoriz.co.uk/). Lets you define states, set probabilities, and run simulations with animated transitions on the diagram.

- **Python: `PyDTMC`** — A full-featured Python library for DTMC analysis. Install with `pip install PyDTMC`. It provides `plot_graph(mc)` for transition diagrams, `plot_redistributions()` for animated state evolution, and computes steady-state distributions, absorption probabilities, and more. See the [PyDTMC documentation](https://pydtmc.readthedocs.io/) and the [GitHub repository](https://github.com/TommasoBelluzzo/PyDTMC).

- **Python: `QuantEcon.py`** — A widely-used library for quantitative economics that includes excellent Markov chain tools. Install with `pip install quantecon`. The `MarkovChain` class computes stationary distributions, simulates sample paths, and classifies states. See the [QuantEcon Markov Chain lecture](https://python.quantecon.org/finite_markov.html) for a complete tutorial with code.

I encourage you to use these tools to build the transition diagrams for all five examples in Section 4 and observe how the structure (one-directional vs. bidirectional, absorbing vs. non-absorbing) is immediately visible in the graph.

---

## 7  Summary

| Concept | What It Is |
|---|---|
| **Stochastic process** | Random variables indexed by time — a system evolving randomly |
| **Markov property** | Future depends only on present, not the past |
| **DTMC** | Discrete time + discrete states + Markov property |
| **State space** $S$ | All possible system states |
| **Transition matrix** $\mathbf{P}$ | Row-stochastic matrix; entry $(i,j) = P(i \to j)$ in one step |
| **Initial distribution** $\boldsymbol{\pi}_0$ | Starting state probabilities (deterministic or random) |
| **Absorbing state** | $p_{ii} = 1$; once entered, never left |
| **Transition diagram** | Directed graph visualization of the chain |

**Complete specification:** $S$ + $\mathbf{P}$ + $\boldsymbol{\pi}_0$ fully determine a DTMC.

---

## Coming Next

- **n-step transition probabilities** via matrix powers
- **Chapman–Kolmogorov equations**
- **State classification:** transient vs. recurrent, communicating classes
- **Steady-state behavior**

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Discrete-time Markov chains, states and one-step transition matrices: Hillier & Lieberman, §§28.1–28.2 (Stochastic Processes; Markov Chains); Taha, Ch. 16 (Markov Chains).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
