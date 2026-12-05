# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 03:14:07  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedbns_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBNS** = **98.74%** (R48 / R66) | **Server Global:** **FEDBNS** = **89.51%** (R57 / R57)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.1` | **98.74%** | R48 / R66 | 0.9841 / 0.9875 / 0.9857 | **98.17%** | R64 / R66 | 0.0481 | **89.51%** | R57 / R57 | 0.9036 / 0.8655 / 0.8782 | 1.5615 | 1065.7s |