# ISYE 371: Probabilistic Operations Research

# **DECISION ANALYSIS — Making Decisions Under Uncertainty**

**Northern Illinois University** · Department of Industrial and Systems Engineering · Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Learning Objectives

By the end of this lecture, you will be able to:

1. Understand the fundamental elements of a decision problem: alternatives, states of nature, and payoffs
2. Apply decision-making criteria (Maximin, Maximax, Maximum Likelihood, Bayes' Decision Rule)
3. Use Bayesian inference to update probabilities with new information (experimentation)
4. Calculate the Expected Value of Perfect Information (EVPI) and Expected Value of Experimentation (EVE)
5. Construct and analyze decision trees for sequential decision problems

*Reference: Hillier & Lieberman, Introduction to Operations Research, Chapter 16*

---

## 1. A Prototype Example: The Goferbroke Company


### 1.1 The Scenario

The **Goferbroke Company** owns a tract of land that may contain oil. A consulting geologist has provided an estimate that there is **one chance in four (25%)** of finding oil.

Because of this prospect, another oil company has offered to purchase the land for **$90,000**. However, Goferbroke is considering holding the land to drill for oil itself:

| Scenario | Detail |
|:---|:---|
| **If oil is found:** | Revenue = $800,000; Cost of drilling = $100,000 |
| **Net profit if oil:** | **$700,000** = $800,000 − $100,000 |
| **If land is dry:** | **−$100,000** (drilling cost is lost) |
| **If land is sold:** | **$90,000** guaranteed, regardless of oil |

**The question:** Should Goferbroke drill for oil or sell the land?

### 1.2 Decision Analysis Terminology

As we discuss this problem, several key concepts emerge naturally:

> **📖 Key Terminology**
>
> **Decision Maker:** The individual or group responsible for making the decision (Goferbroke's management).
>
> **Alternatives (Actions):** The options available to the decision maker. Here: (1) Drill for oil, or (2) Sell the land.
>
> **States of Nature:** The possible outcomes of the uncertain event that affect the payoff. Here: (1) Oil (land contains oil), or (2) Dry (land has no oil). The decision maker does *not* control these.
>
> **Payoff:** The resulting profit/loss for each combination of alternative and state of nature.
>
> **Prior Probabilities:** Initial probability estimates for each state of nature before any experimentation. Here: P(Oil) = 1/4, P(Dry) = 3/4.
>
> **Payoff Table:** A table that organizes the payoffs for each alternative–state combination.

*Table 1. Prospective Profits for the Goferbroke Company (in $thousands)*

| Alternative | Oil | Dry |
|:---|:---:|:---:|
| Drill for oil | $700 | −$100 |
| Sell the land | $90 | $90 |
| **Prior Probability** | **0.25 (1 in 4)** | **0.75 (3 in 4)** |

---

## 2. Decision Making Without Experimentation

Given only the payoff table and prior probabilities, how should we decide? We present four classical criteria.

### 2.1 Maximin Payoff Criterion (Conservative / Pessimistic)

**Philosophy:** Protect against the worst case. For each alternative, identify the **minimum** payoff across all states of nature, then choose the alternative with the **maximum** of these minimums.

| Alternative | Oil | Dry | Minimum Payoff |
|:---|:---:|:---:|:---:|
| Drill for oil | $700 | −$100 | −$100 |
| Sell the land | $90 | $90 | **$90 ← Maximum** |

**Decision: Sell the land.** The worst case for selling ($90K) is better than the worst case for drilling (−$100K).

*Critique: This criterion completely ignores the probabilities and the potential upside of drilling. It is very conservative.*

### 2.2 Maximax Payoff Criterion (Optimistic)

**Philosophy:** Go for the best possible outcome. For each alternative, identify the **maximum** payoff, then choose the alternative with the **maximum** of these maximums.

| Alternative | Oil | Dry | Maximum Payoff |
|:---|:---:|:---:|:---:|
| Drill for oil | $700 | −$100 | **$700 ← Maximum** |
| Sell the land | $90 | $90 | $90 |

**Decision: Drill for oil.** The best possible outcome from drilling ($700K) far exceeds the best from selling ($90K).

*Critique: This criterion also ignores probabilities and the significant downside risk. It is overly optimistic.*

### 2.3 Maximum Likelihood Criterion

**Philosophy:** Focus on the **most likely** state of nature and choose the best alternative for that state.

The most probable state is **Dry** with P(Dry) = 0.75. Given this state:

| Alternative | Payoff if Dry (most likely) |
|:---|:---:|
| Drill for oil | −$100 |
| Sell the land | **$90 ← Best** |

**Decision: Sell the land.**

*Critique: This ignores all information about less likely states. What if Oil had P = 0.49? It would still be ignored under this rule.*

### 2.4 Bayes' Decision Rule (Expected Value Criterion)

> **📖 Bayes' Decision Rule**
>
> For each alternative, compute the **expected payoff (EP)** by weighting each payoff by the prior probability of its corresponding state of nature. Then choose the alternative with the largest expected payoff.
>
> **EP(alternative) = Σ [Payoff × P(state)]**

**Calculation:**

$$\text{EP(Drill)} = (0.25)(700) + (0.75)(-100) = 175 - 75 = \$100 \text{ thousand}$$

$$\text{EP(Sell)} = (0.25)(90) + (0.75)(90) = 22.5 + 67.5 = \$90 \text{ thousand}$$

| Alternative | Oil (p=0.25) | Dry (p=0.75) | Expected Payoff |
|:---|:---:|:---:|:---:|
| Drill for oil | $700 | −$100 | **$100 ← Maximum** |
| Sell the land | $90 | $90 | $90 |

**Decision: Drill for oil.** The expected payoff of drilling ($100K) exceeds that of selling ($90K) by $10K.

*Note: Bayes' decision rule uses ALL information—both the payoffs and the probabilities. It is optimal in the long run if the same type of decision were repeated many times.*

### 2.5 Summary: Comparing the Criteria

| Criterion | Decision | Philosophy |
|:---|:---:|:---|
| Maximin | Sell | Pessimistic (worst-case protection) |
| Maximax | Drill | Optimistic (best-case pursuit) |
| Maximum Likelihood | Sell | Focus on most probable state |
| Bayes' Decision Rule | Drill | Maximize long-run expected payoff |


---

## 3. The Value of Information

### 3.1 Expected Value of Perfect Information (EVPI)

Before spending money on experimentation, we should ask: *how much is information worth?*

> **📖 Expected Value of Perfect Information (EVPI)**
>
> EVPI tells us the maximum amount a rational decision maker should be willing to pay for perfect information about the true state of nature.
>
> **EVPI = EP(with perfect info) − EP(without perfect info)**

**Step 1: EP with perfect information**

If we knew the state of nature before deciding, we would always choose the best action for that state:

| State of Nature | Best Alternative | Payoff | Probability |
|:---|:---:|:---:|:---:|
| Oil | Drill | $700 | 0.25 |
| Dry | Sell | $90 | 0.75 |

$$\text{EP(with perfect info)} = (0.25)(700) + (0.75)(90) = 175 + 67.5 = \$242.5 \text{ thousand}$$

**Step 2: EP without perfect information**

From Bayes' Decision Rule: EP(Drill) = **$100 thousand**

**Step 3: EVPI**

$$\text{EVPI} = 242.5 - 100 = \$142.5 \text{ thousand}$$

**Interpretation:** We should never pay more than $142,500 for any information about the state of nature.

---

## 4. Decision Making with Experimentation


### 4.1 The Seismic Survey Option

Goferbroke can conduct a **seismic survey** at a cost of **$30,000** before deciding whether to drill or sell. The survey produces one of two findings:

| Finding | Meaning |
|:---|:---|
| **USS** (Unfavorable Seismic Soundings) | Oil is fairly unlikely |
| **FSS** (Favorable Seismic Soundings) | Oil is fairly likely |

**Conditional (Likelihood) Probabilities from historical data:**

| | P(USS \| State) | P(FSS \| State) |
|:---|:---:|:---:|
| State = Oil | 0.4 | 0.6 |
| State = Dry | 0.8 | 0.2 |

Read carefully: If there *is* oil, the survey gives an unfavorable reading 40% of the time (it's not perfect!). If the land *is* dry, the survey correctly gives an unfavorable reading 80% of the time.

### 4.2 Computing Posterior Probabilities via Bayes' Theorem

We want to **reverse the direction of conditioning**: given the survey result, what is the updated probability of Oil vs. Dry?

> **📖 Bayes' Theorem**
>
> $$P(\text{State} \mid \text{Finding}) = \frac{P(\text{Finding} \mid \text{State}) \times P(\text{State})}{P(\text{Finding})}$$
>
> where $P(\text{Finding}) = \sum_{\text{all states}} P(\text{Finding} \mid \text{State}) \times P(\text{State})$

#### Case 1: Given USS (Unfavorable Seismic Soundings)

*Table 2. Posterior Probability Computation Given USS*

| State | Prior P(State) | Likelihood P(USS\|State) | Joint Probability | Posterior P(State\|USS) |
|:---|:---:|:---:|:---:|:---:|
| Oil | 0.25 | 0.4 | 0.25 × 0.4 = 0.10 | 0.10 / 0.70 = 1/7 ≈ 0.143 |
| Dry | 0.75 | 0.8 | 0.75 × 0.8 = 0.60 | 0.60 / 0.70 = 6/7 ≈ 0.857 |
| **Total** | | | **P(USS) = 0.70** | **1.000** |

After an unfavorable survey result, the probability of oil **drops from 25% to about 14.3%**. The survey significantly reduces our belief in oil being present.

#### Case 2: Given FSS (Favorable Seismic Soundings)

*Table 3. Posterior Probability Computation Given FSS*

| State | Prior P(State) | Likelihood P(FSS\|State) | Joint Probability | Posterior P(State\|FSS) |
|:---|:---:|:---:|:---:|:---:|
| Oil | 0.25 | 0.6 | 0.25 × 0.6 = 0.15 | 0.15 / 0.30 = 1/2 = 0.500 |
| Dry | 0.75 | 0.2 | 0.75 × 0.2 = 0.15 | 0.15 / 0.30 = 1/2 = 0.500 |
| **Total** | | | **P(FSS) = 0.30** | **1.000** |

After a favorable survey result, the probability of oil **increases from 25% to 50%**. Now it's a coin flip!

### 4.3 Optimal Policy with Experimentation

Now apply Bayes' Decision Rule using the posterior probabilities for each survey outcome:

**If USS (unfavorable):**

$$\text{EP(Drill} \mid \text{USS)} = \tfrac{1}{7}(700) + \tfrac{6}{7}(-100) = 100 - 85.71 = \$14.29\text{K}$$

$$\text{EP(Sell} \mid \text{USS)} = \tfrac{1}{7}(90) + \tfrac{6}{7}(90) = \$90\text{K}$$

**Optimal action if USS: Sell the land** (EP = $90K)

**If FSS (favorable):**

$$\text{EP(Drill} \mid \text{FSS)} = \tfrac{1}{2}(700) + \tfrac{1}{2}(-100) = 350 - 50 = \$300\text{K}$$

$$\text{EP(Sell} \mid \text{FSS)} = \tfrac{1}{2}(90) + \tfrac{1}{2}(90) = \$90\text{K}$$

**Optimal action if FSS: Drill for oil** (EP = $300K)

*Table 4. Optimal Policy with Experimentation*

| Survey Finding | Optimal Action | EP (excl. survey cost) | EP (incl. survey cost) |
|:---|:---:|:---:|:---:|
| USS (P = 0.70) | Sell the land | $90 | $90 − $30 = $60 |
| FSS (P = 0.30) | Drill for oil | $300 | $300 − $30 = $270 |

### 4.4 Expected Value of Experimentation (EVE)

Is the $30,000 survey worth it?

**EP with experimentation (before subtracting survey cost):**

$$= P(\text{USS}) \times \text{EP(optimal} \mid \text{USS)} + P(\text{FSS}) \times \text{EP(optimal} \mid \text{FSS)}$$

$$= (0.70)(90) + (0.30)(300) = 63 + 90 = \$153 \text{ thousand}$$

**EP without experimentation:** $100 thousand (from Bayes' Rule in Section 2.4)

> **Expected Value of Experimentation (EVE)**
>
> $$\text{EVE} = \text{EP(with experimentation)} - \text{EP(without experimentation)} = 153 - 100 = \$53\text{K}$$
>
> Since EVE ($53K) > cost of survey ($30K), **the survey is worth conducting!**
>
> Net gain from experimentation = $53K − $30K = **$23K**

**Overall expected payoff with the survey strategy:**

$$\text{EP} = \$153\text{K} - \$30\text{K (survey cost)} = \$123 \text{ thousand}$$

(compared to $100K without the survey)

---

## 5. Decision Trees


### 5.1 Components of a Decision Tree

> **📖 Decision Tree Elements**
>
> **■ Decision Node (Square):** A point where the decision maker chooses an action.
>
> **● Event/Chance Node (Circle):** A point where a random event occurs (nature "chooses" the state).
>
> **─ Branch:** A line representing an alternative (from decision node) or an outcome (from chance node).
>
> **Payoff:** The value at each terminal node (rightmost endpoint).
>
> **Backward Induction:** Solve right-to-left: at chance nodes compute expected value; at decision nodes pick the maximum. Dashed lines indicate rejected branches.

### 5.2 Decision Tree — First Goferbroke Problem (No Survey)

The simple decision tree for the first problem (drill vs. sell without the survey option):

![Decision Tree — Simple (No Survey)](tree_simple.png)

The backward induction yields EP = $100K at the decision node, confirming the Bayes' Rule result: **Drill.**

### 5.3 Decision Tree — Full Goferbroke Problem (With Survey Option)

The complete decision tree includes the survey option at the first decision node:

![Decision Tree — Full (With Survey)](tree_full.png)

**Reading the tree (backward induction):**

1. **Rightmost chance nodes:** Compute expected payoffs at each Oil/Dry chance node using posterior probabilities.
2. **Decision nodes after survey:** At each USS/FSS decision node, pick the action with the higher EP. The rejected branch is shown as a dashed line.
3. **Survey chance node:** Compute EP = P(USS) × EP(best|USS) + P(FSS) × EP(best|FSS) = (0.70)(60) + (0.30)(270) = **$123K**.
4. **Root decision node:** Compare Survey ($123K) vs. No Survey ($100K). **Survey wins.**

**Optimal Policy:** Conduct the seismic survey. If USS → Sell the land. If FSS → Drill for oil. **Expected payoff = $123K.**

---

## 6. Practice Exercises

### ✍ Exercise 1: TechStart Investment Decision

A startup (TechStart) must decide whether to develop Product A (high-risk, high-reward) or Product B (safe, moderate return). A market research firm offers a study for $20,000.

**Payoff table (in $thousands):**

| Alternative | Hot Market | Cold Market |
|:---|:---:|:---:|
| Product A | $500 | −$200 |
| Product B | $150 | $100 |
| Prior Probability | 0.40 | 0.60 |

**Market research likelihoods:**

$$P(\text{Positive report} \mid \text{Hot Market}) = 0.7 \qquad P(\text{Positive report} \mid \text{Cold Market}) = 0.2$$

**(a)** Apply all four decision criteria (Maximin, Maximax, Maximum Likelihood, Bayes' Rule).

**(b)** Calculate the EVPI.

**(c)** Compute the posterior probabilities given a Positive and a Negative market report.

**(d)** Determine the optimal policy with experimentation and the EVE.

**(e)** Should TechStart pay for the market research? Justify.

**(f)** Draw the complete decision tree and verify your answer using backward induction.

---

### ✍ Exercise 2: Sensitivity Analysis (Goferbroke)

Return to the Goferbroke Company problem.

**(a)** At what prior probability of oil, $p$, does Bayes' Decision Rule switch from "Sell" to "Drill"? *(Hint: set EP(Drill) = EP(Sell) and solve for p.)*

**(b)** Suppose the cost of the seismic survey increases to $60,000. Would it still be worth conducting? Show your calculation.

**(c)** If the geologist revised the prior probability of oil to 10% (instead of 25%), what would the new EVPI be? Would the seismic survey still pass the EVPI screen?

---

### ✍ Exercise 3: Quick Concept Checks

**(a)** In your own words, explain the difference between prior and posterior probabilities.

**(b)** Why is the EVPI always ≥ EVE?

**(c)** A decision maker uses the Maximin criterion and another uses Bayes' Decision Rule. They disagree on the best action. Which one would you follow if you could repeat this exact decision 1,000 times? Why?

**(d)** Can a seismic survey with cost greater than the EVPI ever be worthwhile? Explain.

---

## 7. Key Takeaways

1. **Decision analysis** provides a structured framework for making decisions under uncertainty by identifying alternatives, states of nature, and payoffs.

2. **Different criteria** (Maximin, Maximax, Maximum Likelihood, Bayes' Rule) reflect different attitudes toward risk and use of available information.

3. **Bayes' Decision Rule** is the gold standard for expected-value maximizers — it uses all available information (both payoffs and probabilities).

4. **EVPI** provides an upper bound on how much we should pay for any information.

5. **Bayesian updating** (posterior probabilities) allows us to formally incorporate new evidence into our decision process.

6. **Decision trees** provide a powerful visual tool for organizing and solving sequential decision problems using backward induction.

7. **EVE** tells us the actual (expected) value of an experiment, which we compare against its cost to decide whether to conduct it.

---

*— End of Lecture Notes —*

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Decision making under uncertainty, the value of information, Bayesian updating and decision trees: Hillier & Lieberman, §§16.1–16.4 (A Prototype Example; Decision Making without Experimentation; Decision Making with Experimentation; Decision Trees); Taha, Ch. 15 (Decision Analysis and Games).

**Specific results, examples and tools.**

- The Goferbroke Company example follows the prototype example of Hillier & Lieberman, §16.1, and its continuation in §§16.2–16.4. The classroom framing, discussion prompts and Python implementation are the instructor's.
- The lab notebook uses NumPy (Harris et al., 2020), pandas (McKinney, 2010) and Matplotlib (Hunter, 2007).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
