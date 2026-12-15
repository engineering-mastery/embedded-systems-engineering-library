# Competency matrix

[Home](README.md) · [Catalog](COURSES.md) · [Methodology](docs/methodology.md)

This is an outcome-oriented curriculum map, not a certification matrix or record of student achievement. Each row specifies a primary learning owner and an observable exit task. Related courses may reinforce the same skill from a different perspective.

## Levels of demonstrated competence

| Level | Evidence |
|---|---|
| L0 — Not assessed | No independent evidence yet |
| L1 — Explain | Explain the mechanism and its constraints |
| L2 — Apply | Complete a reproducible example or laboratory |
| L3 — Diagnose | Investigate a defect, establish root cause and verify correction |
| L4 — Design | Deliver an integrated solution and justify trade-offs against requirements |

Use separate records for each competency and platform; a high level in one topic does not imply mastery of the entire course.

## Tools and infrastructure

| Primary course | Competency | Observable evidence |
|---|---|---|
| Git Mastery | History, branching, recovery, bisect, review and release workflows | Recover a disposable repository and explain the resulting history. |
| Docker Mastery | Images, containers, networks, storage, BuildKit and reproducible environments | Build and diagnose a containerized engineering application. |
| Build Systems & Toolchains Mastery | Compiler/linker pipeline, ELF, ABI, Make, CMake, Ninja, cross-builds | Produce and inspect a native executable and a cross-linked firmware image. |
| CI/CD Mastery | Pipelines, artifacts, quality gates, reproducibility and release promotion | Run a pipeline with independently verifiable build and test artifacts. |

## Programming languages

| Primary course | Competency | Observable evidence |
|---|---|---|
| C Programming Mastery | C semantics, memory, pointers, lifetime, undefined behavior, interfaces and concurrency | Implement a bounded telemetry component and test its error paths. |
| Modern C++ Mastery | Object lifetime, RAII, templates, ownership, concurrency, ABI and embedded constraints | Implement a resource-owning component and measure relevant costs. |
| Python & Engineering Automation Mastery | Typed Python, packaging, tests, subprocesses, instrumentation and automation | Automate a reproducible build/test campaign and emit structured evidence. |
| Rust & Embedded Rust Mastery | Ownership, borrowing, error handling, concurrency, FFI and no_std | Build and test a systems library with a documented embedded profile. |

## Linux and operating systems

| Primary course | Competency | Observable evidence |
|---|---|---|
| Linux Systems Mastery | Shell, files, processes, permissions, IPC, networking, services and isolation | Deploy and diagnose a local telemetry service. |
| Embedded Linux Mastery | Boot chain, cross-compilation, kernel, Device Tree, rootfs, Buildroot and BSP | Build a reproducible bootable image for a documented supported target. |
| Linux Kernel & Device Drivers Mastery | Kernel modules, memory, concurrency, device model, IRQ, MMIO, DMA and driver interfaces | Build and exercise a driver in a disposable guest before target integration. |
| Yocto Project Mastery | BitBake, recipes, layers, image configuration, SDKs and product maintenance | Build and boot an image and document its package and layer provenance. |
| Linux Debugging & Performance Mastery | ELF, GDB, sanitizers, tracing, profiling, performance and root cause analysis | Reproduce a failure, collect evidence, correct it and demonstrate regression. |

## Firmware and embedded systems

