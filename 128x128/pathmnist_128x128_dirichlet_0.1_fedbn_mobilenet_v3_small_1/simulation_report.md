# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 18:28:40  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedbn_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBN** = **94.09%** (R75 / R79) | **Server Global:** **FEDBN** = **79.16%** (R80 / R57)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.1` | **94.09%** | R75 / R79 | 0.9272 / 0.9225 / 0.9223 | **94.08%** | R75 / R79 | 0.6605 | **79.16%** | R80 / R57 | 0.7638 / 0.7588 / 0.7437 | 3.2257 | 6595.5s |