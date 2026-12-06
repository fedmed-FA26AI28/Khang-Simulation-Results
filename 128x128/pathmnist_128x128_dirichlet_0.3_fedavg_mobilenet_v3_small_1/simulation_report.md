# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 06:11:18  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedavg_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDAVG** = **89.65%** (R80 / R80) | **Server Global:** **FEDAVG** = **89.67%** (R80 / R80)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | **89.65%** | R80 / R80 | 0.8730 / 0.8571 / 0.8495 | **88.70%** | R80 / R80 | 0.5142 | **89.67%** | R80 / R80 | 0.8733 / 0.8574 / 0.8499 | 0.5142 | 5622.1s |