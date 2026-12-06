# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 02:55:26  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedbns_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBNS** = **93.25%** (R61 / R73) | **Server Global:** **FEDBNS** = **90.50%** (R38 / R54)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.3` | **93.25%** | R61 / R73 | 0.9138 / 0.9085 / 0.9059 | **92.60%** | R61 / R73 | 0.4523 | **90.50%** | R38 / R54 | 0.8713 / 0.8669 / 0.8633 | 1.2017 | 6267.8s |