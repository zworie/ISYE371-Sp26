# ISYE 371: Probabilistic Operations Research
## In-Class Case Discussion: The 2026 TSA Checkpoint Crisis
### A Queuing Theory Perspective

**Northern Illinois University — Department of Industrial & Systems Engineering** | Spring 2026

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

## The Situation (This Is Happening Right Now)

Since February 14, 2026, a partial government shutdown has left TSA officers working without pay. The result is an unprecedented queuing crisis at U.S. airports:

- **Wait times exceeding 4 hours** at major hubs (Houston IAH, Atlanta ATL, JFK, LaGuardia) [1, 2, 4]
- **Callout rates of 40–50%** at the worst-affected airports; the national callout rate hit a record 11.76% [1, 2]
- **Nearly 500 TSA officers have quit** since the shutdown began [1, 5]
- Houston's George Bush Intercontinental Airport (IAH) normally operates **37 checkpoint lanes** — currently **fewer than half are open** [5, 8]
- TSA's deputy administrator testified to Congress that these are **"the highest wait times in TSA history"** across the agency's 24-year existence [2, 4]
- Airports are advising passengers to arrive **4 hours early** for domestic flights (normally 2 hours) [8]
- Some smaller airports face the possibility of **complete checkpoint shutdowns** if staffing drops further [4]

**The response so far:** ICE agents have been deployed to 14 airports to assist with non-specialized tasks (ID checks, crowd control, exit lane monitoring) [1, 4]. Airport employees and airline partners are helping with bin organization and passenger communication [5, 8]. But ICE agents cannot operate X-ray machines or body scanners — the bottleneck tasks [4].

---

## Modeling the TSA Checkpoint as a Queuing System

### Step 1: Identify the Components

| Component | In this system |
|-----------|---------------|
| **Customers** | Passengers needing security screening |
| **Servers** | Screening lanes (each staffed by ~3–5 TSA officers) |
| **Queue** | The line of passengers waiting to enter a screening lane |
| **Service process** | ID check → divesting (bins) → X-ray scan of bags → body scanner/metal detector → re-collect belongings |
| **Arrival process** | Passengers arrive based on flight schedules; bursty during peak departure waves |
| **Queue discipline** | Mostly FCFS, with priority lanes for PreCheck and CLEAR members |

### Step 2: Quantify with Data

From public sources, we can estimate reasonable parameters:

| Parameter | Normal operations | During shutdown |
|-----------|------------------|-----------------|
| Screening lanes open (IAH) | 37 | ~16 |
| Throughput per lane | ~150–180 passengers/hr [12] | ~150–180 passengers/hr (same per lane) |
| Total screening capacity | ~5,500–6,660 pax/hr | ~2,400–2,880 pax/hr |
| Peak arrival rate | ~4,000–5,000 pax/hr | ~4,000–5,000 pax/hr (unchanged) |
| Avg service time per passenger | ~20–24 sec (in lane) | ~20–24 sec (same) |
| Wait time (typical) | 15–30 min | **60–270 min** |

**The demand hasn't changed. Only the supply has.**

### Step 3: What Kendall's Notation Applies?

The TSA checkpoint is approximately:

$$M/G/s/K$$

- **M**: Arrivals are reasonably modeled as Poisson (many independent passengers from many flights)
- **G**: Service times are general — they vary significantly (PreCheck is faster; passengers with many bags are slower; random secondary screening adds time)
- **s**: Multiple servers (screening lanes) in parallel
- **K**: Finite capacity (the physical terminal can only hold so many people)

For a simplified analysis, we can approximate it as **M/M/s** and examine what happens when $s$ drops dramatically.

---

## Discussion Questions for Class

### Question 1: Why does halving the lanes more than double the wait?

IAH went from 37 lanes to ~16 (a 57% reduction). But wait times went from ~20 minutes to 240+ minutes — a **12× increase**.

**Use queuing theory to explain this.** Think about the utilization trap:

- **Normal:** $\rho = \lambda/(s\mu)$. If $\lambda = 5{,}000$ pax/hr and $s\mu = 37 \times 160 = 5{,}920$ pax/hr, then $\rho = 0.84$. Busy but manageable.
- **Shutdown:** Same $\lambda = 5{,}000$, but now $s\mu = 16 \times 160 = 2{,}560$ pax/hr. So $\rho = 1.95$.

