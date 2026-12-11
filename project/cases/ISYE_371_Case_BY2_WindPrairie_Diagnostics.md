# Case Study: Equipment Failure Diagnostics at WindPrairie Energy

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

WindPrairie Energy operates a wind farm with 60 turbines across a stretch of farmland in LaSalle County, Illinois. Each turbine is a complex machine with multiple subsystems that can fail, and diagnosing the root cause of a failure is both time-consuming and expensive. The maintenance team, led by Chief Technician Marcus Cole, must decide which diagnostic tests to run when a turbine goes down, and in what order.

Marcus describes the situation to the Operations Manager, Keiko Tanaka: "When a turbine shuts down, we get an alarm code, but that code only tells us the symptom — not the cause. The actual failure could be in the gearbox, the generator, the pitch system, or the control electronics. Each diagnostic test costs money and takes time, and every hour a turbine is down costs us revenue. I need a systematic approach to figure out what's wrong as efficiently as possible."

Keiko replies: "Can we use Bayesian reasoning? Start with what we know from historical data about failure frequencies, then update our beliefs as diagnostic test results come in?"

## Failure and Diagnostic Data

When a turbine triggers a **High-Vibration Alarm** (the most common alarm type), the root cause is one of four subsystems:

| Root Cause | Prior Probability | Repair Cost | Repair Time (hours) |
|:---------- |:----------------- |:----------- |:------------------- |
| **Gearbox (G)** | 0.35 | $45,000 | 48 |
| **Generator (E)** | 0.25 | $30,000 | 24 |
| **Pitch System (P)** | 0.25 | $12,000 | 12 |
| **Control Electronics (C)** | 0.15 | $5,000 | 6 |

The priors are based on five years of maintenance records across the fleet.

Marcus has three diagnostic tests available, each providing partial information about the root cause:

### Test 1: Oil Particulate Analysis ($800, 2 hours)
Examines gearbox oil for metal particles. Results: **Positive** (particles detected) or **Negative**.

| Root Cause | P(Positive) | P(Negative) |
|:---------- |:----------- |:----------- |
| Gearbox | 0.90 | 0.10 |
| Generator | 0.15 | 0.85 |
| Pitch System | 0.05 | 0.95 |
| Control Electronics | 0.02 | 0.98 |

### Test 2: Electrical Signature Analysis ($1,200, 3 hours)
Monitors electrical patterns during a brief restart attempt. Results: **Abnormal** or **Normal**.

| Root Cause | P(Abnormal) | P(Normal) |
|:---------- |:----------- |:--------- |
| Gearbox | 0.10 | 0.90 |
| Generator | 0.85 | 0.15 |
| Pitch System | 0.20 | 0.80 |
| Control Electronics | 0.70 | 0.30 |

### Test 3: Blade Pitch Response Test ($600, 1.5 hours)
Commands pitch changes and measures blade response. Results: **Sluggish** or **Normal**.

| Root Cause | P(Sluggish) | P(Normal) |
|:---------- |:----------- |:--------- |
| Gearbox | 0.05 | 0.95 |
| Generator | 0.10 | 0.90 |
| Pitch System | 0.92 | 0.08 |
| Control Electronics | 0.35 | 0.65 |

**Revenue lost per hour of downtime:** $180 per turbine (based on average wind conditions and electricity prices).

---

## Questions

**(a)** Turbine #17 has triggered a High-Vibration Alarm. Marcus runs **Test 1 (Oil Particulate Analysis)** first and the result is **Positive**. Using Bayes' theorem, compute the posterior probability of each root cause given this test result. Show your complete Bayesian update calculation. Which root cause is now most likely?

**(b)** Continuing from part (a), Marcus then runs **Test 2 (Electrical Signature Analysis)** and the result is **Normal**. Perform a second Bayesian update using the posterior from part (a) as your new prior. What are the updated probabilities? How has the diagnostic picture changed?

**(c)** Finally, Marcus runs **Test 3 (Blade Pitch Response)** and the result is **Normal**. Perform a third Bayesian update. Present a summary table showing the evolution of posterior probabilities after each test. Create a bar chart showing the posterior distribution at each stage (prior, after Test 1, after Test 2, after Test 3).

**(d)** What is the total cost (diagnostic test costs + downtime cost during testing) Marcus has incurred to reach this diagnosis? If Marcus is now confident enough to proceed with repair, what is the expected total cost of the incident (diagnostics + downtime during diagnostics + repair cost + downtime during repair)?

**(e)** **Fleet-level analysis.** Over the past year, WindPrairie recorded 85 High-Vibration Alarms across the fleet. Marcus has data on the first test result for each alarm. Here is the summary:

| | Oil Positive | Oil Negative | Total |
|:--- |:--- |:--- |:--- |
| Actual Gearbox | 27 | 3 | 30 |
| Actual Generator | 3 | 18 | 21 |
| Actual Pitch System | 1 | 20 | 21 |
| Actual Control Electronics | 0 | 13 | 13 |
| **Total** | **31** | **54** | **85** |

Using this empirical data, compute the **empirical conditional probabilities** (e.g., P(Positive | Gearbox)) and compare them to the assumed likelihoods in the Test 1 table above. Are the assumed likelihoods accurate? If not, use the empirical data to update the likelihood table and re-solve part (a). How do the posteriors change?

**(f)** **Prior updating over time (Empirical Bayes).** As WindPrairie accumulates more data, the prior probabilities should be updated. Using the fleet data from part (e), compute updated prior probabilities based on observed failure frequencies. Then, using these updated priors and the empirical likelihoods, repeat the full three-test diagnostic sequence from parts (a)-(c) for a new alarm with results: Oil Positive, Electrical Abnormal, Pitch Normal. Compare the final posteriors under the original and updated priors. How much difference does the prior make when you have three tests' worth of evidence?

---

## Deliverables

1. A written report (PDF or Word) containing your full diagnostic analysis and recommendations for Marcus and Keiko.
2. A Google Colab notebook with all computational work, organized with markdown headers.
