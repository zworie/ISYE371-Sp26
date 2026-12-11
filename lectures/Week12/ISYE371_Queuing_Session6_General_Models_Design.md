# ISYE 371: Probabilistic Operations Research
## Queuing Systems — Session 6: Beyond M/M Models, General Queues & Design Optimization

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Where We Stand

In Sessions 1–5, we built a complete toolkit for **M/M-type queues**: M/M/1, M/M/$s$, and M/M/1/$K$. These models assume exponential interarrival *and* service times — a powerful simplification that yields elegant formulas.

But real systems often violate the exponential service assumption:

| System | Service time distribution | Why not exponential? |
|--------|--------------------------|---------------------|
| Automated assembly | Nearly constant (deterministic) | Machines repeat the same operation |
| Hospital consultation | Long-tailed (lognormal or Pareto) | Some patients need much more time |
| Web server | Bimodal (quick cache hit or slow database query) | Two distinct processing modes |
| TSA checkpoint | High variance, right-skewed | Families and secondary screening create outliers |

**Today's agenda:**
1. The **M/G/1 queue** — Poisson arrivals, general service times, 1 server — and the **Pollaczek-Khinchine (P-K) formula**
2. How to handle **G/G/1** and other fully general models using approximations
3. A comprehensive framework for **queuing system design**: optimal servers, capacity sizing, and cost trade-offs

---

## Part I: The M/G/1 Queue

### 1.1  Why Move Beyond Exponential Service?

The exponential distribution has a very specific property: its **coefficient of variation** (CV) is always exactly 1.

$$CV = \frac{\sigma}{\mu_{\text{mean}}} = \frac{1/\mu}{1/\mu} = 1$$

This means the standard deviation *equals* the mean. In many real systems, service times are either:

- **Less variable** than exponential ($CV < 1$): e.g., automated processes, standardized procedures
- **More variable** than exponential ($CV > 1$): e.g., repair times, medical consultations, customer service calls

The M/G/1 model lets us capture any service time distribution, as long as we know its mean and variance.

### 1.2  Setup

| Feature | M/G/1 assumption |
|---------|------------------|
| Arrivals | Poisson with rate $\lambda$ |
| Service times | **General** distribution with mean $E[S] = 1/\mu$ and variance $\text{Var}(S) = \sigma_S^2$ |
| Servers | 1 |
| Capacity | Infinite |
| Discipline | FCFS |
| Stability | $\rho = \lambda / \mu = \lambda \cdot E[S] < 1$ |

The "G" means we don't need to specify the exact distribution — only its first two moments (mean and variance).

### 1.3  The Pollaczek-Khinchine (P-K) Formula

The central result for M/G/1 is a formula for the average number in the queue:

$$\boxed{L_q = \frac{\rho^2 + \lambda^2 \sigma_S^2}{2(1 - \rho)}}$$

Equivalently, using the coefficient of variation $C_S = \sigma_S / E[S] = \sigma_S \mu$:

$$\boxed{L_q = \frac{\rho^2(1 + C_S^2)}{2(1 - \rho)}}$$

This is the **Pollaczek-Khinchine mean value formula**, one of the most important results in queuing theory.

**Once you have $L_q$, everything else follows from Little's Law and the standard relationships:**

$$W_q = \frac{L_q}{\lambda}, \qquad W = W_q + \frac{1}{\mu}, \qquad L = \lambda W$$

### 1.4  What the P-K Formula Tells Us

Compare the M/G/1 formula to the M/M/1 formula for $L_q$:

$$L_q^{\text{M/M/1}} = \frac{\rho^2}{1 - \rho} \qquad \text{vs.} \qquad L_q^{\text{M/G/1}} = \frac{\rho^2}{1-\rho} \cdot \frac{1 + C_S^2}{2}$$

The M/G/1 result is exactly the M/M/1 result **multiplied by a correction factor**:

$$\boxed{\frac{1 + C_S^2}{2}}$$

This correction factor captures the impact of service time variability:

