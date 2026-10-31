## Purpose

This page supplements the [Requirements Process](https://github.iu.edu/Eagle-10/565-Marketplace-Eagle10/wiki/Requirements-Process). Continue using its issue format and approval process.

Write requirements with a clear actor, condition, expected result, and verification method. For mandatory functional behavior, use `shall`.

## Word List

These words prompt review; they are not automatically prohibited.

### Candidate Terms

| Category | Words and phrases |
| --- | --- |
| Weak obligation | should, may, might, could, would, preferably, ideally, recommended, it is preferred, if possible, where possible |
| Undefined condition | as needed, as appropriate, when necessary, where applicable, as applicable, if required, if necessary |
| Vague quantity or frequency | some, several, many, few, most, usually, normally, generally, often, occasionally, periodically, sometimes, frequently, regularly |
| Unmeasured quality | fast, quick, quickly, easy, easily, simple, user-friendly, user friendly, intuitive, efficient, robust, secure, safe, private, reliable, scalable, flexible, adequate, acceptable, seamless, understandable |
| Missing comparison baseline | better, faster, improved, optimized, optimal, minimal, sufficient, as soon as possible |
| Open-ended scope | etc., etc, and so on, and the like, something like, including but not limited to |
| Unresolved placeholder | TBD, TBC, TODO, to be determined, to be decided, to be specified |

When rewriting, define the obligation, triggering condition, quantity, threshold, baseline, or required scope.

### Context-Only Terms

| Category | Words and phrases |
| --- | --- |
| References | it, this, that, they, these, those |
| Absolute scope | all, any, always, never, every, without failure |

These terms do not contribute to the automated RSI numerator. Check whether their meaning and scope are clear.

**Exceptions and interpretation:**

- `should` in an explicitly labeled nonfunctional requirement is context-only, consistent with the Requirements Process.
- Quality words can remain when measurable criteria or a referenced standard explain them.
- Human review also covers expressions outside this list, including `can`, `appropriate`, and `TBR` mentioned in the original metric document.

## Rewrite Examples

These examples illustrate wording; they do not introduce new project requirements.

| Before | Clearer wording |
| --- | --- |
| The system should reject empty reviews. | When a submitted review has an empty body, the system shall reject the submission and display a validation message. |
| Metrics shall be collected periodically. | The requirements metrics workflow shall be scheduled every Monday at 13:17 UTC. |
| The system shall display product details, etc. | The product page shall display the product title, price, and description. |
| Robustness shall be improved. | Using the same test suite and environment as the baseline, at least one previously failing robustness test shall pass, with no previously passing test failing. |

## Automated Review

The current rules are maintained in `config/requirements_rsi_words.json` (version **1.0.0**).

- The checker scans recognized Requirements sections in all issues labeled `Requirement`, including closed issues.
- **RSI_CANDIDATE** is the percentage of assessable issues with at least one candidate match. Each issue counts once; context-only notes do not count.
- Issues without assessable Requirements text are reported separately and excluded from the RSI denominator.
- Once enabled on the default branch, the workflow runs on configured issue, PR, and Wiki events, weekly, and by manual dispatch.
- Findings are advisory. Review the surrounding text, clarify genuine problems, and retain justified wording. Existing approval and testing rules still apply.

A match is not a confirmed defect. No match does not prove that a requirement is clear.

Automated RCR_TEMPLATE, RSI_CANDIDATE, and FRTC_DELIVERABLE_LINK are separate from the original manual definitions in the [Metric Tracking Document](https://github.iu.edu/Eagle-10/565-Marketplace-Eagle10/wiki/Metric-Tracking-Document). Do not combine their results with the original baselines.