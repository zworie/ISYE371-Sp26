# ISYE 371: Probabilistic Operations Research
## Queuing Systems — Session 1: Why Queues? Motivation & Examples

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Opening: You Already Know Queuing

You've been in queues your entire life. This morning, maybe you waited for coffee. Yesterday, you might have waited for a web page to load. Last time you called customer service, you heard: *"Your call is important to us. Please hold."*

Queuing is so universal that we barely notice it — until the wait becomes painful. But here's what makes queuing a rich *engineering* problem: **someone designed that system**, and they made choices about capacity, staffing, and priorities that directly determined your wait time.

As industrial and systems engineers, you will design, analyze, and improve systems where *demand is random* and *service takes time*. Queuing theory gives you the mathematical tools to do this.

---

## 1  Classic Queuing Scenarios

Let's start with five scenarios you can picture immediately. For each, think about: *Who or what is waiting? Who or what provides service? What makes this random?*

### 1.1  The Bank Lobby

A bank branch has 3 teller windows. Customers arrive throughout the day — sometimes one per minute, sometimes nobody for 5 minutes. Each transaction takes a different amount of time: a quick deposit might take 2 minutes, while opening an account takes 15.

**The queue forms** because customers sometimes arrive faster than tellers can serve them.

| Component | In this scenario |
|-----------|-----------------|
| Customers (arrivals) | Bank patrons |
| Server(s) | Teller windows |
| Queue | The line of waiting customers |
| Service | Completing the banking transaction |

**Engineering question:** How many tellers should be staffed during lunch hour to keep the average wait under 5 minutes?

### 1.2  The Emergency Room

Patients arrive at an ER at unpredictable times with varying severity. A trauma case needs immediate attention; a sprained ankle can wait. The ER has limited beds, doctors, and nurses.

| Component | In this scenario |
|-----------|-----------------|
| Customers | Patients |
| Server(s) | Doctors/nurses + treatment rooms |
| Queue | Waiting room |
| Service | Medical treatment |
| Special feature | **Priority** — triage assigns urgency levels |

**Engineering question:** If the ER adds one more treatment room, how much does the average wait for non-critical patients decrease?

### 1.3  The Manufacturing Production Line

Parts arrive at a CNC machining station from an upstream process. The machine processes one part at a time. If the machine is busy, parts wait in a buffer.

| Component | In this scenario |
|-----------|-----------------|
| Customers | Parts/jobs |
| Server(s) | CNC machine |
| Queue | Buffer/WIP inventory |
| Service | Machining operation |

**Engineering question:** How large should the buffer be so that arriving parts are turned away less than 1% of the time?

### 1.4  The Checkout Line at a Grocery Store

Shoppers finish selecting items and join a checkout line. Some stores have a single serpentine line feeding multiple registers; others have a separate line per register.

| Component | In this scenario |
|-----------|-----------------|
| Customers | Shoppers |
| Server(s) | Checkout registers |
| Queue | Line(s) of waiting shoppers |
| Service | Scanning and payment |
| Special feature | **Queue discipline** — single line vs. multiple lines |

**Engineering question:** Is a single serpentine line with 4 registers better or worse than 4 independent lines?

### 1.5  The Highway Toll Plaza

Vehicles approach a toll plaza. Each toll booth processes one vehicle at a time. Before electronic tolling, every car stopped. Now, E-ZPass lanes serve as "fast servers."

| Component | In this scenario |
|-----------|-----------------|
| Customers | Vehicles |
| Server(s) | Toll booths |
| Queue | Line of cars |
| Service | Toll collection |
| Special feature | **Heterogeneous servers** — cash vs. E-ZPass |

**Engineering question:** How many E-ZPass lanes are needed so that 90% of electronic-toll vehicles experience zero wait?

---

## 2  Modern and Non-Obvious Queuing Scenarios

Queuing theory isn't just about people standing in lines. The same mathematical framework applies whenever *entities compete for limited resources under uncertainty*.

### 2.1  Cloud Computing and Web Servers

