# ISYE 371: Probabilistic Operations Research
## Session 3: State Classification & Steady-State Probability

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Quick Recap from Session 2

Last session, we computed $n$-step transition probabilities using $P^{(n)} = P^n$ and noticed something remarkable: as $n$ gets large, the rows of $P^n$ start to look identical.

For the 3D printer (states: Optimal, Degraded, Down), we saw:

$$
P^{50} \approx
\begin{pmatrix}
0.463 & 0.317 & 0.220 \\
0.463 & 0.317 & 0.220 \\
0.463 & 0.317 & 0.220
\end{pmatrix}
$$

**The printer "forgets" where it started.** No matter what condition it was in initially, the long-run probabilities are the same.

But for the employee career model (with an absorbing "Departed" state), every row eventually converged to $(0,\ 0,\ 0,\ 1)$ — everyone departs eventually.

**Today's agenda:**
1. *Why* does this happen for some chains but not others? → **State classification**
2. *How* do we compute that long-run distribution efficiently? → **Steady-state equations**
3. *What* can we do with it? → **Decision-making applications**

---

## 1  Can States "Reach" Each Other?

Before talking about long-run behavior, we need a way to describe the *structure* of a chain — specifically, which states can reach which other states.

### 1.1  Accessibility

> **State $j$ is accessible from state $i$** (written $i \to j$) if there is some sequence of transitions — in one or more steps — that can take the chain from $i$ to $j$ with positive probability.

**Think of it like a road network.** State $j$ is accessible from $i$ if there is a path connecting them. You don't have to get there in one step — you can pass through intermediate states.

**Quick check:** Is Down accessible from Optimal in the 3D printer?

$$
P =
\begin{pmatrix}
0.7 & 0.2 & 0.1 \\
0.3 & 0.5 & 0.2 \\
0.2 & 0.3 & 0.5
\end{pmatrix}
\quad S = \{\text{Optimal (O), Degraded (D), Down (X)}\}
$$

Yes — directly, since $p_{OX} = 0.1 > 0$. But even if $p_{OX}$ were 0, we could go $O \to D \to X$ in two steps.

### 1.2  Communication

> **States $i$ and $j$ communicate** (written $i \leftrightarrow j$) if $i \to j$ **and** $j \to i$. A two-way connection.

States that communicate form **communicating classes** — groups where everyone can reach everyone else within the group.

### 1.3  Examples

**3D Printer** — $S = \{O, D, X\}$

Every entry of $P$ is positive → can get from any state to any other in one step. All three states communicate. **One communicating class:** $\{O, D, X\}$.

**Employee Career Model** — $S = \{J, S, M, X\}$ (Junior, Senior, Manager, Departed)

$$
P =
\begin{pmatrix}
0.50 & 0.30 & 0.00 & 0.20 \\
0.00 & 0.60 & 0.15 & 0.25 \\
0.00 & 0.05 & 0.70 & 0.25 \\
0.00 & 0.00 & 0.00 & 1.00
\end{pmatrix}
$$

Let's check each pair carefully:

- $J \to S$? Yes ($p_{JS} = 0.30$). $S \to J$? No — no path back to Junior from Senior (neither directly nor through any intermediate).
- $S \to M$? Yes ($p_{SM} = 0.15$). $M \to S$? Yes! Managers can be demoted ($p_{MS} = 0.05$). So $S \leftrightarrow M$ — they communicate.
- $J \to X$? Yes ($p_{JX} = 0.20$). $X \to J$? No — once departed, no return. So $J$ and $X$ do not communicate.

**Communicating classes:** $\{J\}$, $\{S, M\}$, $\{X\}$.

> Note: $S$ and $M$ form one class because demotion ($M \to S$) is possible. Junior is its own class because there is no return path from Senior to Junior.

---

## 2  Recurrent and Transient States

The most important question about any communicating class: **if the chain enters it, will it ever leave?**

### 2.1  The Intuition

Imagine tracking a manufacturing cell over many months:

