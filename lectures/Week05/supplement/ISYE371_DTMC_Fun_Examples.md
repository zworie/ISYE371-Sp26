# ISYE 371: Probabilistic Operations Research
## Markov Chains Are Everywhere — A Fun Companion Guide

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*These examples supplement the formal lecture notes. They're meant to build intuition, make you laugh (or groan), and convince you that Markov chains are hiding in your daily life.*

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## 🎲 Example 1: Monopoly — The Most Argued-About Markov Chain in History

You're three hours into Monopoly. Your sister just built a hotel on Boardwalk. Your brother flipped the board last Thanksgiving. But here's the thing: *Monopoly is a Markov chain*, and math can tell you which properties are actually worth fighting over.

**The setup.** The board has 40 squares. On each turn, you roll two dice and advance. Your position after the roll depends only on *where you are now* — not on how you got there. That's the Markov property! The state space is $S = \{0, 1, 2, \ldots, 39\}$ (Go = 0, Mediterranean = 1, ..., Boardwalk = 39).

**But wait — it's more interesting than a simple dice roll.** Monopoly has *Chance cards* and *Community Chest cards* that teleport you to random locations. There's the "Go to Jail" square. There's the rule that rolling doubles three times in a row sends you to Jail. All of these create a transition matrix that is far from uniform.

**The punchline.** Using Markov chain analysis, you can compute the *steady-state probability* of landing on each square. The result? **Jail is by far the most visited square** (about 5.9% of all turns), followed by Illinois Avenue (3.2%) and Go (3.1%). Boardwalk, despite being the most expensive, is only visited about 2.5% of the time. So the orange properties (St. James Place, Tennessee Avenue, New York Avenue) — right after Jail — are statistically the best investment. Tell your family *that* next Thanksgiving.

**Why is the Markov assumption reasonable?** Your next position depends on your current square plus a dice roll. The dice don't know (or care) whether you just passed Go for the eighth time or landed on Free Parking last turn. The cards are reshuffled. Your position right now is all that matters.

