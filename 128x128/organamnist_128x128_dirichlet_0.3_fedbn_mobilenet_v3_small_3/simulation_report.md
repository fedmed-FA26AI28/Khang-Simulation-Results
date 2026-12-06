# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 18:07:16  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedbn_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBN** = **94.36%** (R70 / R80) | **Server Global:** **FEDBN** = **92.95%** (R30 / R31)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.3` | **94.36%** | R70 / R80 | 0.9422 / 0.9322 / 0.9363 | **94.25%** | R70 / R80 | 0.2857 | **92.95%** | R30 / R31 | 0.9294 / 0.9217 / 0.9248 | 0.5614 | 3009.8s |