# 8_bit_alu

* **Contributors:** 
  * Ujjwal Krishna (240102266)
  * Naitik Agarwal (240102271)
  * Sumesh Madhur Palla (240102068)

---

## Technical Specifications & Architecture

### Functional Operation Mapping (Opcode Table)
The ALU decodes a 4-bit `Opcode` execution line to drive internal executions. The identical behavior is structurally achieved across all three modeling variations:

| Opcode | Operation | Type | Description |
| :---: | :--- | :--- | :--- |
| `4'b0000` | $A + B$ | Arithmetic | 8-bit addition with Carry & Overflow detection |
| `4'b0001` | $A - B$ | Arithmetic | 8-bit subtraction with Borrow & Overflow detection |
| `4'b0010` | $A \ \\& \ B$ | Logical | Bitwise AND |
| `4'b0011` | $A \ \| \ B$ | Logical | Bitwise OR |
| `4'b0100` | $A \ \wedge \ B$ | Logical | Bitwise XOR |
| `4'b0101` | $\sim A$ | Logical | Bitwise NOT (Inversion of Input A) |
| `4'b0110` | $A \ll 1$ | Shift | Logical Shift Left by 1 bit |
| `4'b0111` | $A \gg 1$ | Shift | Logical Shift Right by 1 bit |
| `4'b1000` | $(A == B)$ | Relational | Equality check (outputs `8'd1` if true, else `8'd0`) |
| `4'b1001` | $(A < B)$ | Relational | Signed Magnitude Less Than (outputs `8'd1` if true, else `8'd0`) |

### Status Flags Computation Logic
* **Zero Flag (Z):** Asserted (`1'b1`) if the final evaluation bus `Result[7:0]` equates exactly to `8'b00000000`.
* **Carry Flag (C):** Captures the 9th bit (`temp_result[8]`) during arithmetic configurations. Acts as an unsigned carry-out during addition or an unsigned borrow-out during subtraction.
* **Overflow Flag (O):** Dedicated hardware logic tracking signed 2's complement boundary violations:
  * *Addition Overflow:* Asserted if both inputs possess identical signs, but the computed result yields an inverted sign bit: `(A[7] == B[7]) && (Result[7] != A[7])`.
  * *Subtraction Overflow:* Asserted if inputs carry opposing signs and the result sign conflicts with the minuend: `(A[7] != B[7]) && (Result[7] != A[7])`.

---

## Modeling Paradigms

### 1. Behavioral Model (`alu_behavioral.v`)
Employs algorithmic description styles inside a fully combinational sensitivity block (`always @(*)`). Employs a clean `case(Opcode)` mechanism that translates high-level functional requirements into highly readable HDL. Synthesis infers a generalized logic cloud mapping into specialized look-up tables and dedicated carry chain primitives.

### 2. Dataflow Model (`alu_dataflow.v`)
Models hardware in a completely parallel, concurrent style using explicit continuous `assign` statements combined with ternary conditional operators (`? :`). All 10 execution paths are computed concurrently in raw silicon, feeding into a wide tree network of multiplexers gated by the selector line opcode bits.

### 3. Structural Model (`alu_structural.v`)
Maintains a rigorous design philosophy that explicitly defines the hardware partition boundaries. It instantiates individual isolated functional primitives linked through localized interconnected wire buses:
* `arithmetic_unit`: Manages addition, subtraction, carry generation, and overflow checks.
* `logical_unit`: Implements localized bitwise routing (`AND`, `OR`, `XOR`, `NOT`).
* `shift_unit`: Implements hardwired positional shifting.
* `relational_unit`: Controls comparative evaluation logic blocks.

---

## Synthesis & Performance Comparison

All three implementations were mapped and synthesized targeting the exact same FPGA board profiles within Xilinx Vivado.

| Metric / Feature | Behavioral Model | Dataflow Model | Structural Model (Fixed) |
| :--- | :---: | :---: | :---: |
| **Design Complexity** | Low | Medium | High |
| **Code Readability** | High | Low | High |
| **Hardware Control** | Low | Medium | High |
| **Max Combinational Delay (Speed)** | 11.478 ns | 12.169 ns | **10.951 ns** *(Fastest)* |
| **Area Utilization (LUTs)** | 54 LUTs | 57 LUTs | **52 LUTs** *(Smallest footprint)* |
| **Total On-Chip Power** | **4.301 W** | **4.268 W** | 4.528 W |

### Architectural Insights
1. **Structural Superiority:** Manual modular partition hints provided optimal clustering boundaries for the Vivado placer and router tool chains. This yielded the lowest footprint (**52 LUTs**) and optimized timing margins (**10.951 ns**).
2. **Behavioral Efficiency:** Modern synthesis tools excel at parsing sequential code structures into efficient networks, finishing a very close second in speed and area, while maintaining the highest readability.
3. **Dataflow Bottleneck:** Cascading nested ternary conditional expressions (`? :`) forced the generation of a wider, less optimized multiplexing tree network, causing an inflation in silicon area and propagation delay.

---

## Verification Strategy & Testbench

A rigorous standalone verification harness (`alu_testbench.v`) was built to dynamically feed specialized edge-case values, boundary numbers, and operational configurations sequentially into the device under test (DUT).

### Test Case Profiles
* **Arithmetic Boundary Checks:** Validates multi-bit additions with deliberate unsigned wraps (`200 + 100`) to test the `Carry` pin, and signed limit crosses (`100 + 100 = 200 -> -56`) to test the `Overflow` pin.
* **Flag Testing:** Validates subtraction nulling (`10 - 10`) to assert the `Zero` flag, alongside a complete sweep of shifting, logical masking, and relational configurations.

### Simulation Waveform Analysis
The outputs remain completely uniform across all three modeling variants under behavioral simulation. The time-trace signals confirm exact logical alignment:

```text
Time = 0      | A=0x0a, B=0x05, Op=0000 | Result=0x0f | Flags (Z,C,O)=000
Time = 10000  | A=0xc8, B=0times64, Op=0000 | Result=0x2c | Flags (Z,C,O)=010  (Carry Asserted)
Time = 20000  | A=0x64, B=0x64, Op=0000 | Result=0xc8 | Flags (Z,C,O)=001  (Overflow Asserted)
Time = 50000  | A=0x0a, B=0x0a, Op=0001 | Result=0x00 | Flags (Z,C,O)=100  (Zero Asserted)
```

---

## Design Limitations & Future Enhancements

* **Combinational Propagation Overhead:** The worst-case delay profile depends heavily on long propagation paths through ripple-carry sequences. This could be resolved by integrating a **Carry-Lookahead Adder (CLA)** architecture.
* **Throughput Constrictions:** The ALU lacks sequential elements, preventing pipeline staging. Introducing pipeline registers between stages will greatly enhance clock frequency and operational throughput.
* **Functional Scope:** Shifting operations are currently constrained to static single-bit shifts. Implementing a **Barrel Shifter** primitive would facilitate single-cycle multi-bit dynamic execution.
```
