# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 05:27:46  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedbn_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBN** = **98.30%** (R66 / R76) | **Server Global:** **FEDBN** = **94.77%** (R61 / R61)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.3` | **98.30%** | R66 / R76 | 0.9815 / 0.9782 / 0.9798 | **98.16%** | R66 / R76 | 0.0732 | **94.77%** | R61 / R61 | 0.9439 / 0.9455 / 0.9437 | 0.4433 | 961.7s |