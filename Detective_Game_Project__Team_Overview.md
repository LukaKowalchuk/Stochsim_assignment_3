# Detective-Game Project: Team Overview

> **Status:** Planning only. Nothing has been built yet, so there are no results.
> All probabilities, likelihoods and weights below are **assumptions** that the team can change.
> To be checked against the original docx, the JSON file (described as v1.4, not yet verified) and the CSI episode description.

---

## 1. The concept

We turn a numbered, branching detective game into a **graph simulator**. Each node is an action, such as interrogating someone, searching the suite or running a lab test. Actions cost forensic budget and reveal clues. Some actions unlock further branches.

Simulated investigators follow different **search policies**. They update beliefs about who did it and with what, then either accuse or abstain. We compare the policies and ask which model assumptions drive the results most.

### Hidden ground truth (used only for scoring)

- **Culprit:** Janet Jackson
- **Weapon:** the crucifix / decorated artefact

The simulated investigator never sees these.

### The game

- A man (Bert Baringer) is found below a hotel/casino roof.
- Node numbers identify branches, not costs. Node costs run from 1 to 10.
- The original budget is **100**. We model **50** by default and vary it from **20 to 100**.
- Backtracking is **free**.
- There are several valid routes, not one "correct path".

### Key clues

| Node | Clue |
|---|---|
| 50 | Autopsy: killed with a decorated artefact, like a crucifix, before the fall |
| 46 | Crucifix hidden in the couch |
| 56 | Crucifix fingerprint matches Janet |
| 40 / 54 | Janet admits a bottle attack, and her prints are on the bottle. This is a partial explanation and a red herring. |
| 10, 29 | Janet's relationship to Baringer |
| 31–36, 41–42 | Alibis (Janet and Redfort cover for each other) |
| 48 | He was pushed |

**Possible hooks for the alibi clues:**
- Redfort's office is about 45 minutes from the hotel.
- His secretary didn't actually see him leave.

---

## 2. How a simulated run works

```mermaid
flowchart TD
    A["Start at node 1<br>budget B"] --> B["List affordable,<br>unlocked actions"]
    B --> C["Search policy<br>picks an action"]
    C --> D["Pay cost,<br>discover clue (prob d)"]
    D --> E["Interpret clue (prob q),<br>strength k"]
    E --> F["Bayesian update:<br>culprit and weapon beliefs"]
    F --> G{"Stop rule:<br>threshold met<br>or budget out?"}
    G -- "No" --> B
    G -- "Yes" --> H["Output label<br>or ABSTAIN"]
    H --> I["Score using hidden truth"]
```

### Belief model (assumed, all adjustable)

- **Culprit priors:** Janet / Redfort / Other = **0.35 / 0.25 / 0.40**
- **Weapon priors:** crucifix / bottle / other object / no weapon = **0.20 / 0.30 / 0.30 / 0.20**
- Each clue has a likelihood P(evidence | hypothesis). These **don't need to sum to 1** across hypotheses. The **posterior** is normalized and does sum to 1.
- Example: the node 56 match has culprit likelihoods of **0.80 / 0.15 / 0.15** for Janet / Redfort / Other.
- Example: the node 50 autopsy has weapon likelihoods of **0.90 / 0.05 / 0.15 / 0.01** for crucifix / bottle / other / no weapon.
- Evidence groups are counted once to avoid double counting. The initial model assumes conditional independence.

### Four separate clue concepts

1. **Discovery:** does the investigator find the clue?
2. **Test reliability:** is the test result correct?
3. **Interpretation:** does the investigator understand it?
4. **Evidential strength:** how much should it shift beliefs?

Clue categories are forensic, testimonial/alibi, records/digital, scene-search and navigation. Category does not by itself determine reliability.

### Illustrative run (assumed model, not a result)

- Route: `3, 5, 10, 38, 40, 41, 43, 45, 46, 56, 57, 50`, with free backtracking and perfectly understood clues.
- At cost **29**, beliefs are about **0.834 Janet** and **0.637 crucifix**.
- After the autopsy at cost **40**, the crucifix reaches **0.957**.
- At threshold 0.6, both pass at cost 29. At 0.8, both pass at cost 40.
- At threshold 0.9, the culprit is still below threshold at the end of this route, so the policy abstains.
- Other proposed routes to Janet: `3 → 5 → 10 → 38 → 40` or `3 → 6 → 29 → 38 → 40`.
- One proposed investigation set cost **39** under assumed branch accounting. Legality and costs must be checked against the actual game data.

---

## 3. Search policies

All policies get the same budget.

1. **Brownian-like:** local moves to neighbouring nodes in the graph.
2. **Lévy-like:** mostly local moves, with occasional longer jumps (tail exponent α = 1.5, assumed).
3. **Benchmark:** cheapest-first or targeted search.

> These are **analogies**. We must define a graph distance and what a "jump" means before they are meaningful. Budget is spent on actions, not modelled as Brownian motion. The movement rule determines which clues become reachable.

---

## 4. Scoring

### Provisional composite score