| Primary course | Competency | Observable evidence |
|---|---|---|
| ARM Cortex-M & Bare-Metal Mastery | Cortex-M, startup, registers, interrupts, timers, memory, DMA and faults | Link and execute a firmware on a supported target or emulator. |
| RISC-V & Bare-Metal Mastery | RV32/RV64, ABI, startup, CSRs, traps, timers and platform integration | Build and execute a firmware with explicit ISA, ABI and platform contracts. |
| Embedded Interfaces Mastery | UART, SPI, I2C, CAN, RS-485, USB, Ethernet and robust driver contracts | Verify communication with a model and, when available, a physical interface. |
| FreeRTOS Mastery | Scheduling, queues, synchronization, memory, time and kernel integration | Run a concurrent application with the actual kernel and test its resource limits. |
| Mbed CE Mastery | Mbed CE APIs, HAL integration, RTOS, networking and CMake | Build a portable device application for a supported target. |
| Zephyr RTOS Mastery | West, Kconfig, Device Tree, kernel, device model, subsystems and testing | Build and run a Zephyr application with explicit board configuration. |
| Apache NuttX Mastery | POSIX-style APIs, kernel, VFS, device drivers, networking and board integration | Build and exercise a NuttX application with documented configuration. |
| Networking & Embedded Connectivity Mastery | Ethernet, IP, TCP/UDP, sockets, application protocols and industrial networks | Measure a local network application's behavior under controlled impairment. |
| Firmware Architecture & Engineering Mastery | BSP/HAL, modularity, events, resource budgets, concurrency and recovery | Deliver a modular controller with tested contracts and explicit resource budgets. |
| Embedded Systems Security & Secure Firmware Mastery | Threat modeling, secure coding, identity, cryptographic APIs, secure boot and updates | Validate defensive controls and recovery in an authorized isolated environment. |

## FPGA and digital design

| Primary course | Competency | Observable evidence |
|---|---|---|
| VHDL Mastery | VHDL types, concurrency, RTL, testbenches and synthesis semantics | Simulate and synthesize representative parameterized RTL with documented tools. |
| SystemVerilog Mastery | RTL semantics, sizing, interfaces, testbenches, assertions and verification constructs | Validate a modular design and its testbench against an independent contract. |
| Digital Architecture & RTL Design Mastery | Pipelines, datapaths, memories, FIFOs, CDC/RDC, arbitration and AXI | Compare functionally equivalent architectures using reproducible evidence. |
| Hardware Verification Mastery | Verification plans, UVM, RAL, assertions, coverage, formal and regressions | Trace requirements to tests and properties, and detect deliberate design defects. |
| FPGA Implementation & Timing Closure Mastery | Synthesis, constraints, STA, placement, routing, timing and power analysis | Implement a design and justify timing closure with complete constraints. |
| FPGA & SoC Integration Mastery | PS–PL, AXI, register maps, memory, DMA, firmware, Linux and drivers | Integrate a controlled accelerator and validate its hardware/software contract. |

## Software engineering and quality

| Primary course | Competency | Observable evidence |
|---|---|---|
| Software Architecture & Engineering Mastery | Modularity, contracts, architecture decisions, persistence, integration and evolution | Refactor an application while preserving behavior and documenting trade-offs. |
| Software Testing & Quality Engineering Mastery | Risk-based tests, contracts, test doubles, coverage, generative tests, SIL and HIL | Build a regression suite that detects known faults and traces requirements. |
| Embedded Debugging, Performance & Reliability Mastery | GDB, ELF, fault diagnosis, timing, memory, concurrency and root cause analysis | Reproduce and isolate a firmware incident with a verified correction. |

## Cross-area competencies

| Competency | Primary owner | Complementary application |
|---|---|---|
| Reproducible builds and release evidence | Build Systems, CI/CD | All implementation courses |
| Resource ownership and lifetime | C, C++, Rust | Firmware Architecture, drivers, DMA |
| Temporal contracts and concurrency | Firmware Architecture, RTOS | Embedded Debugging, Networking |
| Clock/reset domain crossings | RTL Design | Hardware Verification, FPGA Implementation |
| Hardware/software interface contracts | FPGA SoC | RTL Design, Linux Kernel, Software Testing |
| Risk-based verification | Software Testing, Hardware Verification | All projects |
| Security and resilience | Embedded Security | CI/CD, Networking, firmware and Linux |

Record the task, date, source revision, environment, observed result, limitations and reviewer (when applicable). Do not assign L4 based solely on reading or an automated pass count.
