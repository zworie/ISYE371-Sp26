# ISYE 371: Probabilistic Operations Research
## Queuing Systems — Session 2: Classification, Notation & Probability Foundations

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Quick Recap from Session 1

We saw that queuing systems appear everywhere — bank lobbies, ERs, cloud servers, ride-sharing, semiconductor fabs — and they all share a common anatomy: arrivals, queue, servers, departures. We previewed two surprises: the **utilization trap** (congestion is highly nonlinear) and the **pooling effect** (one shared line beats separate lines).

**Today's agenda:**
1. A standard notation system for classifying queues — **Kendall's notation**
2. The probability distributions that power queuing models — **Poisson process** and **exponential distribution**
3. The **birth-death process** — the Markov chain framework that connects to what you learned in our DTMC sessions

---

## 1  Kendall's Notation: A Language for Queues

In the 1950s, British mathematician David Kendall proposed a compact notation to describe queuing systems. Just as chemists use molecular formulas (H₂O, NaCl), queuing theorists use Kendall's notation.

### 1.1  The Format

A queue is described by up to six symbols:

$$\boxed{A \;/\; S \;/\; s \;/\; K \;/\; N \;/\; D}$$

| Position | Symbol | Meaning | Common values |
|----------|--------|---------|---------------|
| 1st | $A$ | **Arrival** process (interarrival time distribution) | M, D, G, Ek |
| 2nd | $S$ | **Service** time distribution | M, D, G, Ek |
| 3rd | $s$ | Number of **servers** | 1, 2, 3, ... |
| 4th | $K$ | System **capacity** (max customers allowed) | Default: $\infty$ |
| 5th | $N$ | **Population** size (calling source) | Default: $\infty$ |
| 6th | $D$ | Queue **discipline** | Default: FCFS |

When the last three are at their defaults ($K = \infty$, $N = \infty$, $D = \text{FCFS}$), we drop them.

### 1.2  The Distribution Codes

| Code | Distribution | Meaning |
|------|-------------|---------|
| **M** | **M**arkovian (exponential) | Memoryless — the most common assumption |
| **D** | **D**eterministic (constant) | No randomness in timing |
| **G** | **G**eneral | Any distribution (no specific assumption) |
| $E_k$ | **E**rlang with $k$ phases | Between exponential and deterministic |

The letter **M** stands for "Markovian" because the exponential distribution has the **memoryless property** — the same property that defines Markov chains. This is not a coincidence; it's the reason queuing theory and Markov chains are so tightly connected.

### 1.3  Reading Kendall's Notation: Examples

| Notation | Translation |
|----------|-------------|
| **M/M/1** | Poisson arrivals, exponential service, 1 server, infinite capacity, FCFS |
| **M/M/3** | Poisson arrivals, exponential service, 3 servers |
| **M/M/1/10** | Same as M/M/1 but system capacity is 10 (at most 10 customers total) |
| **M/D/1** | Poisson arrivals, deterministic (constant) service, 1 server |
| **G/G/1** | General arrivals, general service, 1 server |
| **M/M/3/20/100** | Poisson arrivals, exponential service, 3 servers, max 20 in system, population of 100 |
| **M/G/1** | Poisson arrivals, general service, 1 server |

### 1.4  Matching Scenarios to Kendall's Notation

Let's classify the scenarios from Session 1:

| Scenario | Kendall's notation | Reasoning |
|----------|-------------------|-----------|
| Bank lobby (3 tellers, unlimited space) | M/M/3 | Random arrivals ≈ Poisson, service times ≈ exponential, 3 servers |
| Manufacturing buffer (1 machine, buffer holds 20 parts) | M/M/1/21 | Capacity = buffer + 1 in service = 21 |
| IT help desk (2 techs) | M/G/2 | Arrivals ≈ Poisson, but repair times vary widely (not exponential) |
| Highway toll (5 booths, deterministic E-ZPass service) | M/D/5 | Poisson arrivals, constant electronic-toll processing time |
| Call center (agents, callers may hang up) | M/M/s + reneging | Standard notation + behavioral modification |


---

## 2  The Poisson Process and Exponential Distribution

The letter "M" appears in almost every basic queue. Understanding *why* requires a review of two closely related probability concepts.

### 2.1  Starting with an Observation