When you visit a website, your browser sends a request to a server. If the server is busy handling other requests, yours waits in a queue. Cloud platforms like AWS automatically spin up additional servers when demand spikes — this is **dynamic capacity** in queuing language.

| Component | In this scenario |
|-----------|-----------------|
| Customers | HTTP requests / API calls |
| Server(s) | Virtual machines / containers |
| Queue | Request buffer |
| Service | Processing and returning response |

**Engineering question:** How many server instances should auto-scale to maintain sub-200ms response times during peak hours?

### 2.2  Call Centers and Customer Service

A call center routes incoming calls to available agents. Callers who don't reach an agent immediately hear hold music. Some callers **abandon** (hang up) if the wait is too long — a phenomenon called **reneging**.

| Component | In this scenario |
|-----------|-----------------|
| Customers | Callers |
| Server(s) | Customer service agents |
| Queue | Hold queue |
| Special features | **Reneging** (impatient customers), **skill-based routing** |

**Engineering question:** If 5% of callers hang up after 2 minutes on hold, how many agents are needed to keep the abandonment rate below 2%?

### 2.3  Supply Chain: Warehouse Order Fulfillment

Online orders arrive at an Amazon fulfillment center. Robots and human pickers process orders. During Prime Day, arrival rates spike dramatically.

| Component | In this scenario |
|-----------|-----------------|
| Customers | Customer orders |
| Server(s) | Picking stations (human + robot) |
| Queue | Order backlog |
| Service | Pick, pack, and ship |

**Engineering question:** How does next-day delivery promise constrain the minimum number of picking stations?

### 2.4  Healthcare: Organ Transplant Waiting List

Patients needing a kidney transplant are placed on a waiting list. Donor organs become available at random times. Matching rules determine which patient receives each organ.

| Component | In this scenario |
|-----------|-----------------|
| Customers | Patients on the waiting list |
| Server(s) | Available donor organs |
| Queue | The transplant waiting list |
| Special features | **Priority rules** (medical urgency, compatibility), **limited patience** (patient health may deteriorate) |

**Engineering question:** How does expanding the donor pool by 10% affect the median wait time?

### 2.5  Ride-Sharing (Uber/Lyft)

A rider requests a car. The platform searches for a nearby available driver. If no driver is close, the rider waits — and sees a dynamic price (**surge pricing**) designed to attract more drivers and reduce demand simultaneously.

| Component | In this scenario |
|-----------|-----------------|
| Customers | Riders |
| Server(s) | Drivers |
| Queue | Rider wait (implicit, in the app) |
| Special feature | **Pricing as a control mechanism** to manage the queue |

**Engineering question:** How should surge pricing respond to a sudden demand spike (e.g., concert ending) to keep average pickup time under 8 minutes?

### 2.6  Semiconductor Fabrication

A silicon wafer visits dozens of processing stations in a fab. At each station, it may need to wait behind other wafers. The entire fab is a **network of queues** — and a single bottleneck station can slow down the entire production.

| Component | In this scenario |
|-----------|-----------------|
| Customers | Wafers / lots |
| Server(s) | Processing stations (lithography, etching, etc.) |
| Queue | WIP at each station |
| Special feature | **Queuing network** — multiple connected queues |

**Engineering question:** Which station is the bottleneck, and how much does adding a second tool at that station improve fab throughput?

---

## 3  Common Structure: The Anatomy of a Queuing System

Looking across all these examples, every queuing system has the same basic components:

```
                        ┌──────────────────────────────────────────┐
                        │           QUEUING SYSTEM                 │
                        │                                          │
   Arrivals             │    Queue          Server(s)              │    Departures
   ──────────►          │   ┌─┐┌─┐┌─┐     ┌────────┐             │   ──────────►
   (random)             │   │●││●││●│ ──► │ Service │             │   (served)
                        │   └─┘└─┘└─┘     └────────┘             │
                        │                                          │
                        └──────────────────────────────────────────┘
```

Six elements define any queuing system:

### 3.1  Input Process (Arrivals)

How do customers arrive? The key questions are:

- **How are interarrival times distributed?** (e.g., exponential, deterministic, general)
- **Do arrivals come one at a time or in batches?**
- **Is the arrival rate constant or time-varying?**

