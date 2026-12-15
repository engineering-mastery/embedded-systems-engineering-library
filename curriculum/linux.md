# Linux and operating systems

[Home](../README.md) · [Catalog](../COURSES.md) · [Roadmap](../STUDY_ROADMAP.md)

## Purpose

Develop, integrate and diagnose Linux-based products. The 5 courses in this area have independent learning and validation contracts. The order below is a recommended progression; consult the overall roadmap for cross-area dependencies.

| Course | Recommended entry knowledge | Scope | Practical exit evidence |
|---|---|---|---|
| [Linux Systems Mastery](https://github.com/engineering-mastery/linux-lessons) | Basic computer literacy | Shell, files, processes, permissions, IPC, networking, services and isolation | Deploy and diagnose a local telemetry service. |
| [Embedded Linux Mastery](https://github.com/engineering-mastery/embedded-linux-lessons) | Linux Systems, C, Build Systems | Boot chain, cross-compilation, kernel, Device Tree, rootfs, Buildroot and BSP | Build a reproducible bootable image for a documented supported target. |
| [Linux Kernel & Device Drivers Mastery](https://github.com/engineering-mastery/linux-kernel-lessons) | Linux Systems, C, Embedded Linux basics | Kernel modules, memory, concurrency, device model, IRQ, MMIO, DMA and driver interfaces | Build and exercise a driver in a disposable guest before target integration. |
| [Yocto Project Mastery](https://github.com/engineering-mastery/yocto-lessons) | Embedded Linux, Build Systems | BitBake, recipes, layers, image configuration, SDKs and product maintenance | Build and boot an image and document its package and layer provenance. |
| [Linux Debugging & Performance Mastery](https://github.com/engineering-mastery/linux-debugging-lessons) | Linux Systems, C; kernel basics for advanced labs | ELF, GDB, sanitizers, tracing, profiling, performance and root cause analysis | Reproduce a failure, collect evidence, correct it and demonstrate regression. |

## Integration checkpoint

Build a Linux acquisition gateway, document the boot and service lifecycle, exercise a driver in a disposable guest and diagnose a measured bottleneck.

## Boundaries

Use [methodology](../docs/methodology.md) to classify essential and optional content. Use [quality gates](../QUALITY_POLICY.md) and [platform profiles](../PLATFORMS.md) to record actual evidence; unsupported or unavailable tools do not count as passed checks. Cross-course projects are optional integration exercises, not mandatory dependencies between repositories.
