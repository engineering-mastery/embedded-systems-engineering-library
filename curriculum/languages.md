# Programming languages

[Home](../README.md) · [Catalog](../COURSES.md) · [Roadmap](../STUDY_ROADMAP.md)

## Purpose

Reliable software for systems, firmware and automation. The 4 courses in this area have independent learning and validation contracts. The order below is a recommended progression; consult the overall roadmap for cross-area dependencies.

| Course | Recommended entry knowledge | Scope | Practical exit evidence |
|---|---|---|---|
| [C Programming Mastery](https://github.com/engineering-mastery/c-lessons) | Linux basics, Git | C semantics, memory, pointers, lifetime, undefined behavior, interfaces and concurrency | Implement a bounded telemetry component and test its error paths. |
| [Modern C++ Mastery](https://github.com/engineering-mastery/cpp-lessons) | C, Build Systems | Object lifetime, RAII, templates, ownership, concurrency, ABI and embedded constraints | Implement a resource-owning component and measure relevant costs. |
| [Python & Engineering Automation Mastery](https://github.com/engineering-mastery/python-lessons) | Linux basics, Git | Typed Python, packaging, tests, subprocesses, instrumentation and automation | Automate a reproducible build/test campaign and emit structured evidence. |
| [Rust & Embedded Rust Mastery](https://github.com/engineering-mastery/rust-lessons) | C, Build Systems | Ownership, borrowing, error handling, concurrency, FFI and no_std | Build and test a systems library with a documented embedded profile. |

## Integration checkpoint

Implement a telemetry codec with explicit memory and error contracts, an independent test oracle and automation for build and test evidence. Compare language choices only under comparable requirements.

## Boundaries

Use [methodology](../docs/methodology.md) to classify essential and optional content. Use [quality gates](../QUALITY_POLICY.md) and [platform profiles](../PLATFORMS.md) to record actual evidence; unsupported or unavailable tools do not count as passed checks. Cross-course projects are optional integration exercises, not mandatory dependencies between repositories.
