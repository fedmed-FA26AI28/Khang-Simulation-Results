# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 02:34:24  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedsol_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSOL** = **80.01%** (R39 / R39) | **Server Global:** **FEDSOL** = **79.98%** (R39 / R39)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.1` | **80.01%** | R39 / R39 | 0.8491 / 0.7605 / 0.7295 | **79.68%** | R39 / R64 | 0.6169 | **79.98%** | R39 / R39 | 0.8489 / 0.7603 / 0.7292 | 0.6170 | 1322.5s |