- **Recurrent state:** The 3D printer keeps cycling — Optimal → Degraded → Optimal → Down → Optimal → … It always comes back. States the system *visits over and over*.
- **Transient state:** Once an employee leaves Junior, they never return. Junior is a state the system passes through and then *leaves for good*.

> **Recurrent state:** Starting from state $i$, the chain returns to $i$ with probability 1 — and therefore visits $i$ infinitely often over time.
>
> **Transient state:** Starting from state $i$, there is a positive probability of *never* returning. Eventually the chain drifts away permanently.

### 2.2  The Drain Analogy

Think of probability as water flowing through the system:

- A **recurrent class** is a **closed basin** — water that flows in stays in and keeps circulating.
- A **transient state** is a **funnel** — water passes through and drains out. It doesn't accumulate in the long run.

### 2.3  Absorbing States

The simplest recurrent state is an **absorbing state**: $p_{ii} = 1$. Once you enter, you never leave.

> **Absorbing state:** $p_{ii} = 1$. The chain is permanently "stuck" there.

The Departed state in the employee model is absorbing — once an employee leaves the company, they don't come back (in this model).

### 2.4  Applying This to Our Examples

**3D Printer:** One class, all states recurrent. The printer keeps running and cycling — it always returns to any given state eventually.

**Employee Career Model:**
- $\{X\}$ (Departed): $p_{XX} = 1$ — absorbing, hence **recurrent**.
- $\{S, M\}$ (Senior/Manager): These two states communicate with each other (including demotion $M \to S$), but can they stay in this class forever? No — both Senior ($p_{SX} = 0.25$) and Manager ($p_{MX} = 0.25$) have a positive probability of departing. Once in $X$, they cannot return to $\{S, M\}$. So this class is **transient**.
- $\{J\}$ (Junior): Similarly, Junior can reach Departed ($p_{JX} = 0.20$) but cannot return. **Transient**.

> **Useful rule (finite chains):** Every communicating class is *either* entirely recurrent or entirely transient. At least one recurrent class must exist.

---

## 3  Two Conditions for "Nice" Long-Run Behavior

We want to know when the chain converges to a unique steady state — the same distribution regardless of where we started. Two conditions are needed.

### 3.1  Condition 1 — Irreducibility

> A chain is **irreducible** if there is only **one communicating class**: every state can reach every other state.

- **3D Printer:** ✅ Irreducible — one class, all states communicate.
- **Employee Career:** ❌ Not irreducible — multiple classes ($\{J\}$, $\{S,M\}$, $\{X\}$); cannot return from Departed.

**Why it matters:** If a chain is not irreducible, different starting states might lead to completely different long-run behaviors — there's no single universal answer for "where does the chain end up?"

### 3.2  Condition 2 — Aperiodicity

Even in an irreducible chain, there's a subtle issue: **cycles**.

**Example:** A machine alternates strictly between two states — Heating ($H$) and Cooling ($C$), with $p_{HC} = p_{CH} = 1$.

The chain oscillates: $H, C, H, C, H, C, \ldots$ If you start in $H$, you're always in $H$ at even steps and $C$ at odd steps — forever. The rows of $P^n$ flip back and forth and never settle. This chain has **period 2**.

> **Period of state $i$:** The GCD of all possible numbers of steps to return to $i$.
> - $d(i) = 1$: **aperiodic** — can return in irregular intervals; no locking into a fixed cycle.
> - $d(i) > 1$: **periodic** — can only return in multiples of $d$.

**Easy sufficient condition:** Any state with $p_{ii} > 0$ (a self-loop) has $d(i) = 1$ — automatically aperiodic. The 3D printer has self-loops on all states ($p_{OO} = 0.7$, $p_{DD} = 0.5$, $p_{XX} = 0.5$) → aperiodic.

**Why it matters:** A periodic chain oscillates instead of converging. In practice, real-world randomness almost always ensures $d = 1$, so this is rarely an issue in engineering models.

### 3.3  The Ergodic Chain

> A chain that is both **irreducible** and **aperiodic** is called **ergodic**.

