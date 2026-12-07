# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 14:49:48  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedavg_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDAVG** = **68.80%** (R80 / R64) | **Server Global:** **FEDAVG** = **68.77%** (R80 / R64)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | **68.80%** | R80 / R64 | 0.6911 / 0.6802 / 0.6336 | **68.87%** | R80 / R64 | 0.8759 | **68.77%** | R80 / R64 | 0.6908 / 0.6801 / 0.6334 | 0.8761 | 6455.9s |