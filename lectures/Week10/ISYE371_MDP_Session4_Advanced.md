# ISYE 371: Probabilistic Operations Research
## MDP Session 4: Linear Programming and the Bridge to Reinforcement Learning

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

### Recap: The MDP Journey So Far

| Session | Key Idea |
|---|---|
| Session 1 | MDP = Markov chain + decisions; policy evaluation |
| Session 2 | Finite horizon → backward induction (DP) |
| Session 3 | Infinite horizon → stationary policies, policy iteration, value iteration |

**Today:** Two advanced topics to close the MDP module:
1. **Linear programming formulation** — solve MDPs using LP (connecting to your optimization coursework)
2. **From MDP to Reinforcement Learning** — what happens when the model is unknown?

---

## Part I: Linear Programming Formulation of MDPs

### 1  Motivation: Why LP?

We've learned three methods for solving infinite-horizon MDPs. Why add a fourth?

1. **Unification:** LP is the universal language of optimization. Expressing MDPs as LPs connects this course to your optimization background.
2. **Flexibility:** LP formulations make it easy to add **constraints** — for example, "the machine must be maintained at least 30% of the time" or "the driver must relocate at most twice per day."
3. **Scalability:** LP solvers are highly optimized and can handle large problems efficiently.
4. **Duality:** The LP dual provides economic interpretations (shadow prices, reduced costs) that give additional insight.

### 2  The Discounted-Reward LP

We want to find the optimal policy for an infinite-horizon discounted MDP.

**Recall the Bellman optimality equation:**

$$V^*(s) = \max_{a \in A(s)} \left[ r(s, a) + \gamma \sum_j p_{sj}(a) \cdot V^*(j) \right], \quad \forall s \in S$$

It turns out that finding $V^*$ is equivalent to solving the following LP:

### 2.1  The Primal LP

$$\min \sum_{s \in S} V(s)$$

subject to:

$$V(s) \geq r(s, a) + \gamma \sum_{j \in S} p_{sj}(a) \cdot V(j), \quad \forall s \in S, \; \forall a \in A(s)$$

**Decision variables:** $V(s)$ for each state $s$.

**What's happening here?** 
- Each constraint says: "the value of state $s$ must be at least as good as taking action $a$ and then following the optimal policy."
- The minimization pushes each $V(s)$ *down* until at least one constraint (the best action) is binding.
- At optimality, $V(s) = V^*(s)$ and the binding constraint at each state reveals the optimal action.

### 2.2  Understanding the Constraints

For the 3D printer MDP ($\gamma = 0.9$), the LP has:
- **Variables:** $V(O)$, $V(D)$, $V(X)$ — 3 variables
- **Constraints:** 3 states × 3 actions = 9 constraints

$$V(O) \geq 100 + 0.9[0.7 V(O) + 0.2 V(D) + 0.1 V(X)] \quad (\text{O, DN})$$
$$V(O) \geq 50 + 0.9[0.9 V(O) + 0.1 V(D)] \quad (\text{O, PM})$$
$$V(O) \geq -100 + 0.9[0.95 V(O) + 0.05 V(D)] \quad (\text{O, MR})$$

$$V(D) \geq 60 + 0.9[0.3 V(O) + 0.5 V(D) + 0.2 V(X)] \quad (\text{D, DN})$$

...and so on for all 9 state-action pairs.

### 2.3  Reading the Optimal Policy from the LP Solution

At the optimal LP solution:
- For each state $s$, exactly one constraint is **tight** (binding, holds with equality)
- The action in that binding constraint is the optimal action $\delta^*(s)$

> **💡 Intuition:** The LP "tries" all actions simultaneously through the constraints and selects the best one by making it the only tight constraint at each state.

### 3  The Dual LP and Occupation Measures

The LP dual provides an alternative — and equally informative — view.

### 3.1  The Dual LP

$$\max \sum_{s \in S} \sum_{a \in A(s)} r(s, a) \cdot x(s, a)$$

