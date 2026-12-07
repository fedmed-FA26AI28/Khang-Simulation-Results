# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 07:25:09  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedbns_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBNS** = **95.07%** (R64 / R65) | **Server Global:** **FEDBNS** = **82.17%** (R57 / R62)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.1` | **95.07%** | R64 / R65 | 0.9355 / 0.9358 / 0.9338 | **94.52%** | R64 / R64 | 0.3099 | **82.17%** | R57 / R62 | 0.7904 / 0.7928 / 0.7804 | 2.7453 | 6821.9s |