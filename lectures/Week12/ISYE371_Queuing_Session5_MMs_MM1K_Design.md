# ISYE 371: Probabilistic Operations Research
## Queuing Systems — Session 5: M/M/$s$, M/M/1/$K$ & Engineering Design

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Quick Recap from Session 4

We fully analyzed the **M/M/1 queue**: derived $P_n = (1-\rho)\rho^n$, obtained closed-form formulas for $L$, $L_q$, $W$, $W_q$, and saw the dramatic nonlinear explosion of congestion as $\rho \to 1$.

**Today's agenda:**
1. **M/M/$s$** — multiple servers with a shared queue (the pooled system)
2. **M/M/1/$K$** — finite system capacity (customers turned away when full)
3. **Engineering design applications** — capacity planning and system optimization

---

## 1  The M/M/$s$ Queue: Multiple Servers

### 1.1  Why Multi-Server?

In Session 1, we saw that a single serpentine line feeding multiple servers outperforms separate lines. The M/M/$s$ model captures this **pooled** setup:

- Customers arrive following a Poisson process with rate $\lambda$
- Service times are exponential with rate $\mu$ per server
- There are $s$ identical servers working in parallel
- A single shared queue feeds all servers (FCFS)
- Infinite capacity, infinite population

### 1.2  Birth-Death Setup

The number of customers in the system $N(t)$ is still a birth-death process, but now the death rate depends on how many servers are busy:

- **Birth rates:** $\lambda_n = \lambda$ for all $n$ (constant arrivals)
- **Death rates:** $\mu_n = \begin{cases} n\mu & \text{if } n \leq s \\ s\mu & \text{if } n > s \end{cases}$

When $n \leq s$, all $n$ customers are being served simultaneously, so departures occur at rate $n\mu$. When $n > s$, all $s$ servers are busy and departures occur at rate $s\mu$.

```
        λ         λ         λ         λ         λ         λ
   ──────►   ──────►   ──────►   ──────►   ──────►   ──────►
  (0)       (1)       (2)      ...(s)      (s+1)     (s+2)   ...
   ◄──────   ◄──────   ◄──────      ◄──────   ◄──────   ◄──────
        μ        2μ        3μ        sμ        sμ        sμ
```

The utilization per server is:

$$\rho = \frac{\lambda}{s\mu}$$

**Stability condition:** $\rho < 1$, i.e., $\lambda < s\mu$.

### 1.3  Steady-State Probabilities

Using the birth-death solution from Session 2:

$$P_n = \begin{cases} \displaystyle\frac{(s\rho)^n}{n!} P_0 & \text{if } 0 \leq n \leq s \\[10pt] \displaystyle\frac{(s\rho)^n}{s! \cdot s^{n-s}} P_0 = \frac{s^s \rho^n}{s!} P_0 & \text{if } n > s \end{cases}$$

where $P_0$ is found from normalization:

$$P_0 = \left[ \sum_{n=0}^{s-1} \frac{(s\rho)^n}{n!} + \frac{(s\rho)^s}{s!} \cdot \frac{1}{1-\rho} \right]^{-1}$$

> **Don't memorize this formula.** Understand the structure: for $n \leq s$ (all customers in service), rates increase as more servers activate. For $n > s$ (queue is building), all $s$ servers are busy and the geometric pattern kicks in.

### 1.4  The Erlang C Formula

The probability that an arriving customer must **wait** (all $s$ servers are busy) is called the **Erlang C formula**:

$$C(s, \lambda/\mu) = P(N \geq s) = \frac{(s\rho)^s}{s!(1-\rho)} \cdot P_0$$

This is the key quantity for call center staffing, hospital bed planning, and other capacity decisions.

### 1.5  Performance Metrics for M/M/$s$

$$L_q = C(s, \lambda/\mu) \cdot \frac{\rho}{1-\rho}$$

