<p align="center"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-Large-Scale-Domain-Expert-Feedback-Governance-and-Adaptive-Review/main/assets/cover-mobile.webp"><img src="assets/cover.webp" alt="Cover: Large-Scale Domain Expert Feedback Governance and Adaptive Review" width="100%"></picture></p>

# Large-Scale Domain Expert Feedback Governance and Adaptive Review

**Letao (Theodore) Ouyang** · Researcher · Duke University × Leading Foundation Model Developer · September 2023 – September 2026

<p><a href="manuscript/large-scale-domain-expert-feedback-governance-and-adaptive-review.md" title="Article"><img src="assets/readme/article.svg" alt="Article" width="20%" height="48" align="top"></a><a href="paper/paper.pdf" title="PDF"><img src="assets/readme/pdf.svg" alt="PDF" width="14%" height="48" align="top"></a><a href="reproduce/README.md" title="Reproduce"><img src="assets/readme/reproduce.svg" alt="Reproduce" width="27%" height="48" align="top"></a><a href="reproduce/run_all.py" title="Code"><img src="assets/readme/code.svg" alt="Code" width="17%" height="48" align="top"></a><a href="reproduce/results.md" title="Results"><img src="assets/readme/results.svg" alt="Results" width="22%" height="48" align="top"></a></p>

On a reference batch of 10,000 submissions, my joint allocation of audits and expert reviews cuts the expected number of defects at delivery by **38.6%**, from 320.9 under risk-first routing to 197.1. Both plans have a budget of 5,000 cost units and estimate the original defect rate with a standard deviation of 0.657 percentage points.

