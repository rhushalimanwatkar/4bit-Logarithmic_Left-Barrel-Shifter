# 4-Bit Structural Logical Left Barrel Shifter

A structural gate-level Verilog implementation of a **4-bit logical left barrel shifter** built using a two-stage 2:1 multiplexer architecture and verified in **ModelSim** across all 64 `(Din, ShiftAmt)` input combinations.

---

## Architecture Overview

Instead of relying on behavioral shift operators (`<<`), the design implements combinational shifting in $\log_2(4) = 2$ multiplexer stages:

* **Primitive Cell (`mux2_1`):** Gate-level 2:1 multiplexer constructed with `not`, `and`, and `or` primitives (`Y = (A & ~S) | (B & S)`).
* **Stage 1 (Shift by 0 or 1):** Controlled by `ShiftAmt[0]`. Passes `Din` unchanged when `ShiftAmt[0] = 0`, or shifts left by 1 bit with `1'b0` zero-fill at `stage1[0]` when `ShiftAmt[0] = 1`.
* **Stage 2 (Shift by 0 or 2):** Controlled by `ShiftAmt[1]`. Passes `stage1` unchanged when `ShiftAmt[1] = 0`, or shifts left by 2 bits with `1'b0` zero-fill at `Dout[1:0]` when `ShiftAmt[1] = 1`.

### Shift Truth Table

| `ShiftAmt` | Active Stages | Operation | `Dout[3:0]` |
| :---: | :---: | :--- | :---: |
| `2'b00` | None | Shift left by 0 | `{Din[3], Din[2], Din[1], Din[0]}` |
| `2'b01` | Stage 1 | Shift left by 1 | `{Din[2], Din[1], Din[0], 1'b0}` |
| `2'b10` | Stage 2 | Shift left by 2 | `{Din[1], Din[0], 1'b0, 1'b0}` |
| `2'b11` | Stage 1 + Stage 2 | Shift left by 3 | `{Din[0], 1'b0, 1'b0, 1'b0}` |





### Logarithmic Architecture

The number of stages required for an N-bit logarithmic barrel shifter is:

\[
Stages = log_2(N)
\]

For a 4-bit barrel shifter:

\[
Stages = log_2(4) = 2
\]

Therefore, the design requires:
- 2 shifting stages.
- 4 multiplexers per stage.
- 8 total 2:1 multiplexers.

---

## Repository Structure

```text
Barrel_shifter/
├── mux2_1.v                # Gate-level 2:1 multiplexer module
├── barrelshifter.v         # 4-bit structural barrel shifter top-level RTL
├── tb_barrelshifter.v      # Self-checking and directed ModelSim testbench        
└── README.md               # Project documentation