> 📖 **Fun reads:**
> - [*Oh, the Places You'll Go in Monopoly*](https://towardsdatascience.com/oh-the-places-youll-go-in-monopoly-96abf70cdbd7/) — A beautiful data science walkthrough with Python code and steady-state visualizations.
> - [*Monopoly as a Markov Process*](https://www.researchgate.net/publication/257947135_Monopoly_as_a_Markov_Process) — The classic 1972 paper by Ash and Bishop at the University of Illinois. Yes, a peer-reviewed math paper about Monopoly. It's real.
> - [*A Markovian Exploration of Monopoly*](https://pi4math.web.illinois.edu/wp-content/uploads/2014/10/Gartland-Burson-Ferguson-Markovopoly.pdf) — Another Illinois analysis, complete with expected rental income calculations.
> - [*Exploring Strategies in Monopoly using Markov Chains*](https://uu.diva-portal.org/smash/get/diva2:1471765/FULLTEXT01.pdf) — A Swedish thesis asking: which color group gives the most bang for your buck?

---

## 🤖 Example 2: Your Phone's Autocomplete — The OG Markov Chain App

You type "I" on your phone. It suggests "am," "have," "think." You tap "am." It suggests "going," "so," "not." Each suggestion depends on the *last word you typed*, not your entire message history. That's a (first-order) Markov chain generating text, one word at a time.

**The state space** is the vocabulary — every word your phone knows. **The transition probabilities** are learned from billions of text messages: $P(\text{next word} = \text{"going"} \mid \text{current word} = \text{"am"})$ might be 0.15, while $P(\text{"happy"} \mid \text{"am"})$ might be 0.08.

**How does this relate to ChatGPT and Claude?** Modern large language models (LLMs) are *not* simple Markov chains — they use transformer architectures with attention mechanisms that consider the *entire* context window (thousands of tokens). But there's a deep mathematical connection. A 2024 paper at ICLR formally proved that any autoregressive LLM with vocabulary size $T$ and context window $K$ can be viewed as a Markov chain on a state space of size $O(T^K)$. The "state" is not a single word but the *entire context window* — and given that state, the next token is probabilistically determined.

So in a sense, Claude (the AI writing these notes for your professor) is a very, very, very large Markov chain. Just with $T \approx 100{,}000$ tokens and $K \approx 200{,}000$, giving a state space larger than the number of atoms in the observable universe. Not exactly something you'd write on a whiteboard.

**The Markov property for text generation:** Given everything I've written so far in this sentence, the next word depends on that full context — but *not* on all the sentences I considered and rejected. The current state (the context window) is sufficient.

> 📖 **Fun reads:**
> - [*How Do Markov Chain Chatbots Work?*](https://www.baeldung.com/cs/markov-chain-chatbots) — A Baeldung tutorial building a chatbot from scratch using Markov chains.
> - [*Markov Chains Are Funnier Than LLMs*](https://emnudge.dev/blog/markov-chains-are-funny/) — A delightful argument that Markov chains make better comedians than ChatGPT because their "mistakes" are surprising.
> - [*Large Language Models as Markov Chains*](https://arxiv.org/html/2410.02724v1) — The ICLR 2024 paper establishing the formal equivalence. Heavy math, but Figure 1 alone is worth the click.

---

## 🏀 Example 3: Basketball Momentum — Hot Hand or Hot Take?

A basketball player has made three shots in a row. Is she more likely to make the next one? The "hot hand" debate has raged since a famous 1985 paper by Gilovich, Vallone, and Tversky claimed the hot hand was an illusion.

**Model it as a Markov chain.** Two states: **Hit (H)** and **Miss (M)**. If shooting is memoryless (i.e., each shot is independent), then the transition matrix looks like:

|       | → H  | → M  |
|-------|:----:|:----:|
| **H** | 0.45 | 0.55 |
| **M** | 0.45 | 0.55 |

Both rows are identical — the "hot hand" doesn't exist. The probability of hitting is 45% regardless of the previous shot. This is actually a *Bernoulli process* (a trivial Markov chain where rows are equal).

But if there *is* a hot hand effect:

|       | → H  | → M  |
|-------|:----:|:----:|
| **H** | 0.55 | 0.45 |
| **M** | 0.40 | 0.60 |

Now the rows differ! After a Hit, there's a 55% chance of the next shot being a Hit (elevated from the base 45%). After a Miss, only 40%. The process has memory — but only one step back, which is exactly the Markov property.

Recent statistical work (Miller and Sanjurjo, 2018) actually found evidence *for* the hot hand after correcting a subtle bias in the original study. The debate continues, but the point is: **a Markov chain is the natural framework for asking the question.**

**The bigger lesson:** Markov chains let you formalize vague claims like "momentum" or "streakiness" into testable hypotheses. If the rows of the estimated transition matrix are statistically different, there's evidence for state dependence. If they're not, the process is memoryless.

---

## ✈️ Example 4: The Airline Loyalty Trap — Brand Switching as a Markov Chain

You fly United because you have status. You have status because you fly United. Every quarter, a traveler flies one of three airlines: **United (U)**, **American (A)**, or **Delta (D)**. Based on customer behavior data:

|       | → U  | → A  | → D  |
|-------|:----:|:----:|:----:|
| **U** | 0.75 | 0.15 | 0.10 |
| **A** | 0.10 | 0.70 | 0.20 |
| **D** | 0.15 | 0.15 | 0.70 |

High diagonal entries (0.70–0.75) reflect brand loyalty — most customers stick with their current airline. The off-diagonal entries represent switching: United loses more customers to American (0.15) than to Delta (0.10). Delta bleeds equally to both competitors.

**This is the classic Markov chain marketing model.** Companies use it to answer: "In the long run, what market share will each airline have?" The steady-state distribution $\boldsymbol{\pi}$ gives the answer. It's found by solving $\boldsymbol{\pi} = \boldsymbol{\pi} \mathbf{P}$ — which we'll learn to do in the next session.

**Markov property:** Your airline choice next quarter depends on which airline you flew *this* quarter (because of accumulated miles, status tier, and habit) — not on what you flew two quarters ago. That's approximately true, and it's why this model has been used in marketing since the 1960s.

**College life version:** Replace airlines with coffee shops. Every morning, you go to Starbucks, Dunkin', or the campus coffee cart. Your choice today depends on where you went yesterday (convenience, habit, loyalty card). After the midterm, when you have time to compute steady-state probabilities, you can calculate what fraction of mornings you'll spend at each place in the long run.

---

## 📱 Example 5: Social Media Doom Scrolling — Where Does Your Attention Go?

It's 11 PM. You opened your phone to set an alarm. Now it's 1 AM. What happened? Model your attention state every 5 minutes:

- **Productive (P)** — Setting alarms, replying to emails
- **Short-form Video (V)** — TikTok, Instagram Reels, YouTube Shorts
- **Doomscrolling News (N)** — Twitter/X, news apps, Reddit
- **Phone Down (D)** — You escaped. Congratulations.

|       | → P  | → V  | → N  | → D  |
|-------|:----:|:----:|:----:|:----:|
| **P** | 0.20 | 0.40 | 0.30 | 0.10 |
| **V** | 0.05 | 0.65 | 0.20 | 0.10 |
| **N** | 0.05 | 0.25 | 0.55 | 0.15 |
| **D** | 0.00 | 0.00 | 0.00 | 1.00 |

The algorithm-driven feeds are designed to maximize $p_{VV}$ and $p_{NN}$ — the self-loop probabilities of staying in the attention trap. Short-form Video has a 65% retention rate per 5-minute window. Notice that the transition from Productive to Video (0.40) is *twice* the probability of escaping to Phone Down (0.10). The apps are engineered so that the absorbing state (Phone Down) is hard to reach.

**Is the Markov property reasonable?** Approximately. Your likelihood of staying in TikTok depends on the fact that you're currently *in* TikTok (the autoplay algorithm, the dopamine), not on whether you started from email or from a news article. The current state of "what's on your screen right now" dominates your next action.

**Practical takeaway for students:** If you computed the expected number of steps to absorption (reaching Phone Down), starting from Productive, you'd find it's *much* longer than you think. That's the math behind "I'll just check one thing" turning into two hours. We'll learn how to compute expected absorption times later in the course.

---

## 🎰 Example 6: The Gambler's Ruin — The Original Markov Chain Problem

You walk into a casino with \$50. You play a game where each round you win \$1 with probability 0.48 or lose \$1 with probability 0.52 (the house edge). You'll keep playing until you either reach \$100 (double your money!) or go broke (\$0).

**State space:** $S = \{0, 1, 2, \ldots, 100\}$ — your current wealth. **Transition probabilities:** from state $i$ (where $0 < i < 100$), go to $i+1$ with probability 0.48 and $i-1$ with probability 0.52. States 0 and 100 are absorbing.

This is the *Gambler's Ruin problem*, one of the earliest applications of Markov chain theory. The math gives a devastating answer: starting with \$50, your probability of reaching \$100 before going broke is:

$$P(\text{reach } 100 \mid \text{start at } 50) = \frac{1 - (q/p)^{50}}{1 - (q/p)^{100}} \approx 0.12$$

You have only about a 12% chance of doubling your money — and an 88% chance of going broke — even though the house edge is "only" 2%. The asymmetry compounds over many rounds. This is why casinos have marble floors and you don't.

**The Markov property is exact here:** your probability of winning from the current state depends *only* on your current wealth, not on whether you won or lost the last five hands. Each round is independent.

---

## 🧠 Summary: Where Are Markov Chains Hiding?

| Example | States | Key Markov Feature |
|---------|--------|--------------------|
| **Monopoly** | 40 board positions | Dice + cards → steady-state analysis |
| **Autocomplete / LLMs** | Words or token sequences | Next-token prediction |
| **Basketball** | Hit, Miss | Testing "hot hand" via row comparison |
| **Airline loyalty** | United, American, Delta | Brand switching + market share |
| **Doom scrolling** | Productive, Video, News, Phone Down | Designed-in retention (high self-loops) |
| **Gambler's ruin** | Wealth level \$0–\$100 | Random walk with absorbing barriers |

**The common thread:** In every case, we have a system that moves randomly between states over discrete time steps, and the next state depends (approximately) only on the current state. That's a DTMC. The formal tools we'll develop — steady-state distributions, expected hitting times, absorption probabilities — apply to *all* of these.

---

## Try It Yourself

- 🎮 [**Setosa: Markov Chains Explained Visually**](https://setosa.io/ev/markov-chains/) — An interactive playground. Build any transition matrix and watch the chain run.
- 🎲 [**Online Markov Chain Simulator**](http://markov.yoriz.co.uk/) — Define states, set probabilities, hit "Run."
- 🧮 [**Using Board Games to Teach Markov Chains**](https://arxiv.org/pdf/1410.1107) — A paper by a professor who uses Monopoly, Chutes & Ladders, and other games in class. We're not the only ones having fun with this.

Pick one example from this handout (or invent your own). Define the states, write a plausible transition matrix, and check: (1) Are all entries non-negative? (2) Do rows sum to 1? (3) Is the Markov property approximately reasonable? (4) Are there any absorbing states? Bring your example to class.

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Examples of Markov chains in everyday settings: Hillier & Lieberman, Ch. 28 (Markov Chains); Taha, Ch. 16 (Markov Chains).

**Specific results, examples and tools.**

- The examples are informal illustrations written to build intuition; they are not models taken from a published source.

Full bibliographic details are in the course [REFERENCES](../../../REFERENCES.md) file.