$\rho > 1$: **the system is unstable.** The queue grows without bound. There is no steady state — the line grows faster than it can be served. This isn't a "longer wait" problem; it's a **system failure**.

> **Key insight for students:** The relationship between capacity reduction and wait time is not linear. A 57% capacity cut doesn't cause a 57% increase in wait — it causes the system to cross the stability boundary, and queuing theory tells us the consequences are catastrophic.

### Question 2: Why doesn't deploying ICE agents help much?

ICE agents perform non-specialized tasks: ID checks at entrances, guarding exit lanes, crowd control. They **cannot** operate the bottleneck equipment (X-ray machines, body scanners).

**In queuing terms:** The screening checkpoint is a **tandem (series) queue** with multiple stages:

```
ID check → Divesting → X-ray + Body Scan → Re-collect belongings
 (Stage 1)   (Stage 2)      (Stage 3)           (Stage 4)
```

The **bottleneck** is Stage 3 — the X-ray and body scanning, which requires trained TSA officers and specialized equipment. Adding capacity at Stage 1 (ID checks) does not increase throughput if Stage 3 is the constraint.

This is a direct application of the **bottleneck principle**: in a series of queues, the overall throughput is limited by the slowest stage. Adding ICE agents at non-bottleneck stages is like widening a highway on-ramp while leaving the bridge at one lane.

### Question 3: Why are PreCheck lines shorter but not immune?

TSA PreCheck passengers use separate, dedicated lanes with a faster service process (no shoe removal, no laptop removal, no liquid restrictions) [6, 9]. This is a **priority queue** with a separate, faster server pool.

But even PreCheck lines are getting longer during the shutdown because:

1. **Shared staffing pool:** TSA officers assigned to PreCheck lanes may be reassigned to standard lanes when understaffed
2. **Reduced PreCheck lanes:** Fewer total lanes means fewer PreCheck lanes too
3. **Increased PreCheck enrollment:** More passengers sign up for PreCheck to escape long lines, increasing $\lambda_{\text{PreCheck}}$

**Queuing insight:** Splitting into PreCheck and standard is a form of **customer class segmentation**. It works well when there's enough total capacity. When total capacity drops below demand, even the priority class suffers.

### Question 4: Why is Houston IAH so much worse than Houston Hobby?

Both airports are in Houston. Hobby is 30 miles south of IAH. But Hobby's wait times have been significantly shorter [5].

Reported reason: additional TSA officers sent by the National Deployment Office were disproportionately assigned to Hobby [5].

**Queuing insight:** This is a **resource allocation** problem across a network of queues. Given a fixed number of officers, how should they be distributed across airports (or checkpoints within an airport) to minimize total system-wide waiting?

This is *not* as simple as giving more officers to the busier airport. The nonlinear relationship between utilization and wait time means that moving officers from a low-utilization checkpoint to a high-utilization one can produce huge net benefits — or make things worse if both end up near $\rho = 1$.

---

## Proposals to Improve the Situation: A Queuing Theory Toolkit

### Proposal 1: Increase the Number of Servers (Restore Capacity)

**The obvious fix:** Pay the TSA officers so they come back to work. Reopen all 37 lanes at IAH. This is the direct solution — increase $s$ until $\rho < 1$ again. (Note: even if funding is restored, TSA reports it takes 4–6 months to train a new officer [2], so the ~500 who quit cannot be quickly replaced.)

**Queuing model:** For $\lambda = 5{,}000$ pax/hr and $\mu = 160$ pax/hr per lane:
- $s = 37$: $\rho = 0.84$, system stable, reasonable wait times
- $s = 32$: $\rho = 0.98$, barely stable, very long waits
- $s = 31$: $\rho = 1.01$, **unstable** — queues grow forever

There is a sharp **cliff** around $s = 32$. The system is highly sensitive to capacity near the stability boundary.

### Proposal 2: Reduce the Arrival Rate (Demand Management)

If you can't increase $s$, reduce $\lambda$:

