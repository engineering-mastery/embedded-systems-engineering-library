# Tools and infrastructure

[Home](../README.md) · [Catalog](../COURSES.md) · [Roadmap](../STUDY_ROADMAP.md)

## Purpose

Reproducible development, build and release workflows. The 4 courses in this area have independent learning and validation contracts. The order below is a recommended progression; consult the overall roadmap for cross-area dependencies.

| Course | Recommended entry knowledge | Scope | Practical exit evidence |
|---|---|---|---|
| [Git Mastery](https://github.com/engineering-mastery/git-lessons) | Linux basics | History, branching, recovery, bisect, review and release workflows | Recover a disposable repository and explain the resulting history. |
| [Docker Mastery](https://github.com/engineering-mastery/docker-lessons) | Linux Systems, Git | Images, containers, networks, storage, BuildKit and reproducible environments | Build and diagnose a containerized engineering application. |
| [Build Systems & Toolchains Mastery](https://github.com/engineering-mastery/build-lessons) | Linux Systems, Git, basic C | Compiler/linker pipeline, ELF, ABI, Make, CMake, Ninja, cross-builds | Produce and inspect a native executable and a cross-linked firmware image. |
| [CI/CD Mastery](https://github.com/engineering-mastery/cicd-lessons) | Git, Build Systems, Docker, basic testing | Pipelines, artifacts, quality gates, reproducibility and release promotion | Run a pipeline with independently verifiable build and test artifacts. |

## Integration checkpoint

Maintain a versioned engineering application with reproducible build artifacts, a containerized environment and a CI pipeline. Demonstrate failure detection and release traceability.

## Boundaries

Use [methodology](../docs/methodology.md) to classify essential and optional content. Use [quality gates](../QUALITY_POLICY.md) and [platform profiles](../PLATFORMS.md) to record actual evidence; unsupported or unavailable tools do not count as passed checks. Cross-course projects are optional integration exercises, not mandatory dependencies between repositories.
