# ISYE 371: Probabilistic Operations Research
## Session 4: First Passage and Absorption Analysis

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Quick Recap from Session 3

Last session, we answered the question *where does the chain end up in the long run?* by computing the steady-state distribution $\pi$ and using it to calculate long-run costs and mean return times.

For the 3D printer we found $\pi \approx (0.463,\ 0.317,\ 0.220)$, meaning the printer is Optimal about 46% of the time in the long run. We also noted that $m_j = 1/\pi_j$ gives the mean time to return to state $j$.

But for the **employee career model**, the chain doesn't reach a balanced equilibrium — it eventually gets absorbed into "Departed." We flagged that the interesting questions there are not *where does the chain end up* (we know: absorbed) but rather *how long until it gets there* and *into which absorbing state?*

**Today's agenda:**
1. *When will the chain first reach a given state?* → **Mean First Passage Time**
2. *How long until absorption, and which absorbing state?* → **Absorption Analysis**

---

## 1  Mean First Passage Time

### 1.1  Starting with an Example

The 3D printer's transition matrix from Session 1:

$$P = \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.3 & 0.5 & 0.2 \\ 0.2 & 0.3 & 0.5 \end{pmatrix} \qquad S = \{O,\ D,\ X\}$$

The print farm manager knows the printer is currently in **Optimal** condition. She wants to plan a maintenance window and asks: **on average, how many jobs until the printer first goes Down?**

This is not a long-run frequency question — it is a question about the *first* time a specific state is reached.

Let $m_{OX}$ = expected number of jobs to first reach Down, starting from Optimal. Let $m_{DX}$ = expected jobs from Degraded to Down.

We find $m_{OX}$ by thinking carefully about what happens on the **very first job**:

- With probability 0.1, the printer goes **directly to Down** → the journey took exactly 1 job. Done.
- With probability 0.7, the printer **stays Optimal** → 1 job has passed, but we're still in Optimal and still need $m_{OX}$ more jobs on average.
- With probability 0.2, the printer moves to **Degraded** → 1 job has passed, and now we need $m_{DX}$ more jobs on average.

Combining all three branches (each contributes the 1 job just taken, plus any remaining expected journey):

$$m_{OX} = 0.1 \cdot 1 + 0.7 \cdot (1 + m_{OX}) + 0.2 \cdot (1 + m_{DX})$$

Expanding and simplifying:

$$m_{OX} = 1 + 0.7\, m_{OX} + 0.2\, m_{DX}$$

