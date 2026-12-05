# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 04:38:13  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedavg_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDAVG** = **94.15%** (R45 / R69) | **Server Global:** **FEDAVG** = **94.18%** (R45 / R69)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | **94.15%** | R45 / R69 | 0.9378 / 0.9479 / 0.9414 | **94.70%** | R45 / R69 | 0.2063 | **94.18%** | R45 / R69 | 0.9383 / 0.9483 / 0.9418 | 0.2064 | 890.4s |