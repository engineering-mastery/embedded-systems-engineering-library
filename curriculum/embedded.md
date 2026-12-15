# Firmware and embedded systems

[Home](../README.md) · [Catalog](../COURSES.md) · [Roadmap](../STUDY_ROADMAP.md)

## Purpose

Develop, integrate and maintain resource-constrained devices. The 10 courses in this area have independent learning and validation contracts. The order below is a recommended progression; consult the overall roadmap for cross-area dependencies.

| Course | Recommended entry knowledge | Scope | Practical exit evidence |
|---|---|---|---|
| [ARM Cortex-M & Bare-Metal Mastery](https://github.com/engineering-mastery/arm-bare-metal-lessons) | C, Build Systems | Cortex-M, startup, registers, interrupts, timers, memory, DMA and faults | Link and execute a firmware on a supported target or emulator. |
| [RISC-V & Bare-Metal Mastery](https://github.com/engineering-mastery/riscv-bare-metal-lessons) | C, Build Systems | RV32/RV64, ABI, startup, CSRs, traps, timers and platform integration | Build and execute a firmware with explicit ISA, ABI and platform contracts. |
| [Embedded Interfaces Mastery](https://github.com/engineering-mastery/embedded-interfaces-lessons) | C, one bare-metal course | UART, SPI, I2C, CAN, RS-485, USB, Ethernet and robust driver contracts | Verify communication with a model and, when available, a physical interface. |
| [FreeRTOS Mastery](https://github.com/engineering-mastery/freertos-lessons) | C, ARM or RISC-V bare-metal basics | Scheduling, queues, synchronization, memory, time and kernel integration | Run a concurrent application with the actual kernel and test its resource limits. |
| [Mbed CE Mastery](https://github.com/engineering-mastery/mbed-ce-lessons) | C++, ARM bare-metal basics | Mbed CE APIs, HAL integration, RTOS, networking and CMake | Build a portable device application for a supported target. |
| [Zephyr RTOS Mastery](https://github.com/engineering-mastery/zephyr-lessons) | C, bare-metal basics, interfaces | West, Kconfig, Device Tree, kernel, device model, subsystems and testing | Build and run a Zephyr application with explicit board configuration. |
| [Apache NuttX Mastery](https://github.com/engineering-mastery/nuttx-lessons) | C, bare-metal basics, Linux concepts | POSIX-style APIs, kernel, VFS, device drivers, networking and board integration | Build and exercise a NuttX application with documented configuration. |
| [Networking & Embedded Connectivity Mastery](https://github.com/engineering-mastery/networking-lessons) | Linux Systems, C or Python, interface basics | Ethernet, IP, TCP/UDP, sockets, application protocols and industrial networks | Measure a local network application's behavior under controlled impairment. |
| [Firmware Architecture & Engineering Mastery](https://github.com/engineering-mastery/firmware-architecture-lessons) | C/C++, bare-metal, interfaces, one RTOS | BSP/HAL, modularity, events, resource budgets, concurrency and recovery | Deliver a modular controller with tested contracts and explicit resource budgets. |
| [Embedded Systems Security & Secure Firmware Mastery](https://github.com/engineering-mastery/embedded-security-lessons) | C/C++, firmware architecture, networking, testing | Threat modeling, secure coding, identity, cryptographic APIs, secure boot and updates | Validate defensive controls and recovery in an authorized isolated environment. |

## Integration checkpoint

Build a modular acquisition and control node, integrate communication and a supported execution model, and verify timing, recovery and security controls within documented limits.

## Boundaries

Use [methodology](../docs/methodology.md) to classify essential and optional content. Use [quality gates](../QUALITY_POLICY.md) and [platform profiles](../PLATFORMS.md) to record actual evidence; unsupported or unavailable tools do not count as passed checks. Cross-course projects are optional integration exercises, not mandatory dependencies between repositories.
