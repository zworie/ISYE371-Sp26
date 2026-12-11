# ISYE 371: Probabilistic Operations Research
## Session 2: Multi-Step Transition Probabilities & a Glimpse of the Long Run

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Quick Recap from Session 1

We established three building blocks for a DTMC:

| Piece | Symbol | What It Captures |
|---|---|---|
| State space | $S$ | All possible system states |
| One-step transition matrix | $P$ | $p_{ij}$ = probability of moving from state $i$ to $j$ in *one* step |
| Initial distribution | $\pi_0$ | Where the chain starts |

**Today's question:** What if we want to know where the system is *two* steps from now? Or *ten*? Or *a hundred*?

---

## 1  Two-Step Probabilities: The 3D Printer Revisited

### The Scenario

Recall the 3D print farm from Session 1. After every print job, Printer #3 is classified as **Optimal (O)**, **Degraded (D)**, or **Down (X)**. From the maintenance logs, the one-step transition matrix is:

$$
P = \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.3 & 0.5 & 0.2 \\ 0.2 & 0.3 & 0.5 \end{pmatrix}
$$

where the rows/columns are ordered (O, D, X).

The printer just finished a job in **Optimal** condition. **What is the probability it will be Down two jobs from now?**

### Thinking It Through

We can't jump directly from now to two steps ahead — the chain doesn't give us a "two-step shortcut" by default. But we *can* break the journey into two one-step pieces.

To go from Optimal to Down in two steps, the printer must pass through *some* intermediate state $k$ after the first job. That intermediate state could be anything in $S$:

$$
\text{Optimal} \xrightarrow{\text{job 1}} k \xrightarrow{\text{job 2}} \text{Down}
$$

where $k \in \{O, D, X\}$.

### The Calculation

By the **law of total probability**, we condition on the intermediate state:

$$
P(X_2 = X \mid X_0 = O) = \sum_{k \in S} P(X_1 = k \mid X_0 = O) \cdot P(X_2 = X \mid X_1 = k)
$$

Working it out path by path:

| Path | Step 1: $O \to k$ | Step 2: $k \to X$ | Product |
|---|---|---|---|
| $O \to O \to X$ | 0.7 | 0.1 | 0.070 |
| $O \to D \to X$ | 0.2 | 0.2 | 0.040 |
| $O \to X \to X$ | 0.1 | 0.5 | 0.050 |
| | | **Total** | **0.160** |

So: even though only 10% of the time the printer goes directly from Optimal to Down in one job, the two-step probability rises to 16% because there are *multiple paths* through intermediate states.

### Why This Works

The key insight is **conditioning on the first step**. The Markov property guarantees that once we know the intermediate state $k$, the second step depends *only* on $k$ — not on the original state Optimal. This is exactly what lets us multiply the one-step probabilities.

> **Two-Step Transition Probability.**
> $p_{ij}^{(2)} = P(X_2 = j \mid X_0 = i) = \displaystyle\sum_{k \in S} p_{ik} \cdot p_{kj}$

If this formula looks familiar — it should. It's a **dot product**. Specifically, $p_{ij}^{(2)}$ is the dot product of row $i$ of $P$ with column $j$ of $P$.

---

## 2  The Matrix Connection

### From Dot Products to Matrix Multiplication

Let's compute *all* two-step probabilities, not just $p_{OX}^{(2)}$.

For each pair $(i, j)$, we take row $i$ dotted with column $j$. That's exactly the definition of **matrix multiplication**:

$$
P^{(2)} = P \times P = P^2
$$

Let's verify with our 3D printer:

$$
P^2 = \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.3 & 0.5 & 0.2 \\ 0.2 & 0.3 & 0.5 \end{pmatrix} \times \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.3 & 0.5 & 0.2 \\ 0.2 & 0.3 & 0.5 \end{pmatrix}
$$

Computing row by row:

**Row 1** (starting from Optimal):

- $p_{OO}^{(2)} = (0.7)(0.7) + (0.2)(0.3) + (0.1)(0.2) = 0.49 + 0.06 + 0.02 = 0.57$
- $p_{OD}^{(2)} = (0.7)(0.2) + (0.2)(0.5) + (0.1)(0.3) = 0.14 + 0.10 + 0.03 = 0.27$
- $p_{OX}^{(2)} = (0.7)(0.1) + (0.2)(0.2) + (0.1)(0.5) = 0.07 + 0.04 + 0.05 = 0.16$ ✓ matches!

