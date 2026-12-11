# ISYE 371 — Probabilistic Operations Research

# Session: What Now? From Introduction to Continued Learning in Operations Research

**Department of Industrial & Systems Engineering, Northern Illinois University**
**Spring 2026**

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## 🎯 Learning Objectives

By the end of this session, students will be able to:

1. Identify advanced topics that naturally extend the material covered in ISYE 371.
2. Recognize how OR methods connect to modern AI, data science, and industry applications.
3. Articulate why OR thinking — modeling, analysis, and decision-making under uncertainty — is a durable professional advantage in an AI-driven world.
4. Navigate resources for continued self-study in OR and related fields.

---

## 1. Where You Are Now

Take a moment to appreciate what you have built this semester. You now have working knowledge of five foundational pillars of probabilistic OR:

**Decision Analysis** — You learned to structure decisions under uncertainty using payoff tables, decision trees, Bayes' decision rule, and the expected value of perfect and experimental information. You saw how a rational decision-maker can quantify the worth of gathering more data before committing to a course of action.

**Bayesian Modeling** — You learned to update beliefs with evidence, moving from prior to posterior distributions. This is the mathematical engine behind learning from data, and it connects directly to how modern AI systems are trained and calibrated.

**Markov Chains** — You modeled systems that evolve randomly over discrete time steps. You classified states, computed steady-state distributions, and analyzed first passage and absorption. These tools let you reason about the long-run behavior of everything from manufacturing equipment to career trajectories.

**Markov Decision Processes (MDPs)** — You added *decisions* to Markov chains. You learned to find optimal policies over finite and infinite horizons, connecting OR to the foundations of reinforcement learning and AI planning.

**Queuing Systems** — You analyzed systems where customers arrive randomly and compete for limited service capacity. You derived performance metrics, applied Little's Law, and explored cost optimization — the bread and butter of service system design.

Each of these topics is an entry point into a deeper world. The rest of this lecture maps out those deeper worlds and gives you directions for the journey.

---

## 2. Where You Can Go Next

### 2.1 Continuous-Time Markov Chains (CTMCs)

In ISYE 371, our Markov chains operated in discrete time — the system transitions at steps 1, 2, 3, and so on. But many real systems evolve continuously. A machine does not wait for a clock tick to break down; a patient does not arrive at the emergency room only at the top of each hour. **Continuous-time Markov chains** (CTMCs) generalize what you learned by allowing transitions to occur at any moment, governed by exponential holding times.

**What changes mathematically.** The transition probability matrix $P$ is replaced by a **rate matrix** (also called a generator matrix) $Q$, where off-diagonal entries $q_{ij}$ represent the rate of transitioning from state $i$ to state $j$, and the diagonal entries satisfy $q_{ii} = -\sum_{j \neq i} q_{ij}$. The Chapman-Kolmogorov equations become a system of ordinary differential equations known as the **Kolmogorov forward and backward equations**:

$$\frac{dP(t)}{dt} = P(t) \cdot Q \quad \text{(forward equation)}$$

The steady-state distribution $\pi$ is found by solving $\pi Q = 0$ with $\sum_i \pi_i = 1$ — analogous to what you did with discrete chains, but now using the rate matrix.

**Why it matters.** CTMCs are the theoretical backbone of the queuing models you studied. The M/M/1 and M/M/s systems are, at their core, birth-death CTMCs. Understanding CTMCs lets you analyze more complex queuing systems (networks, non-standard arrival patterns) and reliability models where components fail and are repaired continuously.

**Where to learn more.**

- Hillier & Lieberman, *Introduction to Operations Research*, Chapter 29 (Markov Chains supplement on continuous-time).
- Kulkarni, V.G. (2017). *Modeling and Analysis of Stochastic Systems*, 3rd ed. CRC Press. — An excellent bridge from discrete to continuous stochastic models.
- Ross, S.M. (2019). *Introduction to Probability Models*, 12th ed. Academic Press, Chapters 5–6.

---

### 2.2 From MDPs to Reinforcement Learning

This is perhaps the most exciting bridge in all of OR. When you studied MDPs, you solved for optimal policies when the transition probabilities and rewards were *known*. But what if the agent does not know the model? What if it must *learn* optimal behavior through trial and error, by interacting with the environment?

That is **reinforcement learning** (RL).

**The conceptual link.** Every RL problem is, at its core, an MDP — with states, actions, transitions, and rewards. The difference is informational: in classical OR, you solve the MDP analytically (value iteration, policy iteration, or linear programming); in RL, the agent learns by collecting experience. The Bellman equation you used in ISYE 371 is the same Bellman equation that powers Q-learning, SARSA, and deep RL algorithms.

