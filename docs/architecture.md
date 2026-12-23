# Mini-TPU

## FPGA-Based INT8 Neural Network Accelerator

Mini-TPU is a custom FPGA-based neural network accelerator inspired by Google's Tensor Processing Unit architecture.

The project explores the design, implementation, verification and optimization of a resource-efficient INT8 systolic-array accelerator.

### Target Platform
- FPGA Board: PYNQ-Z2
- FPGA: Xilinx Zynq-7020 (XC7Z020)
- Design Language: SystemVerilog
- Development Tool: Vivado 2025.2
- Processor: ARM Cortex-A9

### Architecture
- Configurable 2D systolic array
- Signed INT8 multiply-accumulate processing elements
- 32-bit accumulation
- Output-stationary dataflow
- On-chip BRAM buffers
- AXI4-Lite control interface

### Research Objectives
- Investigate resource-efficient systolic-array architectures.
- Evaluate processing-element scalability.
- Study operand reuse and memory-buffering strategies.
- Investigate precision versus hardware efficiency.
- Measure latency, throughput and FPGA resource utilization.

### Verification
- SystemVerilog testbenches
- Python reference model
- Scoreboard-based checking
- SystemVerilog Assertions
- Functional coverage

### Application
Demonstrate matrix multiplication and explore neural-network inference using the FPGA accelerator.

### Project Status
Initial repository setup.
