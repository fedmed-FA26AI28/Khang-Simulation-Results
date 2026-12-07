# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 07:51:05  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedavg_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDAVG** = **90.06%** (R20 / R48) | **Server Global:** **FEDAVG** = **90.06%** (R20 / R48)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | **90.06%** | R20 / R48 | 0.8653 / 0.8652 / 0.8630 | **88.67%** | R41 / R76 | 0.3525 | **90.06%** | R20 / R48 | 0.8653 / 0.8652 / 0.8630 | 0.3525 | 5948.7s |