> **Theorem (Long-Run Convergence).** For an ergodic Markov chain, there exists a **unique** probability vector $\pi = (\pi_1, \ldots, \pi_m)$ such that:
> $$\lim_{n \to \infty} p_{ij}^{(n)} = \pi_j \quad \text{for all states } i \text{ and } j$$
>
> No matter where the chain starts, it eventually settles into the distribution $\pi$.

This $\pi$ is the **steady-state distribution** (also called: stationary or equilibrium distribution).

| Condition | Plain meaning | What fails without it |
|---|---|---|
| Irreducible | All states talk to each other | Long-run behavior depends on starting state |
| Aperiodic | No strict cycling | $P^n$ oscillates instead of converging |

---

## 4  Computing the Steady-State Distribution

Now the practical payoff: how do we find $\pi$ without computing $P^{1000}$?

### 4.1  The Balance Equation

The steady-state distribution satisfies:

$$\pi P = \pi$$

Written out for each state $j$:

$$\pi_j = \sum_{i \in S} \pi_i \, p_{ij}$$

**What does this say?** The long-run probability of being in state $j$ equals the weighted sum of transitioning *into* $j$ from all other states — weighted by how often the chain is in each state. **Flow in = Flow out.** The system is in equilibrium.

Together with normalization:

$$\sum_{j \in S} \pi_j = 1$$

### 4.2  The Solving Algorithm

The balance equations are slightly redundant: one equation is always implied by the others. So:

1. Write the $|S|$ balance equations.
2. Rearrange each: move all terms to one side.
3. **Drop any one equation** (it's redundant — which one you drop doesn't matter).
4. **Replace it** with the normalization equation $\sum_j \pi_j = 1$.
5. Solve the resulting $|S| \times |S|$ linear system.

### 4.3  Worked Example: 3D Printer

$$
P =
\begin{pmatrix}
0.7 & 0.2 & 0.1 \\
0.3 & 0.5 & 0.2 \\
0.2 & 0.3 & 0.5
\end{pmatrix}
\quad S = \{O, D, X\}
$$

**Step 1 — Balance equations** (one per column of $P$):

$$\pi_O = 0.7\pi_O + 0.3\pi_D + 0.2\pi_X \tag{1}$$
$$\pi_D = 0.2\pi_O + 0.5\pi_D + 0.3\pi_X \tag{2}$$
$$\pi_X = 0.1\pi_O + 0.2\pi_D + 0.5\pi_X \tag{3}$$

**Step 2 — Rearrange** (move all terms left):

$(1)$: $0.3\pi_O - 0.3\pi_D - 0.2\pi_X = 0$  
$(2)$: $-0.2\pi_O + 0.5\pi_D - 0.3\pi_X = 0$  
$(3)$: *Drop — it is redundant.*

**Step 3 — Add normalization:**

$$\pi_O + \pi_D + \pi_X = 1 \tag{4}$$

**Step 4 — Solve the 3×3 system:**

$$
\begin{cases}
0.3\pi_O - 0.3\pi_D - 0.2\pi_X = 0 \\
-0.2\pi_O + 0.5\pi_D - 0.3\pi_X = 0 \\
\pi_O + \pi_D + \pi_X = 1
\end{cases}
$$

From equation (1): $\pi_O = \pi_D + \frac{2}{3}\pi_X$. Substituting into (2) and (4) and solving:

$$\boxed{\pi_O \approx 0.463, \quad \pi_D \approx 0.317, \quad \pi_X \approx 0.220}$$

**Verify:** $0.463 + 0.317 + 0.220 = 1.000$ ✓

This matches the $P^{50}$ result from Session 2 — but now we got it by solving three equations rather than 50 matrix multiplications.

### 4.4  Worked Example: Midwest Weather Model

States: Sunny (S), Cloudy (C), Rainy (R).

$$
P =
\begin{pmatrix}
0.6 & 0.3 & 0.1 \\
0.2 & 0.5 & 0.3 \\
0.1 & 0.4 & 0.5
\end{pmatrix}
$$