**Full result:**

$$
P^2 = \begin{pmatrix} 0.570 & 0.270 & 0.160 \\ 0.400 & 0.370 & 0.230 \\ 0.330 & 0.340 & 0.330 \end{pmatrix}
$$

**Check:** Every row still sums to 1. This isn't a coincidence — the product of row-stochastic matrices is always row-stochastic.

### Reading the Matrix

$P^2$ answers *every* "where will the printer be in 2 jobs?" question simultaneously:

- Starting Optimal: 57% chance of Optimal, 27% Degraded, 16% Down
- Starting Degraded: 40% Optimal, 37% Degraded, 23% Down
- Starting Down: 33% Optimal, 34% Degraded, 33% Down

Notice something: after just two steps, the *starting state matters less*. The rows of $P^2$ are more similar to each other than the rows of $P$. We'll come back to this.

---

## 3  The General Case: $n$-Step Transition Probabilities

### Extending the Idea

The same conditioning argument works for any number of steps. To go from state $i$ to state $j$ in $n$ steps, we can break the journey at *any* intermediate point $m$ (where $0 < m < n$):

$$
p_{ij}^{(n)} = \sum_{k \in S} p_{ik}^{(m)} \cdot p_{kj}^{(n-m)}
$$

This is the **Chapman-Kolmogorov equation**.

> **Chapman-Kolmogorov Equation.**
> For any $0 < m < n$:
> $$P^{(n)} = P^{(m)} \cdot P^{(n-m)}$$
> or equivalently: $p_{ij}^{(n)} = \displaystyle\sum_{k \in S} p_{ik}^{(m)} \cdot p_{kj}^{(n-m)}$

**Special case:** Setting $m = 1$ and applying repeatedly:

$$
P^{(n)} = P^{(1)} \cdot P^{(n-1)} = P \cdot P^{(n-1)} = \underbrace{P \cdot P \cdot \ldots \cdot P}_{n \text{ times}} = P^n
$$

This is beautiful: **to find the $n$-step transition probabilities, just raise $P$ to the $n$-th power.**

### Why Chapman-Kolmogorov is More Than Just "$P^n$"

You might wonder: if the answer is always $P^n$, why bother with the general equation? Two reasons:

1. **Computational efficiency.** To compute $P^{100}$, you don't need 99 multiplications. By Chapman-Kolmogorov: $P^{100} = P^{50} \cdot P^{50}$, so compute $P^{50}$ first, then square it. Similarly, $P^{50} = P^{25} \cdot P^{25}$. This is called **repeated squaring** and it's how computers actually do it.

2. **Conceptual power.** The equation lets you break a long journey at *any* intermediate time and reason about the chain's behavior in stages. This flexibility is critical for proofs and more advanced analysis.

---

## 4  Computing $P^n$ in Practice

### By Hand? No Thanks.

For a $3 \times 3$ matrix, computing $P^2$ by hand is manageable (we just did it). $P^3$? Tedious. $P^{10}$? Forget about it.

This is a job for a computer. See the accompanying **Google Colab notebook** where we:

- Compute $P^n$ for any $n$ with one line of NumPy code
- Verify our hand calculations
- Visualize how transition probabilities evolve as $n$ grows
- Experiment with different starting matrices

**Key Python idea** (preview):

```python
import numpy as np
P = np.array([[0.7, 0.2, 0.1],
              [0.3, 0.5, 0.2],
              [0.2, 0.3, 0.5]])
P_n = np.linalg.matrix_power(P, n)
```

That's it. One function call. The math is deep; the code is simple.

---

## 5  What Happens When $n$ Gets Big?

This is the most important question of today's session. We'll explore it through four examples — three with convergence to a balanced equilibrium, and one where the behavior is fundamentally different.

### Example 1: 3D Printer Long-Run Behavior

Let's compute $P^n$ for increasing values of $n$ and watch what happens:

$$
P^5 \approx \begin{pmatrix} 0.474 & 0.313 & 0.213 \\ 0.458 & 0.319 & 0.222 \\ 0.449 & 0.322 & 0.229 \end{pmatrix}
$$