| Service distribution | $C_S$ | Correction factor $(1+C_S^2)/2$ | Effect on $L_q$ |
|---------------------|--------|-------------------------------|-----------------|
| Deterministic (constant) | 0 | $1/2$ | **Half** of M/M/1 |
| Exponential | 1 | $1$ | Same as M/M/1 |
| Erlang-$k$ | $1/\sqrt{k}$ | $(1 + 1/k)/2$ | Between constant and exponential |
| Hyperexponential | $> 1$ | $> 1$ | **Worse** than M/M/1 |
| High-variance (e.g., $C_S = 2$) | 2 | $5/2$ | **2.5× worse** than M/M/1 |

> **Key insight:** Variability in service time is costly. If you can reduce the variance of service (e.g., standardize procedures, automate steps), you can cut average queue length — even without changing the mean service time or adding servers.

### 1.5  Special Cases of M/G/1

**M/D/1 (Deterministic service):** $C_S = 0$

$$L_q = \frac{\rho^2}{2(1 - \rho)}$$

This is exactly half of M/M/1. Deterministic service is the best-case scenario for a single server.

$$W_q^{\text{M/D/1}} = \frac{\rho}{2\mu(1-\rho)} = \frac{1}{2} W_q^{\text{M/M/1}}$$

> **Practical implication:** If you can make your service process perfectly consistent (like an automated machine), you cut queue length in half compared to a variable process with the same average time.

**M/E$_k$/1 (Erlang-$k$ service):** $C_S = 1/\sqrt{k}$

$$L_q = \frac{\rho^2}{1-\rho} \cdot \frac{k+1}{2k}$$

The Erlang-$k$ distribution interpolates between exponential ($k=1$) and deterministic ($k \to \infty$). As $k$ increases, service becomes more predictable and queues shrink.

### 1.6  Worked Example: Comparing Service Distributions

A single CNC machine processes parts at an average rate of $\mu = 12$ parts/hour (mean service time = 5 minutes). Parts arrive at $\lambda = 9$/hour (Poisson).

$\rho = 9/12 = 0.75$

Compute $W_q$ under three different service time assumptions:

| Service type | $C_S$ | $L_q$ | $W_q$ (min) |
|-------------|--------|--------|-------------|
| Deterministic ($C_S = 0$) | 0 | $\frac{0.75^2}{2(0.25)} = 1.125$ | $\frac{1.125}{9} \times 60 = 7.5$ |
| Exponential ($C_S = 1$) | 1 | $\frac{0.75^2}{0.25} = 2.25$ | $\frac{2.25}{9} \times 60 = 15.0$ |
| High-variance ($C_S = 2$) | 2 | $\frac{0.75^2 \times 5}{2 \times 0.25} = 5.625$ | $\frac{5.625}{9} \times 60 = 37.5$ |

**Same arrival rate. Same average service time. But $W_q$ ranges from 7.5 to 37.5 minutes!** The high-variance process creates 5× more waiting than the deterministic one.

---

## Part II: General Models (G/G/1 and Beyond)

### 2.1  The Problem with Full Generality

When both arrival and service processes are general (not Poisson/exponential), the queuing system is no longer a Markov chain. Exact solutions are generally not available.

For G/G/1 and beyond, we rely on:

1. **Approximation formulas** (easy to compute, reasonably accurate)
2. **Simulation** (flexible, can model any complexity, but requires computation)

### 2.2  The Kingman (Allen-Cunneen) Approximation for G/G/1

For a single-server queue with general interarrival times (mean $1/\lambda$, CV = $C_A$) and general service times (mean $1/\mu$, CV = $C_S$):

$$\boxed{W_q^{\text{G/G/1}} \approx \frac{\rho}{1-\rho} \cdot \frac{C_A^2 + C_S^2}{2} \cdot \frac{1}{\mu}}$$

This is known as **Kingman's formula** (or the VUT equation). It says the average wait is the product of three factors:

