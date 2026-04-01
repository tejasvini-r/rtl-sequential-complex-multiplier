# Sequential Complex Multiplier using FSM and Datapath (Verilog)

## 📌 Overview

This project implements a **Sequential Complex Multiplier** using **Finite State Machine (FSM)** and **Datapath design** in Verilog HDL.

The design multiplies two complex numbers:

$$
(A + jB) \times (C + jD)
$$

and produces the result:

$$
(A \times C - B \times D) + j(A \times D + B \times C)
$$

The implementation is **sequential**, meaning operations are performed step-by-step using clock cycles, reducing hardware usage compared to a fully parallel design.

---

## 🎯 Objectives

- Design a **sequential complex multiplier**
- Implement an **FSM-based control unit**
- Design a **datapath with registers and ALU**
- Optimize hardware usage using sequential operations
- Verify functionality using **testbench simulation**

---

## 🏗️ Architecture

### 🔹 Datapath

The datapath includes:

- Registers for inputs (A, B, C, D)
- Multipliers
- Adders / Subtractors
- Temporary storage registers

### 🔹 Control Unit (FSM)

The FSM controls:

- Loading of inputs
- Sequencing of multiplications
- Addition / subtraction operations
- Output generation

#### FSM States

| State      | Description              |
|------------|--------------------------|
| `IDLE`     | Waiting for start signal |
| `LOAD`     | Load inputs A, B, C, D   |
| `MUL1`     | Compute A × C            |
| `MUL2`     | Compute B × D            |
| `MUL3`     | Compute A × D            |
| `MUL4`     | Compute B × C            |
| `SUBTRACT` | Real = AC − BD           |
| `ADD`      | Imag = AD + BC           |
| `DONE`     | Output result            |

---

## ⚙️ Working Principle

1. **Load** inputs A, B, C, D
2. **Multiply** sequentially:
   - AC
   - BD
   - AD
   - BC
3. **Compute** final outputs:
   - Real part = AC − BD
   - Imaginary part = AD + BC
4. **Output** the result from the `DONE` state


## ▶️ Simulation Steps

### 1. Compile all Verilog files

```bash
vlog *.v
```

### 2. Run the simulation

```bash
vsim testbench
run -all
```

### 3. View waveform

```bash
add wave *
```

---

## 📊 Expected Output

**Input:**

```
A = 2,  B = 3
C = 4,  D = 5
```

**Output:**

```
Real  = (2×4 − 3×5) = 8  − 15 = −7
Imag  = (2×5 + 3×4) = 10 + 12 =  22
```

Result: `−7 + j22`

---

## 📈 Advantages

- Reduced hardware complexity
- Efficient resource utilization
- Scalable for larger bit-widths

---

## ⚠️ Limitations

- Higher latency due to sequential operation
- Requires multiple clock cycles per computation

---

## 🚀 Future Improvements

- Pipeline optimization for reduced latency
- Parallel architecture comparison
- Fixed-point / floating-point support
- Full FPGA implementation and synthesis

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Verilog HDL | Hardware description |
| ModelSim / QuestaSim | Simulation |
| Vivado / Quartus | Synthesis (optional) |
| GTKWave | Waveform viewing |

---

## 👩‍💻 Author

**Tejasvini**  
VLSI Design Student

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