$$V^*(s) = \max_a \left[ r(s,a) + \gamma \sum_{s'} p(s'|s,a) V^*(s') \right]$$

You already understand this equation. RL researchers spend years working with variants of it.

**Where RL is going.** Reinforcement learning is experiencing a renaissance. It is the training methodology behind reasoning capabilities in large language models like ChatGPT and Claude (through a process called Reinforcement Learning from Human Feedback, or RLHF). It powers autonomous driving, robotic manipulation, and real-time supply chain optimization. A 2025 survey in *Operations Research* (the flagship INFORMS journal) demonstrated how RL methods can be combined with classical OR for tasks like dynamic treatment effect estimation and adaptive policy evaluation (Syrgkanis & Zhan, 2025). Recent research also shows RL being applied to combinatorial optimization problems traditionally solved by integer programming, such as vehicle routing and job-shop scheduling (Xi et al., 2025).

**Where to learn more.**

- Sutton, R.S. & Barto, A.G. (2018). *Reinforcement Learning: An Introduction*, 2nd ed. MIT Press. — The definitive textbook; freely available at [incompleteideas.net](http://incompleteideas.net/book/the-book.html).
- Silver, D. (2015). UCL Reinforcement Learning Course. — Lecture videos freely available on YouTube. An outstanding bridge from MDPs to modern RL.
- Powell, W.B. (2022). *Reinforcement Learning and Stochastic Optimization*. Wiley. — Written by an OR professor, explicitly connecting OR and RL vocabulary.

---

### 2.3 Queuing Networks and Multi-Stage Systems

In ISYE 371, you analyzed single-station queues (M/M/1, M/M/s, M/M/1/K). But real production and service systems are rarely single stations. A factory floor has multiple workstations in sequence and in parallel; a hospital patient moves from triage to examination to treatment to discharge. These are **queuing networks**.

**Open vs. closed networks.** In an *open* queuing network, customers arrive from outside, pass through a series of stations, and eventually leave. In a *closed* network, a fixed population of customers circulates indefinitely (think of a finite number of jobs cycling through machines in a manufacturing cell).

**Jackson networks.** The foundational result is **Jackson's theorem** (1957): for a network of M/M/s queues with Poisson external arrivals and probabilistic routing, the joint steady-state distribution has a *product form* — meaning you can analyze each station independently as if it were an isolated M/M/s queue with an adjusted arrival rate. This is a remarkably powerful and elegant result. It lets you decompose a complex network into manageable pieces.

**Why it matters for production systems.** Manufacturing systems, semiconductor fabs, fulfillment centers, and hospital patient flows are all naturally modeled as queuing networks. Understanding network effects — how bottlenecks propagate, how variability compounds across stages, and how the "bullwhip effect" in supply chains arises from queuing dynamics — is essential for any industrial engineer.

**Where to learn more.**

- Hillier & Lieberman, *Introduction to Operations Research*, Section 17.8 (Queuing Networks).
- Hopp, W.J. & Spearman, M.L. (2011). *Factory Physics*, 3rd ed. Waveland Press. — The gold standard for applying queuing theory to manufacturing.
- Bolch, G., Greiner, S., de Meer, H., & Trivedi, K.S. (2006). *Queueing Networks and Markov Chains*, 2nd ed. Wiley. — A thorough mathematical treatment.

---

### 2.4 Contemporary Applications of Operations Research

OR is not a dusty academic discipline from the 1950s. It is alive, evolving, and deeply embedded in the most innovative organizations in the world.

**Healthcare.** OR models are used to optimize operating room scheduling, emergency department patient flow, organ transplant matching (the kidney exchange problem is a triumph of combinatorial optimization), and pandemic response logistics. The COVID-19 pandemic demonstrated the critical importance of OR in vaccine distribution, hospital capacity planning, and epidemiological modeling.

**Supply chain and logistics.** Companies like Amazon, FedEx, UPS, and Walmart rely on OR at massive scale — for warehouse layout, inventory positioning, last-mile delivery routing, and demand forecasting. The 2021–2023 supply chain disruptions elevated OR from a back-office function to a boardroom priority.

**Revenue management.** Airlines, hotels, ride-share platforms, and e-commerce companies use dynamic pricing models rooted in stochastic optimization and MDPs. Every time you see a price change on an airline ticket or an Uber surge, an OR model is behind it.

**Sports analytics.** From lineup optimization in baseball (the direct descendant of OR-style analysis) to play-calling in football and match strategy in soccer, OR provides the quantitative backbone of modern sports analytics.

**Energy and sustainability.** OR is central to power grid optimization, renewable energy integration, electric vehicle charging network design, and carbon emissions reduction planning.

**Cybersecurity.** Game-theoretic models (a close relative of decision analysis) are used to allocate security resources, design intrusion detection systems, and model adversarial behavior.

**Where to learn more.**

- INFORMS (Institute for Operations Research and the Management Sciences): [informs.org](https://www.informs.org) — The professional society for OR. Student membership is inexpensive and gives access to journals, conferences, and competitions.
- *OR/MS Today* and *Analytics* magazines — Accessible publications showcasing real-world OR applications.
- Bertsimas, D. & Freund, R.M. (2004). *Data, Models, and Decisions*. Dynamic Ideas. — A modern, application-driven OR textbook.

---

### 2.5 Generative AI and LLMs as OR Power Tools

This is the frontier where your OR training meets the AI revolution — and the combination is more powerful than either alone.

**LLMs as problem formulation assistants.** One of the hardest skills in OR is *formulating* the right model. Large language models can help translate a natural-language problem description into a mathematical formulation, suggest appropriate modeling frameworks, and even generate starter code for solvers. A systematic literature review published in the *Journal of the Operational Research Society* found that generative AI is being applied across all three core OR dimensions: mathematical programming and optimization, stochastic systems, and simulation (published September 2025). Active research at venues like NeurIPS 2025 and ICLR 2026 is exploring how LLMs can serve as end-to-end solvers for combinatorial optimization problems like the traveling salesman problem and vehicle routing.

**LLMs as coding accelerators.** You experienced Python-based OR in this course. Tools like Claude, ChatGPT, and GitHub Copilot can dramatically accelerate your coding workflow — generating boilerplate, debugging, writing documentation, and even suggesting algorithmic approaches. Research suggests that AI-assisted engineering work sees 35–45% faster code generation and 45–50% faster documentation.

**LLMs for sensitivity analysis and communication.** After solving an OR model, you need to interpret results, perform sensitivity analysis, and communicate findings to stakeholders who may not speak the language of mathematics. LLMs excel at translating technical results into executive summaries, generating visualization code, and exploring "what-if" scenarios conversationally.

**But: the human remains essential.** LLMs can hallucinate constraints, miss subtle modeling assumptions, and produce plausible-looking but incorrect formulations. The OR professional who understands the *mathematics* can verify, validate, and correct AI-generated solutions. This is precisely why your ISYE 371 training matters — you have the judgment to know when the AI is right and when it is wrong.


**Where to learn more.**

- Rolf, E. et al. (2025). Unsupervised Learning for Operations Research. — Review of ML/AI techniques for classic OR problems.
- Ghanbarzadeh, T. & Mirjalili, S. (2025). The Role of LLMs in Metaheuristic Optimization. — Covers algorithm generation, parameter tuning, and constraint handling.
- GitHub repository: [ai4co/awesome-fm4co](https://github.com/ai4co/awesome-fm4co) — A curated, actively maintained list of research on foundation models for combinatorial optimization.
- Anthropic Documentation: [docs.claude.com](https://docs.claude.com) — Learn to use Claude effectively for technical problem-solving.

---

### 2.6 Working with Data in OR

Classical OR textbooks often present problems with *given* parameters: the arrival rate is $\lambda = 5$, the service rate is $\mu = 8$. But in practice, those numbers come from *data*. The modern OR professional must be comfortable at the intersection of data science and optimization.

**Parameter estimation.** Before you can build an M/M/1 model, you need to estimate $\lambda$ and $\mu$ from observed data. This involves statistical techniques — maximum likelihood estimation, hypothesis testing (is the arrival process really Poisson?), and goodness-of-fit tests. The Bayesian methods you learned in this course are directly applicable: you can place priors on arrival rates and update them as data comes in.

**Simulation as the bridge.** When analytical models are too restrictive (non-exponential service times, complex routing, time-varying arrival rates), simulation becomes the tool of choice. Discrete-event simulation (DES) lets you model arbitrarily complex systems and estimate performance through computational experimentation. Python libraries like SimPy make this accessible.

**Data-driven optimization.** A growing field combines machine learning (for prediction) with OR (for optimization). For example, you might use a random forest to *predict* demand, then feed those predictions into an inventory optimization model. This "predict-then-optimize" pipeline is a hot research area with practical impact across industries.

**Digital twins.** A digital twin is a simulation model that mirrors a real system in real time, continuously updated with sensor data. Manufacturing plants, hospitals, and logistics networks increasingly use digital twins — built on queuing theory, Markov models, and simulation — to monitor performance and test interventions before implementing them physically.

**Where to learn more.**

- Law, A.M. (2024). *Simulation Modeling and Analysis*, 6th ed. McGraw-Hill. — The definitive simulation textbook.
- SimPy documentation: [simpy.readthedocs.io](https://simpy.readthedocs.io) — Discrete-event simulation in Python.
- Elmachtoub, A.N. & Grigas, P. (2022). Smart "predict, then optimize." *Management Science*, 68(1), 9–26. — Foundational paper on integrating prediction and optimization.
- VanderPlas, J. (2016). *Python Data Science Handbook*. O'Reilly. — For building your data skills in Python.

---

## 3. Living, Studying, Working, and Competing with AI

This section is not about a specific OR topic. It is about *you* and the world you are entering.

### 3.1 The Reality

AI is not coming — it is here. Large language models can write code, summarize documents, generate analysis, and pass professional exams. Autonomous agents are beginning to execute multi-step tasks without human guidance. By some estimates, LLMs already impact 40% of global working hours. Student use of AI tools rose from 66% to 92% in a single year (2024–2025).

This is not a reason to panic. It is a reason to *think strategically* about what skills remain valuable — and OR skills are near the top of that list.

### 3.2 Why OR Professionals Have an Edge

Here is the key insight: **AI is very good at generating outputs, but it needs humans who can formulate the right problems, validate the solutions, and make judgment calls under uncertainty.** That is exactly what OR training teaches you to do.

Consider the following capabilities that you have developed in this course and that AI cannot reliably replicate:

**Modeling judgment.** Deciding whether a system should be modeled as a Markov chain or a queuing network, choosing the right state space, and knowing what to include and exclude — these are *judgment calls* that require understanding, not pattern matching.

**Assumption awareness.** Every model rests on assumptions (memoryless property, steady-state existence, independence of arrivals). You know what those assumptions are, when they hold, and when they break. An LLM might generate a model without questioning whether the assumptions are appropriate.

**Verification and validation.** You can check whether an AI-generated solution satisfies the Bellman equation, whether a steady-state distribution sums to one, whether Little's Law holds. You have the mathematical literacy to audit AI outputs.

**Communication under uncertainty.** OR professionals do not just solve models — they communicate what the results *mean* for decision-makers. Explaining that "there is a 15% probability of stockout" is more valuable than producing the number, because it requires understanding both the model and the audience.

### 3.3 A Framework for Thriving

Think of your relationship with AI through the lens of the **complementarity principle**: your goal is not to compete with AI at what AI does best (pattern matching, code generation, speed), but to combine your strengths (judgment, formulation, communication, domain expertise) with AI's strengths.

In practice, this means:

**Use AI as a force multiplier.** Let it write the boilerplate code while you focus on model design. Let it generate sensitivity analysis plots while you interpret the results. Let it draft reports while you ensure the conclusions are sound.

**Stay mathematically literate.** The temptation will be to let AI handle all the math. Resist it. Your ability to *understand* the math is what makes you a reliable checker of AI outputs. If you lose that, you become dependent on a tool you cannot verify.

**Keep learning.** The half-life of technical skills is shrinking. The students who thrive will be the ones who treat this course not as the end of their OR education, but as the beginning. The references in this lecture are your roadmap.

**Build domain expertise.** AI is general; you can be specific. Deep knowledge of a particular industry — healthcare, manufacturing, logistics, finance — combined with OR skills and AI fluency makes you extraordinarily valuable.


---

## 4. Your Continued Learning Roadmap

### Courses to Take Next at NIU

- **ISYE 470 / ISYE 480**: Advanced OR topics (if offered) — deeper optimization, simulation, and stochastic modeling.
- **CSCI courses in Machine Learning / AI**: Build the computational side of the OR-AI bridge.
- **STAT courses in Applied Statistics**: Strengthen the data foundation for parameter estimation and model validation.

### Free Online Resources

- **MIT OpenCourseWare**: Multiple OR courses with full lecture notes and problem sets. Search for 15.053 (Optimization Methods) and 6.262 (Discrete Stochastic Processes).
- **Stanford Online**: CS229 (Machine Learning) and CS234 (Reinforcement Learning) — world-class instruction, freely available.
- **Coursera / edX**: Search for "Operations Research" — multiple university-backed courses from introductory to advanced.
- **INFORMS Student Chapter**: Join the NIU chapter (or start one). Attend the annual INFORMS conference. The student competitions are an excellent way to apply OR to real problems.

### Books for Your Shelf

| Topic | Book | Why |
|-------|------|-----|
| Broad OR | Hillier & Lieberman, *Introduction to Operations Research* | Your textbook — keep it as a reference |
| Reinforcement Learning | Sutton & Barto, *Reinforcement Learning: An Introduction* | The bridge from MDPs to AI |
| Factory Physics | Hopp & Spearman, *Factory Physics* | Queuing theory applied to manufacturing |
| Simulation | Law, *Simulation Modeling and Analysis* | The standard simulation reference |
| Data-Driven Decisions | Powell, *Sequential Decision Analytics and Modeling* | Modern OR with data and uncertainty |
| Stochastic Processes | Ross, *Introduction to Probability Models* | Deepens your Markov chain and queuing foundations |
| AI + Optimization | Powell, *Reinforcement Learning and Stochastic Optimization* | Explicitly bridges OR and RL terminology |

### Professional Development

- **INFORMS Certified Analytics Professional (CAP)**: A professional certification that validates OR and analytics skills.
- **Kaggle and Competitions**: Practice data-driven problem solving. OR skills give you a structural advantage in competition settings.
- **GitHub Portfolio**: Build and share OR projects — simulation models, optimization solvers, decision tools. This is increasingly how employers evaluate technical talent.

---

## 5. Closing Reflection

Operations research was born in wartime — the British military coined the term in World War II to describe the scientific approach to strategic decision-making. Since then, OR has quietly shaped the modern world: airline scheduling, telecommunications network design, supply chain logistics, financial engineering, healthcare delivery, and now, artificial intelligence itself.

The tools you learned in ISYE 371 are not just academic exercises. They are the same tools that engineers, analysts, and scientists use every day to make better decisions in the face of uncertainty. The difference between you and someone who has not taken this course is that *you can see the structure* in a messy, uncertain problem. You can draw the state diagram. You can write the transition matrix. You can set up the Bellman equation. You can compute the steady-state. You can ask: is this system stable? What is the bottleneck? What is the optimal policy?

Those skills do not expire. They do not become obsolete when the next AI model is released. If anything, they become *more* valuable — because the world increasingly needs people who can formulate the problems that AI solves, validate the solutions AI produces, and make the decisions that AI informs.

So: what now?

**Keep going.** The journey does not end here. It begins here.

---

## References

Bertsimas, D. & Freund, R.M. (2004). *Data, Models, and Decisions: The Fundamentals of Management Science*. Dynamic Ideas.

Bolch, G., Greiner, S., de Meer, H., & Trivedi, K.S. (2006). *Queueing Networks and Markov Chains: Modeling and Performance Evaluation with Computer Science Applications*, 2nd ed. Wiley.

Elmachtoub, A.N. & Grigas, P. (2022). Smart "predict, then optimize." *Management Science*, 68(1), 9–26.

Hillier, F.S. & Lieberman, G.J. (2021). *Introduction to Operations Research*, 11th ed. McGraw-Hill.

Hopp, W.J. & Spearman, M.L. (2011). *Factory Physics*, 3rd ed. Waveland Press.

Kulkarni, V.G. (2017). *Modeling and Analysis of Stochastic Systems*, 3rd ed. CRC Press.

Law, A.M. (2024). *Simulation Modeling and Analysis*, 6th ed. McGraw-Hill.

Powell, W.B. (2022). *Reinforcement Learning and Stochastic Optimization: A Unified Framework for Sequential Decisions*. Wiley.

Ross, S.M. (2019). *Introduction to Probability Models*, 12th ed. Academic Press.

Sutton, R.S. & Barto, A.G. (2018). *Reinforcement Learning: An Introduction*, 2nd ed. MIT Press.

Syrgkanis, V. & Zhan, R. (2025). Post reinforcement learning inference. *Operations Research*, 74(2), 917–957.

Xi, R., Ni, Y., & Wu, W. (2025). Information bottleneck-enhanced reinforcement learning for solving operation research problems. *Sensors*, 25(24), 7572.

---

*ISYE 371 — Probabilistic Operations Research — Spring 2026 — Northern Illinois University*

---

## Sources and Textbook Correspondence

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Directions for further study after the course: Hillier & Lieberman; Taha.

Bibliographic details for the reference texts are in the course [REFERENCES](../../REFERENCES.md) file.
