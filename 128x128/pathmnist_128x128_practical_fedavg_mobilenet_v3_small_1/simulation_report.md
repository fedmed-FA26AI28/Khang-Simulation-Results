# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 21:42:35  
**Run Name:** `pathmnist_128x128_practical_fedavg_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDAVG** = **87.69%** (R51 / R64) | **Server Global:** **FEDAVG** = **87.70%** (R51 / R64)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDAVG** | `practical` | **87.69%** | R51 / R64 | 0.8631 / 0.8440 / 0.8361 | **87.61%** | R51 / R64 | 0.4985 | **87.70%** | R51 / R64 | 0.8631 / 0.8440 / 0.8361 | 0.4983 | 6638.2s |