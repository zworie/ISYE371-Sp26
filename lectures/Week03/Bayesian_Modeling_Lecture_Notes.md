# Operations Research: Probabilistic Models
## Lecture Notes: Bayesian Modeling for Decision Making

*This lecture note was prepared with the assistance of Claude (Anthropic). The instructor is responsible for all content and any errors.*

---

# Part 1: Fundamental Concepts

## 1.1 The Bayesian Framework

In operations research, we make decisions under uncertainty. Bayesian reasoning allows us to update our beliefs as we gather new evidence—precisely how rational decision-makers should operate.

**Core Components:**
- **Prior Probability** $P(H)$: Initial belief about a hypothesis *before* observing new data
- **Likelihood** $P(E|H)$: Probability of observing evidence $E$ *given* that hypothesis $H$ is true
- **Posterior Probability** $P(H|E)$: Updated belief *after* observing evidence

## 1.2 Bayes' Theorem

$$P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E)}$$

**Expanded Form:**

$$P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E|H) \cdot P(H) + P(E|\neg H) \cdot P(\neg H)}$$

The **Bayes Factor** $= \frac{P(E|H)}{P(E|\neg H)}$ measures the strength of evidence:
- Bayes Factor $> 1$: Evidence supports the hypothesis
- Bayes Factor $< 1$: Evidence contradicts the hypothesis
- Bayes Factor $= 1$: Evidence is uninformative

---

# Part 2: Applications in Industrial & Systems Engineering

## 2.1 Predictive Maintenance: Machine Failure Prediction

**Scenario:** A factory has two types of CNC machines: Type A (60% of fleet) with a 5% monthly failure rate, and Type B (40% of fleet) with a 12% monthly failure rate. A machine fails this month.

**Question:** What is the probability the failed machine is Type A?

**Given:**
- $P(\text{Type A}) = 0.60$, $P(\text{Type B}) = 0.40$
- $P(\text{Failure} | \text{Type A}) = 0.05$
- $P(\text{Failure} | \text{Type B}) = 0.12$

**Solution:**

$$P(\text{Failure}) = (0.05)(0.60) + (0.12)(0.40) = 0.03 + 0.048 = 0.078$$

$$P(\text{Type A} | \text{Failure}) = \frac{0.05 \times 0.60}{0.078} = \frac{0.03}{0.078} \approx \mathbf{0.385 \text{ or } 38.5\%}$$

**Decision Insight:** Although Type A machines are more numerous (60%), when a failure occurs, it's more likely (61.5%) to be a Type B machine due to their higher failure rate. This insight can guide maintenance resource allocation.

---

## 2.2 Supply Chain: Supplier Quality Assessment

**Scenario:** A company sources components from three suppliers. Supplier X provides 50% of parts with 2% defect rate, Supplier Y provides 30% with 3% defect rate, and Supplier Z provides 20% with 5% defect rate. A defective part is found.

**Question:** Which supplier most likely provided the defective part?

**Solution:**

$$P(\text{Defect}) = (0.02)(0.50) + (0.03)(0.30) + (0.05)(0.20) = 0.01 + 0.009 + 0.01 = 0.029$$

$$P(X | \text{Defect}) = \frac{0.02 \times 0.50}{0.029} = \frac{0.01}{0.029} \approx \mathbf{34.5\%}$$

$$P(Y | \text{Defect}) = \frac{0.03 \times 0.30}{0.029} = \frac{0.009}{0.029} \approx \mathbf{31.0\%}$$

$$P(Z | \text{Defect}) = \frac{0.05 \times 0.20}{0.029} = \frac{0.01}{0.029} \approx \mathbf{34.5\%}$$

**Insight:** Suppliers X and Z are equally likely sources (34.5% each), despite Z having the highest defect rate! X's large volume compensates for its lower defect rate. This analysis supports data-driven supplier management decisions.

---

## 2.3 Diagnostic Testing: Key Terminology

Before examining quality control and medical diagnosis examples, we must understand the fundamental terminology of diagnostic testing.

### The Confusion Matrix

When a test classifies items as positive or negative, four outcomes are possible:

|  | **Actual Positive** | **Actual Negative** |
|--|---------------------|---------------------|
| **Test Positive** | True Positive (TP) | False Positive (FP) |
| **Test Negative** | False Negative (FN) | True Negative (TN) |

### Definitions