$$
P^{10} \approx \begin{pmatrix} 0.4636 & 0.3170 & 0.2194 \\ 0.4633 & 0.3171 & 0.2196 \\ 0.4631 & 0.3172 & 0.2197 \end{pmatrix}
$$

$$
P^{20} \approx \begin{pmatrix} 0.4634 & 0.3171 & 0.2195 \\ 0.4634 & 0.3171 & 0.2195 \\ 0.4634 & 0.3171 & 0.2195 \end{pmatrix}
$$

The rows are **converging to the same vector**: approximately $(0.463, 0.317, 0.220)$.

### Example 2: Chronic Disease Progression

Recall the diabetes patient model from Session 1 with states Well-Controlled (W), Moderate (M), Severe (S), Hospitalized (H):

$$
P = \begin{pmatrix} 0.80 & 0.15 & 0.04 & 0.01 \\ 0.30 & 0.45 & 0.20 & 0.05 \\ 0.05 & 0.25 & 0.50 & 0.20 \\ 0.01 & 0.04 & 0.25 & 0.70 \end{pmatrix}
$$

Computing $P^{50}$:

$$
P^{50} \approx \begin{pmatrix} 0.384 & 0.215 & 0.211 & 0.190 \\ 0.384 & 0.215 & 0.211 & 0.190 \\ 0.384 & 0.215 & 0.211 & 0.190 \\ 0.384 & 0.215 & 0.211 & 0.190 \end{pmatrix}
$$

Same phenomenon: identical rows. **No matter what health state the patient starts in, after enough months the long-run probabilities are the same.**

### Example 3: Ride-Share Driver

From Session 1, the ride-share driver in Chicago transitions between **Surge (S)**, **Normal (N)**, and **Quiet (Q)** zones after each trip. Suppose from her trip logs:

$$
P = \begin{pmatrix} 0.5 & 0.4 & 0.1 \\ 0.2 & 0.5 & 0.3 \\ 0.1 & 0.3 & 0.6 \end{pmatrix}
$$

After many trips ($P^{30}$):

$$
P^{30} \approx \begin{pmatrix} 0.234 & 0.404 & 0.362 \\ 0.234 & 0.404 & 0.362 \\ 0.234 & 0.404 & 0.362 \end{pmatrix}
$$

Long-run zone distribution: about 23.4% Surge, 40.4% Normal, 36.2% Quiet — regardless of where the driver starts her shift. A driver could use this to estimate long-run earnings: if Surge pays \$25/trip, Normal \$15/trip, and Quiet \$8/trip, the long-run average is approximately $0.234(25) + 0.404(15) + 0.362(8) = \$14.81$ per trip.

### The Pattern (So Far)

In all three examples, the same thing happens:

1. **The rows of $P^n$ become increasingly similar** as $n$ grows
2. **They converge to a common row vector** $\pi = (\pi_1, \pi_2, \ldots, \pi_m)$
3. **The starting state stops mattering** — the chain "forgets" where it began

This vector $\pi$ is called the **steady-state distribution** (or stationary distribution, or equilibrium distribution).

> **Steady-State Distribution (Preview).**
> A probability vector $\pi$ such that:
> $$\pi = \pi P \quad \text{and} \quad \sum_j \pi_j = 1$$
> Meaning: if the chain's state distribution is $\pi$ at some time, it stays $\pi$ forever. The system has reached equilibrium.

### What the Steady State Tells Us

For the 3D printer, $\pi \approx (0.463, 0.317, 0.220)$ means:

- **In the long run, the printer is in Optimal condition about 46.3% of jobs** — regardless of its initial condition
- The print farm manager can plan: expect the printer to need major repair (Down state) about 22.0% of the time
- If a job costs \$5 in materials when Optimal, \$8 when Degraded (rework, slower speed), and \$20 when Down (failed print + repair), the long-run average cost per job is approximately: $0.463(5) + 0.317(8) + 0.220(20) = \$9.25$

### Example 4: Employee Career Trajectory — A Different Long-Run Story

Now consider the employee career model from Session 1 with states Junior (J), Senior (S), Manager (M), Departed (X):

