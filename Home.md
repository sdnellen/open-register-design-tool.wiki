# open register design tool

[[images/ordt_xform_pic.png]]
## Overview (sdnellen)

Ordt is a tool for automation of IC register definition and documentation. It currently supports 2 input formats:

1. SystemRDL - a standard register description format released by Accellera.org (see http://accellera.org/activities/working-groups/systemrdl)
2. JSpec - a register description format used within Juniper Networks

The tool can generate several outputs from SystemRDL or JSpec, including:

* SystemVerilog/Verilog RTL code description of registers
* UVM model of the registers
* Python/C++ models of the registers
* XML and text file register descriptions
* SystemRDL and JSpec (conversion)

Easiest way to get started with ordt is to download a runnable jar from the [release area](https://github.com/Juniper/open-register-design-tool/releases) (see [[running ordt|Running-ORDT]] for more info).