$$W_q \approx \underbrace{\frac{\rho}{1-\rho}}_{\text{Utilization effect (U)}} \times \underbrace{\frac{C_A^2 + C_S^2}{2}}_{\text{Variability effect (V)}} \times \underbrace{\frac{1}{\mu}}_{\text{Time scale (T)}}$$

**The VUT interpretation:**

| Factor | Meaning | What drives it |
|--------|---------|---------------|
| **V** (Variability) | How unpredictable are arrivals and service? | $C_A^2 + C_S^2$; more variability → longer waits |
| **U** (Utilization) | How busy is the server? | $\rho/(1-\rho)$; higher utilization → longer waits |
| **T** (Time) | What's the time scale of the process? | $1/\mu$; longer average service → longer waits |

> **Why VUT matters for engineers:** You have three levers to reduce waiting — reduce variability, reduce utilization (add capacity), or reduce service time. The VUT formula tells you which lever has the most impact in your specific situation.

### 2.3  Checking the G/G/1 Formula Against Known Results

| Queue | $C_A$ | $C_S$ | VUT formula gives | Exact formula |
|-------|--------|--------|-------------------|---------------|
| M/M/1 | 1 | 1 | $\frac{\rho}{(1-\rho)\mu}$ | $\frac{\rho}{(1-\rho)\mu}$ ✓ exact |
| M/D/1 | 1 | 0 | $\frac{\rho}{2(1-\rho)\mu}$ | $\frac{\rho}{2(1-\rho)\mu}$ ✓ exact |
| M/G/1 | 1 | $C_S$ | $\frac{\rho(1+C_S^2)}{2(1-\rho)\mu}$ | $\frac{\rho(1+C_S^2)}{2(1-\rho)\mu}$ ✓ exact |
| D/D/1 | 0 | 0 | $0$ | $0$ ✓ (no randomness, no queue) |

The formula is exact for all M/G/1 cases and reduces to the correct limit for deterministic systems. For general G/G/1, it's an approximation — typically accurate within 10–20%.

### 2.4  The G/G/$s$ Approximation

For multi-server systems with general distributions, a practical approximation is:

$$W_q^{\text{G/G/s}} \approx W_q^{\text{M/M/s}} \cdot \frac{C_A^2 + C_S^2}{2}$$

That is: compute the M/M/$s$ result (which you know how to do from Session 5), then multiply by the variability correction factor. This is sometimes called the **two-moment approximation**.

### 2.5  When Formulas Aren't Enough: Simulation

Approximation formulas work for single queues or simple networks. For complex systems — queuing networks, priority queues with multiple classes, queues with reneging/balking, time-varying arrivals — **simulation** is the primary tool.

We've already been simulating throughout this course (Sessions 1–5 notebooks). The key advantage of simulation:

- Handles **any** arrival or service distribution
- Models **complex behaviors** (abandonment, jockeying, priorities, batch arrivals)
- Captures **time-varying** demand patterns (e.g., the TSA day-long profile)
- Produces **distributions**, not just averages (critical for service-level targets like "95% of customers wait < 10 minutes")

The key disadvantage: requires careful design (warm-up periods, sufficient run length, replications for confidence intervals).

---

## Part III: Queuing System Design — A Comprehensive Framework

Design problems in queuing ask: **given what we want the system to achieve, what should we build or staff?** This section organizes the major design decisions.

### 3.1  The Central Trade-Off

Every queuing design problem involves the same fundamental tension:

$$\text{Total Cost} = \underbrace{c_s \cdot (\text{capacity})}_{\text{Cost of providing service}} + \underbrace{c_w \cdot L}_{\text{Cost of customers waiting}}$$

More capacity → less waiting → happier customers, but higher operating cost.

Less capacity → more waiting → lower cost, but risk of losing customers, violating SLAs, or system instability.

The **optimal design** minimizes total cost.

### 3.2  Decision Type 1: How Many Servers? (Staffing Problem)

**Given:** Arrival rate $\lambda$, service rate $\mu$ per server, a service level target.