subject to:

$$\sum_{a \in A(s)} x(s, a) - \gamma \sum_{s' \in S} \sum_{a \in A(s')} p_{s'j}(a) \cdot x(s', a) = \alpha(s), \quad \forall s \in S$$

$$x(s, a) \geq 0, \quad \forall s, a$$

where $\alpha(s)$ is the initial state distribution (e.g., $\alpha(s) = 1/|S|$ uniform).

### 3.2  Interpreting the Dual Variables

The dual variable $x(s, a)$ represents the **expected discounted frequency** of being in state $s$ and taking action $a$. It's called an **occupation measure** — it measures how much "time" the system spends in each state-action pair.

**Extracting the optimal policy from the dual:**

$$\delta^*(s) = \arg\max_{a \in A(s)} x^*(s, a)$$

Or equivalently, the probability of choosing action $a$ in state $s$ is:

$$P(\text{action } a \mid \text{state } s) = \frac{x^*(s, a)}{\sum_{a'} x^*(s, a')}$$

> **Key insight:** The dual naturally gives a **randomized policy** (probability distribution over actions). If $x^*(s, a)$ concentrates on a single action for each $s$, the optimal policy is deterministic. (For discounted MDPs with finite state/action spaces, this is always the case.)

### 4  Adding Constraints: The Power of the LP Formulation

The LP formulation shines when we need to add **side constraints** — restrictions that the other methods can't handle easily.

**Example: Maintenance budget constraint.**

Suppose the makerspace has a policy: "Preventive maintenance must be performed on at least 20% of all jobs."

In the dual LP, this is simply an extra constraint:

$$\sum_{s} x(s, \text{PM}) \geq 0.20 \cdot \sum_{s} \sum_{a} x(s, a)$$

**Example: Relocate limit for ride-share driver.**

"The driver must not relocate more than 30% of all trips":

$$\sum_{s} x(s, \text{Relocate}) \leq 0.30 \cdot \sum_{s} \sum_{a} x(s, a)$$

These constraints are trivial to add to the LP but would be very difficult to incorporate into policy iteration or value iteration.

### 5  Worked Example: 3D Printer via LP

*(The full implementation is in the Colab notebook using `scipy.optimize.linprog`.)*

**Summary of results** (for $\gamma = 0.9$):
- LP optimal $V^* = $ same as value iteration and policy iteration
- Binding constraints reveal: DN is optimal in all states
- Adding a "PM at least 20% of the time" constraint changes the optimal policy

---

## Part II: From MDPs to Reinforcement Learning

### 6  What Changes When the Model Is Unknown?

In everything we've done so far, we **knew** the transition probabilities $p_{sj}(a)$ and rewards $r(s, a)$. But in many real situations, we don't:

| MDP (Known Model) | RL (Unknown Model) |
|---|---|
| Transition probabilities given | Must learn from experience |
| Rewards specified in advance | Discovered by trying actions |
| Plan before acting | Learn by acting |
| Solve equations (LP, PI, VI) | Explore and exploit |

> **Reinforcement Learning (RL)** is the framework for solving MDPs when the model is unknown. The agent learns optimal behavior by *interacting with the environment* — taking actions, observing rewards and state transitions, and gradually improving its strategy.

### 7  The RL Framework

An RL agent interacts with an environment in a loop:

```
At each time step t:
  1. Agent observes current state s_t
  2. Agent chooses action a_t
  3. Environment returns:
     - Reward r_t = r(s_t, a_t)
     - Next state s_{t+1} ~ P(·|s_t, a_t)
  4. Agent updates its strategy based on this experience
```

This is exactly the MDP setup, but the agent doesn't know $P$ or $r$ in advance — it must learn them.

### 8  Key RL Concepts

### 8.1  Exploration vs. Exploitation

The central dilemma in RL:

- **Exploitation:** Use the currently best-known action to maximize immediate reward
- **Exploration:** Try new or uncertain actions to learn more about the environment

