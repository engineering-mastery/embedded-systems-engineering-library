# FPGA and digital design

[Home](../README.md) · [Catalog](../COURSES.md) · [Roadmap](../STUDY_ROADMAP.md)

## Purpose

Design, verify, implement and integrate digital hardware. The 6 courses in this area have independent learning and validation contracts. The order below is a recommended progression; consult the overall roadmap for cross-area dependencies.

| Course | Recommended entry knowledge | Scope | Practical exit evidence |
|---|---|---|---|
| [VHDL Mastery](https://github.com/engineering-mastery/vhdl-lessons) | Digital logic fundamentals | VHDL types, concurrency, RTL, testbenches and synthesis semantics | Simulate and synthesize representative parameterized RTL with documented tools. |
| [SystemVerilog Mastery](https://github.com/engineering-mastery/systemverilog-lessons) | Digital logic fundamentals | RTL semantics, sizing, interfaces, testbenches, assertions and verification constructs | Validate a modular design and its testbench against an independent contract. |
| [Digital Architecture & RTL Design Mastery](https://github.com/engineering-mastery/rtl-design-lessons) | VHDL or SystemVerilog, digital logic | Pipelines, datapaths, memories, FIFOs, CDC/RDC, arbitration and AXI | Compare functionally equivalent architectures using reproducible evidence. |
| [Hardware Verification Mastery](https://github.com/engineering-mastery/hardware-verification-lessons) | SystemVerilog, RTL Design, Python basics | Verification plans, UVM, RAL, assertions, coverage, formal and regressions | Trace requirements to tests and properties, and detect deliberate design defects. |
| [FPGA Implementation & Timing Closure Mastery](https://github.com/engineering-mastery/fpga-implementation-lessons) | RTL Design, one HDL | Synthesis, constraints, STA, placement, routing, timing and power analysis | Implement a design and justify timing closure with complete constraints. |
| [FPGA & SoC Integration Mastery](https://github.com/engineering-mastery/fpga-soc-lessons) | RTL Design, FPGA Implementation, C, Embedded Linux basics | PS–PL, AXI, register maps, memory, DMA, firmware, Linux and drivers | Integrate a controlled accelerator and validate its hardware/software contract. |

## Integration checkpoint

Develop a configurable accelerator, verify its functional contracts, implement it with explicit constraints, and integrate a software control interface. Treat simulation, synthesis and target execution separately.

## Boundaries

Use [methodology](../docs/methodology.md) to classify essential and optional content. Use [quality gates](../QUALITY_POLICY.md) and [platform profiles](../PLATFORMS.md) to record actual evidence; unsupported or unavailable tools do not count as passed checks. Cross-course projects are optional integration exercises, not mandatory dependencies between repositories.