In many practical systems, arrivals are well-modeled by a **Poisson process** — arrivals occur one at a time, at a constant average rate, independently of each other. We'll formalize this in Session 2.

### 3.2  Service Mechanism

How long does service take? Key questions:

- **How are service times distributed?** (e.g., exponential, deterministic, general)
- **Is service time the same for all customers?**
- **Does the server speed depend on how many customers are waiting?**

### 3.3  Number of Servers

How many servers work in parallel? A single-server system forces all customers through one bottleneck. A multi-server system (like a bank with 3 tellers) can serve multiple customers simultaneously.

### 3.4  System Capacity

Is the queue infinite or finite? An infinite-capacity system lets the line grow without bound (at least in the model). A finite-capacity system **turns away** customers when the queue is full — like a parking garage with limited spaces.

### 3.5  Population Size (Calling Population)

How large is the pool of potential customers? If the population is very large relative to the system (e.g., web users), we model it as **infinite** — arrivals are unaffected by how many customers are already in the system. If the population is small (e.g., 10 machines that may break down), having 3 machines in repair *reduces* the rate at which new breakdowns occur.

### 3.6  Queue Discipline

In what order are waiting customers served?

| Discipline | Rule | Example |
|-----------|------|---------|
| FCFS / FIFO | First come, first served | Bank line, grocery checkout |
| LCFS / LIFO | Last come, first served | Stack of parts, elevator |
| Priority | Highest priority first | ER triage, first-class boarding |
| Random (SIRO) | Service in random order | Some government offices |
| Round Robin | Fixed time slices | CPU scheduling |

Most queuing models assume FCFS, and that's what we'll focus on. Priority queues are an important extension but beyond our scope.

---

## 4  The Fundamental Questions of Queuing Analysis

Across all these scenarios, the same questions keep appearing. These are the **performance metrics** we'll learn to compute:

### Questions about waiting

- **How long** does a customer wait on average before being served? → $W_q$ (average wait in queue)
- **How long** does a customer spend in the system total (waiting + service)? → $W$ (average time in system)

### Questions about congestion

- **How many** customers are waiting in line on average? → $L_q$ (average queue length)
- **How many** customers are in the system total? → $L$ (average number in system)

### Questions about utilization and design

- **How busy** are the servers? → $\rho$ (server utilization)
- **What fraction** of customers must wait? → $P(\text{wait} > 0)$
- **What fraction** of time is the system empty? → $P_0$ (probability of zero customers)
- **What capacity** is needed to meet a service level target?

### The central trade-off

> **Every queuing design problem is a trade-off between the cost of waiting and the cost of capacity.**

More servers → shorter waits → happier customers, but higher staffing/equipment costs.

Fewer servers → longer waits → lower costs, but risk of losing customers or violating service agreements.

Queuing theory quantifies this trade-off so you can make informed decisions rather than guessing.

---

## 5  Where Queuing Theory Fits in This Course

We've been building toward this. Consider the progression:

| Topic | What it gave you |
|-------|-----------------|
| Probability review | Tools for modeling randomness |
| Bayesian modeling | Updating beliefs with data |
| Markov chains (DTMC) | Modeling systems that evolve randomly over discrete time |
| **Markov decision processes** | **Optimal decisions in stochastic systems** |
| **Queuing theory** | **Analyzing systems where random arrivals compete for service** |

Queuing theory uses several tools you've already learned:

- **Exponential distribution** and **Poisson process** (from your probability course)
- **Birth-death processes** — a special class of **continuous-time Markov chains** (extending what you learned about DTMCs)
- **Steady-state analysis** — the same idea as steady-state probabilities $\pi$ in Markov chains

In fact, many basic queues are analyzed by modeling the number of customers in the system as a birth-death Markov chain and finding its steady-state distribution. So your Markov chain knowledge will pay off directly.

---

## 6  A First Look: Why Intuition Fails

Before we develop the theory, let's see why we *need* it — because intuition about queues is often wrong.

### The Utilization Trap

