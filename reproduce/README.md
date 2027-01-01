# Reproduce the results

<p><a href="../manuscript/large-scale-domain-expert-feedback-governance-and-adaptive-review.md" title="Article"><img src="../assets/readme/guide/article.svg" alt="Article" width="23%" height="42" align="top"></a><a href="../README.md#research-map" title="Research map"><img src="../assets/readme/guide/open-map.svg" alt="Research map" width="34%" height="42" align="top"></a><a href="run_all.py" title="Code"><img src="../assets/readme/guide/code.svg" alt="Code" width="19%" height="42" align="top"></a><a href="results.md" title="Results"><img src="../assets/readme/guide/results.svg" alt="Results" width="24%" height="42" align="top"></a></p>

The [full report](results.md) records **158 of 158 checks passing** against the [article](../manuscript/large-scale-domain-expert-feedback-governance-and-adaptive-review.md), with 200,000 draws of the audit lottery per policy and seed `20231101`.

## Run the analysis

Use Python 3.12 or later from the repository root. The code uses only the standard library, including `random.binomialvariate`. The full run takes a few minutes and includes the sensitivity analysis.

```bash
python reproduce/run_all.py
```

For a shorter run with 20,000 draws per policy and no sensitivity analysis, use

```bash
python reproduce/run_all.py --quick
```

**Both commands overwrite [`reproduce/results.md`](results.md)** and print the report. Run the full command again to restore the complete report after a quick run. The optional `--seed` argument sets the integer seed for the audit draws.

[`run_all.py`](run_all.py) contains the article’s numerical targets, comparison tolerances and additional checks of the formulas. It returns `0` when every check passes and `1` if any check fails.

The [reproduction workflow](../.github/workflows/reproduce.yml) runs `python -I reproduce/run_all.py` with Python 3.12 on pushes to `main`, pull requests and manual runs.

## Reference batch

The `REFERENCE` profile in [`profile_study.py`](profile_study.py) defines the 10,000 submissions in [Section 6, Table 1](../manuscript/large-scale-domain-expert-feedback-governance-and-adaptive-review.md#6-results-on-a-reference-batch).

| Input | Routine | Intermediate | Hardest |
| --- | ---: | ---: | ---: |
| Share of submissions | 60% | 30% | 10% |
| Original defect rate $`q`$ | 1% | 10% | 35% |
| Frozen risk prediction $`f`$ | 2% | 8% | 30% |
| Reference audit cost $`c`$ | 1 | 1.5 | 3 |
| Share of defects removed by one review | 80% | 80% | 30% |

The batch contains 710 original defects. A review costs half as much as an audit in the same stratum. Every submission has an audit probability of at least 3%. A reference audit produces a solution that corrects an audited defect before delivery.

## Measurement at 2,000 cost units

[`audit_allocation.py`](audit_allocation.py) compares three policies at equal expected audit cost. The `budget_matched` function finds the multiplier by bisection, subject to the probability floor and ceiling in [D7](../docs/derivations.md#d7-the-optimal-audit-allocation).

| Policy | Audit probability before clipping | SD of the estimate (percentage points) |
| --- | --- | ---: |
| Uniform | Constant | 0.568 |
| Risk-first | Proportional to $`f_i`$ | 0.657 |
| Residual- and cost-aware | Proportional to $`\sqrt{m_i/c_i}`$ | 0.515 |

Here $`m_i = q_i(1-q_i)+(q_i-f_i)^2`$ is the expected squared prediction error. The runner compares the optimal standard deviation from the direct calculation, the [closed form](../docs/derivations.md#d8-the-gain-over-uniform-sampling-and-the-budget-identity) and the independent implementation in `profile_study.py`.

**Repeated sampling.** Within each stratum, the prediction and audit probability are constant. Independent Bernoulli sampling makes the counts of audited defective and clean submissions independent binomial variables. Drawing these two counts per stratum gives the same distribution for the estimate as drawing all 10,000 audit indicators.

The runner checks the mean estimate, the variance across draws and the mean of the [variance estimator](../docs/derivations.md#d5-the-design-variance-and-an-unbiased-estimator-of-it). The two variance comparisons allow a relative difference of 1% in the full run and 3% with `--quick`.

## Repair at fixed capacity

[`remediation.py`](remediation.py) reproduces the worked example in Section 5. Two groups of 100 tasks compete for 100 equal-cost reviews. Review reduces risk from 40% to 30% in one group and from 15% to 1% in the other. Ranking by initial risk leaves 45 expected errors. Ranking by removable loss leaves 41, the exhaustive optimum.

The script checks the [exchange identity](../docs/derivations.md#d11-repair-follows-removable-loss) on 10,000 random pairs and the [allocation error bound](../docs/derivations.md#d12-allocation-under-estimated-action-risks) on 300 exhaustively solved instances. The bound is $`2N\delta`$ when each estimated post-action risk differs from its true value by at most $`\delta`$.

## Joint allocation at 5,000 cost units

[`profile_study.py`](profile_study.py) computes the [five plans in Table 5](results.md#one-budget-two-products-section-6). For fixed audit probabilities, the optimal review shares have a closed form. The search follows the precision ceiling when one applies and checks the solution against a search over the full range of audit probabilities.

The script recovers the budget price $`\lambda`$ and precision price $`\nu`$ from the resulting plans. For the plans matching risk-first and uniform precision, the values of $`\nu`$ implied independently by the routine and intermediate strata agree to six digits, a numerical check of [D13](../docs/derivations.md#d13-the-joint-rule).

Two comparisons use different precision targets.

- **Against risk-first routing.** At a standard deviation of 0.657 percentage points, compare `joint_rule_matched_precision` with `risk_first_both`. The expected reduction is $`1-197.0724/320.8556 \approx 38.6\%`$.
- **Against sequential planning.** At 0.515 percentage points, compare `joint_rule_sequential_precision` with `measure_then_repair`. The expected reduction is 34.7%.

## Sensitivity and calibration

The full run evaluates every combination of low, reference and high values for the inputs varied in each comparison. Low and high values differ from the reference by 20% in either direction. The [reported ranges](results.md#ranges-over-the-20-envelope-summary-and-section-6) describe variation across these cases.

The joint comparison varies eight inputs. They are the hardest stratum’s share, prediction and audit cost, the defect rates and review effects of the two harder strata, and the ratio of review cost to audit cost.

**Residual estimates.** Alternating relative errors of ±20% across the three strata raise variance by 1.23% above the optimum. The second-order approximation in [D9](../docs/derivations.md#d9-the-quarter-variance-law) gives 1.19%.

**Reversed ranking.** Reversing the residual ordering raises variance by 199.7% above uniform sampling. Giving uniform sampling a weight of 0.7 reduces the increase to 17.1%. At this budget and mixture weight, [D10](../docs/derivations.md#d10-the-mixture-bounds-the-loss-for-any-estimates) bounds the increase at 50.3% for any residual estimates.

**Auditor and contributor calibration.** At a target standard deviation of 0.568 percentage points, flagging 2% of clean items raises the required audit budget by 43.8% relative to an error-free auditor. Missing 5% of defects raises it by 5.2%. The final checks cover the [auditor error correction](../docs/derivations.md#d14-the-price-of-an-auditors-error) and the [contributor tail probabilities](../docs/derivations.md#d15-selection-by-tail-probability) under a $`\mathrm{Beta}(18,2)`$ prior and an accuracy standard of 0.85.