$$
P = \begin{pmatrix} 0.50 & 0.30 & 0.00 & 0.20 \\ 0.00 & 0.60 & 0.15 & 0.25 \\ 0.00 & 0.05 & 0.70 & 0.25 \\ 0.00 & 0.00 & 0.00 & 1.00 \end{pmatrix}
$$

Let's see what happens as $n$ grows:

$$
P^{10} \approx \begin{pmatrix} 0.001 & 0.024 & 0.043 & 0.933 \\ 0.000 & 0.016 & 0.040 & 0.944 \\ 0.000 & 0.013 & 0.043 & 0.944 \\ 0.000 & 0.000 & 0.000 & 1.000 \end{pmatrix}
$$

$$
P^{30} \approx \begin{pmatrix} 0.000 & 0.000 & 0.001 & 0.999 \\ 0.000 & 0.000 & 0.001 & 0.999 \\ 0.000 & 0.000 & 0.001 & 0.999 \\ 0.000 & 0.000 & 0.000 & 1.000 \end{pmatrix}
$$

$$
P^{50} \approx \begin{pmatrix} 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 \end{pmatrix}
$$

**This is fundamentally different.** The rows still converge to the same vector, but that vector is $(0, 0, 0, 1)$ — every employee eventually ends up in the absorbing state **Departed**. The chain doesn't settle into a balanced mix of states; it gets *absorbed*.

**Why?** Departed has $p_{XX} = 1$ — once entered, the chain stays there forever. Since every other state has a nonzero probability of eventually reaching Departed (directly or through intermediate states), the chain is guaranteed to be absorbed in the long run. The "steady state" here is not a distribution over all states — it's **certainty** of being in the absorbing state.

**HR interpretation:** Given enough time, every employee will eventually leave the company. The interesting questions are not *whether* they leave, but *how long* it takes and *which path they follow*. After 10 years, roughly 93–94% of employees have departed depending on starting role. These are questions about **absorption times** and **absorption probabilities** — topics we'll cover in a later session.

### Summary of Long-Run Behaviors

| Chain Type | Long-Run Behavior | Example |
|---|---|---|
| No absorbing states, all states communicate | Rows of $P^n$ converge to $\pi > 0$ | 3D printer, diabetes, ride-share |
| Has absorbing state(s), all other states can reach it | Rows of $P^n$ converge to $(0, \ldots, 0, 1, \ldots)$ concentrated on absorbing states | Employee career |

Both types "converge," but the interpretation is completely different. In the first, the system reaches a *dynamic equilibrium* — it keeps moving but with stable long-run frequencies. In the second, the system eventually *stops moving*.

### Questions to Think About (For Next Session)

- Does the steady-state $\pi$ *always* exist?
- Does it always converge *regardless of starting state*?
- How do we compute $\pi$ *without* raising $P$ to a huge power?
- What conditions on the chain guarantee convergence?

These are the questions we'll answer in **Session 3** when we formally study steady-state behavior and solve $\pi P = \pi$ directly.

---

## Summary

| Concept | Key Idea |
|---|---|
| Two-step probability $p_{ij}^{(2)}$ | Condition on the intermediate state; sum over all paths |
| Matrix form | $P^{(2)} = P^2$ — matrix multiplication does the conditioning automatically |
| Chapman-Kolmogorov | $P^{(n)} = P^{(m)} \cdot P^{(n-m)}$ — break the journey at any intermediate time |
| $n$-step matrix | $P^{(n)} = P^n$ — just raise the matrix to the $n$-th power |
| Computational tool | `np.linalg.matrix_power(P, n)` — one line in Python |
| Long-run: no absorbing states | Rows of $P^n$ converge to steady-state distribution $\pi$ |
| Long-run: with absorbing state | Rows of $P^n$ converge to certainty of absorption |
| Steady-state (preview) | $\pi P = \pi$ — the distribution that the chain "settles into" |

> **Coming Next (Session 3):** Formal treatment of steady-state distributions. Solving $\pi P = \pi$ analytically. Conditions for convergence (irreducibility, aperiodicity). State classification: transient vs. recurrent states, communicating classes. Absorption probabilities and expected absorption times.

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- n-step transition probabilities: Hillier & Lieberman, §28.3 (Chapman-Kolmogorov Equations); Taha, Ch. 16 (Markov Chains).

**Specific results, examples and tools.**

- Matrix computations in the notebook use NumPy (Harris et al., 2020).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
