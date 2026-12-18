# Welcome to `Hasunosora IC Design Club`
*Note: This is a side of Nijigasaki IC Design Club*

We will provide some open-source free-to-use ASIC/FPGA IP cores, modules, design projects for everyone!

## Here are our TOP projects
### [Hasunosora Infrastructure](https://github.com/hasu-ic-club/hasunosora-hdl-infra)
This repository provides a collection of **Mordern System Verilog** infrastructure components for **RTL design and Verification**, 
focusing on scalability, modularity, and maintainability. Each module is designed to simplify integration and promote best practices across different hardware projects.

### HSFx Floating-Point Arithmetic Series
This is a series of floating-point arithmetic library which compatible with IEEE754 standard or ANY other mantissa/exponent combination.
All IP cores in this series are fully pipelined for maximize the performance, but also optimize to reduce the area.

| Math Function | Repository | FPGA | ASIC | Latency | II | Eval. Report |
| -- | -- | -- | -- | -- | -- | -- |
| Add (a + b) | [HSF1-FPADD-PIPE](https://github.com/hasu-ic-club/hsf1-fpadd-pipe) | O | O | 3 | 1 | |
| Multiply  (a * b) | [HSF2-FPMUL-PIPE](https://github.com/hasu-ic-club/hsf2-fpmul-pipe) | O | O | 3 | 1 | | 
| FMA (a * b + c) | [HSF3-FPFMA-PIPE](https://github.com/hasu-ic-club/hsf3-fpfma-pipe) | O | O | 5-10 (Configurable) | 1 | [FPGA/ASIC](https://github.com/hasu-ic-club/hsf3-fpfma-pipe/blob/master/EVALUATION_RESULT.md) |
| SFU (exp, exp2, sqrt, rcp, rsqrt, different variants available) | [HSF4-FPSFU-PIPE](https://github.com/hasu-ic-club/hsf4-fpsfu-pipe) | O | O | 5-6 (For different function) | 1 | [FPGA/ASIC](https://github.com/hasu-ic-club/hsf4-fpsfu-pipe/blob/master/EVALUATION_RESULT.md) |

### HSAx Integer/Fixed-point Arithmetic Series
This is a series of integer/fixed-point arithmetic library. All IP cores in this series are parameterizable and easy to integrate.

| Math Function | Repository |
| -- | -- |
| Division (a / b, a % b) | [HSA1-NON-RESTORING-DIV](https://github.com/hasu-ic-club/hsa1-non-restoring-div) |

### HSXx FPGA-based High-Speed Communication
HSX series IPs are optimized for FPGAs to implement high-performance high-speed communication buses on them.

- [HSX1-XUS-PCIE-AXIL](https://github.com/hasu-ic-club/hsx1-xus-pcie-axil): PCIe to AXI-Lite Bridge for Xilinx UltraScale+ FPGAs

## Dependency Management
We use [FuseSoC](https://github.com/olofk/fusesoc) to manage **dependencies and relationships** between components. 
FuseSoC allows easy reuse, configuration, and simulation of IP blocks across projects.
You can also use FuseSoC to integrate our components directly into your design, ensuring a consistent and automated build flow.

## Coding Style and Licensing

All components in this library follow a clean and consistent coding style, with an emphasis on readability, maintainability, and synthesizability.

The library adopts the **Apache License 2.0 (Apache-2.0)** together with the **Solderpad Hardware License 2.1 (SHL-2.1)**. SHL-2.1 is based on Apache-2.0 and provides additional licensing provisions tailored to hardware designs. Both licenses are included in each repository and are intended to be read together.

Some repositories have already adopted this licensing scheme, and the remaining repositories will be migrated accordingly. Please refer to the license files in each repository for the complete terms and conditions governing the use, modification, and redistribution of the components.

