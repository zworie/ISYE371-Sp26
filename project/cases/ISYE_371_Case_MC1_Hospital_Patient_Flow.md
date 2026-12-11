# Case Study: Hospital Patient Flow at Midwest Regional Medical Center

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

Dr. Linda Okafor, Chief Medical Officer of Midwest Regional Medical Center (MRMC), is facing growing pressure from the hospital's Board of Directors to improve patient throughput and reduce average length of stay across the facility. MRMC is a 400-bed hospital in the northern Illinois region that serves a diverse patient population across its Emergency Department (ED), Medical/Surgical floors, the Intensive Care Unit (ICU), and a Step-Down Unit (SDU).

During a recent executive meeting, Dr. Okafor presented data showing that patients frequently cycle between units before eventual discharge or, in unfortunate cases, mortality. "We need a systematic way to understand how patients move through our hospital," she said. "If we can model these transitions, we can better predict bed demand, plan staffing, and identify bottlenecks."

She has asked you, the hospital's newly hired operations research analyst, to develop a Markov chain model of patient flow. After two weeks of analyzing Electronic Health Records (EHR) data, you have compiled the following daily transition data based on 10,000 patient-day observations.

## Patient Flow Data

The hospital tracks patients across five states: **Emergency Department (ED)**, **Medical/Surgical (M/S)**, **Intensive Care Unit (ICU)**, **Step-Down Unit (SDU)**, and **Discharged/Deceased (Out)**. Transitions are recorded at the end of each day.

| From \ To     | ED   | M/S  | ICU  | SDU  | Out  |
|:------------- |:---- |:---- |:---- |:---- |:---- |
| **ED**        | 0.10 | 0.45 | 0.15 | 0.05 | 0.25 |
| **M/S**       | 0.00 | 0.50 | 0.05 | 0.10 | 0.35 |
| **ICU**       | 0.00 | 0.10 | 0.55 | 0.20 | 0.15 |
| **SDU**       | 0.00 | 0.05 | 0.05 | 0.40 | 0.50 |
| **Out**       | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 |

Dr. Okafor has also provided the following cost data:

- **ED** daily operating cost per patient: $1,200
- **M/S** daily operating cost per patient: $800
- **ICU** daily operating cost per patient: $3,500
- **SDU** daily operating cost per patient: $1,500

On a typical day, MRMC has the following patient census entering the system: 40 patients in ED, 180 in M/S, 50 in ICU, and 30 in SDU.

---

## Questions

**(a)** Verify that the transition matrix is valid (rows sum to 1). Identify the absorbing state(s) and classify each remaining state as transient. Explain in plain language what the absorbing state represents in this hospital context.

**(b)** Draw a state transition diagram for this Markov chain. Label all transitions with their probabilities. Your diagram should clearly show the direction and magnitude of patient flows.

**(c)** Compute the two-step transition matrix $P^{(2)}$ by hand for a selected subset of transitions (e.g., the row for ICU patients). Then verify your hand calculations using Python (NumPy). Interpret the meaning of $P^{(2)}_{\text{ICU, Out}}$ — what does this probability tell Dr. Okafor about ICU patients?

**(d)** Using Python, compute the $n$-step transition matrices for $n = 1, 2, 3, 5, 7, 10, 15, 20, 30$. Create a plot showing how the probability of being in the **Out** (Discharged/Deceased) state evolves over time for a patient starting in each of the four transient states. What do you observe about the convergence behavior?

**(e)** Since **Out** is an absorbing state, use the fundamental matrix approach to determine:
   1. The expected number of days a patient starting in each unit will spend in each transient state before absorption.
   2. The expected total length of stay (total days in the hospital) for a patient starting in each unit.

Show your derivation of the fundamental matrix $N = (I - Q)^{-1}$, where $Q$ is the transient-to-transient submatrix. Verify computationally.

**(f)** Using the fundamental matrix results from part (e) and the daily operating cost data, compute the expected total cost of care for a patient entering through each unit. Which entry point leads to the highest expected cost? Provide a recommendation to Dr. Okafor about where to focus cost reduction efforts.

**(g)** Dr. Okafor is considering a **new rapid-assessment protocol** in the ED that would change the ED transition probabilities to:

| From ED To | ED   | M/S  | ICU  | SDU  | Out  |
|:---------- |:---- |:---- |:---- |:---- |:---- |
| **ED**     | 0.05 | 0.50 | 0.10 | 0.05 | 0.30 |

(All other rows remain unchanged.) Recompute the fundamental matrix and expected lengths of stay under this new protocol. How much does this protocol reduce the expected length of stay for ED patients? What is the expected cost savings per ED patient?

**(h)** Simulate 1,000 individual patient trajectories starting from the ICU using the original transition matrix. For each simulated patient, record the total length of stay and the sequence of units visited. Plot a histogram of the simulated lengths of stay and compare the simulated mean to the analytical result from part (e). Discuss any discrepancies.

**(i)** Dr. Okafor asks: "If I have the current census of 40 ED, 180 M/S, 50 ICU, and 30 SDU patients today, how many patients should I expect in each unit after 3 days? After 7 days?" Use matrix multiplication with the state distribution vector to answer her question.

---

## Deliverables

1. A written report (PDF or Word) containing your analysis, interpretations, and recommendations.
2. A Google Colab notebook with all computational work, clearly commented and organized with markdown headers for each part.
