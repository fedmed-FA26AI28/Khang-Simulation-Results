# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 23:49:50  
**Run Name:** `pathmnist_128x128_practical_fedavg_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDAVG** = **85.81%** (R58 / R58) | **Server Global:** **FEDAVG** = **85.78%** (R58 / R58)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDAVG** | `practical` | **85.81%** | R58 / R58 | 0.8172 / 0.8179 / 0.8036 | **81.37%** | R58 / R58 | 0.4864 | **85.78%** | R58 / R58 | 0.8166 / 0.8176 / 0.8033 | 0.4863 | 5893.9s |