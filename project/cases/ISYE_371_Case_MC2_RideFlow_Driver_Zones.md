# Case Study: RideFlow Driver Zone Transitions in Metro Chicago

## ISYE 371 — Probabilistic Operations Research

*This case study was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## Background

RideFlow is a mid-sized ride-sharing company operating in the greater Chicago metropolitan area. The company divides its service region into four zones: **Downtown (D)**, **North Side (N)**, **South Side (S)**, and **Suburbs (B)**. After completing a ride, a driver's next pickup is almost always in the same zone where they dropped off the previous passenger, so the drop-off zone effectively determines the driver's next working zone.

Priya Sharma, RideFlow's Director of Operations, has been studying driver movement patterns to optimize incentive programs and driver positioning. She explains the challenge to her analytics team: "Our drivers start their shifts in various zones, but over the course of a day they tend to drift. Some zones become oversaturated while others are underserved. If we can model how drivers move between zones, we can predict where they'll end up and proactively reposition them or offer surge incentives."

After analyzing GPS data from 5,000 completed trips, Priya's team has estimated the following hourly transition probabilities. Each entry represents the probability that a driver currently in the row zone will be in the column zone after their next trip (approximately one hour later).

## Transition Data

| From \ To      | Downtown | North Side | South Side | Suburbs |
|:-------------- |:-------- |:---------- |:---------- |:------- |
| **Downtown**   | 0.40     | 0.25       | 0.20       | 0.15    |
| **North Side** | 0.30     | 0.35       | 0.10       | 0.25    |
| **South Side** | 0.20     | 0.10       | 0.45       | 0.25    |
| **Suburbs**    | 0.10     | 0.20       | 0.20       | 0.50    |

RideFlow currently has **200 active drivers** distributed as follows at the start of the morning shift (7:00 AM): 80 Downtown, 50 North Side, 30 South Side, 40 Suburbs.

Revenue per trip by zone:

| Zone | Avg. Revenue per Trip |
|:---- |:-------------------- |
| Downtown | $18.00 |
| North Side | $14.50 |
| South Side | $12.00 |
| Suburbs | $16.00 |

---

## Questions

**(a)** Verify the transition matrix is a valid stochastic matrix. For this Markov chain, are there any absorbing states? Is the chain irreducible (i.e., is it possible to get from any zone to any other zone)? Is it aperiodic? What do these properties imply about the long-run behavior of the chain?

**(b)** Draw a complete state transition diagram with all transition probabilities labeled. Use arrow thickness or color coding to highlight the strongest transition flows (probabilities ≥ 0.25).

**(c)** By hand, compute the probability that a driver starting Downtown will be in the Suburbs after exactly 2 hours. Show your work using the Chapman-Kolmogorov equation. Then verify using Python matrix multiplication.

**(d)** Using Python (NumPy), compute the distribution of the 200 drivers across zones after 1, 2, 3, 4, 5, and 8 hours. Create a stacked area chart or grouped bar chart showing how the driver distribution evolves over time. At approximately what hour does the distribution begin to stabilize?

**(e)** Find the steady-state (long-run) distribution $\boldsymbol{\pi}$ by solving the system $\boldsymbol{\pi} P = \boldsymbol{\pi}$ subject to $\sum \pi_i = 1$. Solve this both analytically (set up the linear system) and computationally (using NumPy's linear algebra solver or by raising $P$ to a large power). How many drivers does RideFlow expect in each zone in the long run?

**(f)** Using the steady-state distribution and the revenue-per-trip data, compute the expected revenue per trip for a randomly selected driver in the long run. If each driver completes an average of 8 trips per shift, what is the expected total daily revenue across all 200 drivers?

**(g)** Priya is considering a **Downtown Incentive Program** that would increase the probability of drivers staying Downtown (by encouraging shorter Downtown-to-Downtown trips). Under this program, the Downtown row changes to:

| From Downtown To | Downtown | North Side | South Side | Suburbs |
|:---------------- |:-------- |:---------- |:---------- |:------- |
| **Downtown**     | 0.55     | 0.20       | 0.15       | 0.10    |

All other rows remain unchanged. Compute the new steady-state distribution. How does the long-run Downtown driver count change? What is the impact on expected daily revenue?

**(h)** Compute the **mean first passage times** — the expected number of hours for a driver to first reach each zone starting from each other zone. Which zone is the hardest to reach from the Suburbs? Present your results in a 4×4 table.

**(i)** Simulate 500 driver trajectories over a 10-hour shift, with each driver starting from their assigned initial zone. Track the number of trips each driver completes in each zone. Compute the simulated average fraction of time spent in each zone and compare it to the theoretical steady-state distribution. Create a visualization comparing the two.

**(j)** Priya wants to know: "If we start the day with our current distribution, how many hours until the actual distribution is within 5% of the steady-state distribution for all zones?" Write code to determine this convergence time. How sensitive is this convergence time to the initial distribution? Test with an extreme case where all 200 drivers start Downtown.

---

## Deliverables

1. A written report (PDF or Word) containing your analysis, interpretations, and recommendations for Priya.
2. A Google Colab notebook with all computational work, clearly commented and organized.
