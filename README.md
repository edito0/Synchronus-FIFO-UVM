# 📦 Synchronous FIFO Verification using UVM

## 📖 Overview

This project focuses on the design and verification of a Synchronous
FIFO (First-In First-Out) using SystemVerilog and Universal Verification
Methodology (UVM).

The goal is to build a scalable, reusable, and industry-style
verification environment.

## 🎯 Objectives

-   Verify FIFO functionality using UVM methodology
-   Ensure correct data ordering (FIFO property)
-   Validate status flags (full, empty)

## 🏗️ UVM Architecture

Test → Env → Agent → (Driver, Sequencer, Monitor) → Scoreboard


---

## 🧪 Test Scenarios

### 🔹 1. Write Only Test (`wr_test`)
- Continuously writes data into FIFO
- Checks full condition

---

### 🔹 2. Write + Read Test (`wr_rd_test`)
- Writes data and then reads
- Validates FIFO order

---

### 🔹 3. Parallel Read/Write (`wr_rd_parll_test`)
- Simultaneous read and write operations
- Tests real-time FIFO behavior

---

### 🔹 4. Write Then Read (`wr_then_rd_test`)
- Burst write followed by burst read
- Ensures correct sequencing

---

## 🔍 Verification Strategy

### ✔️ Data Checking
- Scoreboard uses queue model
- Push on write, pop on read

### ✔️ Functional Checks
- FIFO order maintained
- No data corruption
- No data loss

### ✔️ Corner Cases Covered
- FIFO full condition
- FIFO empty condition
- Back-to-back transactions
- Simultaneous read/write

---

