# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 09:19:04  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedbns_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBNS** = **96.39%** (R74 / R75) | **Server Global:** **FEDBNS** = **68.54%** (R71 / R71)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.1` | **96.39%** | R74 / R75 | 0.9541 / 0.9514 / 0.9525 | **95.68%** | R73 / R75 | 0.1958 | **68.54%** | R71 / R71 | 0.6819 / 0.6655 / 0.6295 | 4.0366 | 6791.8s |