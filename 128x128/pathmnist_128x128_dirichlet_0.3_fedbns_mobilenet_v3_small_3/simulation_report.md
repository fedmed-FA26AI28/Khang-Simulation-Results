# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 04:36:59  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedbns_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBNS** = **92.20%** (R65 / R73) | **Server Global:** **FEDBNS** = **91.13%** (R28 / R28)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.3` | **92.20%** | R65 / R73 | 0.9019 / 0.8998 / 0.8988 | **91.67%** | R65 / R73 | 0.4397 | **91.13%** | R28 / R28 | 0.8806 / 0.8750 / 0.8763 | 0.9973 | 6055.5s |