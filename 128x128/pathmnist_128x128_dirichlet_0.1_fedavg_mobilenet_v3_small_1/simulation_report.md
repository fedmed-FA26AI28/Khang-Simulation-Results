# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 13:01:35  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedavg_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDAVG** = **78.64%** (R77 / R78) | **Server Global:** **FEDAVG** = **78.66%** (R77 / R78)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | **78.64%** | R77 / R78 | 0.7966 / 0.7869 / 0.7636 | **77.43%** | R78 / R78 | 0.5823 | **78.66%** | R77 / R78 | 0.7969 / 0.7873 / 0.7641 | 0.5824 | 6451.7s |