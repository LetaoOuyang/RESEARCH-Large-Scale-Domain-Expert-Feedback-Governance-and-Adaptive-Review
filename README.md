<p align="center"><img src="assets/cover.webp" alt="Cover: Large-Scale Domain Expert Feedback Governance and Adaptive Review" width="100%"></p>

# Large-Scale Domain Expert Feedback Governance and Adaptive Review

**Letao (Theodore) Ouyang** · Researcher · Duke University × Leading Foundation Model Developer · September 2023 – September 2026

[Article](manuscript/large-scale-domain-expert-feedback-governance-and-adaptive-review.md) · [PDF](paper/paper.pdf) · [Reproduce](reproduce/README.md) · [Code](reproduce/run_all.py) · [Results](reproduce/results.md)

On a reference batch of 10,000 submissions, my joint allocation of audits and expert reviews cuts the expected number of defects at delivery by **38.6%**, from 320.9 under risk-first routing to 197.1. Both plans have a budget of 5,000 cost units and estimate the original defect rate with a standard deviation of 0.657 percentage points.

The reduction ranges from **19% to 67%** across the [tested combinations](reproduce/results.md#ranges-over-the-20-envelope-summary-and-section-6) of eight inputs varied independently by up to 20% each.

<p align="center"><a href="reproduce/profile_study.py"><img src="assets/review-allocation.svg" alt="At the same budget and precision on a reference batch, risk-first routing leaves 320.9 expected defects and the joint allocation leaves 197.1." width="100%"></a></p>

## What the review queue measures

The risk-first queue averages **19.60%** defective submissions on a batch whose defect rate is **7.10%**. Better targeting alone can [raise the queue rate](docs/derivations.md#d1-what-a-review-queue-estimates) while the quality of the batch stays unchanged.

I keep original submissions separate from revisions and fix predictions and positive audit probabilities before seeing the reference labels. Independent audits let me correct the batch’s mean prediction by weighting each observed prediction error by the inverse of its audit probability. The [estimate is unbiased](docs/derivations.md#d4-the-estimator-is-unbiased-for-any-predictions) even when the predictions are poorly calibrated.

For measurement alone, I adapted Neyman allocation to each task’s expected squared prediction error $`m_i`$ and audit cost $`c_i`$. Between the sampling floor and full coverage, audit probabilities follow $`\sqrt{m_i/c_i}`$. When neither limit binds, the [budget ratio](docs/derivations.md#d8-the-gain-over-uniform-sampling-and-the-budget-identity) is independent of the precision target. On this batch, the allocation saves **15.2% of the uniform audit budget** at equal precision.

## Which defects a review can fix

A second expert can correct a calculation error but may have no way to recover missing evidence. I used randomized pilots to estimate the loss remaining after each review action. With equal review costs, the best use of a slot is the task with the largest [expected reduction in loss](docs/derivations.md#d11-repair-follows-removable-loss).

A reference audit also supplies a corrected solution. If an action leaves expected loss $`r_i`$, an audit with probability $`\pi_i`$ brings expected loss at delivery down to $`(1-\pi_i)r_i`$. My [joint rule](docs/derivations.md#d13-the-joint-rule) chooses the action and audit probability together under the budget, precision target and specialist capacity limits.

The hardest tenth of the reference batch illustrates the difference. One additional review removes 30% of defects there. A reference audit costs twice as much and corrects every audited defect. The joint plan audits that entire group and assigns the additional reviews to intermediate tasks, where one pass removes 80% of defects.

## How the design took shape

The [research route](docs/research-route.md) traces two findings back to the [design](docs/design-notes.md). Reversing the ranking of residual uncertainty led me to mix uniform sampling into the audit plan. Planning audits first and reviews second left 336.2 expected defects. At that plan’s own precision of 0.515 percentage points, joint allocation left **34.7% fewer**.

## In production

I led the design for a post-training program with more than 300 domain specialists and an external vendor network handling weekly batches of over 10,000 tasks. I built the SQL and Python pipelines that supplied verification costs, turnaround times and specialist capacity limits. Contributor reliability estimates, tiered review and independent reference audits became operating standards that later programs reused.

The [158 checks](reproduce/results.md) use the reference batch in [Section 6](manuscript/large-scale-domain-expert-feedback-governance-and-adaptive-review.md#6-results-on-a-reference-batch) and its sensitivity analysis. The partner’s identity and production records are covered by a nondisclosure agreement.

[Derivations](docs/derivations.md) · [Route diagram](assets/route.webp) · [Literature](docs/literature.md)

## Citation

Letao (Theodore) Ouyang, *Large-Scale Domain Expert Feedback Governance and Adaptive Review* (Duke University, 2026), <https://www.theodoreoy.com/experience/large-scale-domain-expert-feedback-governance-and-adaptive-review/>.

[CITATION.cff](CITATION.cff) · [Bibliography · 154 sources](docs/bibliography.md)

[theodore.oy2025@gmail.com](mailto:theodore.oy2025@gmail.com) · [10@alumni.duke.edu](mailto:10@alumni.duke.edu)

© Letao (Theodore) Ouyang. All rights reserved.
