# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 04:54:21  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedbn_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBN** = **97.02%** (R56 / R80) | **Server Global:** **FEDBN** = **94.83%** (R30 / R62)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.3` | **97.02%** | R56 / R80 | 0.9705 / 0.9648 / 0.9675 | **96.82%** | R56 / R72 | 0.1213 | **94.83%** | R30 / R62 | 0.9419 / 0.9470 / 0.9441 | 0.4407 | 937.3s |