**True Positive (TP):** The test correctly identifies a positive case.
- Example: A defective chip is correctly flagged as defective.

**True Negative (TN):** The test correctly identifies a negative case.
- Example: A good chip is correctly passed as non-defective.

**False Positive (FP):** The test incorrectly flags a negative case as positive (Type I Error).
- Example: A good chip is incorrectly flagged as defective.
- Also called: "False alarm"

**False Negative (FN):** The test incorrectly misses a positive case (Type II Error).
- Example: A defective chip is incorrectly passed as non-defective.
- Also called: "Miss"

### Performance Metrics

**Sensitivity (True Positive Rate):** The probability that the test correctly identifies positive cases.

$$\text{Sensitivity} = \frac{TP}{TP + FN} = P(\text{Test Positive} | \text{Actually Positive})$$

- High sensitivity means few false negatives (rarely misses actual positives)
- A sensitive test is good for *ruling out* disease/defects when negative

**Specificity (True Negative Rate):** The probability that the test correctly identifies negative cases.

$$\text{Specificity} = \frac{TN}{TN + FP} = P(\text{Test Negative} | \text{Actually Negative})$$

- High specificity means few false positives (rarely raises false alarms)
- A specific test is good for *confirming* disease/defects when positive

**False Positive Rate:** The probability of a false alarm.

$$\text{False Positive Rate} = \frac{FP}{FP + TN} = 1 - \text{Specificity} = P(\text{Test Positive} | \text{Actually Negative})$$

**False Negative Rate:** The probability of missing a positive case.

$$\text{False Negative Rate} = \frac{FN}{FN + TP} = 1 - \text{Sensitivity} = P(\text{Test Negative} | \text{Actually Positive})$$

### Memory Aid

- **Sensitivity:** How *sensitive* is the test to detecting actual positives? (Catches the sick/defective)
- **Specificity:** How *specific* is the test to actual negatives? (Avoids false accusations)

---

## 2.4 Quality Control: Diagnostic Testing

**Scenario:** A semiconductor manufacturing facility uses an automated optical inspection (AOI) system to detect defective chips. Historical data shows 3% of chips are defective. The AOI system has a 98% sensitivity (true positive rate) and a 95% specificity (5% false positive rate).

**Question:** If a chip tests positive, what is the probability it is actually defective?

**Given Information:**
- $P(\text{Defective}) = 0.03$ (prior: base rate of defects)
- $P(\text{Not Defective}) = 0.97$
- $P(\text{Positive} | \text{Defective}) = 0.98$ (sensitivity)
- $P(\text{Positive} | \text{Not Defective}) = 0.05$ (false positive rate = 1 − specificity)

**Solution:**

Step 1: Calculate $P(\text{Positive})$ using the Law of Total Probability:

$$P(\text{Positive}) = P(\text{Positive} | \text{Defective}) \cdot P(\text{Defective}) + P(\text{Positive} | \text{Not Defective}) \cdot P(\text{Not Defective})$$

$$P(\text{Positive}) = (0.98)(0.03) + (0.05)(0.97) = 0.0294 + 0.0485 = 0.0779$$

Step 2: Apply Bayes' Theorem:

$$P(\text{Defective} | \text{Positive}) = \frac{P(\text{Positive} | \text{Defective}) \cdot P(\text{Defective})}{P(\text{Positive})}$$

$$P(\text{Defective} | \text{Positive}) = \frac{0.98 \times 0.03}{0.0779} = \frac{0.0294}{0.0779} \approx \mathbf{0.377 \text{ or } 37.7\%}$$

**Key Insight:** Even with a highly accurate test (98% sensitivity), only 37.7% of positive results are true defectives! This is due to the low base rate (3%). This phenomenon is called the **base rate fallacy** and has major implications for quality control decisions.

**Decision Implication:** Should the facility scrap all chips that test positive? At 37.7% precision, they would be discarding ~62.3% good chips. A two-stage inspection or more specific test might be more cost-effective.

---

## 2.5 Medical Diagnosis: Screening Tests

**Scenario:** A hospital implements a screening test for a disease that affects 1 in 1,000 people in the population. The test has 99% sensitivity (true positive rate) and 99% specificity (1% false positive rate).