The reduction ranges from **19% to 67%** across the [tested combinations](reproduce/results.md#ranges-over-the-20-envelope-summary-and-section-6) of eight inputs varied independently by up to 20% each.

<p><a name="research-map"></a><a href="https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=expert-feedback" title="Explore this study in the Research Atlas"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-Large-Scale-Domain-Expert-Feedback-Governance-and-Adaptive-Review/main/assets/readme/research-map-mobile.svg"><img src="assets/readme/research-map.svg" alt="Where should the next review go? The queue showed 19.60% defects in a batch with a 7.10% defect rate. Estimate quality from randomized audits. Reversing the error ranking raised variance 199.7% over uniform sampling. Mix uniform sampling into the audit plan. A reference audit can detect a defect and also correct it. Allocate audits and repairs together. Joint allocation cut expected delivery defects from 320.9 to 197.1 against risk-first routing." width="100%" align="top"></picture></a><br>
<a href="https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=expert-feedback&amp;step=R4#path" title="Trace the decision in the interactive atlas"><img src="assets/readme/atlas.svg" alt="Explore the interactive atlas · Audit design" width="54%" height="66" align="top"></a><a href="#argument-network" title="Full research map · 35 steps and 35 connections"><img src="assets/readme/outline.svg" alt="Full research map · 35 steps and 35 connections" width="46%" height="66" align="top"></a></p>

<details>
<summary>What if the pilot gets the ranking backwards?</summary>

In my audit example, reversing the estimated ranking of residual uncertainty pushed variance **199.7% above uniform sampling**. I mixed uniform sampling back into the audit plan. At the same budget, the resulting bound limits excess variance to **50.3%** even if every estimate is wrong.

</details>

## What the review queue measures

The risk-first queue averages **19.60%** defective submissions on a batch whose defect rate is **7.10%**. Better targeting alone can [raise the queue rate](docs/derivations.md#d1-what-a-review-queue-estimates) while the quality of the batch stays unchanged.

I keep original submissions separate from revisions and fix predictions and positive audit probabilities before seeing the reference labels. Independent audits let me correct the batch’s mean prediction by weighting each observed prediction error by the inverse of its audit probability. The [estimate is unbiased](docs/derivations.md#d4-the-estimator-is-unbiased-for-any-predictions) even when the predictions are poorly calibrated.

For measurement alone, I adapted Neyman allocation to each task’s expected squared prediction error $`m_i`$ and audit cost $`c_i`$. Between the sampling floor and full coverage, audit probabilities follow $`\sqrt{m_i/c_i}`$. When neither limit binds, the [budget ratio](docs/derivations.md#d8-the-gain-over-uniform-sampling-and-the-budget-identity) is independent of the precision target. On this batch, the allocation saves **15.2% of the uniform audit budget** at equal precision.

## Which defects a review can fix

A second expert can correct a calculation error but may have no way to recover missing evidence. I used randomized pilots to estimate the loss remaining after each review action. With equal review costs, the best use of a slot is the task with the largest [expected reduction in loss](docs/derivations.md#d11-repair-follows-removable-loss).

A reference audit also supplies a corrected solution. If an action leaves expected loss $`r_i`$, an audit with probability $`\pi_i`$ brings expected loss at delivery down to $`(1-\pi_i)r_i`$. My [joint rule](docs/derivations.md#d13-the-joint-rule) chooses the action and audit probability together under the budget, precision target and specialist capacity limits.

The hardest tenth of the reference batch illustrates the difference. One additional review removes 30% of defects there. A reference audit costs twice as much and corrects every audited defect. The joint plan audits that entire group and assigns the additional reviews to intermediate tasks, where one pass removes 80% of defects.

<p align="center"><a href="reproduce/profile_study.py"><img src="assets/review-allocation.svg" alt="At the same budget and precision on a reference batch, risk-first routing leaves 320.9 expected defects and the joint allocation leaves 197.1." width="100%"></a></p>

## How the design took shape

The [research route](docs/research-route.md) traces two findings back to the [design](docs/design-notes.md). Reversing the ranking of residual uncertainty led me to mix uniform sampling into the audit plan. Planning audits first and reviews second left 336.2 expected defects. At that plan’s own precision of 0.515 percentage points, joint allocation left **34.7% fewer**.

<p><a name="argument-network"></a><a href="assets/route.webp"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-Large-Scale-Domain-Expert-Feedback-Governance-and-Adaptive-Review/main/assets/readme/network.svg"><img src="assets/route.webp" alt="Where should the next review go? The full network links 35 steps of the argument. The accompanying research notes explain each connection." width="100%"></picture></a></p>

[Read the reasoning behind each connection](docs/research-route.md) · [Explore the interactive map](https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=expert-feedback&view=map#path)

## In production

I led the design for a post-training program with more than 300 domain specialists and an external vendor network handling weekly batches of over 10,000 tasks. I built the SQL and Python pipelines that supplied verification costs, turnaround times and specialist capacity limits. Contributor reliability estimates, tiered review and independent reference audits became operating standards that later programs reused.

The [158 checks](reproduce/results.md) use the reference batch in [Section 6](manuscript/large-scale-domain-expert-feedback-governance-and-adaptive-review.md#6-results-on-a-reference-batch) and its sensitivity analysis. The partner’s identity and production records are covered by a nondisclosure agreement.

<details>
<summary>Proofs and related work</summary>

- [Derivations](docs/derivations.md)
- [Literature](docs/literature.md)
- [Bibliography · 154 sources](docs/bibliography.md)

</details>

## Citation

Letao (Theodore) Ouyang, [*Large-Scale Domain Expert Feedback Governance and Adaptive Review*](https://www.theodoreoy.com/experience/large-scale-domain-expert-feedback-governance-and-adaptive-review/) (Duke University, 2026).

See [CITATION.cff](CITATION.cff).

<p align="center"><sub><a href="mailto:theodore.oy2025@gmail.com">theodore.oy2025@gmail.com</a> · <a href="mailto:10@alumni.duke.edu">10@alumni.duke.edu</a></sub></p>

© Letao (Theodore) Ouyang. All rights reserved.