$$W_q = \frac{L_q}{\lambda} \quad \text{(Little's Law)}$$

$$W = W_q + \frac{1}{\mu}$$

$$L = \lambda W$$

### 1.6  Worked Example: Bank with 3 Tellers

Customers arrive at $\lambda = 10$/hour. Each teller serves at rate $\mu = 4$/hour. There are $s = 3$ tellers.

$\rho = \lambda/(s\mu) = 10/(3 \times 4) = 10/12 = 0.833$

Note: A single server at rate 4/hr could not handle $\lambda = 10$ (would need $\mu > 10$). But 3 servers at rate 4/hr each give total capacity of 12/hr, which handles 10/hr with 83.3% utilization per server.

We'll compute the exact metrics in the Colab notebook. The key takeaway: **pooling multiple servers creates a dramatic improvement** over the equivalent number of independent single-server queues.

### 1.7  M/M/$s$ vs. $s$ Independent M/M/1 Queues

Consider two bank designs, both with 2 tellers and total arrival rate $\lambda = 6$/hr, $\mu = 4$/hr per teller:

| Metric | 2 × M/M/1 (separate lines) | M/M/2 (shared line) |
|--------|---------------------------|---------------------|
| $\rho$ per server | $\lambda_{\text{each}}/\mu = 3/4 = 0.75$ | $\lambda/(s\mu) = 6/8 = 0.75$ |
| $W_q$ | 9.0 min | 2.6 min |
| $L_q$ | 2.25 | 0.26 |
| $P(\text{wait})$ | 75% | 32% |

**Same utilization, but the pooled system has one-third the wait time.** This is the **pooling effect** we previewed in Session 1 — now quantified.

---

## 2  The M/M/1/$K$ Queue: Finite Capacity

### 2.1  Motivation

Not all systems can let the queue grow indefinitely. Examples:

- A parking garage with $K$ spaces
- A hospital with $K$ beds
- A manufacturing buffer that holds at most $K$ parts
- A web server that drops requests when the buffer is full

When the system is full (has $K$ customers), new arrivals are **lost** — they leave without service.

### 2.2  Birth-Death Setup

The birth-death rates are:

$$\lambda_n = \begin{cases} \lambda & \text{if } n < K \\ 0 & \text{if } n = K \end{cases}, \qquad \mu_n = \mu \quad \text{for } n \geq 1$$

The transition diagram has a finite number of states:

```
        λ        λ        λ              
   ──────►  ──────►  ──────►  ···   
  (0)      (1)      (2)            (K)
   ◄──────  ◄──────  ◄──────  ···   
        μ        μ        μ              
```

### 2.3  Steady-State Probabilities

Using the same approach as M/M/1, but the sum is finite:

$$P_n = \rho^n P_0, \quad n = 0, 1, \ldots, K$$

$$P_0 = \left(\sum_{n=0}^{K} \rho^n\right)^{-1} = \frac{1 - \rho}{1 - \rho^{K+1}}$$

If $\rho = 1$ (arrival rate equals service rate): $P_n = \frac{1}{K+1}$ for all $n$ (uniform distribution!).

> **Key difference from M/M/1:** The M/M/1/$K$ queue is stable for *any* value of $\rho$, even $\rho \geq 1$, because the finite capacity prevents the queue from growing without bound.

### 2.4  Performance Metrics

**Expected number in system:**

$$L = \sum_{n=0}^{K} n P_n = \frac{\rho}{1-\rho} - \frac{(K+1)\rho^{K+1}}{1-\rho^{K+1}}$$

For $\rho = 1$: $L = K/2$.

**Loss probability (blocking probability):**

$$P_K = \frac{(1-\rho)\rho^K}{1-\rho^{K+1}}$$

This is the fraction of arrivals that are **turned away**. It's a critical metric for system design.

**Effective arrival rate:** Not all arrivals enter the system. The effective rate is:

$$\lambda_{\text{eff}} = \lambda(1 - P_K)$$

**Little's Law** still holds, but with $\lambda_{\text{eff}}$:

$$L = \lambda_{\text{eff}} \cdot W, \qquad L_q = \lambda_{\text{eff}} \cdot W_q$$

### 2.5  Worked Example: Manufacturing Buffer

Parts arrive at a workstation at rate $\lambda = 8$/hour. Service rate $\mu = 10$/hour. The buffer holds at most 4 parts (total capacity $K = 5$ including the one in service).

$\rho = 8/10 = 0.8$

$$P_0 = \frac{1 - 0.8}{1 - 0.8^6} = \frac{0.2}{1 - 0.2621} = \frac{0.2}{0.7379} = 0.2711$$

$$P_5 = 0.8^5 \times 0.2711 = 0.3277 \times 0.2711 = 0.0889$$

About **8.9% of parts are lost** (turned away). The effective arrival rate is:

$$\lambda_{\text{eff}} = 8 \times (1 - 0.0889) = 7.29 \text{ parts/hour}$$

**Design question:** How large should the buffer be to keep the loss rate below 1%? We'll solve this computationally in the notebook.

---

## 3  Engineering Design Applications

### 3.1  Staffing a Call Center (M/M/$s$)

**Problem:** A call center receives $\lambda = 50$ calls/hour. Each call takes on average 6 minutes ($\mu = 10$/hour). How many agents $s$ are needed to ensure that $W_q \leq 1$ minute?

**Approach:**
1. Compute $\rho = \lambda/(s\mu) = 50/(10s) = 5/s$
2. Need $s \geq 6$ for stability ($\rho < 1$)
3. For each candidate $s = 6, 7, 8, \ldots$, compute $W_q$ until the target is met

| $s$ | $\rho$ | $W_q$ (min) | Meets target? |
|-----|--------|-------------|---------------|
| 6 | 0.833 | 5.1 | No |
| 7 | 0.714 | 1.4 | No |
| 8 | 0.625 | 0.5 | **Yes** |

**Answer:** 8 agents. Note that going from 6 to 8 (adding 33% capacity) reduces $W_q$ by 90%.

### 3.2  Sizing a Manufacturing Buffer (M/M/1/$K$)

**Problem:** A workstation has $\lambda = 8$/hour, $\mu = 10$/hour. Find the minimum buffer size $K$ such that fewer than 1% of parts are lost.

**Approach:** Compute $P_K$ for increasing values of $K$:

| $K$ | $P_K$ (loss rate) | Meets target? |
|-----|-------------------|---------------|
| 3 | 14.1% | No |
| 5 | 8.9% | No |
| 10 | 2.3% | No |
| 15 | 0.6% | **Yes** |
| 20 | 0.15% | Yes |

A buffer of 14–15 (total capacity including server) keeps the loss rate under 1%.

### 3.3  The Cost Trade-Off Framework

In practice, we optimize a **total cost**:

$$\text{Total Cost} = \text{Cost of Service Capacity} + \text{Cost of Waiting}$$

$$TC(s) = c_s \cdot s + c_w \cdot L$$

where $c_s$ is the cost per server per unit time and $c_w$ is the cost per customer per unit time of being in the system.

**Example:** A hospital outpatient clinic has $\lambda = 20$ patients/hour, $\mu = 8$ patients/hour per doctor.

- Cost per doctor: \$150/hour
- Cost of patient waiting: \$50/hour (considering patient satisfaction, follow-up appointments, etc.)

| # Doctors ($s$) | $\rho$ | $L$ | Server cost | Waiting cost | **Total** |
|-----------------|--------|-----|------------|-------------|-----------|
| 3 | 0.833 | 6.0 | \$450 | \$300 | \$750 |
| 4 | 0.625 | 2.9 | \$600 | \$145 | **\$745** |
| 5 | 0.500 | 2.6 | \$750 | \$130 | \$880 |

The optimal number of doctors is **4** — balancing capacity cost against patient waiting cost.

---

## 4  Summary: Which Model When?

| Model | Use when | Key feature |
|-------|----------|-------------|
| **M/M/1** | Single server, infinite queue | Simplest; $L = \rho/(1-\rho)$ |
| **M/M/$s$** | Multiple servers, shared queue | Pooling reduces waits; Erlang C for staffing |
| **M/M/1/$K$** | Single server, finite capacity | Customers lost when full; always stable |
| **M/M/$s$/$K$** | Multi-server, finite capacity | Combines both features |
| **M/G/1** | General (non-exponential) service | Pollaczek-Khinchine formula (beyond our scope) |
| **G/G/1** | General arrivals and service | Only approximations available |

For this course, M/M/1, M/M/$s$, and M/M/1/$K$ are the core models. The key lesson is not to memorize formulas, but to understand:

1. **How to set up the birth-death model** (identify states, rates)
2. **How to find steady-state probabilities** (balance equations)
3. **How to compute metrics** ($L \to W \to W_q \to L_q$ via Little's Law)
4. **How to use metrics for design** (cost trade-offs, capacity planning)

---

## 5  Practice Problems

**Problem 1 — M/M/$s$ metrics.** A hospital emergency department has $s = 4$ doctors. Patients arrive at $\lambda = 10$/hour (Poisson). Each doctor's consultation time is exponential with mean 20 minutes ($\mu = 3$/hour per doctor).

(a) Compute $\rho$. Is the system stable?

(b) Use the Colab notebook to compute $P_0$, $L_q$, $W_q$, $L$, and $W$.

(c) What fraction of patients must wait before seeing a doctor?

(d) If the hospital adds a 5th doctor, how do the metrics change?

**Problem 2 — M/M/1/$K$ design.** A small parking lot has $K = 20$ spaces. Cars arrive at $\lambda = 15$/hour and stay an average of 1 hour ($\mu = 1$/hour per space). Model this as M/M/1/$K$ with $\mu$ being the overall departure rate when $n$ cars are present ($\mu_n = n\mu$ — each car departs independently).

*(Note: this is actually M/M/$\infty$/$K$ but think about what changes.)*

(a) What fraction of arriving cars find the lot full?

(b) On average, how many spaces are occupied?

**Problem 3 — System comparison.** A company can choose between two IT support configurations:

- **Option A:** 1 senior technician who resolves tickets at rate $\mu = 8$/hour. Cost: \$80/hour.
- **Option B:** 2 junior technicians, each resolving at rate $\mu = 4$/hour. Cost: \$45/hour each.

Tickets arrive at $\lambda = 6$/hour. Waiting cost is \$30 per ticket per hour.

(a) Compute $L$, $W$, and total cost for each option.

(b) Which option is better? Why does pooling help even though total capacity is the same?

**Problem 4 — Conceptual.** Without computing, rank these three systems from shortest to longest $W_q$. Then verify with the notebook.

- System A: M/M/1, $\lambda = 4$, $\mu = 5$
- System B: M/M/2, $\lambda = 8$, $\mu = 5$ per server
- System C: M/M/4, $\lambda = 16$, $\mu = 5$ per server

(All have $\rho = 0.8$. What's different?)

---

> **This concludes our queuing systems unit.** You now have the tools to model, analyze, and design queuing systems using M/M/1, M/M/$s$, and M/M/1/$K$ models. The key takeaways: congestion is nonlinear, pooling servers is powerful, and queuing theory quantifies the cost-capacity trade-off that drives engineering design decisions.

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- The M/M/s and M/M/1/K queues and capacity design: Hillier & Lieberman, §17.6 (Queueing Models Based on the Birth-and-Death Process); Taha, Ch. 18 (Queuing Systems).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