**Given:**
- $P(\text{Disease}) = 0.001$
- $P(\text{No Disease}) = 0.999$
- $P(\text{Positive} | \text{Disease}) = 0.99$ (sensitivity)
- $P(\text{Positive} | \text{No Disease}) = 0.01$ (false positive rate)
- $P(\text{Negative} | \text{Disease}) = 0.01$ (false negative rate)
- $P(\text{Negative} | \text{No Disease}) = 0.99$ (specificity)

### Question 1: If a patient tests positive, what is the probability they actually have the disease?

**Solution:**

$$P(\text{Positive}) = (0.99)(0.001) + (0.01)(0.999) = 0.00099 + 0.00999 = 0.01098$$

$$P(\text{Disease} | \text{Positive}) = \frac{0.99 \times 0.001}{0.01098} = \frac{0.00099}{0.01098} \approx \mathbf{0.090 \text{ or } 9.0\%}$$

**Surprising Result:** Despite the test being 99% accurate in both directions, a positive result only indicates a 9% chance of actually having the disease! The rare disease prevalence (base rate) dominates the calculation.

### Question 2: If a patient tests negative, what is the probability they actually do NOT have the disease?

**Solution:**

First, calculate $P(\text{Negative})$:

$$P(\text{Negative}) = P(\text{Negative} | \text{Disease}) \cdot P(\text{Disease}) + P(\text{Negative} | \text{No Disease}) \cdot P(\text{No Disease})$$

$$P(\text{Negative}) = (0.01)(0.001) + (0.99)(0.999) = 0.00001 + 0.98901 = 0.98902$$

Apply Bayes' Theorem:

$$P(\text{No Disease} | \text{Negative}) = \frac{P(\text{Negative} | \text{No Disease}) \cdot P(\text{No Disease})}{P(\text{Negative})}$$

$$P(\text{No Disease} | \text{Negative}) = \frac{0.99 \times 0.999}{0.98902} = \frac{0.98901}{0.98902} \approx \mathbf{0.99999 \text{ or } 99.999\%}$$

**Clinical Insight:** A negative test result is highly reliable—we can be 99.999% confident the patient does not have the disease. This is because:
1. The disease is rare (low prior), so most people tested are healthy
2. The test has high specificity (99%), so it correctly identifies most healthy people

This asymmetry between positive and negative predictive values is crucial for understanding screening programs. A negative result effectively "rules out" the disease, while a positive result requires follow-up confirmatory testing.

---

## 2.6 Sequential Bayesian Inference in Quality Inspection

A powerful feature of Bayesian reasoning is **sequential updating**: each observation updates our belief, and today's posterior becomes tomorrow's prior.

### Scenario: Batch Quality Assessment

A quality engineer receives a new batch of components and must determine if it's from a "Good" production run (2% defect rate) or a "Bad" production run (15% defect rate). Based on the supplier's recent history, the prior probability of receiving a Good batch is 80%.

- $P(\text{Good}) = 0.80$, $P(\text{Bad}) = 0.20$
- $P(\text{Defective} | \text{Good}) = 0.02$
- $P(\text{Defective} | \text{Bad}) = 0.15$

The engineer samples items for inspection. Let's compare two approaches:

### Approach 1: Sampling Two Items Simultaneously

The engineer samples two items at once and finds: **one defective, one non-defective**.

For a Good batch, the probability of this outcome (1 defective, 1 non-defective in 2 samples):

$$P(\text{1D, 1ND} | \text{Good}) = \binom{2}{1}(0.02)^1(0.98)^1 = 2 \times 0.02 \times 0.98 = 0.0392$$

For a Bad batch:

$$P(\text{1D, 1ND} | \text{Bad}) = \binom{2}{1}(0.15)^1(0.85)^1 = 2 \times 0.15 \times 0.85 = 0.255$$

Total probability of this evidence:

$$P(\text{1D, 1ND}) = (0.0392)(0.80) + (0.255)(0.20) = 0.03136 + 0.051 = 0.08236$$

Posterior probability:

$$P(\text{Good} | \text{1D, 1ND}) = \frac{0.0392 \times 0.80}{0.08236} = \frac{0.03136}{0.08236} \approx \mathbf{0.381 \text{ or } 38.1\%}$$

### Approach 2: Sequential Sampling (One at a Time)

Now let's sample one item at a time and update sequentially.

**First Sample: Defective**

$$P(\text{Defective}) = (0.02)(0.80) + (0.15)(0.20) = 0.016 + 0.03 = 0.046$$