- **Staggered arrival times:** Airlines and airports could spread departure schedules more evenly to reduce peak-hour surges. This converts a bursty (non-Poisson) arrival process into a smoother one.
- **Appointment-based screening:** Some airports in other countries use reservation systems for security. Passengers book a screening time slot, converting random arrivals into scheduled (deterministic) arrivals. In Kendall's notation, changing the "A" from M to D dramatically reduces queue length.
- **Divert to less-congested airports:** Hobby has shorter lines than IAH. Travelers with flexible itineraries could reroute. This is **load balancing** across a network of queues.

### Proposal 3: Reduce the Service Time (Speed Up the Bottleneck)

Reduce $1/\mu$ — make each screening faster:

- **Automated Screening Lanes (ASLs):** These allow multiple passengers to load bins simultaneously on parallel conveyor belts, with automated return. Bags needing secondary inspection are automatically diverted without stopping the line. ASLs increase throughput per lane from ~150 to potentially 200+ passengers/hr [11, 12].
- **CT X-ray technology:** 3D scanning allows passengers to leave electronics and liquids in bags, eliminating the divesting bottleneck. Denver's new checkpoint uses these [10].
- **Expand PreCheck enrollment:** PreCheck passengers have fewer divesting steps, so their $1/\mu$ is smaller. Increasing the fraction of PreCheck travelers effectively reduces the system-wide average service time.
- **Biometric identity verification (CLEAR, CAT-2):** Automated facial recognition replaces manual ID checks, reducing Stage 1 time and freeing officers for Stage 3 [6, 10].

**Queuing impact:** Even modest reductions in service time have outsized effects when $\rho$ is near 1. If ASLs increase lane throughput by 20% (from 160 to 192 pax/hr), then 16 lanes can handle $16 \times 192 = 3{,}072$ pax/hr instead of 2,560 — potentially enough to handle off-peak demand.

### Proposal 4: Pool Resources (Consolidation)

The **pooling effect** from our Session 1 notebook applies directly:

- **Consolidate checkpoints:** Instead of operating 3 separate checkpoints at 30% capacity each, close 2 and operate 1 at near-full capacity with all available officers. This is exactly the "one serpentine line" principle.
- **Cross-train non-TSA staff:** Airport employees already help with bin organization and passenger communication [8]. If they could be certified for additional tasks (e.g., divesting assistance, document checks), this effectively increases the server pool.
- **Flexible lane assignment:** Dynamically convert standard lanes to PreCheck lanes (or vice versa) based on real-time demand in each class.

### Proposal 5: Redesign the Queue Discipline

- **Virtual queuing:** Instead of physically standing in line, passengers get a place in a virtual queue (via app) and are called when it's their turn. This doesn't reduce wait time but transforms the experience — passengers can sit, eat, or shop instead of standing. Airlines in some countries use this approach. (Note: several airports including JFK and Atlanta have suspended online wait time reporting during the crisis, highlighting the lack of real-time queue information [4, 8].)
- **Batch processing:** During peak periods, process passengers in batches aligned with flight departures. Passengers on the next departing flight get priority. This is a form of **dynamic priority scheduling**.
- **Separate lanes by complexity:** Create express lanes for passengers with no checked bags or minimal carry-ons (low service time), and standard lanes for families or passengers with many items (high service time). This reduces the variance of service times within each lane — the M/D/s effect (lower variance → lower wait).

### Proposal 6: Private Screening Contractors

Twenty U.S. airports use private security contractors instead of TSA, and they are **not affected by the shutdown**. San Francisco (SFO) and Kansas City (MCI) are among them. These airports have maintained normal operations throughout the crisis [3].

**Queuing insight:** This is a **redundancy and resilience** strategy. Having a mix of federal and private screeners creates a system that is robust to single points of failure (like government shutdowns). In reliability engineering terms, it's the difference between a series system (one failure breaks everything) and a parallel system (redundant capacity absorbs failures).

---

## Summary: What Queuing Theory Teaches Us About the TSA Crisis

