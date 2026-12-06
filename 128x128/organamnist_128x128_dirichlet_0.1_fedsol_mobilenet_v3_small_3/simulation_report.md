# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 10:44:14  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedsol_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSOL** = **85.77%** (R50 / R50) | **Server Global:** **FEDSOL** = **85.80%** (R50 / R50)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.1` | **85.77%** | R50 / R50 | 0.8971 / 0.8429 / 0.8588 | **85.51%** | R50 / R50 | 0.4476 | **85.80%** | R50 / R50 | 0.8973 / 0.8431 / 0.8590 | 0.4475 | 3530.7s |