$$P(\text{Good} | \text{Defective}) = \frac{0.02 \times 0.80}{0.046} = \frac{0.016}{0.046} \approx 0.348$$

After finding one defective item, our belief in a Good batch drops from 80% to 34.8%.

**Second Sample: Non-Defective** (using updated prior of 0.348)

$$P(\text{Non-Defective}) = (0.98)(0.348) + (0.85)(0.652) = 0.341 + 0.554 = 0.895$$

$$P(\text{Good} | \text{Non-Defective}) = \frac{0.98 \times 0.348}{0.895} = \frac{0.341}{0.895} \approx \mathbf{0.381 \text{ or } 38.1\%}$$

### Key Result: Order Doesn't Matter!

Both approaches yield the same final posterior (38.1%). This is a fundamental property of Bayesian inference—the final belief depends only on the total evidence, not the order in which it was observed.

**Mathematically:** Sequential updating is equivalent to batch updating because:

$$P(H | E_1, E_2) = \frac{P(E_1, E_2 | H) \cdot P(H)}{P(E_1, E_2)} = \frac{P(E_2|H) \cdot P(E_1|H) \cdot P(H)}{P(E_1, E_2)}$$

When we update sequentially:
$$P(H|E_1) \rightarrow P(H|E_1, E_2)$$

We get the same result because we're applying the same likelihood ratios, just in different orders.

**Practical Advantage of Sequential Updating:** While the final answer is the same, sequential updating allows for **adaptive decision-making**. After the first defective item, the engineer might decide to:
- Sample more items before deciding
- Implement more stringent inspection
- Reject the batch immediately if posterior falls below a threshold

This flexibility is valuable in real-time quality control systems.

---

# Part 3: Student Exercises

Work through these problems using Bayes' Theorem. You may use Python/Google Colab to verify your calculations.

---

## Exercise 1: Warehouse Inventory (Basic)

A distribution center stores products from two warehouses. Warehouse A supplies 70% of products with a 4% damage rate. Warehouse B supplies 30% with an 8% damage rate. A customer receives a damaged product.

**Questions:**
1. What is the probability of receiving a damaged product overall?
2. Given that a product is damaged, what is the probability it came from Warehouse A?
3. If you want to reduce the overall damage rate, which warehouse should you focus on improving?

---

## Exercise 2: Production Line Diagnosis (Intermediate)

An automotive assembly line has three possible states: Normal (85% of the time), Minor Fault (12%), and Major Fault (3%). A sensor alarm triggers with the following probabilities: 2% when Normal, 70% when Minor Fault, 95% when Major Fault.

**Questions:**
1. What is the overall probability of an alarm?
2. If an alarm sounds, what is the probability of each state (Normal, Minor, Major)?
3. Should you stop the line when the alarm sounds? Justify using your posterior probabilities.

---

## Exercise 3: Sequential Bayesian Update (Advanced)

A quality engineer believes a new batch of raw materials has either High Quality (prior = 0.70) or Low Quality (prior = 0.30). Each test sample from a high-quality batch passes with 90% probability; from a low-quality batch, only 50% pass. Three samples are tested: Pass, Pass, Fail.

**Questions:**
1. Update the probability of High Quality after the first Pass.
2. Update again after the second Pass (using your previous posterior as the new prior).
3. Update after the Fail. What is your final assessment?
4. Verify that testing all three samples simultaneously gives the same final answer.
5. Write Python code to automate this sequential updating process.

---

## Exercise 4: Diagnostic Test Design (Application)

You are designing a quality inspection system. The defect rate is 5%. You can choose between two tests:
- Test A: 95% sensitivity, 90% specificity
- Test B: 85% sensitivity, 98% specificity

**Questions:**
1. For each test, calculate P(Defective | Positive) and P(Not Defective | Negative).
2. Which test would you choose if false positives are very costly (e.g., scrapping good parts)?
3. Which test would you choose if false negatives are very costly (e.g., shipping defective parts)?
4. Propose a two-stage testing strategy using both tests.

---

## Exercise 5: Naïve Bayes Classification (Coding)

Build a simple Naïve Bayes classifier for machine condition monitoring. You have historical data on machine vibration (High/Low) and temperature (High/Low) for machines that eventually failed or continued operating.

