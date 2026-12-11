# Case Study: Quality Inspection at ChipRight Semiconductor

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

ChipRight Semiconductor manufactures integrated circuits (ICs) at its fabrication plant in Naperville, Illinois. The company supplies chips to automotive electronics manufacturers who demand extremely high quality — defect rates above 3% trigger costly recalls and contract penalties.

Sandra Voss, the Quality Assurance Director, manages a two-stage inspection process. First, wafers go through automated optical inspection (AOI), which is fast but imperfect. Second, a subset of wafers undergo detailed manual inspection, which is slow but considered the ground truth. Sandra wants to use Bayesian analysis to make better decisions about which production lots require detailed manual inspection.

Sandra explains her challenge at the Monday production meeting: "Our AOI system flags wafers as either 'Pass' or 'Fail,' but it's not perfect. Sometimes good wafers get flagged as failures, and sometimes defective wafers slip through as passes. We need a systematic way to update our beliefs about a lot's true defect rate based on what the AOI tells us, so we can make smarter inspection decisions."

## Production and Inspection Data

ChipRight's production process operates in **lots of 500 wafers**. Based on five years of production history, Sandra's team has classified the production process into three possible states:

| Process State | True Defect Rate | Prior Probability |
|:------------- |:---------------- |:----------------- |
| **In Control** | 1% | 0.70 |
| **Marginal** | 5% | 0.20 |
| **Out of Control** | 15% | 0.10 |

The prior probabilities reflect how often each process state has been observed historically.

The AOI system inspects each wafer and reports either "Pass" or "Fail." The AOI system has the following performance characteristics:

| | AOI says "Pass" | AOI says "Fail" |
|:--- |:--- |:--- |
| **Wafer is actually Good** | 0.95 (sensitivity) | 0.05 (false alarm) |
| **Wafer is actually Defective** | 0.10 (miss rate) | 0.90 (detection rate) |

## Cost Structure

- **Manual inspection cost:** $8 per wafer
- **Shipping a defective wafer (undetected):** $500 per wafer (recall + penalty)
- **Discarding a good wafer (false positive from AOI):** $25 per wafer (waste)
- **Full lot manual inspection:** $4,000 per lot (500 wafers × $8)
- **AOI inspection:** Already included in production costs (no additional charge)

---

## Questions

**(a)** Sandra randomly selects a single wafer from a production lot. The AOI reports "Fail." Using Bayes' theorem, compute the posterior probability that this wafer is actually defective. Show your work step by step, clearly identifying:
   - The prior probability that a randomly selected wafer is defective (this depends on the process state — use the law of total probability)
   - The likelihood of AOI reporting "Fail" given the wafer is defective vs. good
   - The posterior probability

**(b)** Now consider the lot-level analysis. Suppose the AOI inspects all 500 wafers in a lot and finds that **30 wafers fail** the AOI test. Using Bayes' theorem, compute the posterior probabilities of each process state (In Control, Marginal, Out of Control) given this AOI evidence.

To do this, compute the likelihood of observing exactly 30 AOI failures in a lot of 500 for each process state. Under each state, the number of AOI failures follows a distribution that combines the true defect rate with the AOI error rates. Specifically:

$$P(\text{AOI Fail}) = P(\text{Defective}) \times 0.90 + P(\text{Good}) \times 0.05$$

Use the binomial distribution for the likelihood of 30 failures out of 500 under each state.

**(c)** Create a Python function that takes the number of AOI failures as input and returns the posterior probabilities of each process state. Generate a plot showing how the posterior probabilities change as the number of AOI failures varies from 0 to 100. At what number of AOI failures does "Out of Control" become the most probable state?

**(d)** Sandra needs a **decision rule**: given the AOI results for a lot, should she send the lot for full manual inspection or ship it directly? Formulate this as a Bayesian decision problem:

   - **Action 1: Ship directly** — Expected cost = expected number of defective wafers shipped × $500
   - **Action 2: Full manual inspection** — Cost = $4,000 (all defects are caught)

Using the posterior probabilities from part (b) (30 AOI failures), compute the expected cost of each action. Which action minimizes expected cost?

**(e)** Find the **critical threshold**: What is the minimum number of AOI failures that should trigger full manual inspection? Plot the expected cost of both actions as a function of the number of AOI failures (from 0 to 100). Identify the crossover point.

**(f)** Sandra's team has developed an **upgraded AOI system** (AOI-2) with improved performance:

| | AOI-2 says "Pass" | AOI-2 says "Fail" |
|:--- |:--- |:--- |
| **Wafer is actually Good** | 0.98 | 0.02 |
| **Wafer is actually Defective** | 0.05 | 0.95 |

The upgrade costs $150,000 per year. Repeat the analysis from parts (b) through (e) with the AOI-2 system. How does the critical threshold change? If ChipRight processes 1,200 lots per year, estimate the annual cost savings from the improved AOI system. Is the upgrade worth the investment?

**(g)** **Sequential Bayesian updating.** Suppose Sandra doesn't inspect all 500 wafers with the AOI at once. Instead, she inspects them one at a time and updates her beliefs after each inspection. Starting from the prior, implement a sequential Bayesian updater that processes one wafer result at a time.

Simulate a lot from the "Marginal" process state (true defect rate 5%). Generate 500 wafer results (each defective with probability 5%, then passed through the AOI). After each AOI result, update the posterior over the three process states. Plot the evolution of the posterior probabilities over the 500 sequential inspections. At what point (how many wafers inspected) is Sandra 90% confident in the correct process state?

**(h)** **Prior sensitivity analysis.** Sandra's boss argues that the prior probabilities are just rough estimates. Investigate how sensitive the Bayesian decision (from part d) is to the prior. Consider three alternative priors:

   - **Optimistic:** In Control = 0.85, Marginal = 0.10, Out of Control = 0.05
   - **Baseline:** In Control = 0.70, Marginal = 0.20, Out of Control = 0.10
   - **Pessimistic:** In Control = 0.50, Marginal = 0.30, Out of Control = 0.20

For each prior, re-derive the critical AOI failure threshold. Present results in a table and discuss. How robust is the inspection decision to prior uncertainty?

---

## Deliverables

1. A written report (PDF or Word) containing your full analysis and recommendations for Sandra.
2. A Google Colab notebook with all computational work, organized with markdown headers.