The same argument from Degraded (where going to Down means 1 job and we're done, so only the non-Down branches survive):

$$m_{DX} = 1 + 0.3\, m_{OX} + 0.5\, m_{DX}$$

**Solving.** From the second equation:

$$0.5\, m_{DX} = 1 + 0.3\, m_{OX} \implies m_{DX} = 2 + 0.6\, m_{OX}$$

Substituting into the first:

$$m_{OX} = 1 + 0.7\, m_{OX} + 0.2(2 + 0.6\, m_{OX}) = 1.4 + 0.82\, m_{OX}$$
$$0.18\, m_{OX} = 1.4 \implies \boxed{m_{OX} \approx 7.78 \text{ jobs}}$$

And: $m_{DX} = 2 + 0.6 \times 7.78 \approx 6.67$ jobs.

**Interpretation:** A printer in Optimal condition takes nearly 8 jobs on average before its first Down event — even though the direct one-step probability $p_{OX} = 0.1$ seems small. The multiple indirect paths through Degraded and back add up to a lot of expected time. A printer already in Degraded condition is closer to failure at about 6.7 jobs.

### 1.2  The General Setup

The reasoning above generalizes to any target state $j$ in any chain. For each starting state $i \neq j$, we condition on the first step: one step is always paid, and then we account for where we might land and the remaining expected journey from there.

> **Mean First Passage Time Equations.**
> Fix a target state $j$. For every other state $i \neq j$:
> $$m_{ij} = 1 + \sum_{k \neq j} p_{ik} \cdot m_{kj}$$
>
> This is a system of linear equations — one equation per starting state $i$ — solved simultaneously. The target $j$ does not appear in the sum because stepping directly into $j$ ends the journey with no additional steps needed.

To find first passage times to a different target, set up and solve a new system. The Colab notebook automates this using the $Z$-matrix method, which computes the entire MFPT table in one step.

### 1.3  Mean Recurrence Time

What if the chain is already *in* state $i$ — how long until it *returns* to $i$?

We know from Session 3 that $m_{ii} = 1/\pi_i$. Now we can see why this must be true. If the chain visits state $i$ a fraction $\pi_i$ of all steps in the long run, it must return to $i$ on average every $1/\pi_i$ steps — otherwise the long-run frequency couldn't work out. The first passage perspective and the steady-state perspective are telling the same story.

**3D Printer:**

| State | $\pi_j$ | Mean recurrence time $m_{jj}$ |
|---|---|---|
| Optimal | 0.463 | $1/0.463 \approx 2.16$ jobs |
| Degraded | 0.317 | $1/0.317 \approx 3.15$ jobs |
| Down | 0.220 | $1/0.220 \approx 4.55$ jobs |

Optimal is visited most often (highest $\pi$) so it returns fastest. Down is visited least often, so there are about 4–5 jobs between consecutive Down events on average.

---

## 2  Absorption Analysis

### 2.1  Shifting the Question

Now we return to chains with **absorbing states** — states that, once entered, are never left. The chain will eventually be absorbed; that much is certain. But two practical questions remain open:

- **How many steps** does the journey through the transient states take?
- **Which absorbing state** does the chain end up in when there are multiple?

We work through the **Gambler's Ruin** — a small, concrete example that illustrates every idea.

### 2.2  The Gambler's Ruin: Setup

A gambler enters a casino with **\$2**. She plays a simple game each round:

- Win \$1 with probability $p = 0.4$
- Lose \$1 with probability $q = 0.6$

The game ends when she reaches **\$0** (broke) or **\$4** (goal — she walks away). Her wealth \{0, 1, 2, 3, 4\} is the state space. States \$0 and \$4 are **absorbing**; states \$1, \$2, \$3 are **transient**.

$$\$0 \xleftarrow{0.6} \$1 \underset{0.6}{\stackrel{0.4}{\rightleftharpoons}} \$2 \underset{0.6}{\stackrel{0.4}{\rightleftharpoons}} \$3 \xrightarrow{0.4} \$4$$

### 2.3  How Long Does the Game Last? — Building the Equations

Let $t_1$, $t_2$, $t_3$ be the expected total rounds until the game ends, starting from \$1, \$2, \$3 respectively.

We build the equation for each state by conditioning on the first round — the same logic we used for the printer. One round always passes first; then we add the expected remaining time from wherever we land.

**From \$1:**
- With prob 0.4 → move to \$2. One round passes, then $t_2$ more expected rounds.
- With prob 0.6 → move to \$0 (absorbed). Game over — exactly 1 round total.

$$t_1 = 0.4 \cdot (1 + t_2) + 0.6 \cdot (1) = 1 + 0.4\, t_2$$

**From \$2:**
- With prob 0.4 → move to \$3. One round passes, then $t_3$ more.
- With prob 0.6 → move to \$1. One round passes, then $t_1$ more.
- (No direct absorption from \$2 in one step — she can only reach \$0 or \$4 after at least two more rounds from here.)

$$t_2 = 0.4 \cdot (1 + t_3) + 0.6 \cdot (1 + t_1) = 1 + 0.4\, t_3 + 0.6\, t_1$$

**From \$3:**
- With prob 0.4 → move to \$4 (absorbed). Game over — exactly 1 round.
- With prob 0.6 → move to \$2. One round passes, then $t_2$ more.

$$t_3 = 0.4 \cdot (1) + 0.6 \cdot (1 + t_2) = 1 + 0.6\, t_2$$

### 2.4  Solving the System

We now have three equations in three unknowns. From the first and third equations:

$$t_1 = 1 + 0.4\, t_2 \qquad \text{and} \qquad t_3 = 1 + 0.6\, t_2$$

Substitute both into the equation for $t_2$:

$$t_2 = 1 + 0.4\,(1 + 0.6\, t_2) + 0.6\,(1 + 0.4\, t_2)$$
$$t_2 = 1 + 0.4 + 0.24\, t_2 + 0.6 + 0.24\, t_2$$
$$t_2 = 2 + 0.48\, t_2$$
$$0.52\, t_2 = 2 \implies \boxed{t_2 = \frac{2}{0.52} \approx 3.85 \text{ rounds}}$$

Then back-substituting:
$$t_1 = 1 + 0.4(3.85) \approx 2.54 \text{ rounds}, \qquad t_3 = 1 + 0.6(3.85) \approx 3.31 \text{ rounds}$$

**Interpretation:** Starting with \$2, the game lasts about 3–4 rounds on average. Starting at \$1 ends fastest because the gambler is just one loss away from \$0; starting at \$3 also ends relatively quickly because she is one win away from \$4.

### 2.5  The Fundamental Matrix — and Why It Agrees

The hand calculation works cleanly here because the chain is small. For larger chains, we would not want to solve a growing system by hand for each question. The **fundamental matrix** packages all of this into a single formula — and it gives *exactly the same answer*.

We extract the transitions **among transient states only** into the submatrix $Q$:

$$Q = \begin{pmatrix} 0 & 0.4 & 0 \\ 0.6 & 0 & 0.4 \\ 0 & 0.6 & 0 \end{pmatrix}$$

Rows and columns correspond to transient states \$1, \$2, \$3. Each entry $q_{ij}$ is the probability of stepping from transient state $i$ to transient state $j$ in one round. Notice that $Q$ captures *only* moves that stay within the transient states — the exits to \$0 and \$4 are handled separately in $R$.

The **fundamental matrix** is:

$$N = (I - Q)^{-1} = \begin{pmatrix} 1.4615 & 0.7692 & 0.3077 \\ 1.1538 & 1.9231 & 0.7692 \\ 0.6923 & 1.1538 & 1.4615 \end{pmatrix}$$

**What does each entry mean?** Entry $n_{ij}$ is the **expected number of times the chain visits transient state $j$ before being absorbed, starting from transient state $i$.**

Starting from \$2 (row 2), the gambler expects to visit:
- \$1 a total of 1.1538 times
- \$2 a total of 1.9231 times (she returns to \$2 multiple times during the game)
- \$3 a total of 0.7692 times

She bounces around among the three states repeatedly before the game finally ends. The row sum gives the total expected number of rounds:

$$t_2 = 1.1538 + 1.9231 + 0.7692 = \mathbf{3.8461} \text{ rounds}$$

This matches our hand calculation of $t_2 = 2/0.52 \approx 3.8462$ — **they are the same answer**, to within rounding. The full table:

| Starting State | Expected visits to \$1 | Expected visits to \$2 | Expected visits to \$3 | **Total rounds** |
|---|---|---|---|---|
| \$1 | 1.4615 | 0.7692 | 0.3077 | **2.5385** |
| \$2 | 1.1538 | 1.9231 | 0.7692 | **3.8462** |
| \$3 | 0.6923 | 1.1538 | 1.4615 | **3.3077** |

### 2.6  Why the Hand Calculation and the Fundamental Matrix Always Agree

This is worth understanding at a deeper level, because it reveals what the fundamental matrix is *doing*.

The hand calculation sets up the system:

$$t_i = 1 + \sum_{j \,\in\, \text{transient}} q_{ij}\, t_j$$

In matrix form, this is $\mathbf{t} = \mathbf{1} + Q\,\mathbf{t}$, which rearranges to:

$$(I - Q)\,\mathbf{t} = \mathbf{1} \implies \mathbf{t} = (I - Q)^{-1}\,\mathbf{1} = N\,\mathbf{1}$$

The hand calculation *is* the fundamental matrix — written out equation by equation. Solving the linear system by hand and inverting $(I - Q)$ are two ways of solving **the exact same equation**. The fundamental matrix is not a different method; it is the same method executed in one compact operation. For a 3-state chain, both are manageable. For a 30-state chain, only the matrix approach is practical.

> **A common source of confusion:** A student might wonder why the entries of $N$ — the expected *visit counts* — differ from the absorption times $t_i$. They are not the same thing. $n_{ij}$ counts expected visits to state $j$. The absorption time $t_i$ is the sum of *all* expected visits, across all transient states: $t_i = \sum_j n_{ij}$. Each visit to any transient state costs one round. Adding up all expected visits gives total expected rounds.

> **Mathematical Summary — Fundamental Matrix.**
> Collect transient-to-transient transition probabilities into $Q$. The fundamental matrix is:
> $$N = (I - Q)^{-1}$$
> Entry $n_{ij}$ = expected number of visits to transient state $j$ before absorption, starting from $i$.
>
> Mean time to absorption from each starting state:
> $$\mathbf{t} = N\,\mathbf{1} \quad \text{(sum each row of } N \text{)}$$
>
> This is equivalent to solving $\mathbf{t} = \mathbf{1} + Q\,\mathbf{t}$ — the same system the hand calculation builds equation by equation.

### 2.7  Which Absorbing State?

The game ends in either **\$0 (broke)** or **\$4 (goal)**. Starting with \$2, which outcome is more likely?

We collect the transient-to-absorbing transition probabilities into the submatrix $R$:

$$R = \begin{pmatrix} 0.6 & 0 \\ 0 & 0 \\ 0 & 0.4 \end{pmatrix}$$

Rows correspond to transient states \$1, \$2, \$3; columns to absorbing states \$0 and \$4. Entry $r_{ik}$ is the probability of stepping *directly* from transient state $i$ into absorbing state $k$ in one round. From \$1, the gambler goes broke (to \$0) with probability 0.6. From \$2, she cannot reach either boundary in one step, so the entire row is zero. From \$3, she reaches \$4 with probability 0.4.

The **absorption probability matrix** $B = N \cdot R$ captures the long-run fate:

$$B = \begin{pmatrix} 1.4615 & 0.7692 & 0.3077 \\ 1.1538 & 1.9231 & 0.7692 \\ 0.6923 & 1.1538 & 1.4615 \end{pmatrix} \begin{pmatrix} 0.6 & 0 \\ 0 & 0 \\ 0 & 0.4 \end{pmatrix} = \begin{pmatrix} 0.8769 & 0.1231 \\ 0.6923 & 0.3077 \\ 0.4154 & 0.5846 \end{pmatrix}$$

| Starting State | P(Broke, \$0) | P(Goal, \$4) | Row sum |
|---|---|---|---|
| \$1 | 0.8769 | 0.1231 | 1.0000 |
| \$2 | **0.6923** | **0.3077** | 1.0000 |
| \$3 | 0.4154 | 0.5846 | 1.0000 |

**Interpretation:** Starting with \$2, the gambler faces a **69% chance of going broke** and only a **31% chance of reaching her \$4 goal**. The unfavorable odds ($p = 0.4 < 0.5$) create a systematic downward drift that makes ruin much more likely than success, even from the midpoint. Starting from \$3, the situation reverses — she now has a 58% chance of reaching the goal.

**Why does $B = NR$ work?** The matrix $N$ accumulates all the expected visits to each transient state. The matrix $R$ records the probability of each transient state being the *last stop* before absorption into each absorbing state. Multiplying $N \cdot R$ weights every possible transient state by how often the chain passes through it and how often that state leads to each absorbing state — giving the overall probability of each final outcome.

Every row of $B$ sums to exactly 1 — the chain is guaranteed to eventually be absorbed into *some* state.

> **Mathematical Summary — Absorption Probabilities.**
> $$B = N \cdot R$$
> Entry $b_{ik}$ = probability of being absorbed into absorbing state $k$, starting from transient state $i$. Every row of $B$ sums to 1.

### 2.8  The Canonical Form: Putting It All Together

The submatrices $Q$ and $R$ come from writing the full transition matrix in **canonical form** — transient states grouped first, absorbing states last:

$$P = \begin{pmatrix} Q & R \\ 0 & I \end{pmatrix}$$

The bottom-left block of zeros says absorbing states never return to transient states. The bottom-right identity $I$ says absorbing states stay in themselves. The entire absorption analysis depends only on $Q$ and $R$:

1. Compute $N = (I - Q)^{-1}$ — one matrix inversion
2. Compute $\mathbf{t} = N\mathbf{1}$ — row sums of $N$ → mean absorption times
3. Compute $B = NR$ — one matrix product → absorption probabilities

---

## 3  Applied Example: Machine Reliability

### Setup

A production machine moves through **Good (G)**, **Degraded (D)**, and **Failed (F)**. Failed is absorbing — once it fails, it leaves service.

From maintenance records:
- Good stays Good with prob 0.9, degrades with prob 0.1, cannot fail directly
- Degraded recovers to Good with prob 0.2, stays Degraded with prob 0.5, fails with prob 0.3

$$Q = \begin{pmatrix} 0.9 & 0.1 \\ 0.2 & 0.5 \end{pmatrix} \qquad R = \begin{pmatrix} 0.0 \\ 0.3 \end{pmatrix}$$

### How Long Until Failure?

Let $t_G$ and $t_D$ = expected periods until failure from Good and Degraded.

Conditioning on the first step, as we have done throughout:

$$t_G = 1 + 0.9\, t_G + 0.1\, t_D$$
$$t_D = 1 + 0.2\, t_G + 0.5\, t_D$$

From the second: $0.5\, t_D = 1 + 0.2\, t_G \implies t_D = 2 + 0.4\, t_G$

Substituting into the first:
$$t_G = 1 + 0.9\, t_G + 0.1(2 + 0.4\, t_G) = 1.2 + 0.94\, t_G$$
$$0.06\, t_G = 1.2 \implies \boxed{t_G = 20 \text{ periods}}, \quad t_D = 2 + 0.4(20) = \boxed{10 \text{ periods}}$$

**Engineering interpretation:** A machine starting in Good condition has an expected service life of **20 periods**. One already Degraded has only **10 periods** of expected life remaining. Restoring a Degraded machine to Good — through maintenance — doubles its remaining life. This is the quantitative foundation for preventive maintenance scheduling.

The fundamental matrix $N = (I - Q)^{-1}$ gives additional detail:

$$N \approx \begin{pmatrix} 16.67 & 3.33 \\ 6.67 & 3.33 \end{pmatrix}$$

Starting from Good: the machine spends an expected **16.67 periods in Good condition** and **3.33 periods Degraded** before failure — 83% of its life in Good condition. Starting from Degraded: only 6.67 of the expected 10 remaining periods are in Good condition.

---

## 4  Summary

### Two Types of "How Long?" Questions

| Situation | Tool | What to do |
|---|---|---|
| Ergodic chain: first visit to state $j$ | MFPT equations | Condition on first step; solve linear system |
| Ergodic chain: return to same state $i$ | Mean recurrence time | $m_{ii} = 1/\pi_i$ |
| Absorbing chain: time until absorbed | Fundamental matrix | $t_i$ = row $i$ sum of $N = (I-Q)^{-1}$ |
| Absorbing chain: which absorbing state | Absorption probabilities | $b_{ik}$ = entry $(i,k)$ of $B = NR$ |

### Step-by-Step Procedure for Absorbing Chains

1. Identify transient and absorbing states
2. Write transition matrix in canonical form: group transient states first
3. Extract $Q$ (transient-to-transient) and $R$ (transient-to-absorbing)
4. Compute $N = (I - Q)^{-1}$
5. Mean absorption times: sum each row of $N$ → vector $\mathbf{t}$
6. Absorption probabilities: multiply $N \times R$ → matrix $B$

> **Colab Notebook:** See `ISYE371_DTMC_Session4_Colab.ipynb` for Python implementations — MFPT via the $Z$ matrix, full absorption analysis, the Gambler's Ruin, machine reliability scenario comparison, Monte Carlo verification, and practice problem starters.

> **Coming Next (Session 5):** Applications of Markov chains — queueing models, inventory management, and healthcare decision modeling.

---

## Practice Problems

**Problem 1.** For the 3D printer chain:

$$P = \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.3 & 0.5 & 0.2 \\ 0.2 & 0.3 & 0.5 \end{pmatrix}$$

(a) Set up and solve the MFPT equations for $m_{XO}$: starting from Down, how many jobs on average until the printer first returns to Optimal?  
(b) Compute the full MFPT matrix in the Colab notebook and interpret $m_{XD}$.  

**Problem 2.** A patient's monthly health state follows this chain: Well-Controlled (W), Moderate (M), and Failed (F), where F is absorbing.

$$Q = \begin{pmatrix} 0.80 & 0.15 \\ 0.30 & 0.50 \end{pmatrix}, \qquad R = \begin{pmatrix} 0.05 \\ 0.20 \end{pmatrix}$$

(a) Set up and solve the absorption time equations by hand for $t_W$ and $t_M$.  
(b) Compute $N = (I - Q)^{-1}$ in the Colab notebook and verify your hand-calculated answers.  
\(c) What does each entry of $N$ tell a care coordinator about patient trajectories?

**Problem 3.** Extend the Gambler's Ruin to **goal = \$5**, with $p = 0.4$ and starting wealth \$2.

(a) Write out $Q$ and $R$ for transient states \$1, \$2, \$3, \$4 and absorbing states \$0, \$5.  
(b) Compute $N$, $\mathbf{t}$, and $B$ using the Colab notebook.  
\(c) Compare the ruin probability starting at \$2 under goal = \$4 vs. goal = \$5. What does this tell a gambler about setting ambitious goals under unfavorable odds?

**Problem 4.** A hospital tracks daily patient status: Stable (A), Improving (B), Critical (C) as transient states, and Discharged (D) and Deceased (E) as absorbing states.

$$Q = \begin{pmatrix} 0.60 & 0.25 & 0.10 \\ 0.10 & 0.65 & 0.05 \\ 0.20 & 0.15 & 0.55 \end{pmatrix}, \qquad R = \begin{pmatrix} 0.05 & 0.00 \\ 0.20 & 0.00 \\ 0.05 & 0.05 \end{pmatrix}$$

(a) Compute $N$, $\mathbf{t}$, and $B$ using the Colab notebook.  
(b) Starting from Critical: what is the expected hospital stay length, and what is the probability of being discharged vs. deceased?  
\(c) A new treatment changes $p_{CB}$ from 0.15 to 0.30 (with $p_{CA}$ decreasing from 0.20 to 0.05). Recompute the expected stay length from Critical and quantify the improvement.

*Verify all numerical answers using the Colab notebook.*

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- First passage times and absorbing states: Hillier & Lieberman, §28.6 (First Passage Times) and §28.7 (Absorbing States); Taha, Ch. 16 (Markov Chains).

**Specific results, examples and tools.**

- Matrix computations in the notebook use NumPy (Harris et al., 2020).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
