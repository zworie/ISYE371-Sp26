# Case Study: Walk-In Clinic Congestion at Huskie Health Services

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

Huskie Health Services (HHS) operates the walk-in clinic at a large midwestern university, providing primary care to the university's 18,000 students. The clinic is open Monday through Friday, 8:00 AM to 5:00 PM, and is the first point of contact for students with non-emergency health concerns — everything from flu symptoms and sports injuries to prescription refills and allergy shots.

Dr. Rachel Nguyen, the clinic director, has called an urgent meeting with the university's Vice President for Student Affairs, Mark Easton. "We're losing students," she says. "They come in, see the wait, and leave without being seen. I've heard from Student Government that students are driving 20 minutes to the urgent care in town instead of using our free clinic. Our problem is congestion, not quality."

Mark responds: "The Provost asked me for a data-driven proposal. We need to know exactly how bad the problem is, what's causing it, and what it would cost to fix. Can you get me something quantitative — not just anecdotes?"

Dr. Nguyen has hired you, a senior ISyE student doing a capstone project, to analyze the clinic's queuing performance and recommend capacity improvements. After two weeks of collecting data from the clinic's electronic check-in system, you have compiled the following.

## Clinic Data

### Current Configuration

The clinic currently operates with **2 providers** (nurse practitioners) during regular hours. Each provider has their own exam room. There is a shared waiting room with seating for 15 patients. Students check in at a kiosk and wait to be called. Service is first-come, first-served.

### Demand Data

Arrival data over 30 weekdays shows that student arrivals follow a Poisson process. The rate varies by time of day:

| Time Block | Avg Arrival Rate ($\lambda$) |
|:---------- |:---------------------------- |
| 8:00 AM – 10:00 AM | 6 patients/hour |
| 10:00 AM – 12:00 PM | 10 patients/hour |
| 12:00 PM – 2:00 PM | 8 patients/hour |
| 2:00 PM – 5:00 PM | 5 patients/hour |

For your primary analysis, Dr. Nguyen asks you to focus on the **peak period (10:00 AM – 12:00 PM)** with $\lambda = 10$ patients/hour.

### Service Data

Consultation times are approximately exponentially distributed. The clinic has tracked 500 recent visits:

- **Mean consultation time:** 10 minutes (i.e., $\mu = 6$ patients/hour per provider)
- **Standard deviation:** approximately 10 minutes (consistent with exponential assumption)

### Cost and Policy Data

- **Provider cost:** $85/hour per nurse practitioner (salary + overhead)
- **Estimated cost of student waiting:** $20/hour per student (based on a Student Affairs valuation that accounts for missed classes, dissatisfaction, and students leaving without being seen)
- **Current clinic capacity:** No hard limit on the queue (waiting room can overflow into the hallway), so model as infinite capacity
- **Abandonment data:** The check-in system shows that approximately 12% of students who arrive during the peak period leave without being seen. Exit surveys indicate most leave after waiting more than 20 minutes.

---

## Questions

### Part I: Analyzing the Current System

**(a)** Model the peak-period clinic as an **M/M/$s$** queue with $s = 2$ providers, $\lambda = 10$/hour, and $\mu = 6$/hour per provider. Verify the stability condition. Compute the utilization $\rho$. Comment on what the utilization value tells Dr. Nguyen about the current state of the clinic.

**(b)** Using the M/M/2 model, compute the following performance metrics:
   - $P_0$ (probability no patients are in the clinic)
   - $L_q$ (average number of patients waiting)
   - $W_q$ (average waiting time before being seen)
   - $L$ (average number of patients in the system)
   - $W$ (average total time in the clinic)
   - $C(s, \lambda/\mu)$ — the probability that an arriving patient must wait (Erlang C)

Present all results in a summary table. Are these numbers consistent with Dr. Nguyen's observation that students are leaving after 20+ minute waits?

**(c)** Using the M/M/2 model, compute $P(W_q > 20 \text{ minutes})$ — the probability that a patient waits more than 20 minutes. Compare this to the observed 12% abandonment rate. Does the model's prediction align with the real-world data?

*Hint:* For M/M/$s$, the conditional wait time given that a customer must wait is exponential with rate $s\mu - \lambda$. So $P(W_q > t) = C(s, \lambda/\mu) \cdot e^{-(s\mu - \lambda)t}$.

### Part II: Capacity Expansion Analysis

**(d)** Dr. Nguyen is considering adding a **3rd provider**. Re-analyze the system as M/M/3 with the same $\lambda = 10$ and $\mu = 6$. Compute all performance metrics from part (b) for the 3-provider system. Present a side-by-side comparison table of the 2-provider vs. 3-provider systems. How much does the 3rd provider reduce $W_q$?

**(e)** Now consider adding a **4th provider** (M/M/4). Compute all metrics again. Create a table showing the progression across $s = 2, 3, 4$ providers. Plot $W_q$ and $L_q$ as functions of the number of providers. Describe the pattern of diminishing returns.

**(f)** Using the cost data (provider cost = $85/hour, waiting cost = $20/hour per student), compute the **total hourly cost** $TC(s) = c_s \cdot s + c_w \cdot L$ for $s = 2, 3, 4, 5$ providers. Which staffing level minimizes total cost during the peak period? Present a cost breakdown table and plot.

### Part III: Sensitivity and What-If Analysis

**(g)** **Sensitivity to arrival rate.** During flu season, the peak arrival rate can increase to $\lambda = 14$ patients/hour. For each staffing level $s = 2, 3, 4$, compute $W_q$ at $\lambda = 6, 8, 10, 12, 14$ patients/hour. Create a plot showing $W_q$ vs. $\lambda$ for each $s$. At what arrival rate does the $s = 3$ system become unstable? What does this tell Dr. Nguyen about seasonal staffing?

**(h)** **Comparing pooled vs. separate systems.** The university is also considering opening a **second satellite clinic** on the other side of campus, staffed with 1 provider each (splitting the student population). Model this as two independent M/M/1 queues, each with $\lambda = 5$/hour and $\mu = 6$/hour. Compare the satellite model's $W_q$ and $L_q$ to the centralized M/M/2 model with $\lambda = 10$ and $\mu = 6$. Which configuration serves students better? Quantify the **pooling advantage**.

**(i)** **Little's Law verification.** Using the M/M/3 results from part (d), verify that $L = \lambda W$ and $L_q = \lambda W_q$ hold. Then use Little's Law in reverse: if Dr. Nguyen's target is $L_q \leq 1$ patient waiting on average, what is the maximum $W_q$ that achieves this target? What is the minimum number of providers needed?

### Part IV: Recommendation

**(j)** Write a one-page memo to Mark Easton (VP for Student Affairs) summarizing your findings and recommending a staffing plan. Your memo should address: (1) why the current system is inadequate, with specific numbers; (2) your recommended staffing level and its expected performance; (3) the cost implications; and (4) a contingency plan for flu season. Use non-technical language — Mark is not an engineer.

---

## Deliverables

1. A written report (PDF or Word) containing your analysis, interpretations, and recommendations.
2. A Google Colab notebook with all computational work, clearly organized with markdown headers for each part.