**Analogy:** The ride-share driver knows that Surge zones pay well (exploit). But should she try a new neighborhood she hasn't visited? It might have even higher demand, or it might be dead (explore).

> **The exploration-exploitation trade-off doesn't exist in MDPs** — because we know the model, we can compute the optimal policy without experimentation. This is the fundamental difference.

### 8.2  Model-Free vs. Model-Based RL

**Model-based RL:** First estimate the transition probabilities and rewards from data, then solve the estimated MDP using methods we've learned (PI, VI, LP).

**Model-free RL:** Skip the model estimation entirely. Learn the value function or policy directly from experience. This is where the famous algorithms live:

| Algorithm | What It Learns | Key Idea |
|---|---|---|
| **Q-Learning** | $Q(s, a)$ values directly | Update toward observed reward + best next value |
| **SARSA** | $Q(s, a)$ values | Update using the action actually taken |
| **Policy Gradient** | Policy parameters | Increase probability of actions that led to high reward |
| **Actor-Critic** | Both value function and policy | Combines value-based and policy-based |

### 8.3  Q-Learning: The Bridge from MDP to RL

Q-Learning is perhaps the clearest bridge between what we've studied and RL. Recall from value iteration:

$$V^*(s) = \max_a Q^*(s, a), \quad \text{where } Q^*(s, a) = r(s, a) + \gamma \sum_j p_{sj}(a) V^*(j)$$

Value iteration computes $Q^*(s, a)$ using the *known* transition probabilities.

**Q-Learning does the same thing, but without knowing $P$:**

$$Q(s_t, a_t) \leftarrow Q(s_t, a_t) + \alpha \left[ r_t + \gamma \max_{a'} Q(s_{t+1}, a') - Q(s_t, a_t) \right]$$

where $\alpha$ is a learning rate. Instead of summing over all possible next states (which requires knowing $P$), Q-Learning uses the *actual* next state observed. Over many episodes, the sample average converges to the true expectation.

