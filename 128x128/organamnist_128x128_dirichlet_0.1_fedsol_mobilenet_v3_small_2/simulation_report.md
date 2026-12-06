# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 09:44:50  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedsol_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSOL** = **88.61%** (R69 / R64) | **Server Global:** **FEDSOL** = **88.62%** (R69 / R64)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.1` | **88.61%** | R69 / R64 | 0.8937 / 0.8696 / 0.8760 | **88.22%** | R56 / R71 | 0.4274 | **88.62%** | R69 / R64 | 0.8938 / 0.8696 / 0.8761 | 0.4274 | 3610.4s |