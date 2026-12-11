# ISYE 371: Probabilistic Operations Research
## Midterm Exam Preparation Guide — Spring 2026

*This guide was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

> **Public edition.** The Spring 2026 practice exams, exams and their keys are not part of this public edition. For practice, use the homework sets and the practice problems at the end of each lecture note.

---

**Exam Format:** 75 min, computer lab, open everything (notes, internet, AI). 100 points across 3 problems.

**What Matters Most:** The exam tests modeling judgment and interpretation, not just computation. You can use Python and AI to crunch numbers, but you must explain your reasoning and interpret results.

---

## Topic Priority at a Glance

| Topic | Priority | Rating | Est. Weight |
|:------|:--------:|:------:|:-----------:|
| Markov Chains (structure, steady state, decisions) | **5/5** | ★★★★★ | ~40% |
| Bayesian Modeling & Updating | **5/5** | ★★★★★ | ~30% |
| Newsvendor Model | **4/5** | ★★★★☆ | ~10–15% |
| $(Q, r)$ Inventory Model / EOQ | **3/5** | ★★★☆☆ | ~10–15% |
| Decision Analysis (EVPI, decision trees) | **2/5** | ★★☆☆☆ | ~0–5% |

---

## 1. Discrete-Time Markov Chains — ★★★★★ CRITICAL

**Key Concepts:**
- **Markov property:** future depends only on current state, not history
- **Transition matrix $P$:** rows sum to 1; entry $p_{ij} = P(X_{n+1} = j \mid X_n = i)$
- **$n$-step transitions:** $P^{(n)} = P^n$; Chapman-Kolmogorov equation: $P^{(n)} = P^{(m)} \cdot P^{(n-m)}$
- **Communicating classes:** states that can reach each other; irreducible = one class
- **Recurrent vs. transient:** recurrent = chain always returns; transient = eventually leaves forever
- **Absorbing state:** $p_{ii} = 1$, never leaves once entered
- **Aperiodic:** no strict cycling; self-loop ($p_{ii} > 0$) is sufficient
- **Ergodic = irreducible + aperiodic** $\Rightarrow$ unique steady-state $\pi$ exists
- **Steady-state distribution $\pi$:** solve $\pi P = \pi$ with $\sum_j \pi_j = 1$; long-run fraction of time in each state
- **Long-run average cost:** $\bar{c} = \sum_j \pi_j \cdot c(j)$
- **Mean return time:** $m_j = 1/\pi_j$

**What You Must Be Able to Do:**
- Given a transition matrix, determine communicating classes, irreducibility, aperiodicity, ergodicity
- Compute $P^2$, $P^3$, $P^n$ (for example, `np.linalg.matrix_power(P, n)`)
- Solve $\pi P = \pi$ for the steady-state distribution
- Compute long-run average cost and use it to compare policies (e.g., with/without preventive maintenance)
- Use $P^n$ to answer short-term prediction questions (e.g., $P(X_3 = j \mid X_0 = i)$)

> **Exam Tip:** Expect a full scenario: given a transition matrix, classify the chain, compute steady state, compare two policies using cost. You MUST be able to interpret results operationally, not just compute.

---

## 2. Bayesian Modeling & Updating — ★★★★★ CRITICAL

**Key Concepts:**
- **Bayes' Theorem:** $P(H \mid E) = \dfrac{P(E \mid H) \cdot P(H)}{P(E)}$
- **Prior $\to$ Likelihood $\to$ Posterior:** identify each clearly in any problem
- **Law of Total Probability:** $P(E) = \sum_i P(E \mid H_i) \cdot P(H_i)$
- **Sensitivity & Specificity:** sensitivity $= P(+ \mid \text{disease})$; specificity $= P(- \mid \text{no disease})$
- **Base rate fallacy:** high test accuracy $\neq$ high posterior when prevalence is low
- **Sequential updating:** today's posterior becomes tomorrow's prior; order doesn't affect final result

**What You Must Be Able to Do:**
- Compute posterior probability given prior + likelihoods (the core calculation)
- Perform multi-step sequential Bayesian updates
- Explain the base rate fallacy in plain language
- Connect posterior probabilities to cost-based decisions (e.g., inspect vs. ignore)
- Identify which piece of evidence is stronger using likelihood ratios

> **Exam Tip:** The exam will likely give you a real scenario with test accuracy data and ask you to compute the posterior AND explain what it means to a non-technical person. Practice the "explain the base rate fallacy" question.

---

## 3. Newsvendor Model — ★★★★☆ HIGH