**Ergodic?** All entries positive → irreducible ✅. $p_{SS} = 0.6 > 0$ (self-loop) → aperiodic ✅.

**Balance equations** (rearranged; equation for R dropped):

$$0.4\pi_S - 0.2\pi_C - 0.1\pi_R = 0$$
$$-0.3\pi_S + 0.5\pi_C - 0.4\pi_R = 0 \quad \leftarrow \text{drop this}$$
$$\pi_S + \pi_C + \pi_R = 1$$

Solving:

$$\boxed{\pi_S \approx 0.341, \quad \pi_C \approx 0.386, \quad \pi_R \approx 0.273}$$

**Interpretation:** Regardless of today's weather, in the long run expect sunny days 34% of the time, cloudy 39%, and rainy 27%.

---

## 5  What Can We Do with $\pi$?

### 5.1  Long-Run Time Fractions

> $\pi_j$ = the **long-run fraction of time** the chain spends in state $j$.

This is the Markov chain analog of the Law of Large Numbers: run the system long enough and the fraction of steps in state $j$ converges to $\pi_j$, regardless of the starting state.

### 5.2  Long-Run Average Cost

If operating in state $j$ costs $c(j)$ per period, the long-run average cost is:

$$\bar{c} = \sum_{j \in S} \pi_j \cdot c(j)$$

**3D Printer:** Suppose the print farm's costs per job are $c(O) = \$5$ (materials only), $c(D) = \$8$ (rework + slower speed), $c(X) = \$20$ (failed print + repair).

$$\bar{c} = 0.463(5) + 0.317(8) + 0.220(20) = 2.315 + 2.536 + 4.40 = \$9.25 \text{ per job}$$

**Engineering decision:** A preventive maintenance contract costs an extra $\$1.50$/job but changes the transition matrix so that $\pi_O$ rises and $\pi_X$ falls, giving a new machine cost of $\$7.50$/job. Total cost: $7.50 + 1.50 = \$9.00 < \$9.25$ — marginally worth it.

### 5.3  Mean Return Time — A Bonus Result

> For an ergodic chain, the **expected number of steps to return** to state $j$, starting from $j$, is:
> $$m_j = \frac{1}{\pi_j}$$

**Intuition:** If the chain spends 46.3% of its time in Optimal, on average it returns to Optimal every $1/0.463 \approx 2.16$ jobs.

**3D Printer:**

| State | $\pi_j$ | Mean return time $m_j$ |
|---|---|---|
| Optimal | 0.463 | 2.16 jobs |
| Degraded | 0.317 | 3.15 jobs |
| Down | 0.220 | 4.55 jobs |

**Weather:**

| State | $\pi_j$ | Mean return time $m_j$ |
|---|---|---|
| Sunny | 0.341 | 2.93 days |
| Cloudy | 0.386 | 2.59 days |
| Rainy | 0.273 | 3.66 days |

On average, about 3.7 days between rainy days — useful for stormwater infrastructure planning.

---

## 6  What If the Chain Is Not Ergodic? (Brief Overview)

Two common situations where the convergence theorem doesn't directly apply:

**Has absorbing states (e.g., employee model):** The chain gets absorbed into the recurrent class. No universal steady state across all states. The interesting question shifts to: *What is the probability of being absorbed?* and *How long until absorption?* *(Session 5.)*

**Periodic:** The chain is irreducible but cycles with $d > 1$. The rows of $P^n$ oscillate and don't converge pointwise. However, $\pi$ still exists as the long-run time average. In practice, real-world randomness almost always ensures $d = 1$ — so this is rarely encountered in engineering.

**Rule of thumb:** Always check irreducibility and aperiodicity before applying the steady-state equations. In most models you'll build, both hold.

---

## 7  Summary

