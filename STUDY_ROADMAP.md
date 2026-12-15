# Study roadmap

[Home](README.md) · [Catalog](COURSES.md) · [Prerequisites](docs/prerequisites.md)

This roadmap is a recommended dependency-aware progression, not a fixed timetable. Courses may be studied in parallel once the necessary entry skills are demonstrated. Use early laboratory success to decide readiness rather than waiting for all advanced platform gates.

## 1. Common foundation

Begin with Linux Systems and Git, then basic C and Build Systems in parallel: C examples provide real inputs to the build exercises. Add Python for automation, Docker for environments, C++ and Rust for systems programming. Introduce Software Testing and Software Architecture concepts early, and CI/CD after basic builds and tests are understood.

| Stage | Courses | Exit checkpoint |
|---|---|---|
| F1 | Linux Systems, Git | Navigate a shell, inspect processes and recover a disposable repository |
| F2 | C, Build Systems, Python | Build a native program, inspect its ELF and automate its tests |
| F3 | C++, Rust, Docker | Compare ownership and error handling; reproduce the build environment |
| F4 | Software Testing, Software Architecture, CI/CD | Document contracts and run a reproducible test/release workflow |

## 2. Specialization paths

| Path | Recommended sequence | Integration outcome |
|---|---|---|
| Firmware | ARM or RISC-V Bare-Metal → Embedded Interfaces → one RTOS → Firmware Architecture → Embedded Debugging → Networking → Embedded Security | Modular connected device with validated resource, timing and recovery contracts |
| RTOS | FreeRTOS as a practical starting point; then Mbed CE, Zephyr or NuttX according to the target | Compare real kernel behavior, APIs and integration constraints |
| Embedded Linux | Embedded Linux → Linux Kernel → Yocto; Linux Debugging techniques in parallel from the beginning | Bootable image, device driver, reproducible distribution and diagnosis |
| Digital design | VHDL or SystemVerilog → RTL Design → Hardware Verification and FPGA Implementation in parallel → FPGA SoC | Verified and implemented accelerator integrated with software |
| Software engineering | Software Architecture → Software Testing → CI/CD, with Networking and Python where relevant | Maintainable application with credible quality evidence |

Learn the second HDL or bare-metal architecture as a complementary route, not a mandatory prerequisite for beginning the first. SystemVerilog verification constructs are a specific prerequisite for UVM. Use the full catalog to identify electives and gaps.

## 3. Cross-area integration

A progressive reference project is a connected acquisition and processing system:

```mermaid
flowchart TD
  A[Requirements and contracts] --> B[Firmware acquisition node]
  A --> C[FPGA accelerator]
  B --> D[Network and Linux gateway]
  C --> D
  D --> E[Engineering application]
  E --> F[Integration evidence]
  G[Testing, security and CI/CD] -.-> B
  G -.-> C
  G -.-> D
  G -.-> E
```

Start with host fixtures and independent contracts. Add emulation, real RTOS or HDL simulation, then physical integration as compatible platforms become available. Compare performance using identical workloads and document transfer overhead, constraints and measurement limitations.

## 4. Progress and maintenance

For each course, record entry competency, completed labs, independent case solutions, project acceptance and remaining qualification gates. Study P1/P2 first; defer P3 unless required by the specialization. Revisit foundations when a project exposes a gap. See [methodology](docs/methodology.md) and [quality policy](QUALITY_POLICY.md).
