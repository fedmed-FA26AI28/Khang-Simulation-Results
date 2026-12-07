# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 16:38:04  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedavg_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDAVG** = **76.55%** (R58 / R78) | **Server Global:** **FEDAVG** = **76.55%** (R58 / R78)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | **76.55%** | R58 / R78 | 0.7218 / 0.7409 / 0.7107 | **76.74%** | R58 / R78 | 0.6674 | **76.55%** | R58 / R78 | 0.7217 / 0.7408 / 0.7107 | 0.6673 | 6456.4s |