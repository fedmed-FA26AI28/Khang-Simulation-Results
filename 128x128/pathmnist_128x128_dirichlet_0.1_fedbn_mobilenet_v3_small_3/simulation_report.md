# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 22:10:41  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedbn_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBN** = **95.31%** (R74 / R78) | **Server Global:** **FEDBN** = **82.37%** (R44 / R78)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.1` | **95.31%** | R74 / R78 | 0.9387 / 0.9248 / 0.9289 | **94.04%** | R77 / R77 | 0.1921 | **82.37%** | R44 / R78 | 0.7732 / 0.7379 / 0.7432 | 2.5510 | 6610.8s |