**Data:**
- $P(\text{Failure}) = 0.20$, $P(\text{Operating}) = 0.80$
- $P(\text{High Vibration} | \text{Failure}) = 0.85$, $P(\text{High Vibration} | \text{Operating}) = 0.15$
- $P(\text{High Temp} | \text{Failure}) = 0.75$, $P(\text{High Temp} | \text{Operating}) = 0.20$

**Tasks:**
1. Calculate $P(\text{Failure} | \text{High Vibration, High Temp})$ manually.
2. Write a Python function to classify any (Vibration, Temp) combination.
3. Create a decision rule: At what threshold probability should maintenance be scheduled?

---

## Python Starter Code for Exercises

Use the following code templates in Google Colab:

### Basic Bayes' Theorem Calculator

```python
def bayes_theorem(prior, likelihood, false_positive):
    """
    Calculate posterior probability using Bayes' Theorem.
    
    Parameters:
    -----------
    prior : float
        P(H) - prior probability of hypothesis
    likelihood : float
        P(E|H) - probability of evidence given hypothesis is true
    false_positive : float
        P(E|not H) - probability of evidence given hypothesis is false
    
    Returns:
    --------
    float : posterior probability P(H|E)
    """
    # Calculate P(E) using law of total probability
    p_evidence = likelihood * prior + false_positive * (1 - prior)
    
    # Apply Bayes' Theorem
    posterior = (likelihood * prior) / p_evidence
    
    return posterior

# Example: Quality Control Problem (Section 2.4)
result = bayes_theorem(prior=0.03, likelihood=0.98, false_positive=0.05)
print(f"P(Defective | Positive Test) = {result:.4f}")
```

### Multi-Hypothesis Bayes Calculator

```python
def bayes_multi_hypothesis(priors, likelihoods):
    """
    Calculate posterior probabilities for multiple hypotheses.
    
    Parameters:
    -----------
    priors : list
        List of prior probabilities P(H_i) for each hypothesis
    likelihoods : list
        List of likelihoods P(E|H_i) for each hypothesis
    
    Returns:
    --------
    list : posterior probabilities P(H_i|E) for each hypothesis
    """
    # Calculate P(E) = sum of P(E|H_i) * P(H_i)
    p_evidence = sum(l * p for l, p in zip(likelihoods, priors))
    
    # Calculate posteriors
    posteriors = [(l * p) / p_evidence for l, p in zip(likelihoods, priors)]
    
    return posteriors

# Example: Supplier Problem (Section 2.2)
priors = [0.50, 0.30, 0.20]  # X, Y, Z
likelihoods = [0.02, 0.03, 0.05]  # defect rates

posteriors = bayes_multi_hypothesis(priors, likelihoods)
for supplier, post in zip(['X', 'Y', 'Z'], posteriors):
    print(f"P(Supplier {supplier} | Defect) = {post:.4f}")
```

### Sequential Bayesian Updater

```python
def sequential_bayes_update(prior, observations, likelihood_if_true, likelihood_if_false):
    """
    Perform sequential Bayesian updates given a series of observations.
    
    Parameters:
    -----------
    prior : float
        Initial prior probability P(H)
    observations : list
        List of boolean observations (True = positive evidence)
    likelihood_if_true : float
        P(positive observation | H is true)
    likelihood_if_false : float
        P(positive observation | H is false)
    
    Returns:
    --------
    list : posterior probability after each observation
    """
    posteriors = []
    current_prior = prior
    
    for obs in observations:
        if obs:  # Positive observation
            likelihood = likelihood_if_true
            false_pos = likelihood_if_false
        else:  # Negative observation
            likelihood = 1 - likelihood_if_true
            false_pos = 1 - likelihood_if_false
        
        # Update using Bayes' theorem
        p_evidence = likelihood * current_prior + false_pos * (1 - current_prior)
        posterior = (likelihood * current_prior) / p_evidence
        
        posteriors.append(posterior)
        current_prior = posterior  # Today's posterior is tomorrow's prior
    
    return posteriors

# Example: Exercise 3 - Quality Assessment
# Pass = True, Fail = False
observations = [True, True, False]  # Pass, Pass, Fail
posteriors = sequential_bayes_update(
    prior=0.70,
    observations=observations,
    likelihood_if_true=0.90,  # P(Pass | High Quality)
    likelihood_if_false=0.50  # P(Pass | Low Quality)
)

print("Sequential Updates for High Quality Hypothesis:")
for i, (obs, post) in enumerate(zip(observations, posteriors)):
    result = "Pass" if obs else "Fail"
    print(f"  After observation {i+1} ({result}): P(High Quality) = {post:.4f}")
```