**Find:** Minimum $s$ such that the target is met.

**Common service level targets:**

| Target type | Formula | Typical values |
|------------|---------|----------------|
| Average wait | $W_q \leq T$ | "Average wait under 5 minutes" |
| Probability of waiting | $P(\text{wait} > 0) \leq p$ | "At most 20% of customers wait" |
| Delay probability | $P(W_q > T) \leq p$ | "95% served within 10 minutes" |

**Solution approach for M/M/$s$:**

1. Compute minimum $s$ for stability: $s_{\min} = \lceil \lambda/\mu \rceil + 1$
2. For $s = s_{\min}, s_{\min}+1, \ldots$, compute $W_q$ (or the relevant metric) using M/M/$s$ formulas
3. Stop at the first $s$ that meets the target

**For M/G/$s$ (general service):** Use the approximation $W_q^{\text{M/G/s}} \approx W_q^{\text{M/M/s}} \cdot (1+C_S^2)/2$ and follow the same iterative approach.

> **Example (revisited).** A hospital ER has $\lambda = 10$ patients/hour. Each doctor sees patients at rate $\mu = 3$/hour. Target: $W_q \leq 15$ minutes.
>
> With exponential service ($C_S = 1$): need $s = 5$ doctors.
>
> But if consultation times are high-variance ($C_S = 1.5$): the correction factor is $(1 + 2.25)/2 = 1.625$. The same $s = 5$ gives $W_q \approx 1.625 \times 15 = 24.4$ minutes — target missed! Need $s = 6$.
>
> **Lesson:** Ignoring service variability leads to under-staffing.

### 3.3  Decision Type 2: What Capacity? (Buffer Sizing)

**Given:** $\lambda$, $\mu$, $s$ (fixed), a loss rate target.

**Find:** Minimum system capacity $K$ such that $P_K \leq \epsilon$.

This applies to M/M/$s$/$K$ systems (finite capacity) — parking lots, hospital beds, call center hold queues, manufacturing buffers.

**Solution approach:** Sweep $K$ upward from $s$ and compute $P_K$ until the target is met. (See Session 5, Section 3.2 for the M/M/1/$K$ version.)

**Key insight:** The required $K$ is very sensitive to $\rho$:

| $\rho$ | $K$ for $P_K \leq 1\%$ (M/M/1/$K$) |
|--------|-------------------------------------|
| 0.5 | 7 |
| 0.7 | 11 |
| 0.8 | 15 |
| 0.9 | 29 |
| 0.95 | 58 |

At high utilization, you need enormous buffers to keep the loss rate low. This is another manifestation of the nonlinear congestion effect.

### 3.4  Decision Type 3: What Service Rate? (Speed vs. Cost)

**Given:** $\lambda$, $s$ (fixed), a performance target.

**Find:** Minimum $\mu$ such that the target is met.

This arises when choosing between equipment options (faster machine at higher cost) or setting staffing standards.

**For M/M/1 with $W_q \leq T$ target:**

$$W_q = \frac{\rho}{\mu - \lambda} \leq T \quad \Longrightarrow \quad \mu \geq \frac{\lambda + \sqrt{\lambda^2 + 4\lambda/T}}{2}$$

(From solving the quadratic $\mu^2 - \lambda\mu - \lambda/T \leq 0$.)

**With general service (M/G/1):** The P-K formula gives:

$$W_q = \frac{\lambda(E[S^2])}{2(1-\rho)} \leq T$$

Since $E[S^2] = \sigma_S^2 + (1/\mu)^2$, changing $\mu$ while keeping $C_S$ fixed changes both $\rho$ and $E[S^2]$.

### 3.5  Decision Type 4: Optimal Cost Design

**Given:** $\lambda$, $\mu$, cost per server $c_s$, cost of waiting per customer-hour $c_w$.

**Find:** $s^*$ that minimizes total cost $TC(s) = c_s \cdot s + c_w \cdot L(s)$.

**Approach:**