Suppose you sit at the entrance of a hospital ER and record when each patient arrives during a typical Tuesday afternoon:

| Patient | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---------|---|---|---|---|---|---|---|---|
| Arrival time (min) | 3.2 | 7.8 | 9.1 | 15.6 | 18.0 | 22.3 | 28.9 | 31.4 |
| Interarrival time | 3.2 | 4.6 | 1.3 | 6.5 | 2.4 | 4.3 | 6.6 | 2.5 |

The interarrival times look random — sometimes short, sometimes long. If you made a histogram of many interarrival times, it would often look like a **decreasing exponential curve**: lots of short gaps, fewer long gaps.

This is the **exponential distribution** at work.

### 2.2  The Exponential Distribution

> **Definition.** A random variable $X$ has an **exponential distribution** with rate $\lambda > 0$, written $X \sim \text{Exp}(\lambda)$, if its PDF is:
> $$f(x) = \lambda e^{-\lambda x}, \quad x \geq 0$$

**Key properties:**

| Property | Formula | Interpretation |
|----------|---------|----------------|
| Mean | $E[X] = 1/\lambda$ | If $\lambda = 10$ arrivals/hr, avg interarrival time = 6 min |
| Variance | $\text{Var}(X) = 1/\lambda^2$ | Standard deviation equals the mean |
| CDF | $P(X \leq t) = 1 - e^{-\lambda t}$ | Probability of arrival within time $t$ |
| Survival | $P(X > t) = e^{-\lambda t}$ | Probability of no arrival for $t$ time units |

### 2.3  The Memoryless Property

The most remarkable property of the exponential distribution:

> **Memoryless Property.** If $X \sim \text{Exp}(\lambda)$, then for any $s, t > 0$:
> $$P(X > s + t \mid X > s) = P(X > t)$$

**In words:** Given that no arrival has occurred in the first $s$ time units, the probability of waiting at least $t$ more time units is the same as if you just started waiting. **The clock resets.**

**Analogy:** Imagine you've been waiting 10 minutes for a bus. If bus arrivals are exponential, the expected additional wait is still the same as when you first arrived. The bus "doesn't know" you've been waiting. (This frustrating property is actually what makes the math tractable!)

**Connection to Markov chains:** This is exactly the same idea as the Markov property — the future doesn't depend on the past given the present. The memoryless property of exponential distributions is what makes "M" queues behave as Markov chains.

### 2.4  The Poisson Process

The exponential distribution describes *individual* interarrival times. The **Poisson process** describes the *counting* side — how many arrivals occur in a given time window.

> **Definition.** A **Poisson process** with rate $\lambda$ is a counting process $\{N(t), t \geq 0\}$ where:
> 1. $N(0) = 0$ (no arrivals at time 0)
> 2. The number of arrivals in *non-overlapping* intervals are **independent**
> 3. The number of arrivals in any interval of length $t$ follows a **Poisson distribution** with mean $\lambda t$:
>    $$P(N(t) = k) = \frac{(\lambda t)^k e^{-\lambda t}}{k!}, \quad k = 0, 1, 2, \ldots$$

**The two-sided coin:**

| View | Distribution | Formula |
|------|-------------|---------|
| Time *between* arrivals | Exponential($\lambda$) | $f(x) = \lambda e^{-\lambda x}$ |
| Number of arrivals in time $t$ | Poisson($\lambda t$) | $P(N(t) = k) = \frac{(\lambda t)^k e^{-\lambda t}}{k!}$ |

These are two descriptions of the same random process. If interarrival times are i.i.d. Exponential($\lambda$), the count in any interval is Poisson($\lambda t$), and vice versa.

### 2.5  Why Poisson Arrivals Are So Common

The Poisson process arises naturally whenever:
- A large number of *independent* potential customers each have a small probability of arriving in any short interval
- Arrivals come one at a time (no batches)
- The arrival rate is approximately constant during the period studied

This describes many real-world settings: patients arriving at an ER, phone calls to a call center, web requests to a server, parts arriving at a workstation from many upstream sources.

> **Quick example.** An ER receives patients at an average rate of $\lambda = 12$ per hour. What's the probability of exactly 3 arrivals in a 15-minute window?
>
> Time window: $t = 0.25$ hours. Mean arrivals: $\lambda t = 12 \times 0.25 = 3$.
>
> $$P(N(0.25) = 3) = \frac{3^3 e^{-3}}{3!} = \frac{27 \cdot 0.0498}{6} = 0.224$$
>
> There's about a 22.4% chance of exactly 3 patients in 15 minutes.

