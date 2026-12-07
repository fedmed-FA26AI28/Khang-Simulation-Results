# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 11:04:02  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedbn_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBN** = **90.79%** (R79 / R74) | **Server Global:** **FEDBN** = **87.20%** (R57 / R57)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.3` | **90.79%** | R79 / R74 | 0.8797 / 0.8614 / 0.8659 | **88.66%** | R79 / R72 | 0.9090 | **87.20%** | R57 / R57 | 0.8282 / 0.8101 / 0.8122 | 2.1325 | 5747.6s |