### Diagnostic Test Evaluator

```python
def evaluate_diagnostic_test(prevalence, sensitivity, specificity):
    """
    Evaluate a diagnostic test's performance metrics.
    
    Parameters:
    -----------
    prevalence : float
        Prior probability of the condition (base rate)
    sensitivity : float
        True positive rate P(Positive | Condition)
    specificity : float
        True negative rate P(Negative | No Condition)
    
    Returns:
    --------
    dict : PPV, NPV, and other metrics
    """
    # Derived probabilities
    false_positive_rate = 1 - specificity
    false_negative_rate = 1 - sensitivity
    
    # P(Positive) and P(Negative)
    p_positive = sensitivity * prevalence + false_positive_rate * (1 - prevalence)
    p_negative = false_negative_rate * prevalence + specificity * (1 - prevalence)
    
    # Positive Predictive Value: P(Condition | Positive)
    ppv = (sensitivity * prevalence) / p_positive
    
    # Negative Predictive Value: P(No Condition | Negative)
    npv = (specificity * (1 - prevalence)) / p_negative
    
    return {
        'prevalence': prevalence,
        'sensitivity': sensitivity,
        'specificity': specificity,
        'PPV (Positive Predictive Value)': ppv,
        'NPV (Negative Predictive Value)': npv,
        'P(Positive)': p_positive,
        'P(Negative)': p_negative
    }

# Example: Medical Screening (Section 2.5)
results = evaluate_diagnostic_test(
    prevalence=0.001,
    sensitivity=0.99,
    specificity=0.99
)

print("Diagnostic Test Evaluation:")
for metric, value in results.items():
    print(f"  {metric}: {value:.6f}")
```

### Naïve Bayes Classifier

```python
def naive_bayes_classifier(features, class_priors, feature_likelihoods):
    """
    Simple Naïve Bayes classifier for binary features.
    
    Parameters:
    -----------
    features : dict
        Dictionary of feature observations, e.g., {'vibration': 'high', 'temp': 'high'}
    class_priors : dict
        Prior probabilities for each class
    feature_likelihoods : dict
        Nested dict: feature_likelihoods[class][feature][value] = probability
    
    Returns:
    --------
    dict : posterior probabilities for each class
    """
    posteriors = {}
    
    for class_name, prior in class_priors.items():
        # Start with prior
        prob = prior
        
        # Multiply by likelihood of each feature (naïve independence assumption)
        for feature, value in features.items():
            prob *= feature_likelihoods[class_name][feature][value]
        
        posteriors[class_name] = prob
    
    # Normalize
    total = sum(posteriors.values())
    posteriors = {k: v / total for k, v in posteriors.items()}
    
    return posteriors

# Example: Machine Condition Monitoring (Exercise 5)
class_priors = {'failure': 0.20, 'operating': 0.80}

feature_likelihoods = {
    'failure': {
        'vibration': {'high': 0.85, 'low': 0.15},
        'temp': {'high': 0.75, 'low': 0.25}
    },
    'operating': {
        'vibration': {'high': 0.15, 'low': 0.85},
        'temp': {'high': 0.20, 'low': 0.80}
    }
}

# Test all combinations
print("Naïve Bayes Classification Results:")
print("-" * 50)
for vib in ['high', 'low']:
    for temp in ['high', 'low']:
        features = {'vibration': vib, 'temp': temp}
        result = naive_bayes_classifier(features, class_priors, feature_likelihoods)
        print(f"Vibration={vib:4s}, Temp={temp:4s} -> P(Failure) = {result['failure']:.4f}")
```

---

# Summary: Key Takeaways

| Concept | Key Points |
|---------|------------|
| **Prior $P(H)$** | Initial belief before seeing evidence. Comes from historical data, expert knowledge, or domain constraints. |
| **Likelihood $P(E \mid H)$** | How probable is the evidence if the hypothesis is true? Not the same as posterior! |
| **Posterior $P(H \mid E)$** | Updated belief after observing evidence. This is what we want for decision-making. |
| **Sensitivity** | True positive rate—how well the test detects actual positives. |
| **Specificity** | True negative rate—how well the test identifies actual negatives. |
| **Base Rate Fallacy** | Ignoring prior probability leads to incorrect conclusions. Even accurate tests can have low positive predictive value with rare events. |
| **Sequential Updating** | Today's posterior becomes tomorrow's prior. Order of evidence doesn't affect final result. |