> **💡 Key Insight:** Q-Learning is "sample-based value iteration." Each experience $(s, a, r, s')$ provides one data point to update the Q-values, replacing the model-based expectation with a running average.

### 9  RL Applications: Where the Ideas We Learned Come Alive

### 9.1  Game-Playing AI

**AlphaGo / AlphaZero:** Learned to play Go, Chess, and Shogi at superhuman levels. The game board is the state, moves are actions, and winning/losing is the reward. The MDP is enormous ($\sim 10^{170}$ states in Go), so value iteration and policy iteration are impossible. Deep neural networks approximate $V(s)$ and $\delta(s)$, trained via RL (self-play).

### 9.2  Robotics

A robot learning to walk: joint angles are states, motor torques are actions, staying upright and moving forward is the reward. The physics (transitions) are complex and unknown to the robot — it must learn by trial and error.

### 9.3  Large Language Models (ChatGPT and Claude)

**RLHF (Reinforcement Learning from Human Feedback):** The language model generates text (action), receives human ratings (reward), and updates its policy to generate text humans prefer. The "state" is the conversation history. This is how models like ChatGPT and Claude are fine-tuned after initial training.

### 9.4  Operations Research and Supply Chain

- **Inventory management:** RL learns ordering policies when demand distributions are unknown
- **Dynamic pricing:** RL learns pricing strategies that maximize revenue in changing markets
- **Vehicle routing:** RL finds efficient routes when traffic conditions are stochastic and unknown
- **Manufacturing:** RL optimizes production scheduling under uncertain processing times

### 10  From This Course to Deep RL: The Layers

| Layer | What's Known | Method | Course Connection |
|---|---|---|---|
| **Full MDP** | States, actions, transitions, rewards | PI, VI, LP | Sessions 1–4 |
| **Tabular RL** | States, actions, rewards. Transitions unknown | Q-Learning, SARSA | Session 4 (today) |
| **Deep RL** | Nothing known; states may be images/text | Deep Q-Networks, Policy Gradient | Graduate courses, AI research |

Each layer builds on the previous one:
- Deep RL uses the same Bellman equation as value iteration
- Q-Learning is value iteration with sampling
- Policy gradient methods are connected to policy iteration
- The LP dual's occupation measures appear in inverse RL

> **You now understand the mathematical foundation of all modern RL.** The concepts of states, actions, policies, value functions, and the Bellman equation carry through unchanged — what changes is how we compute or approximate them.

---

## 11  Summary

### The MDP Module: Complete Picture

| Topic | Core Idea | Method |
|---|---|---|
| MDP Definition | Markov chain + decisions | Five components $(S, A, P, R, T)$ |
| Finite Horizon | Plan for $N$ stages | Backward induction (DP) |
| Infinite Horizon | Stationary optimal policy | PI, VI, Enumeration |
| LP Formulation | MDP as optimization | Primal: min $V$; Dual: max occupancy |
| Constrained MDP | Side constraints on policy | LP dual + extra constraints |
| Reinforcement Learning | Unknown model | Q-Learning, Policy Gradient, Deep RL |

### What You Can Do Now

1. **Model** a sequential decision problem as an MDP
2. **Solve** small MDPs by hand and large ones computationally
3. **Choose** the right method (PI vs. VI vs. LP) based on problem structure
4. **Add constraints** using the LP formulation
5. **Understand** how RL extends MDPs to unknown environments
6. **Connect** course concepts to real AI systems (AlphaGo, ChatGPT, robotics)

---

## Practice Problems

**Problem 1: LP Formulation.** For the 2-state MDP ($G, B$ with $a_1, a_2$), $\gamma = 0.9$: (a) Write out the primal LP (objective + all constraints). (b) Solve it using the Colab notebook. (c) Identify the binding constraints and extract the optimal policy. (d) Write out the dual LP and solve it. (e) Interpret the dual variables as occupation measures.

**Problem 2: Constrained MDP.** For the 3D printer MDP ($\gamma = 0.9$): (a) Solve the unconstrained LP. Verify the optimal policy matches our previous results. (b) Add a constraint: "PM must be used at least 25% of the time." Solve the LP and report the new optimal policy. (c) How much does the objective function decrease due to the constraint? (This is the "price of maintenance compliance.") (d) Add another constraint: "MR can be used at most 10% of the time." How does the policy change?

**Problem 3: Q-Learning Simulation.** Using the Colab notebook, run Q-Learning on the ride-share driver MDP (pretend we don't know the transition probabilities): (a) After 1,000 episodes, what policy does Q-Learning suggest? (b) After 10,000 episodes? (c) Compare the learned Q-values with the true $Q^*$ values computed by value iteration. (d) How does the learning rate $\alpha$ affect convergence speed?

**Problem 4: Connecting the Dots.** In 3–5 sentences each: (a) Explain how the Goferbroke decision analysis problem from the beginning of the course could be modeled as a (trivial) MDP. (b) Explain the relationship between the Markov chain steady-state distribution $\pi$ and the LP dual variables $x(s, a)$. (c) A classmate says "RL is just MDPs without knowing the answers." Is this a fair summary? What's missing?

**Problem 5: Course Reflection.** Think about a system you encounter in your life or senior design project. Model it as an MDP, specifying all five components. Would you solve it as a known MDP or use RL? Why?

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Linear programming formulations of MDPs and an introduction to reinforcement learning: Hillier & Lieberman, §19.3 (Linear Programming and Optimal Policies); Taha, Ch. 17 (Markovian Decision Process).

**Specific results, examples and tools.**

- Q-learning is due to Watkins and Dayan (1992); the standard introduction to reinforcement learning is Sutton and Barto (2018).
- The notebook solves the linear programs with `scipy.optimize.linprog` from SciPy (Virtanen et al., 2020).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