| Concept | What it means | How to check |
|---|---|---|
| $i \to j$ (accessible) | Can reach $j$ from $i$ in some steps | $p_{ij}^{(n)} > 0$ for some $n$ |
| $i \leftrightarrow j$ (communicate) | Two-way reachability | Both $i \to j$ and $j \to i$ |
| Recurrent state | Chain always returns | Closed communicating class |
| Transient state | Chain eventually leaves forever | Class can escape to another |
| Absorbing state | Never leaves ($p_{ii} = 1$) | Diagonal entry equals 1 |
| Irreducible | One communicating class | All states reachable from all |
| Aperiodic | No strict cycling | Self-loop $p_{ii} > 0$ is sufficient |
| **Ergodic** | Irreducible + Aperiodic | **Unique $\pi$ exists; $P^n \to \mathbf{1}\pi$** |
| Steady-state $\pi$ | $\pi P = \pi$, $\sum \pi_j = 1$ | Solve the linear system |
| Long-run cost | $\bar{c} = \sum_j \pi_j c(j)$ | Dot product of $\pi$ and cost vector |
| Mean return time | $m_j = 1/\pi_j$ | Invert the steady-state probabilities |

> **Colab Notebook:** See `ISYE371_DTMC_Session3_Colab.ipynb` for Python implementations — three methods to compute $\pi$, convergence visualization, policy comparison, and practice problem starters.

> **Coming Next (Session 4):** First passage times and absorption probabilities — when the chain has transient states, how long until it gets absorbed, and where does it end up?

---

## Practice Problems

**Problem 1.** Consider two chains:

$$
P_1 =
\begin{pmatrix}
0.5 & 0.5 & 0 \\
0.4 & 0.6 & 0 \\
0.1 & 0.2 & 0.7
\end{pmatrix}
\qquad
P_2 =
\begin{pmatrix}
0 & 1 & 0 \\
0 & 0 & 1 \\
1 & 0 & 0
\end{pmatrix}
$$

For each: (a) identify all communicating classes, (b) classify each state as recurrent or transient, (c) is the chain ergodic? Explain.

**Problem 2.** A new preventive maintenance contract for the 3D printer changes the transition matrix to:

$$
P' =
\begin{pmatrix}
0.85 & 0.10 & 0.05 \\
0.40 & 0.45 & 0.15 \\
0.30 & 0.30 & 0.40
\end{pmatrix}
$$

(a) Solve for the new steady-state distribution $\pi'$.  
(b) Using $c(O)=\$5$, $c(D)=\$8$, $c(X)=\$20$, compute the new long-run cost per job.  
(c) The contract costs an additional $\$1.50$/job. Is it worth adopting?

**Problem 3.** A ride-share driver's demand follows a 3-state chain — Surge (Su), Normal (N), Quiet (Q):

$$
P =
\begin{pmatrix}
0.5 & 0.3 & 0.2 \\
0.2 & 0.5 & 0.3 \\
0.1 & 0.4 & 0.5
\end{pmatrix}
$$

(a) Find the steady-state distribution by hand.  
(b) If the driver earns \$25/trip in Surge, \$15 in Normal, \$8 in Quiet, what is the long-run average earnings per trip?  
(c) On average, how many trips between consecutive Surge periods?

*Verify all answers using the Colab notebook.*

---

**Problem 4 (Optional).** A hospital tracks daily patient status: Stable (A), Improving (B), Critical (C), Discharged (D).

$$
P =
\begin{pmatrix}
0.60 & 0.25 & 0.10 & 0.05 \\
0.10 & 0.65 & 0.05 & 0.20 \\
0.20 & 0.15 & 0.55 & 0.10 \\
0.00 & 0.00 & 0.00 & 1.00
\end{pmatrix}
$$

(a) Classify all states as recurrent or transient. Does a unique steady-state distribution exist? Explain.  
(b) What does the long-run behavior of this chain look like? What happens to every row of $P^n$ as $n \to \infty$, and what does that tell us about patients?

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Classification of states and steady-state probabilities: Hillier & Lieberman, §28.4 (Classification of States of a Markov Chain) and §28.5 (Long-Run Properties of Markov Chains); Taha, Ch. 16 (Markov Chains).

**Specific results, examples and tools.**

- Matrix computations in the notebook use NumPy (Harris et al., 2020).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
