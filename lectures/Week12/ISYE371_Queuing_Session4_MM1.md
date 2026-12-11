# ISYE 371: Probabilistic Operations Research
## Queuing Systems — Session 4: The M/M/1 Queue

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Quick Recap from Session 3

We defined five performance metrics ($L$, $L_q$, $W$, $W_q$, $\rho$) and discovered **Little's Law** ($L = \lambda W$), which connects them across any queuing system in steady state. We also established the workflow:

$$P_n \;\longrightarrow\; L = \sum n P_n \;\longrightarrow\; W = L/\lambda \;\longrightarrow\; W_q = W - 1/\mu \;\longrightarrow\; L_q = \lambda W_q$$

**Today:** We apply this workflow to the **M/M/1 queue** — the simplest and most fundamental queuing model. By the end of this session, you'll derive every formula from scratch and use them to solve design problems.

---

## 1  Setting Up the M/M/1 Model

### 1.1  Assumptions

| Feature | M/M/1 assumption |
|---------|-----------------|
| Arrivals | Poisson process with rate $\lambda$ |
| Service times | Exponential with rate $\mu$ (mean $1/\mu$) |
| Servers | 1 |
| Capacity | Infinite (no customers turned away) |
| Population | Infinite |
| Discipline | FCFS |

### 1.2  Birth-Death Rates

The number of customers $N(t)$ in the system is a birth-death process with constant rates:

$$\lambda_n = \lambda \quad \text{(for all } n \geq 0\text{)}, \qquad \mu_n = \mu \quad \text{(for } n \geq 1\text{)}$$

```
        λ        λ        λ        λ        λ
   ──────►  ──────►  ──────►  ──────►  ──────►
  (0)      (1)      (2)      (3)      (4)     ...
   ◄──────  ◄──────  ◄──────  ◄──────  ◄──────
        μ        μ        μ        μ        μ
```

---

## 2  Derivation of Steady-State Probabilities

### 2.1  Balance Equations

Using the "cutting" method from Session 2, the local balance equation between states $n-1$ and $n$ is:

$$\lambda P_{n-1} = \mu P_n \quad \Longrightarrow \quad P_n = \frac{\lambda}{\mu} P_{n-1}$$

Define $\rho = \lambda / \mu$ (the **traffic intensity** or **utilization**). Then:

$$P_n = \rho \cdot P_{n-1}$$

### 2.2  Solving Recursively

$$P_1 = \rho P_0$$
$$P_2 = \rho P_1 = \rho^2 P_0$$
$$P_3 = \rho P_2 = \rho^3 P_0$$

In general:

$$\boxed{P_n = \rho^n P_0, \quad n = 0, 1, 2, \ldots}$$

This is a **geometric distribution** — the same pattern as the geometric series.

### 2.3  Finding $P_0$

All probabilities must sum to 1:

$$\sum_{n=0}^{\infty} P_n = P_0 \sum_{n=0}^{\infty} \rho^n = 1$$

The geometric series $\sum_{n=0}^{\infty} \rho^n = \frac{1}{1-\rho}$ converges if and only if $\rho < 1$.

$$P_0 \cdot \frac{1}{1-\rho} = 1 \quad \Longrightarrow \quad \boxed{P_0 = 1 - \rho}$$

Therefore:

$$\boxed{P_n = (1 - \rho)\rho^n, \quad n = 0, 1, 2, \ldots}$$

> **Stability condition:** The M/M/1 queue has a steady-state solution if and only if $\rho = \lambda/\mu < 1$, i.e., the arrival rate must be strictly less than the service rate.

### 2.4  Interpretation

- $P_0 = 1 - \rho$ is the probability the system is **empty** (server is idle)
- $1 - P_0 = \rho$ is the fraction of time the server is **busy** — confirming that $\rho$ is indeed the utilization

> **Example.** A tech support agent handles calls at rate $\mu = 5$/hr. Calls arrive at $\lambda = 4$/hr. Then $\rho = 0.8$.
>
> - $P_0 = 0.2$: the agent is idle 20% of the time
> - $P_1 = 0.2 \times 0.8 = 0.16$: exactly 1 customer 16% of the time
> - $P_{\geq 5} = \rho^5 = 0.8^5 = 0.328$: five or more customers 33% of the time
>
> That last number surprises people. Even at 80% utilization, there's a 33% chance of 5+ customers!

---

## 3  Performance Metrics for M/M/1

### 3.1  Expected Number in System ($L$)

$$L = \sum_{n=0}^{\infty} n P_n = \sum_{n=0}^{\infty} n (1-\rho)\rho^n = (1-\rho) \sum_{n=1}^{\infty} n \rho^n$$

