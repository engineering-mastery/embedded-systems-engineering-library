# Platforms and development environments

[Home](README.md) · [Quality policy](QUALITY_POLICY.md) · [Prerequisites](docs/prerequisites.md)

Reference profiles below describe intended learning environments. They are not a claim of compatibility or completed qualification. Use the version and exact platform requirements documented by the individual course.

| Profile | Candidate tools / environment | Typical use | Qualification boundary |
|---|---|---|---|
| Linux host | Ubuntu LTS, Bash, Git, Python, GCC, Clang, Make, CMake, Ninja | Native development and testing | Record distribution, compiler and dependencies |
| Container / VM | Docker Engine, disposable Linux VM | Reproducible environments and isolated experiments | Container tests do not replace target execution |
| ARM Cortex-M | ARM GNU Toolchain, GDB, OpenOCD, compatible QEMU machine | Startup, interrupts, firmware | Verify board and MCU; QEMU is not a generic STM32 peripheral model |
| RISC-V | RISC-V toolchain, QEMU RV32/RV64, Spike where suitable | ISA, traps and firmware | Document ISA, ABI, machine and peripherals; Spike and QEMU differ |
| RTOS | FreeRTOS, Mbed CE, Zephyr, Apache NuttX | Concurrent embedded applications | Real kernel builds/execution are distinct from host models |
| Embedded Linux | Cross-toolchain, U-Boot, Linux, Buildroot, Yocto | Boot, rootfs, drivers and images | Guest, BSP and physical boot are independent gates |
| HDL simulation | GHDL, Icarus Verilog, Verilator, Cocotb; VUnit when applicable | RTL and testbench regression | Verify feature support; open simulators are not interchangeable |
| Formal / advanced verification | Yosys, SymbiYosys, suitable solvers; compatible UVM simulator | Properties, assertions, UVM and coverage | Identify assumptions, bounds and actual supported language features |
| FPGA implementation | AMD Vivado/XSim; Intel Quartus or open tools for supported devices | Synthesis, routing, STA, debug | Use exact device, package, speed grade, constraints and tool version |
| Networking and instrumentation | Local sockets, namespaces, Wireshark, serial interfaces; logic analyzer and oscilloscope where available | Communication and debugging | Virtual traffic and synthetic traces are not physical measurements |

## Candidate hardware families

- STM32H7 Cortex-M microcontrollers (including H743 and dual-core H745): verify board revision, pinout, power, memory and clock configuration.
- BeagleBone Black: verify board revision, boot media and BSP.
- AMD Zynq-7000 and Artix-class FPGA devices: verify exact part, package, board schematic and DDR configuration before programming.
- Intel Cyclone-class FPGA devices: use compatible toolchain and board-specific constraints.

No particular board purchase is required for starting the host-oriented courses. Do not assume pin assignments, electrical levels, peripheral availability or cross-family compatibility. Advanced hardware labs may be deferred and explicitly marked NOT RUN until equipment is available.

## Reproducible setup

Follow the individual repository's installation and dependency instructions. Capture compiler/simulator versions and tool paths, source revision, target identifier and configuration. Prefer project-local environments. Use a disposable guest for experimental kernel modules, isolated networks for communication labs and authorized boards for programming and fault experiments. Do not use a production system as a test bench.
