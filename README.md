# FrequencyMeterFor_DAPHNE_BoardsOfThe_DUNE_Experiment
This repository contains the documentation and VHDL implementation of a frequency-measurement system running on FPGA-based reconfigurable hardware. The design measures a 62.5 MHz input signal using a 200 MHz reference clock.

Developed with Xilinx Vivado 2022.2, the system targets Zynq-7000 platforms such as the Arty Z7, but its modular architecture allows easy adaptation to other FPGA boards.

Included in this repository:

VHDL source modules for the measurement logic

Design diagrams and documentation for reconstruction

Vivado configuration and build files

Test procedures and validation results on the Arty Z7

This project provides a clean, reproducible, and scalable reference for FPGA-based frequency measurement systems, applicable to digital acquisition environments like those used in the DUNE experiment’s DAPHNE boards.