Using the identity $\sum_{n=1}^{\infty} n x^n = \frac{x}{(1-x)^2}$ (for $|x| < 1$):

$$L = (1 - \rho) \cdot \frac{\rho}{(1-\rho)^2} = \frac{\rho}{1-\rho}$$

$$\boxed{L = \frac{\rho}{1 - \rho} = \frac{\lambda}{\mu - \lambda}}$$

### 3.2  All Other Metrics via Little's Law

Once we have $L$, the rest follows:

$$\boxed{W = \frac{L}{\lambda} = \frac{1}{\mu - \lambda}}$$

$$\boxed{W_q = W - \frac{1}{\mu} = \frac{1}{\mu - \lambda} - \frac{1}{\mu} = \frac{\lambda}{\mu(\mu - \lambda)} = \frac{\rho}{\mu - \lambda}}$$

$$\boxed{L_q = \lambda W_q = \frac{\lambda^2}{\mu(\mu - \lambda)} = \frac{\rho^2}{1 - \rho}}$$

**Sanity check:** $L = L_q + \rho = \frac{\rho^2}{1-\rho} + \rho = \frac{\rho^2 + \rho(1-\rho)}{1-\rho} = \frac{\rho}{1-\rho}$ ✓

### 3.3  The Complete M/M/1 Formula Sheet

| Metric | Formula | Alternative form |
|--------|---------|-----------------|
| Utilization | $\rho = \lambda/\mu$ | |
| Prob empty | $P_0 = 1 - \rho$ | |
| Prob of $n$ | $P_n = (1-\rho)\rho^n$ | |
| Prob of $\geq k$ | $P(N \geq k) = \rho^k$ | |
| $L$ | $\frac{\rho}{1-\rho}$ | $\frac{\lambda}{\mu - \lambda}$ |
| $L_q$ | $\frac{\rho^2}{1-\rho}$ | $\frac{\lambda^2}{\mu(\mu-\lambda)}$ |
| $W$ | $\frac{1}{\mu - \lambda}$ | $\frac{L}{\lambda}$ |
| $W_q$ | $\frac{\rho}{\mu - \lambda}$ | $\frac{L_q}{\lambda}$ |

---

## 4  Worked Examples

### 4.1  Manufacturing Workstation

A CNC machine processes parts that arrive from upstream at $\lambda = 6$ parts/hour. The machine's processing time is exponentially distributed with mean 8 minutes ($\mu = 60/8 = 7.5$ parts/hour).

**Compute all metrics:**

$\rho = 6/7.5 = 0.8$

$L = 0.8/(1-0.8) = 4$ parts in the system

$W = 1/(7.5-6) = 0.667$ hours = **40 minutes** per part

$W_q = 0.667 - 1/7.5 = 0.667 - 0.133 = 0.533$ hours = **32 minutes** waiting

$L_q = 6 \times 0.533 = 3.2$ parts waiting in queue

**Interpretation:** Even though the machine can handle 7.5 parts/hour and only 6 arrive, the *average* part waits 32 minutes before processing even begins. The total time from arrival to completion is 40 minutes, even though machining itself takes only 8 minutes on average.

### 4.2  IT Help Desk

A university IT help desk receives trouble tickets at $\lambda = 3$ per hour. A single technician resolves tickets at rate $\mu = 4$ per hour.

$\rho = 3/4 = 0.75$

$L = 0.75/0.25 = 3$ tickets in system

$W = 1/(4-3) = 1$ hour per ticket

$W_q = 1 - 0.25 = 0.75$ hours = **45 minutes** waiting

$L_q = 3 \times 0.75 = 2.25$ tickets waiting

**Additional questions:**

(a) What fraction of time is the technician idle? $P_0 = 1 - 0.75 = 25\%$

(b) What is the probability a student submits a ticket and gets immediate service? $P_0 = 25\%$

(c) What is the probability there are 5 or more tickets in the system?

$P(N \geq 5) = \rho^5 = 0.75^5 = 0.237 = 23.7\%$

### 4.3  Design Problem: What Service Rate Is Needed?

A web application receives $\lambda = 100$ requests/second. The operations team wants $W \leq 50$ milliseconds. What service rate $\mu$ is required?

$$W = \frac{1}{\mu - \lambda} \leq 0.050 \text{ sec}$$

$$\mu - \lambda \geq \frac{1}{0.050} = 20$$

$$\mu \geq 120 \text{ requests/sec}$$

$$\rho = 100/120 = 83.3\%$$

**Engineering takeaway:** To achieve 50ms response time with 100 req/sec arrival rate, you need a server capable of 120 req/sec — 20% headroom above the arrival rate.