**Key Concepts:**
- **Single-period inventory:** one order, one selling season, leftover salvaged
- **Underage cost:** $C_u = p - c$ (cost of ordering too little — lost profit)
- **Overage cost:** $C_o = c - s$ (cost of ordering too much — buy at $c$, salvage at $s$)
- **Critical ratio:** $\alpha = \dfrac{C_u}{C_u + C_o}$
- **Optimal order:** $F(Q^*) = \alpha$, i.e., $Q^* = \mu + z_\alpha \cdot \sigma$ for normal demand
- **Interpretation:** order so that $P(D \leq Q^*) = \alpha$

**What You Must Be Able to Do:**
- Compute $C_u$, $C_o$, and the critical ratio from given $p$, $c$, $s$
- Find $Q^*$ for normally distributed demand using the $z$-table
- Interpret what the critical ratio means (service-level target driven by economics)

> **Exam Tip:** Understand the formula: $C_u$, $C_o$, critical ratio, $Q^*$. Understand WHY asymmetric costs push $Q^*$ away from $\mu$.

---

## 4. EOQ and $(Q, r)$ Inventory Model — ★★★☆☆ MODERATE

**Key Concepts:**
- **EOQ:** $Q^* = \sqrt{\dfrac{2DK}{h}}$ — balances ordering cost vs. holding cost
- **Deterministic reorder point:** $R = d \times L$
- **Key danger:** deterministic $R$ gives **50% service level** with random demand
- **Safety stock:** $ss = z_\alpha \cdot \sigma_L$ where $\sigma_L = \sigma_d \cdot \sqrt{L}$
- **Reorder point with safety stock:** $r = \mu_L + z_\alpha \cdot \sigma_L$
- **Cycle service level:** $\alpha = P(\text{no stockout during one lead time})$
- **Optimal service level:** $\alpha^* = 1 - \dfrac{hQ}{D \cdot C_s}$
- **Expected stockouts/year:** $(1 - \alpha) \times \dfrac{D}{Q}$

**What You Must Be Able to Do:**
- Compute EOQ and deterministic reorder point
- Compute $\sigma_L$, safety stock, and $r$ for a target service level
- Compute optimal $\alpha^*$ from cost parameters and compare to a given target
- Explain what cycle service level means (it's per-cycle, not per-week!)

---

## 5. Decision Analysis — ★★☆☆☆ LOW-MODERATE

**Key Concepts:**
- **Payoff table:** alternatives $\times$ states of nature
- **Decision criteria:** Maximin (pessimistic), Maximax (optimistic), Maximum Likelihood, Bayes' Decision Rule (expected value)
- **EVPI:** $\text{EVPI} = E[\text{payoff with perfect info}] - E[\text{payoff without}]$
- **Decision trees:** backward induction from right to left

**What You Must Be Able to Do:**
- Apply Bayes' Decision Rule to a payoff table
- Compute EVPI
- Understand what EVPI represents conceptually

> **Exam Tip:** This topic is lower priority for the midterm. Focus your limited time on Markov chains and Bayesian updating first. If decision analysis appears, it will likely be folded into one of the other problems (e.g., cost-based decisions after computing a posterior).

---

## Key Formulas Quick Reference

| Formula | When / What |
|:--------|:------------|
| $P(H \mid E) = \dfrac{P(E \mid H) \cdot P(H)}{P(E)}$ | Bayes' Theorem — foundation of all Bayesian problems |
| $P^{(n)} = P^n$ | $n$-step transition probabilities for Markov chains |
| $\pi P = \pi, \quad \sum_j \pi_j = 1$ | Steady-state equations — solve for long-run distribution |
| $\bar{c} = \sum_j \pi_j \cdot c(j)$ | Long-run average cost per period |
| $m_j = 1/\pi_j$ | Mean return time to state $j$ |
| $Q^* = \sqrt{2DK / h}$ | EOQ — optimal order quantity (deterministic) |
| $r = \mu_L + z_\alpha \cdot \sigma_L$ | Reorder point with safety stock |
| $\sigma_L = \sigma_d \cdot \sqrt{L}$ | Lead-time demand std dev (independent daily demands) |
| $\alpha^* = 1 - \dfrac{hQ}{D \cdot C_s}$ | Optimal service level from cost minimization |
| $\alpha = \dfrac{C_u}{C_u + C_o}$ | Newsvendor critical ratio |
| $Q^* = \mu + z_\alpha \cdot \sigma$ | Newsvendor optimal order (normal demand) |

---

## Final Reminders

- **Show your reasoning.** Correct numbers without explanation = partial credit. Clear logic with minor errors = substantial credit.
- **AI is a tool, not a substitute.** Use it to check calculations, but you must interpret results in your own words.
- **Have Python ready.** Pre-load useful libraries and functinos in a Colab notebook before the exam starts.
- **Read before computing.** Each problem has interpretation/discussion sub-questions worth significant points. Don't skip them.

*Good luck! Focus on understanding, not memorization.*