| Component | Weight |
|---|---|
| Correct culprit | +100 |
| Correct weapon | +50 |
| Wrong accusation | −100 |
| Budget spent | −1 per unit |

### Also reported separately

- Culprit accuracy
- Weapon accuracy
- Wrong-accusation rate
- Abstention rate
- Solve rate
- Cost

### Decisions still open

- Does the wrong-accusation penalty apply to the culprit, the weapon, or both separately?
- Does abstaining score 0 for that component?
- What counts as "solved"?

### Accusation thresholds

- Separate culprit and weapon thresholds default to **0.8**, swept over **0.5–0.95**.
- Lower thresholds save budget but risk more wrong accusations.
- The break-even threshold F/(R+F) assumes abstention has zero utility. It doesn't tell us whether to keep investigating.
- Posterior confidence is only as good as the assumed model.

---

## 5. Where the course concepts fit

| Concept | Role in the project | Fit |
|---|---|---|
| **Global sensitivity analysis (Sobol)** | **Main result.** Which inputs drive score, solve rate and cost? | Strong |
| **Monte Carlo** | Repeat investigations to estimate mean score and solve probability, with confidence intervals | Strong |
| **Hypothesis testing** | Paired comparison of policies on matched scenarios. Use a paired t-test or Wilcoxon for score, and McNemar for solved/not solved. Report effect sizes and CIs. | Strong |
| **Variance reduction** | Common random numbers across policies. Compare the variance of independent replicate estimates, not raw score variance. | Good |
| **SDE** | Optional. Model log-odds evidence as dX = μ dt + σ dW hitting a threshold, and validate it against the discrete simulator. | Weak fit. Include only if required. |

### 5.1 Global sensitivity analysis design

This addresses the question: *"How much less uncertain would the output be if we knew this input?"*

- **Method:** Sobol first-order (S_i) and total-effect (S_Ti) indices. Run them separately for expected score, solve probability and mean budget used.
- **Candidate inputs:**
  - budget (20–100)
  - accusation thresholds (0.5–0.95)
  - discovery d
  - interpretation q
  - evidence strength k
  - priors
  - Lévy α
  - score weights
- **The simulator is stochastic.** Define the target as f(θ) = E[score | θ], estimated from R replicate runs per parameter setting. Then quantify the Monte Carlo noise, for example with bootstrap CIs on the indices.
- **Strategy is categorical, and α only matters under Lévy.** Run the analysis per strategy, or handle the conditional parameter explicitly. Standard Sobol assumes independent inputs.
- **Cost:** with SALib, N(D+2) parameter settings (first-order and total effects only), times R replicates. For example, N = 1024 and D = 7 gives 9,216 settings, or about 460k runs at R = 50. That is feasible on a small graph.
- **Interpretation:** the indices depend on the ranges we choose. They show importance, not direction. Add one-at-a-time plots to show direction.
- **Reporting:** we won't present invented numbers as findings. Charts show only what the simulator actually produces.

### 5.2 Monte Carlo

Simulate many investigations per setting. Estimate mean score and solve probability with uncertainty intervals.

### 5.3 Hypothesis testing

- Compare strategies on **matched scenarios**.
- Paired test for score, and McNemar's test for paired binary outcomes, where assumptions hold.
- Report effect sizes and confidence intervals.
- A test on variance can compare policy score variability or estimator variability. These are different questions.

### 5.4 Variance reduction

- Use common random numbers across strategies, applied carefully so outcomes stay valid.
- Compare the variance of **independent replicate estimates**, not raw policy-score variances.
- Stratification and other methods are secondary.
- Prefer confidence intervals or bootstrap over an automatic F-test, because the F-test assumptions are strict.

### 5.5 SDE (optional)

- The game is a discrete graph, so this is the least natural fit.
- If required, approximate evidence/log-odds as dX = μ dt + σ dW and link it to the belief threshold. Validate it against the discrete model.
- Don't confuse this with the Brownian-like **search strategy**.
- A body-cooling SDE would need invented observations and a real effect on decisions. Be candid that it may be forced.

---

## 6. Suggested team workflow

1. **Data:** verify the graph, costs and prerequisites against the original docx and JSON.
2. **Decisions:** agree on candidate answers, scoring rules, valid navigation and stopping rules.
3. **Minimal simulator:** one policy, deterministic clues, with unit checks. The reference route should cost 29 and then 40.
4. **Stochastic layer:** discovery, interpretation, noisy tests, multiple policies.
5. **Experiments:** Monte Carlo and paired policy comparisons, with variance reduction.
6. **Sobol analysis:** the main deliverable.
7. **Optional:** the SDE approximation, if time allows.

---

## 7. Caveats

- All probabilities and likelihoods are **assumptions**, not game facts.
- The reference route's cost depends on prerequisite and branch accounting, so check it against the actual data.
- Fixed clue summaries plus assumed likelihoods don't yet form a full generative model of test results or false positives.
- The JSON file hasn't been checked yet.
- Nothing has been built, so there are no results yet.
