# Case Study: Production Bottleneck at Apex Precision Components

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

Apex Precision Components manufactures custom metal brackets for the aerospace industry at its plant in Aurora, Illinois. The production process follows a linear flow: raw stock is cut, then sent to the **CNC milling station** for precision shaping, then on to finishing and inspection. The CNC milling station has been identified as the plant's bottleneck — upstream cutting is fast and downstream finishing has excess capacity, so the milling station dictates the plant's throughput.

Operations Manager Diane Kowalski explains the situation to plant director Frank Reyes during their Monday morning meeting: "We're bleeding money from two sides. First, our WIP inventory at the milling station keeps growing — parts pile up waiting to be machined, and each part sitting in that buffer ties up material cost. Second, when the buffer is full, upstream cutting has to stop, which idles that equipment and its operator."

Frank replies: "I've been hearing complaints from our aerospace customer too. They want us to guarantee a 90-minute turnaround from when a part arrives at the milling station to when it leaves. What percentage of parts are we making that target right now?"

Diane doesn't know, and neither does anyone else — the plant hasn't been tracking queuing metrics. She asks you, the plant's industrial engineering intern, to build a quantitative model of the milling station and evaluate several improvement options.

## Milling Station Data

After a week of time studies and production log analysis, you collect the following data.

### Current Configuration

- **Number of CNC machines:** 1
- **Buffer capacity:** The staging area next to the machine holds at most **8 parts** waiting. Combined with the 1 part on the machine, the system capacity is $K = 9$. When the buffer is full, arriving parts are diverted to a temporary overflow area, which disrupts the cutting station's rhythm and incurs extra handling costs.
- **Parts arrive** from the upstream cutting station following approximately a Poisson process at rate $\lambda = 7$ parts/hour.
- **Milling time** per part is approximately exponentially distributed with mean 7.5 minutes, giving a service rate of $\mu = 8$ parts/hour.

### Cost Data

| Cost Item | Value |
|:--------- |:----- |
| WIP holding cost | $12 per part per hour (material + space + tracking) |
| Cost per blocked part (buffer full) | $45 per occurrence (handling, disruption, delay) |
| CNC machine operating cost | $110/hour (depreciation + maintenance + power) |
| Overtime premium for CNC operator | $65/hour (on top of regular pay, already in the $110) |
| Cost of a 2nd CNC machine (lease + install) | $4,200/month |
| Cost of expanding buffer from 8 to 15 spaces | $800/month (one-time construction amortized) |

The plant operates 8 hours/day, 22 days/month.

---

## Questions

### Part I: Current System — M/M/1/K Analysis

**(a)** Model the milling station as an **M/M/1/$K$** queue with $\lambda = 7$, $\mu = 8$, and $K = 9$. Compute the traffic intensity $\rho = \lambda/\mu$. Note that unlike the standard M/M/1, the M/M/1/$K$ model is stable for any $\rho$. Explain why, in one or two sentences.

**(b)** Compute the steady-state probabilities $P_0, P_1, \ldots, P_9$ using the M/M/1/$K$ formula:

$$P_n = \frac{(1 - \rho) \rho^n}{1 - \rho^{K+1}}, \quad n = 0, 1, \ldots, K$$

Present the results in a table. Also create a bar chart of the distribution. What is the most probable number of parts in the system?

**(c)** Compute the following performance metrics:
   - $P_K$ — the probability the buffer is full (blocking probability)
   - $\lambda_{\text{eff}} = \lambda(1 - P_K)$ — the effective throughput
   - $L$ — average number of parts in the system
   - $W = L / \lambda_{\text{eff}}$ — average time a part spends at the station (via Little's Law)
   - $W_q = W - 1/\mu$ — average waiting time before machining begins
   - $L_q = \lambda_{\text{eff}} \cdot W_q$ — average number of parts waiting

Address Frank's question: what percentage of parts achieve the 90-minute turnaround target? Compute $P(W > 90 \text{ min})$.

**(d)** Compute the **hourly cost** of the current configuration:
   - WIP cost: $c_h \cdot L = \$12 \times L$
   - Blocking cost: $c_b \cdot \lambda \cdot P_K = \$45 \times 7 \times P_K$ (expected blocked parts per hour × cost per occurrence)
   - Machine cost: $110/hour (fixed)

   What is the total hourly operating cost? What fraction of the cost comes from blocking?

### Part II: Improvement Option A — Expand the Buffer

**(e)** Diane proposes expanding the buffer. Re-solve the M/M/1/$K$ model for buffer capacities $K = 9, 12, 15, 18, 21, 25$ (keeping $\lambda = 7$ and $\mu = 8$ fixed). For each $K$, compute $P_K$ (blocking probability), $\lambda_{\text{eff}}$, $L$, and $W$. Present results in a table and plot $P_K$ and $W$ as functions of $K$.

**(f)** What is the **minimum buffer size** $K^*$ needed to ensure the blocking probability is below 1%? Below 0.1%? At these buffer sizes, what is the average number of parts waiting ($L_q$)? Discuss the trade-off: a larger buffer reduces blocking but increases WIP inventory.

### Part III: Improvement Option B — Add a Second Machine

**(g)** Instead of expanding the buffer, Frank is considering leasing a **2nd CNC machine** (identical to the first). Model this as an **M/M/2** queue (infinite capacity, since with 2 machines the buffer is unlikely to fill). With $\lambda = 7$, $\mu = 8$ per machine, and $s = 2$:

   - Compute $\rho$ (utilization per machine)
   - Compute $P_0$, $L_q$, $W_q$, $L$, $W$, and $C(s, \lambda/\mu)$

   Compare the M/M/2 results to the current M/M/1/9 system in a side-by-side table. How much does the 2nd machine improve throughput, waiting time, and WIP?

**(h)** Now compute the **total hourly cost** for the 2-machine system. The blocking cost drops to essentially zero (infinite capacity model), but machine operating cost doubles. Include the lease cost converted to an hourly rate ($4,200/month ÷ 176 hours/month). Compare to the current system's total cost from part (d). Is the 2nd machine cost-justified?

### Part IV: Improvement Option C — Faster Machine

**(i)** A machine tool vendor offers an upgraded spindle that would reduce average milling time from 7.5 minutes to 6 minutes (increasing $\mu$ from 8 to 10 parts/hour). The upgrade costs $1,800/month. Keeping the single-machine, $K = 9$ configuration, re-solve the M/M/1/9 model with $\mu = 10$. Compute all metrics and the total hourly cost (including the upgrade cost as an hourly rate). Compare to the baseline and to Options A and B.

### Part V: Comprehensive Comparison and Recommendation

**(j)** Create a **comprehensive comparison table** showing all four configurations side by side:

| Metric | Current (M/M/1/9) | A: Expand buffer (M/M/1/K*) | B: 2nd machine (M/M/2) | C: Faster machine (M/M/1/9) |
|:-------|:------------------|:---------------------------|:-----------------------|:---------------------------|

Include: $\rho$, $P_K$ (or $P(\text{wait})$), $\lambda_{\text{eff}}$, $L$, $W$, $W_q$, $L_q$, total hourly cost, and monthly investment cost.

**(k)** Using your analysis, write a recommendation for Diane and Frank (half a page). Address: Which option do you recommend and why? What is the expected return on investment? Are there risks or assumptions that should be monitored? What would you recommend if the arrival rate increases to $\lambda = 10$ parts/hour due to a new contract?

---

## Deliverables

1. A written report (PDF or Word) containing your analysis, comparisons, and recommendations.
2. A Google Colab notebook with all computational work, clearly organized with markdown headers for each part.
