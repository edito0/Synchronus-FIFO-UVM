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

## 🧪 Test Scenarios

-   wr_test
-   wr_rd_test
-   wr_rd_parll_test
-   wr_then_rd_test

## ▶️ Simulation

vlog \*.sv\
vsim -c testbench -do "run -all"

## 👨‍💻 Author

Your Name