### 4.4  Design Problem: What Arrival Rate Can We Handle?

A single toll booth processes vehicles at rate $\mu = 120$ vehicles/hour (30 seconds per vehicle). The highway authority wants average wait $W_q \leq 1$ minute = $1/60$ hour.

$$W_q = \frac{\rho}{\mu - \lambda} = \frac{\lambda}{\mu(\mu - \lambda)} \leq \frac{1}{60}$$

$$\frac{\lambda}{120(120 - \lambda)} \leq \frac{1}{60}$$

$$60\lambda \leq 120(120 - \lambda)$$

$$60\lambda \leq 14400 - 120\lambda$$

$$180\lambda \leq 14400$$

$$\lambda \leq 80 \text{ vehicles/hour}$$

At $\lambda = 80$: $\rho = 80/120 = 66.7\%$, $L = 2$, $W = 1.5$ minutes.

---

## 5  Sensitivity Analysis: How Metrics Respond to Changes

One of the most important uses of queuing formulas is **sensitivity analysis** — understanding how performance changes when parameters change.

### 5.1  The Nonlinear Explosion

As $\rho \to 1$, all metrics blow up:

| $\rho$ | $L$ | $W$ (if $\mu=10$) | $W_q$ (min) |
|--------|-----|-------------------|-------------|
| 0.50 | 1.0 | 12.0 min | 6.0 |
| 0.70 | 2.3 | 20.0 min | 14.0 |
| 0.80 | 4.0 | 30.0 min | 24.0 |
| 0.85 | 5.7 | 40.0 min | 34.0 |
| 0.90 | 9.0 | 60.0 min | 54.0 |
| 0.95 | 19.0 | 120.0 min | 114.0 |
| 0.99 | 99.0 | 600.0 min | 594.0 |

Going from 80% to 90% utilization **doubles** $L$. Going from 90% to 95% **doubles** it again. This nonlinearity is the reason that queuing systems should *never* be designed to operate near 100% utilization.

### 5.2  The Rule of Thumb

> **Practical guideline:** For M/M/1 systems, keep $\rho \leq 0.8$ for manageable queue lengths. Above 85%, performance degrades rapidly. Many practitioners use $\rho \leq 0.7$ as a safety margin.

---

## 6  Practice Problems

**Problem 1 — Basic M/M/1.** A pharmacy fills prescriptions at an average rate of $\mu = 20$/hour (exponential). Prescriptions arrive at $\lambda = 15$/hour (Poisson).

(a) Compute $\rho$, $P_0$, $L$, $L_q$, $W$, $W_q$.

(b) What is the probability that a customer arrives and finds 3 or more prescriptions ahead of them?

(c) The pharmacy promises "turnaround in under 10 minutes." What fraction of prescriptions take longer than 10 minutes?

*Hint for (c):* For M/M/1, the time in system $T$ has distribution $P(T > t) = e^{-(\mu - \lambda)t}$.

**Problem 2 — Design.** An automated guided vehicle (AGV) serves a warehouse. Transport requests arrive at $\lambda = 12$/hour (Poisson). Each transport takes on average 4 minutes (exponential).

(a) Compute all M/M/1 metrics.

(b) Management wants $W_q \leq 5$ minutes. Is the single AGV sufficient?

(c) If a faster AGV is purchased with mean transport time of 3 minutes, recompute all metrics. Is the target met now?

**Problem 3 — Staffing.** A single-server call center agent handles calls at rate $\mu = 6$/hour. Currently $\lambda = 4$/hour.

(a) Compute all metrics.

(b) Marketing launches a campaign expected to increase calls to $\lambda = 5$/hour. How do metrics change?

(c) At what arrival rate does $W$ exceed 30 minutes? Solve for $\lambda$.

**Problem 4 — Probability calculations.** For the IT help desk ($\lambda = 3$, $\mu = 4$):

(a) What is $P(N = 0)$, $P(N = 1)$, $P(N = 2)$, $P(N = 3)$?

(b) Verify that $L = \sum_{n=0}^{3} n P_n + \sum_{n=4}^{\infty} n P_n$ gives the same answer as $L = \rho/(1-\rho)$. (Use the partial sum and the remainder of the geometric series.)

(c) What is $P(N \leq 3)$? $P(N \geq 5)$?

---

> **Coming Next (Session 5):** We extend to **M/M/$s$** (multi-server queues), **M/M/1/$K$** (finite capacity), and use these models for engineering **design and capacity planning** problems.

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- The M/M/1 queue: Hillier & Lieberman, §17.6 (Queueing Models Based on the Birth-and-Death Process); Taha, Ch. 18 (Queuing Systems).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
