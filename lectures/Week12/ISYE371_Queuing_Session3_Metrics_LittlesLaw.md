# ISYE 371: Probabilistic Operations Research
## Queuing Systems — Session 3: Performance Metrics & Little's Law

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Quick Recap from Session 2

We now have a shared language for queuing systems:
- **Kendall's notation** ($A/S/s/K/N/D$) classifies queues precisely
- **Poisson process** and **exponential distribution** provide the building blocks ("M" in Kendall's notation)
- **Birth-death processes** model the number of customers as a continuous-time Markov chain
- **Steady-state balance equations** give us the distribution $\{P_n\}$

**Today's agenda:**
1. Define the **performance metrics** that every queuing analyst uses
2. Derive relationships among them
3. Discover **Little's Law** — arguably the most important result in all of queuing theory

---

## 1  The Performance Metrics: What Do We Measure?

Imagine you manage the 3D printing lab in the engineering building. You want to answer questions like:

- "On average, how many print jobs are waiting in the queue?" → You need $L_q$
- "On average, how long does a student wait before their job starts printing?" → You need $W_q$
- "What fraction of the time are all printers busy?" → You need $\rho$
- "On average, how many total jobs are in the system (waiting + printing)?" → You need $L$
- "On average, what's the total turnaround time from submission to completion?" → You need $W$

Here are the formal definitions:

### 1.1  The Core Five Metrics

| Symbol | Name | Definition |
|--------|------|------------|
| $L$ | **Expected number in system** | Average total customers in the system (waiting + in service) |
| $L_q$ | **Expected number in queue** | Average number of customers waiting (not including those in service) |
| $W$ | **Expected time in system** | Average total time a customer spends (waiting + service) |
| $W_q$ | **Expected wait in queue** | Average time a customer spends waiting before service begins |
| $\rho$ | **Server utilization** | Fraction of time the server(s) are busy |

### 1.2  Relationships Between Them

These five metrics are not independent. Several relationships connect them:

**1. System vs. queue quantities:**

$$L = L_q + L_s$$

where $L_s$ is the expected number *in service*. For a single-server system, $L_s = \rho$ (the server is either busy with 1 customer or idle with 0).

$$W = W_q + \frac{1}{\mu}$$

The total time in system = time waiting + time in service. For exponential service, the average service time is $1/\mu$.

**2. Server utilization:**

For a single-server queue:
$$\rho = \frac{\lambda}{\mu}$$

This is the fraction of time the server is busy. For the system to be stable (queue doesn't grow forever), we need $\rho < 1$, i.e., $\lambda < \mu$.

For a multi-server queue with $s$ servers:
$$\rho = \frac{\lambda}{s\mu}$$

Each server handles a share of the work.

> **Stability condition:** A queue reaches steady state only if $\rho < 1$. If $\rho \geq 1$, the queue grows without bound — arrivals outpace service capacity.

---

## 2  Little's Law: The Most Powerful Result in Queuing

### 2.1  A Scenario First

Suppose you observe the coffee shop on campus during the lunch rush:
- The shop serves $\lambda = 30$ customers per hour (effective throughput)
- On average, there are $L = 10$ customers inside at any time (including those waiting and being served)

How long does the average customer spend inside?

Your intuition might say: "If there are 10 people inside and 30 come through each hour, each person must spend about $10/30 = 1/3$ of an hour = 20 minutes." That's exactly right — and that's Little's Law.

### 2.2  The Theorem

> **Little's Law.** In any queuing system in steady state:
>
> $$\boxed{L = \lambda W}$$
>
> where $L$ is the average number of customers in the system, $\lambda$ is the effective arrival rate (throughput), and $W$ is the average time a customer spends in the system.

**Why is this remarkable?**

1. **It's distribution-free.** It doesn't matter if arrivals are Poisson or not, if service is exponential or not, if there's 1 server or 100. It always holds in steady state.

2. **It's discipline-free.** FCFS, priority, random — doesn't matter.

3. **It's model-free.** You don't even need to know the queuing model. If you can measure any two of $\{L, \lambda, W\}$, you get the third for free.

### 2.3  Little's Law Applied to the Queue Alone

Little's Law also applies to any *subsystem*. In particular, it applies to just the queue (excluding the server):

$$L_q = \lambda W_q$$

And to just the service facility:

$$L_s = \lambda \cdot \frac{1}{\mu} = \frac{\lambda}{\mu} = \rho$$

(For a single server: the average number in service equals the utilization.)

### 2.4  Intuitive Proof

Think of a time-lapse of the system over a long period $T$:

- Total number of arrivals: approximately $\lambda T$
- Total "customer-time" accumulated (sum of all time spent by all customers): this equals $L \times T$ (average number in system times total time observed)
- But it also equals (number of customers) $\times$ (average time each spends) $= \lambda T \times W$

Setting these equal:
$$L \cdot T = \lambda T \cdot W \quad \Longrightarrow \quad L = \lambda W$$

### 2.5  Using Little's Law: Worked Examples

**Example 1.** A technical support hotline receives $\lambda = 20$ calls per hour. On average, 8 calls are in the system (on hold + being served). Find the average time each caller spends.

$$W = \frac{L}{\lambda} = \frac{8}{20} = 0.4 \text{ hours} = 24 \text{ minutes}$$

**Example 2.** An automated warehouse fulfills orders at the rate they arrive: $\lambda = 100$ orders per hour. The average order spends $W = 45$ minutes in the system (from placement to shipping). How many orders are "in process" on average?

$$L = \lambda W = 100 \times \frac{45}{60} = 75 \text{ orders}$$

**Example 3.** A manufacturing workstation has arrival rate $\lambda = 8$ jobs/hour, service rate $\mu = 10$ jobs/hour (single server, M/M/1).

First, compute $\rho$:
$$\rho = \frac{\lambda}{\mu} = \frac{8}{10} = 0.8$$

From M/M/1 formulas (which we'll derive next session): $L = \frac{\rho}{1-\rho} = \frac{0.8}{0.2} = 4$

Using Little's Law:
$$W = \frac{L}{\lambda} = \frac{4}{8} = 0.5 \text{ hours} = 30 \text{ minutes}$$

Then:
$$W_q = W - \frac{1}{\mu} = 30 - 6 = 24 \text{ minutes}$$
$$L_q = \lambda W_q = 8 \times \frac{24}{60} = 3.2 \text{ jobs}$$

**Sanity check:** $L = L_q + \rho = 3.2 + 0.8 = 4$ ✓

---

## 3  Deriving Metrics from Steady-State Probabilities

In Session 2, we derived the steady-state probabilities $\{P_n\}$ using birth-death balance equations. Now we connect $\{P_n\}$ to the performance metrics.

### 3.1  Expected Number in System ($L$)

If $P_n$ is the probability of $n$ customers in the system, then:

$$L = E[N] = \sum_{n=0}^{\infty} n \cdot P_n$$

This is simply the expected value of the state variable $N$.

### 3.2  Expected Number in Queue ($L_q$)

A customer is "in the queue" only if they are waiting (not being served). In a single-server system, the customer in service is not in the queue, so $n$ customers in the queue means $n+1$ in the system:

$$L_q = \sum_{n=1}^{\infty} (n - 1) \cdot P_n = \sum_{n=0}^{\infty} n \cdot P_n - \sum_{n=1}^{\infty} P_n = L - (1 - P_0) = L - \rho$$

For a single-server queue: $L_q = L - \rho$.

### 3.3  From $L$ to Everything Else via Little's Law

Once you have $L$, you can get everything else:

$$W = \frac{L}{\lambda}, \quad W_q = W - \frac{1}{\mu}, \quad L_q = \lambda W_q$$

This is the standard workflow:

```
Steady-state P_n  →  L = Σ n·P_n  →  W = L/λ  →  W_q = W - 1/μ  →  L_q = λ·W_q
```

Or equivalently: $L_q = L - \rho$.

### 3.4  Probability of Waiting

What fraction of customers must wait? A customer waits if and only if the server is busy upon their arrival (in FCFS). By the **PASTA property** (Poisson Arrivals See Time Averages), a Poisson arrival sees the system in its steady-state:

$$P(\text{wait}) = P(\text{server busy upon arrival}) = 1 - P_0 = \rho \quad \text{(for M/M/1)}$$

> **PASTA** is a profound result: if arrivals are Poisson, they see the system as a random outside observer would. This does *not* hold for non-Poisson arrivals (e.g., scheduled appointments would not satisfy PASTA).

---

## 4  The Complete Metrics Toolbox (Summary)

| Metric | Symbol | How to compute | Little's Law form |
|--------|--------|---------------|-------------------|
| Utilization | $\rho$ | $\lambda/(s\mu)$ | — |
| Avg # in system | $L$ | $\sum n P_n$ | $L = \lambda W$ |
| Avg # in queue | $L_q$ | $L - \rho$ (single server) | $L_q = \lambda W_q$ |
| Avg time in system | $W$ | $L/\lambda$ | From Little's Law |
| Avg wait in queue | $W_q$ | $W - 1/\mu$ | From $W$ |
| Prob of empty system | $P_0$ | From balance equations | — |
| Prob of waiting | $P_w$ | $1 - P_0$ (M/M/1) | — |

---

## 5  Practice Problems

**Problem 1 — Little's Law applications.**

(a) A hospital pharmacy fills $\lambda = 40$ prescriptions per hour. At any given time, there are on average $L = 12$ prescriptions in the system (waiting to be filled + being filled). What is the average turnaround time for a prescription?

(b) A call center has average call duration of 6 minutes and receives 50 calls per hour. On average, how many calls are active simultaneously?

(c) An assembly line processes parts. The average part spends 2.5 hours from arrival to completion. The line outputs 20 parts per hour. How many parts are in the line on average?

**Problem 2 — From $P_n$ to metrics.**

A queuing system has steady-state probabilities: $P_0 = 0.4$, $P_1 = 0.24$, $P_2 = 0.144$, $P_3 = 0.0864$, and in general $P_n = 0.4 \times 0.6^n$.

(a) Verify $\sum P_n = 1$.

(b) Compute $L = \sum n P_n$.

(c) If $\lambda = 6$ customers/hour, use Little's Law to find $W$.

(d) If $\mu = 10$/hour, find $\rho$, $W_q$, and $L_q$.

(e) What Kendall's notation queue is this?

**Problem 3 — Stability check.**

A web server handles requests with service rate $\mu = 200$ requests/second. Determine whether the system is stable (i.e., $\rho < 1$) for each arrival rate:

(a) $\lambda = 150$ req/sec

(b) $\lambda = 200$ req/sec

(c) $\lambda = 250$ req/sec

For the stable case(s), compute the utilization.

**Problem 4 — System design.**

A small medical clinic has one doctor. Patients arrive at $\lambda = 3$ per hour (Poisson) and each consultation takes on average 15 minutes (exponential).

(a) Compute $\rho$, $L$, $W$, $L_q$, and $W_q$.

(b) If the clinic wants $W_q \leq 10$ minutes, is the current capacity sufficient?

(c) A second doctor is being considered. Without computing M/M/2 formulas yet, use Little's Law reasoning to explain qualitatively why adding a second doctor would reduce $W_q$ dramatically (not just by half).

---

> **Coming Next (Session 4):** We'll derive the complete set of **M/M/1 formulas** from the birth-death balance equations, compute all metrics, and apply them to realistic engineering problems. Everything we've set up in Sessions 1–3 will come together.

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Performance measures and Little's Law: Hillier & Lieberman, §17.2 (Basic Structure of Queueing Models); Taha, Ch. 18 (Queuing Systems).

**Specific results, examples and tools.**

- Little's Law is from Little (1961).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
