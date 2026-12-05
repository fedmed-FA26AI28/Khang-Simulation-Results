# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 02:11:42  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedsol_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSOL** = **89.33%** (R35 / R53) | **Server Global:** **FEDSOL** = **89.36%** (R35 / R53)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.1` | **89.33%** | R35 / R53 | 0.8974 / 0.8684 / 0.8639 | **87.87%** | R53 / R53 | 0.3645 | **89.36%** | R35 / R53 | 0.8978 / 0.8689 / 0.8647 | 0.3645 | 1253.9s |