**Formula to Remember:**

$$\boxed{P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E)}}$$

---

## Connection to Machine Learning

Bayesian methods are foundational to many ML algorithms:

- **Naïve Bayes Classifier:** Text classification, spam filtering, sentiment analysis
- **Bayesian Neural Networks:** Uncertainty quantification in deep learning
- **Gaussian Processes:** Non-parametric regression with uncertainty estimates
- **Bayesian Optimization:** Hyperparameter tuning, experimental design
- **Hidden Markov Models:** Sequential data modeling, speech recognition
- **Probabilistic Graphical Models:** Complex dependency modeling

---

## Connection to Industrial & Systems Engineering

Bayesian methods have extensive applications across ISE domains. Consider exploring these topics for further study:

### Quality Engineering & Reliability
- **Statistical Process Control (SPC):** Bayesian control charts for detecting process shifts
- **Acceptance Sampling:** Updating beliefs about lot quality based on sample inspection
- **Reliability Analysis:** Estimating failure rates with limited data, Bayesian Weibull analysis
- **Root Cause Analysis:** Probabilistic fault diagnosis in complex systems

### Operations & Supply Chain Management
- **Demand Forecasting:** Bayesian updating of demand distributions as new sales data arrives
- **Inventory Management:** Newsvendor problem with uncertain demand parameters
- **Supplier Evaluation:** Updating supplier quality ratings based on inspection results
- **Risk Assessment:** Quantifying supply chain disruption probabilities

### Healthcare Systems Engineering
- **Clinical Decision Support:** Diagnostic reasoning under uncertainty
- **Drug Development:** Bayesian adaptive clinical trial designs
- **Hospital Operations:** Patient flow prediction, resource allocation
- **Epidemiology:** Disease outbreak detection and modeling

### Manufacturing & Process Engineering
- **Predictive Maintenance:** Estimating remaining useful life of equipment
- **Design of Experiments:** Bayesian optimal experimental design
- **Process Optimization:** Bayesian optimization for manufacturing parameters
- **Calibration:** Updating measurement uncertainty with calibration data

### Human Factors & Decision Analysis
- **Human Reliability Analysis:** Estimating human error probabilities
- **Decision Support Systems:** Incorporating expert judgment with data
- **Risk Communication:** Presenting probabilistic information to decision-makers

### Emerging Applications
- **Digital Twins:** Real-time model updating with sensor data
- **Autonomous Systems:** Sensor fusion for robotics and automated vehicles
- **Smart Manufacturing:** Online learning in Industry 4.0 environments

**Search Terms for Further Study:** Bayesian inference in quality control, Bayesian reliability analysis, Bayesian demand forecasting, Bayesian clinical trials, Bayesian optimization manufacturing, probabilistic risk assessment.

---

## Further Reading & Resources

- "Thinking, Fast and Slow" by Daniel Kahneman (cognitive biases including base rate neglect)
- scikit-learn Naïve Bayes documentation: `sklearn.naive_bayes`
- "Bayesian Reasoning and Machine Learning" by David Barber (free online)
- PyMC for probabilistic programming in Python
- "Bayesian Methods for Hackers" by Cameron Davidson-Pilon (free online, practical Python examples)
- "Statistical Quality Control" by Montgomery (Bayesian methods in SPC)

---

## Sources and References

These notes were written by the instructor for ISYE 371 (Spring 2026) with the assistance of Claude (Anthropic), as stated at the top. No passage is copied from a textbook. The subject matter is standard operations research, and the optional reference texts treat it at the locations below. None is required reading.

**Where the reference texts treat this material.**

- Bayes' theorem, posterior probabilities and their use in decisions: Hillier & Lieberman, §24.4 (Conditional Probability and Independent Events) and §16.3 (Decision Making with Experimentation); Taha, Ch. 15 (Decision Analysis and Games).

**Specific results, examples and tools.**

- Bayes' theorem is named for Thomas Bayes (Bayes, 1763).
- Computations in the companion notebooks use NumPy (Harris et al., 2020), SciPy (Virtanen et al., 2020) and Matplotlib (Hunter, 2007).

Full bibliographic details are in the course [REFERENCES](../../REFERENCES.md) file.