---

## 3  Birth-Death Processes: Queues as Markov Chains

Here's where your Markov chain knowledge pays off directly.

### 3.1  The Connection

In many queuing systems, the **number of customers in the system** at any point in time forms a Markov chain. The state is simply a count: $n = 0, 1, 2, 3, \ldots$

- When a customer **arrives**, the system moves from state $n$ to state $n+1$ — a "**birth**"
- When a customer **departs** (finishes service), the system moves from state $n$ to state $n-1$ — a "**death**"

This is a **birth-death process** — a special type of continuous-time Markov chain where transitions only occur between neighboring states.

### 3.2  Transition Diagram

For a single-server queue with arrival rate $\lambda$ and service rate $\mu$:

```
        λ        λ        λ        λ        λ
   ──────►  ──────►  ──────►  ──────►  ──────►
  (0)      (1)      (2)      (3)      (4)     ...
   ◄──────  ◄──────  ◄──────  ◄──────  ◄──────
        μ        μ        μ        μ        μ
```

**Reading this diagram:**
- State $n$ = "$n$ customers are in the system (waiting + being served)"
- From any state $n$, the system can go "up" (birth/arrival at rate $\lambda$) or "down" (death/departure at rate $\mu$)
- From state 0, only arrivals are possible (can't have a departure when the system is empty)

Compare this to the DTMC transition diagrams you drew in our Markov chain sessions — same idea, but now the transitions happen in continuous time.

### 3.3  From Discrete to Continuous Time

In our Markov chain sessions, we studied **discrete-time** Markov chains where transitions happen at fixed steps ($n = 0, 1, 2, \ldots$). Queuing systems naturally operate in **continuous time** — arrivals and departures happen at random moments, not at regular ticks.

The key difference:
- **DTMC:** Transition *probabilities* $p_{ij}$ — "given we're in state $i$, the probability of being in state $j$ at the next step"
- **CTMC:** Transition *rates* $q_{ij}$ — "given we're in state $i$, the rate at which transitions to state $j$ occur"

For a birth-death process:
- **Birth rate** in state $n$: $\lambda_n$ (rate of arrivals when there are $n$ customers)
- **Death rate** in state $n$: $\mu_n$ (rate of service completions when there are $n$ customers)

For the simplest queues (M/M/1), $\lambda_n = \lambda$ for all $n$ and $\mu_n = \mu$ for $n \geq 1$ (constant rates).

### 3.4  Steady-State Equations for Birth-Death Processes

Just as in DTMC steady-state analysis, we look for a probability distribution $\{P_n\}$ that doesn't change over time — the system is in **statistical equilibrium**.

The principle is beautifully simple:

> **Balance Principle:** In steady state, the rate of flow *into* each state equals the rate of flow *out* of that state.

For the birth-death process:

**State 0:** The only way to enter state 0 is from state 1 (a departure). The only way to leave state 0 is to state 1 (an arrival).

$$\underbrace{\mu_1 P_1}_{\text{rate into state 0}} = \underbrace{\lambda_0 P_0}_{\text{rate out of state 0}}$$

**State $n$ (for $n \geq 1$):** Enter from state $n-1$ (arrival) or state $n+1$ (departure). Leave to state $n+1$ (arrival) or state $n-1$ (departure).

$$\lambda_{n-1} P_{n-1} + \mu_{n+1} P_{n+1} = (\lambda_n + \mu_n) P_n$$

This is the same idea as $\pi P = \pi$ for DTMCs — but now expressed in terms of rates instead of probabilities.

### 3.5  Solving by "Cutting" Between States

There's an elegant shortcut. Imagine drawing a vertical line between state $n-1$ and state $n$. In steady state, the net flow across this cut must be zero:

$$\text{flow from left to right} = \text{flow from right to left}$$
$$\lambda_{n-1} P_{n-1} = \mu_n P_n$$

This gives us **local balance equations** that are much easier to solve than the global ones:

$$P_1 = \frac{\lambda_0}{\mu_1} P_0$$

$$P_2 = \frac{\lambda_1}{\mu_2} P_1 = \frac{\lambda_0 \lambda_1}{\mu_1 \mu_2} P_0$$

$$P_n = \frac{\lambda_0 \lambda_1 \cdots \lambda_{n-1}}{\mu_1 \mu_2 \cdots \mu_n} P_0$$

Finally, we find $P_0$ using the fact that all probabilities sum to 1:

$$\sum_{n=0}^{\infty} P_n = 1 \quad \Longrightarrow \quad P_0 = \left( 1 + \sum_{n=1}^{\infty} \frac{\lambda_0 \lambda_1 \cdots \lambda_{n-1}}{\mu_1 \mu_2 \cdots \mu_n} \right)^{-1}$$

This is the **general solution** for any birth-death queuing model. Different queues (M/M/1, M/M/s, etc.) just plug in different $\lambda_n$ and $\mu_n$.

---

## 4  Summary of Key Probability Facts for Queuing

Here is a reference table of the probability tools we'll use throughout the queuing unit:

| Concept | Formula / Property | Role in queuing |
|---------|-------------------|-----------------|
| Exponential($\lambda$) PDF | $f(x) = \lambda e^{-\lambda x}$ | Models interarrival and service times |
| Exponential mean | $E[X] = 1/\lambda$ | Avg interarrival or service time |
| Memoryless property | $P(X > s+t \mid X > s) = P(X > t)$ | Makes the queue a Markov chain |
| Poisson($\lambda t$) PMF | $P(N=k) = (\lambda t)^k e^{-\lambda t}/k!$ | Number of arrivals in interval $t$ |
| Poisson mean & variance | $E[N] = \text{Var}(N) = \lambda t$ | Both equal $\lambda t$ |
| Birth-death balance | $\lambda_{n-1} P_{n-1} = \mu_n P_n$ | Finds steady-state distribution |
| Normalization | $\sum P_n = 1$ | Determines $P_0$ |

---

## 5  Practice Problems

**Problem 1 — Kendall's notation.** For each scenario, write the Kendall's notation:

(a) A single copier in an office. Jobs arrive randomly (Poisson). Copy time is approximately exponential. Unlimited queue.

(b) A hospital MRI machine. Patients are scheduled at fixed 45-minute intervals (deterministic arrivals). Scan time varies (general distribution). One machine.

(c) A call center with 10 agents. Calls arrive following a Poisson process. Call duration is approximately exponential. Maximum 30 callers allowed in the system (including those on hold and being served).

(d) A machine repair shop. A factory has 20 machines. When a machine breaks, it joins the repair queue. There are 2 repair technicians. Breakdown times are exponential. Repair times are exponential.

**Problem 2 — Poisson calculations.** A web server receives requests at an average rate of 120 per minute.

(a) What is the probability of receiving exactly 5 requests in a 3-second window?

(b) What is the probability of receiving no requests in a 1-second window?

(c) What is the average time between consecutive requests?

**Problem 3 — Exponential memorylessness.** A customer has been waiting on hold for 8 minutes. Service times are exponentially distributed with mean 10 minutes.

(a) What is the probability they will wait at least 5 more minutes?

(b) How does your answer compare to the probability that a *new* customer waits at least 5 minutes? Why?

**Problem 4 — Birth-death setup.** Consider a small dental office with 1 dentist. Patients arrive at rate $\lambda = 3$/hour and service takes on average 15 minutes ($\mu = 4$/hour). Both are exponential.

(a) Draw the birth-death transition diagram with rates labeled.

(b) Write the local balance equation between states 0 and 1, and between states 1 and 2.

(c) Express $P_1$ and $P_2$ in terms of $P_0$.

(d) What is the general formula for $P_n$ in terms of $P_0$?

---

> **Coming Next (Session 3):** We'll define the key performance metrics — $L$, $L_q$, $W$, $W_q$, and $\rho$ — and discover **Little's Law**, the most powerful and general result in all of queuing theory: $L = \lambda W$.

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Kendall's notation, the Poisson process, the exponential distribution and birth-death processes: Hillier & Lieberman, §17.2 (Basic Structure of Queueing Models), §17.4 (The Role of the Exponential Distribution) and §17.5 (The Birth-and-Death Process); Taha, Ch. 18 (Queuing Systems).

**Specific results, examples and tools.**

- Kendall's notation is from Kendall (1953).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