| Concept | How it appears in the TSA crisis |
|---------|----------------------------------|
| **Stability condition** ($\rho < 1$) | Losing half the lanes pushes $\rho$ above 1 — the system breaks |
| **Nonlinear congestion** | 57% capacity cut → 12× wait time increase |
| **Bottleneck analysis** | X-ray/body scan is the constraint; adding ICE at non-bottleneck stages doesn't help |
| **Pooling effect** | Consolidating checkpoints is better than spreading thin |
| **Priority queues** | PreCheck as a customer class; effective when total capacity is sufficient |
| **Tandem queues** | Multi-stage screening process; overall throughput limited by slowest stage |
| **Service time reduction** | ASLs, CT scanners, biometrics reduce $1/\mu$ — outsized impact near $\rho = 1$ |
| **Demand management** | Stagger arrivals, appointment systems → reduce $\lambda$ peaks |
| **Network optimization** | Allocating officers across airports is a network-of-queues resource allocation problem |
| **System resilience** | Private contractor airports unaffected — value of redundancy |

> **The fundamental lesson:** A queuing system operating near capacity is fragile. When utilization crosses the stability boundary, the system doesn't degrade gracefully — it collapses. The TSA crisis is a real-time, nationally visible demonstration of this principle.

---

## References

1. **CNN** (March 26, 2026). "ICE agents take bigger role amid long TSA lines at airports."
   https://www.cnn.com/2026/03/26/us/tsa-airport-weekend-security-delays

2. **NPR** (March 25, 2026). "Travelers are facing the longest TSA wait times in history."
   https://www.npr.org/2026/03/25/nx-s1-5760981/tsa-wait-times-lines

3. **NPR** (March 21, 2026). "TSA wait times are unpredictable amid government shutdown."
   https://www.npr.org/2026/03/21/nx-s1-5755796/airport-security-tsa-lines-travel-tips

4. **Time** (March 24, 2026). "Why Are Airport Wait Times So Long? The TSA Crisis and ICE's Involvement, Explained."
   https://time.com/article/2026/03/24/airport-wait-times-security-lines-tsa-ice-dhs-shutdown

5. **The Texas Tribune** (March 27, 2026). "Long lines continue to plague Houston's busiest airport."
   https://www.texastribune.org/2026/03/27/texas-houston-airport-tsa-staffing-delays-lines

6. **CNN** (March 26, 2026). "Are there ways to reduce airport wait times during the shutdown?"
   https://www.cnn.com/2026/03/26/travel/tsa-precheck-wait-times

7. **11Alive / WXIA Atlanta** (March 26, 2026). "What to know about TSA wait times at Atlanta airport."
   https://www.11alive.com/article/travel/what-to-know-about-tsa-wait-times-atlanta-airport-delays-continue/85-c8e93994-3e6e-4bf3-9ccc-564f18dd6678

8. **Houston Airports** (updated March 25, 2026). "IAH Security — TSA Wait Times & Airport Security Updates."
   https://www.fly2houston.com/iah/security/

9. **TSA.gov**. "Security Screening."
   https://www.tsa.gov/travel/security-screening

10. **TSA.gov** (August 4, 2025). "TSA to begin Operations at New East Security Checkpoint at DEN." (Describes Automated Screening Lanes, CT X-ray, and biometric technologies.)
    https://www.tsa.gov/news/press/releases/2025/08/04/tsa-begin-operations-new-east-security-checkpoint-den

11. **TSA.gov** (September 22, 2020). "TSA highlights features of security checkpoint at The New SLC." (Describes Automated Screening Lane technology and throughput improvements.)
    https://www.tsa.gov/news/press/releases/2020/09/22/tsa-highlights-features-security-checkpoint-new-slc

12. **Mead & Hunt** (2021). "Terminal Capacity Analysis — Checkpoint Requirements and Planning Guide." (Source for screening lane throughput estimate of 150–180 passengers/hr.)
    https://iflysun.com/wp-content/uploads/2022/04/2-SUN-TAP-Terminal-Capacity-Analysis_21-11-30.pdf

13. **DHS.gov**. "Check Wait Times."
    https://www.dhs.gov/check-wait-times

14. **TakeoffTimer** (2026). "TSA Wait Times Live — Security Checkpoint Wait Times 2026."
    https://www.takeofftimer.com/tsa-wait-times/

---

## Sources and Textbook Correspondence

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Queuing analysis applied to a current event: Hillier & Lieberman, Ch. 17 (Queueing Theory); Taha, Ch. 18 (Queuing Systems).

**Specific results, examples and tools.**

- Facts about the 2026 TSA staffing situation come from the news and agency sources listed in the References section above, as of the dates shown there.

Bibliographic details for the reference texts are in the course [REFERENCES](../../../REFERENCES.md) file.