1. Compute $L(s)$ for each feasible $s$ using the appropriate queuing model
2. Compute $TC(s) = c_s \cdot s + c_w \cdot L(s)$
3. Select $s^* = \arg\min_s TC(s)$

This was introduced in Session 5, Section 3.3. Here we extend it:

**Variation — including the cost of lost customers (M/M/$s$/$K$):**

$$TC(s, K) = c_s \cdot s + c_w \cdot L + c_{\text{loss}} \cdot \lambda P_K$$

where $c_{\text{loss}}$ is the cost per lost customer (e.g., lost revenue, goodwill cost). Now we optimize over *both* $s$ and $K$.

**Variation — including service rate choice:**

If we can choose between server types with different $(\mu_i, c_{s,i})$ pairs, the problem becomes:

$$\min_i \left\{ c_{s,i} \cdot s_i^* + c_w \cdot L_i \right\}$$

where $s_i^*$ is the optimal number of type-$i$ servers.

### 3.6  Decision Type 5: Pooling vs. Separation

**Given:** Total demand $\lambda$, $s$ servers, two possible configurations:
- **Pooled:** One queue feeding all $s$ servers (M/M/$s$)
- **Separate:** $s$ independent M/M/1 queues, each with arrival rate $\lambda/s$

**Which is better?** Always pooled — we proved this in Session 1 and quantified it in Session 5. The pooling benefit is:

$$\frac{W_q^{\text{separate}}}{W_q^{\text{pooled}}} \approx s \quad \text{(for large $s$ and high $\rho$)}$$

**But there are reasons to separate:**

- **Physical constraints:** Servers are in different locations (e.g., different terminals at an airport)
- **Specialization:** Different customer types need different service (e.g., PreCheck vs. standard screening)
- **Fairness:** Customers perceive separate lines as "fairer" (no one joins behind you and gets served first)

The design decision is: **quantify the pooling benefit, then decide if the reasons to separate outweigh it.**

### 3.7  Decision Type 6: What Variability Level? (Process Improvement)

The P-K and VUT formulas reveal that **reducing variability** is often the cheapest way to reduce waiting.

$$L_q^{\text{M/G/1}} = \frac{\rho^2(1 + C_S^2)}{2(1 - \rho)}$$

If you can cut $C_S$ in half (e.g., from 1.5 to 0.75), you reduce $L_q$ by:

$$\frac{1 + 0.75^2}{1 + 1.5^2} = \frac{1.5625}{3.25} = 0.48$$

A 52% reduction in $L_q$ — **without adding any capacity or changing the mean service time.**

**Practical strategies to reduce $C_S$:**

- Standardize procedures (checklists, SOPs)
- Automate repetitive tasks
- Separate simple and complex jobs into different streams (reduces within-stream variance)
- Train workers to reduce skill-dependent variability
- Pre-process (e.g., TSA PreCheck eliminates divesting steps, reducing both mean and variance)

---

## Summary: The Complete Queuing Design Toolkit

| Decision | Key formula / approach | Model |
|----------|----------------------|-------|
| **How many servers?** | Sweep $s$: find min $s$ s.t. $W_q \leq T$ | M/M/$s$ or M/G/$s$ approx |
| **What capacity?** | Sweep $K$: find min $K$ s.t. $P_K \leq \epsilon$ | M/M/$s$/$K$ |
| **What service rate?** | Solve $W_q(\mu) \leq T$ for $\mu$ | M/M/1 or M/G/1 (P-K) |
| **Minimize cost?** | $\min_s \; c_s \cdot s + c_w \cdot L(s)$ | Any model |
| **Pool or separate?** | Compare M/M/$s$ vs. $s \times$ M/M/1 | Analytical + judgment |
| **Reduce variability?** | $L_q \propto (1 + C_S^2)/2$; target $C_S$ reduction | M/G/1 (P-K) |
| **Complex system?** | Simulation | SimPy, custom code |

### Formula Reference Card