Consider a single-server system where:
- Customers arrive at rate $\lambda = 9$ per hour (on average, one every 6.67 minutes)
- The server processes at rate $\mu = 10$ per hour (on average, 6 minutes per customer)

The server is busy $\lambda/\mu = 90\%$ of the time. That sounds efficient! But the average number of customers in the system turns out to be **9** — and the average time a customer spends in the system is **60 minutes**.

Now change the arrival rate to $\lambda = 5$ per hour (50% utilization). The average number in the system drops to just **1**, and the average time drops to **12 minutes**.

Going from 90% to 50% utilization **cut congestion by a factor of 9**. That's not linear — it's dramatically nonlinear. This is the key insight: **congestion explodes as utilization approaches 100%.**

We will derive these numbers precisely in Session 4. For now, recognize that **you cannot design queuing systems by intuition alone** — the math reveals surprises.

### The Pooling Effect

Another surprise: combining separate queues into one pooled system dramatically improves performance.

Suppose a bank has 2 tellers, each with their own line. A customer picks a line and stays in it. Alternatively, the bank could use a single serpentine line feeding both tellers.

Intuition might say: "Same number of tellers, same total arrival rate — shouldn't it be the same?"

It's not. The pooled system is significantly better, because:
- In separate lines, one teller can be idle while the other has a long line.
- In the pooled system, a teller finishing a customer immediately serves whoever has waited longest, regardless of which "line" they would have been in.

We'll quantify this precisely when we compare M/M/1 systems to M/M/$s$ systems.

---

## 7  Preview of Upcoming Sessions

| Session | Topic | Key questions |
|---------|-------|---------------|
| **1 (Today)** | Motivation & examples | What is a queuing system? Why study it? |
| **2** | Classification & notation (Kendall's notation), probability review | How do we describe and categorize queues? What probability do we need? |
| **3** | Performance metrics & Little's Law | How do we measure queue performance? How are $L$, $W$, $\lambda$ related? |
| **4** | M/M/1 queue: derivation and computation | How do we analyze the simplest queue? |
| **5** | M/M/$s$, M/M/1/$K$, and design applications | Multi-server queues, finite capacity, and engineering design |

---

## Practice: Identifying Queuing Systems

For each scenario below, identify: (a) the customers, (b) the server(s), (c) the queue, (d) any special features (finite capacity, priority, etc.), and (e) one engineering question queuing theory could answer.

**Exercise 1.** A university's IT help desk receives trouble tickets via email. Two technicians work on tickets in the order received. During finals week, tickets arrive much faster than usual.

**Exercise 2.** An automated warehouse uses 5 autonomous guided vehicles (AGVs) to transport pallets between storage locations and the shipping dock. Transport requests arrive randomly. If all AGVs are busy, requests wait in a dispatch queue.

**Exercise 3.** A 3D printing lab has 4 printers. Students submit print jobs online. Each job takes between 30 minutes and 8 hours. The lab operates 24/7 but has a policy: if all printers are occupied AND more than 10 jobs are waiting, new submissions are rejected.

**Exercise 4.** Patients arrive at a COVID testing site. There are 3 testing booths. Patients with appointments are served before walk-ins. On average, 20 patients per hour arrive, and each test takes about 8 minutes.

**Exercise 5.** A cloud-based machine learning platform receives model training jobs from data scientists across a company. Each job requires a GPU. The platform has 8 GPUs. Jobs are queued by submission time, but "production" jobs are prioritized over "experimental" jobs.

---

> **Coming Next (Session 2):** We'll introduce **Kendall's notation** ($A/S/s/K/N/D$) to classify queues precisely, review the **Poisson process** and **exponential distribution** as the building blocks of queuing models, and introduce **birth-death processes** as the Markov chain framework for analyzing queues.

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Why queues form; the anatomy of a queuing system: Hillier & Lieberman, §§17.1–17.3 (Prototype Example; Basic Structure of Queueing Models; Some Common Types of Real Queueing Systems); Taha, Ch. 18 (Queuing Systems).

**Specific results, examples and tools.**

- The notebook simulates queues with NumPy (Harris et al., 2020) and Matplotlib (Hunter, 2007).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
