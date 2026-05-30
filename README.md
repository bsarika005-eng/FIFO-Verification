# FIFO Design and Verification (Verilog)

## 📌 Project Overview
This project implements a **synchronous FIFO (First-In First-Out) memory** using Verilog HDL along with a simple testbench for functional verification.

The design supports basic **write and read operations**, along with status flags like **full** and **empty**.

---

## 📁 Files Included
- `fifo_project.v` → Contains both FIFO RTL design and testbench
- `fifo.vcd` → Waveform file generated after simulation

---

## ⚙️ Features
- Parameterized FIFO (Depth = 8, Width = 8)
- Write and Read pointer logic
- Count-based full and empty detection
- Clock-driven synchronous design
- Basic testbench with stimulus generation

---

## 🔄 Working
1. Reset initializes FIFO
2. Write operation stores data into memory
3. Read operation retrieves data in same order (FIFO behavior)
4. Waveforms can be viewed using GTKWave

---

## ▶️ How to Run

### Using Icarus Verilog:
```bash
iverilog -o sim fifo_project.v
vvp sim
gtkwave fifo.vcd