| Model | $L_q$ | Stability |
|-------|--------|-----------|
| **M/M/1** | $\frac{\rho^2}{1-\rho}$ | $\rho < 1$ |
| **M/M/$s$** | $C(s,a) \cdot \frac{\rho}{1-\rho}$ | $\rho = \lambda/(s\mu) < 1$ |
| **M/M/1/$K$** | $L - (1 - P_0)$, where $L = \frac{\rho}{1-\rho} - \frac{(K+1)\rho^{K+1}}{1-\rho^{K+1}}$ | Always stable |
| **M/G/1** | $\frac{\rho^2(1+C_S^2)}{2(1-\rho)}$ | $\rho < 1$ |
| **M/D/1** | $\frac{\rho^2}{2(1-\rho)}$ | $\rho < 1$ |
| **G/G/1** (approx) | $\frac{\rho^2(C_A^2+C_S^2)}{2(1-\rho)}$ | $\rho < 1$ |
| **G/G/$s$** (approx) | $L_q^{\text{M/M/s}} \cdot \frac{C_A^2+C_S^2}{2}$ | $\rho < 1$ |

---

## Practice Problems

**Problem 1 — P-K formula.** An automated teller machine (ATM) serves customers at a constant rate of 2 minutes per transaction ($\mu = 30$/hr, $C_S = 0$). Customers arrive at $\lambda = 24$/hr.

(a) Compute $\rho$.

(b) Compute $L_q$ and $W_q$ using the M/G/1 formula with $C_S = 0$ (i.e., M/D/1).

(c) Compare to M/M/1 ($C_S = 1$). How much worse is the variable system?

**Problem 2 — Variability impact.** A repair shop fixes machines with mean time 45 minutes ($\mu = 80/60$ per hr). Machines break down following a Poisson process at rate $\lambda = 1$/hr. Compute $W_q$ for three scenarios: $C_S = 0.5$, $C_S = 1.0$, $C_S = 2.0$.

**Problem 3 — G/G/1 approximation.** A factory workstation has interarrival times with mean 8 minutes and standard deviation 6 minutes ($C_A = 6/8 = 0.75$). Service times have mean 6 minutes and standard deviation 4 minutes ($C_S = 4/6 = 0.67$). Use Kingman's formula to estimate $W_q$.

**Problem 4 — Staffing with variability.** A call center has $\lambda = 60$ calls/hr. Average call duration is 4 minutes ($\mu = 15$/hr), but the standard deviation is 6 minutes ($C_S = 6/4 = 1.5$). Find the minimum $s$ such that $W_q \leq 2$ minutes, using the G/G/$s$ approximation.

**Problem 5 — Design optimization.** A warehouse has $\lambda = 20$ orders/hr. Picking time is exponential with mean 12 minutes ($\mu = 5$/hr). Cost per picker is \$25/hr. Cost of waiting is \$40 per order-hour. Find the optimal number of pickers. Then re-solve assuming picking time has $C_S = 0.5$ (more standardized process). How does the optimal staffing change?

**Problem 6 — Variability reduction.** A hospital check-in desk has $\lambda = 40$ patients/hr, $\mu = 50$/hr, and current $C_S = 1.8$ (high variability due to complex paperwork). A new electronic pre-registration system would reduce $C_S$ to 0.6 without changing the mean. Compute $L_q$ before and after. What is the percentage improvement?

---

> **This completes our queuing systems unit.** You now have tools spanning from basic M/M/1 through general G/G/$s$ approximations, along with a systematic framework for designing queuing systems. The key lessons: variability matters as much as capacity, the P-K formula quantifies this precisely, and every design problem is ultimately a trade-off between cost and performance.

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Queues with nonexponential distributions, G/G/s approximations and design optimization: Hillier & Lieberman, §17.7 (Queueing Models Involving Nonexponential Distributions) and Ch. 26 (The Application of Queueing Theory); Taha, Ch. 18 (Queuing Systems).

**Specific results, examples and tools.**

- Kingman's heavy-traffic approximation is from Kingman (1961).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
