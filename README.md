# Embedded Systems Engineering Library

A structured personal technical library covering embedded systems, firmware, RTOS, Embedded Linux, C/C++, Rust, FPGA, digital verification, DSP, industrial communications, advanced SoC architecture, security, toolchains and systems engineering.

The collection is organized into thematic parts and volumes, progressing from fundamentals to production-level architecture, implementation, verification, debugging and system integration.

## Scope

The library is intended to serve as:

- a long-term technical reference;
- study material for embedded and digital systems engineering;
- preparation for technical interviews;
- a bridge between theory, implementation and debugging;
- a practical reference for firmware, FPGA, SoC and systems work.

The emphasis is on **engineering depth rather than topic count**. Complex subjects are treated with context, implementation details, trade-offs, failure modes, debugging strategies, examples, laboratories and design-oriented reasoning.

## Library Structure

| Part | Topic |
|---|---|
| **0** | Fundamentals |
| **I** | C++ Embedded Systems |
| **II** | Firmware, CPU Architecture & Pre-Silicon Verification |
| **III** | SystemVerilog, RTL & Verification |
| **IV** | VHDL & FPGA Engineering |
| **V** | RTOS Engineering & Embedded Software Platforms |
| **VI** | Embedded Linux & SoC Software Engineering |
| **VII** | C & Rust for Systems and Embedded Engineering |
| **VIII** | Embedded Security, Reliability & Functional Safety |
| **IX** | DSP, Numerical Computing & Hardware Acceleration |
| **X** | Embedded & Industrial Communication Protocols |
| **XI** | Advanced SoC Interconnects & High-Speed Interfaces |
| **XII** | Toolchain, Build, Test & Infrastructure Engineering |
| **XIII** | Systems Engineering, Integration & Verification |

## Design Philosophy

The material follows a recurring engineering progression:

```text
concept
   ↓
mental model
   ↓
implementation
   ↓
hardware/software behavior
   ↓
trade-offs
   ↓
verification
   ↓
debugging
   ↓
production considerations
```

Whenever useful, the volumes include:

- concise interview-oriented answers;
- deep technical explanations;
- architecture and timing diagrams;
- C, C++, Rust, SystemVerilog, VHDL and pseudocode examples;
- hardware/software interaction analysis;
- design trade-offs and common failure modes;
- laboratories and case studies;
- engineering checklists;
- review questions and self-assessment.

## Engineering Mastery curriculum

This repository also serves as the public navigation hub for the 32-course Engineering Mastery program. The thematic reference volumes above and below remain an independent technical library. Course repositories have separate access and licensing terms; a public index does not grant access to their materials.

| Document | Purpose |
|---|---|
| [Courses](COURSES.md) | Catalog of 32 courses across six areas |
| [Study roadmap](STUDY_ROADMAP.md) | Foundation, specialization and integration paths |
| [Competency matrix](COMPETENCY_MATRIX.md) | Expected outcomes and evidence of competence |
| [Quality policy](QUALITY_POLICY.md) | Validation gates and release discipline |
| [Platforms](PLATFORMS.md) | Reference environments, tools and qualification boundaries |
| [Methodology](docs/methodology.md) | Practical learning and assessment |
| [Prerequisites](docs/prerequisites.md) | Entry requirements and readiness checks |

### Curriculum areas

- [Tools and infrastructure](curriculum/tools.md) — 4 courses.
- [Programming languages](curriculum/languages.md) — 4 courses.
- [Linux and operating systems](curriculum/linux.md) — 5 courses.
- [Firmware and embedded systems](curriculum/embedded.md) — 10 courses.
- [FPGA and digital design](curriculum/fpga.md) — 6 courses.
- [Software engineering and quality](curriculum/software-engineering.md) — 3 courses.

Curriculum availability, functional validation, target qualification and production suitability are distinct. This index does not claim accreditation, certification or complete qualification of any course.

## Repository Organization

```text
.
├── README.md
├── STUDY_ROADMAP.md
├── COURSES.md
├── COMPETENCY_MATRIX.md
├── QUALITY_POLICY.md
├── PLATFORMS.md
├── curriculum/                 # Six course-area guides
├── docs/                       # Methodology and prerequisites
├── .gitattributes
├── .gitignore
├── Parte 0 - Fundamentals/
├── Parte 1 - C++ Embedded/
├── Parte 2 - Firmware & Soc/
├── Parte 3 - SystemVerilog & Verification/
├── Parte 4 - VHDL & FPGA/
├── Parte 5 - RTOS/
├── Parte 6 - Embedded Linux/
├── Parte 7 - C & Rust/
├── Parte 8 - Embedded Security/
├── Parte 9 - DSP & Hardware Acceleration/
├── Parte 10 - Industrial Communications/
├── Parte 11 - Advanced SoC Interconnects/
├── Parte 12 - Toolchain & Infrastructure/
└── Parte 13 - Systems Engineering/
```
