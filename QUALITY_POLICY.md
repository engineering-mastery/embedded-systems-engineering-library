# Engineering Mastery quality policy

[Home](README.md) · [Methodology](docs/methodology.md) · [Platforms](PLATFORMS.md)

## Purpose and scope

This is a proposed common qualification policy for educational repositories, not a statement that any existing course already passes all gates. Its purpose is credible technical evidence, professional relevance and reproducibility. Educational release does not imply production certification, safety approval or formal standards conformity.

## Gates

| ID | Gate | Minimum acceptance evidence |
|---|---|---|
| G01 | Curriculum | Declared lessons, examples, labs, cases, solutions and projects reconciled against actual files; planned items distinguished |
| G02 | Documentation | Entry path, local links, tool requirements, reference versions and limitations reviewed |
| G03 | Code | Applicable compilation, lint and static analysis run with recorded tools and configuration |
| G04 | Examples | Executed examples match independent expected behavior; no inspection-only PASS |
| G05 | Laboratories | Intended defect detected; reference correction passes the unchanged independent oracle |
| G06 | Projects | Requirements, interfaces, tests, error paths and acceptance evidence traceable |
| G07 | Portability | Supported profiles identified; only executed platform/tool combinations claimed |
| G08 | CI | Applicable workflows executed against identified revision; required jobs not bypassed |
| G09 | Target | Relevant emulator, simulator, real kernel/RTOS or hardware exercised where required |
| G10 | Release | Version, changelog, evidence, known limits and licensing decision consistent with release scope |

## Status vocabulary

| Status | Meaning |
|---|---|
| PASS | Applicable criterion executed and satisfied with evidence |
| FAIL | Executed criterion not satisfied |
| PARTIAL | Subset validated; explicitly identify the remainder |
| SKIP | Deliberately omitted under a documented condition |
| NOT RUN | No execution evidence |
| BLOCKED | Prerequisite prevents execution; state the reason |
| N/A | Not applicable to the course or declared profile; justify |

SKIP, NOT RUN, BLOCKED and PARTIAL are not PASS. A negative test passes only when the expected defect or diagnostic is detected, not when a tool fails for an unrelated reason.

## Qualification profiles

- Host: native compilation, functional tests and supported analysis instruments.
- Tool/target: actual compiler, simulator, kernel, RTOS, cross-linking or emulator as appropriate.
- Physical: identified board/device, constraints, wiring, instruments and measured results.

Select gates by course and profile. Git does not require a board; FPGA timing closure requires appropriate implementation evidence. A model is not the actual RTOS or peripheral; simulation does not establish physical timing or CDC reliability; measured maximum latency is not a proven worst-case bound.

## Evidence and release discipline

Each result should identify source revision, tool versions, platform, command, parameters, exit status, expected outcome, actual outcome, artifact/log references and limitations. Preserve historical results separately from re-executed evidence. Compare metrics only under equivalent conditions. Maintain independent oracles, seeds where relevant, and regression cases. Never weaken a required gate just to make CI green.

Use development versions during incomplete integration, release candidates for review under explicitly defined criteria, and stable educational versions only when all mandatory gates for the declared scope pass and the maintainer accepts remaining limitations. Physical and production qualification remain separate. Reopen a gate when relevant source, dependencies or tooling change.

## Review and information handling

Prioritize essential technical correctness and reproducible practice over lesson count. Review high-risk technical claims and externally sourced material; respect licenses. Use authorized isolated environments for disruptive experiments. Keep private logs, internal paths, credentials, unpublished code and detailed security findings in access-controlled locations. This public index publishes policy and scope, not private evidence or access grants.
