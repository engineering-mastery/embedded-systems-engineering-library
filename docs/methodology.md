# Learning and assessment methodology

[Home](../README.md) · [Roadmap](../STUDY_ROADMAP.md) · [Quality policy](../QUALITY_POLICY.md)

## Professional relevance

The collection prioritizes engineering depth with practical purpose. Retain theory that explains correctness, resource use, timing, performance, reliability, security, portability or diagnosis. Do not expand a lesson merely to increase word count.

| Priority | Meaning | Study treatment |
|---|---|---|
| P1 | Essential professional skill | Core learning and practice |
| P2 | Important for engineering decisions | Study with a concrete application |
| P3 | Specialized or complementary | Optional by target or role |
| P4 | Peripheral to the stated scope | Summarize or reference rather than expand |

Priority is relative to the course and the intended role. Specialized theory can become essential for a particular project.

## Learning cycle

1. Read the requirements and necessary theory; predict behavior.
2. Execute a minimal example and explain the observed mechanism.
3. Attempt the laboratory using its independent acceptance criteria.
4. Investigate the case without reading the solution first. Record hypotheses, evidence and root cause.
5. Compare the reference solution and run regression tests.
6. Complete the integrative project, document trade-offs and demonstrate acceptance.

The individual course may use a different legacy organization; preserve effective existing materials. Spend most study time on experiments, investigation and projects rather than passive reading. Adjust the ratio to the topic.

## Laboratory and case contract

A laboratory should identify prerequisites, reproducible setup, starter, expected behavior, positive and negative checks, evidence and a separate reference solution. Cases should distinguish the intended fault from incidental build or environment failures. Use synthetic inputs or owned/authorized systems; identify synthetic and physical observations honestly.

## Project assessment

Evaluate technical correctness, relevance, practical completeness, adequate fundamentals, project architecture, validation evidence and reproducibility. Missing critical functionality or misleading evidence cannot be offset by attractive documentation or high test counts. Use the [competency matrix](../COMPETENCY_MATRIX.md) to record what a learner can independently explain, apply, diagnose and design.

## Study log template

```text
Course / lesson / project:
Source revision and platform:
Requirement and expected behavior:
Hypothesis:
Command / experiment:
Observed result and evidence:
Root cause or design decision:
Correction and regression:
Remaining limitations / next task:
```
