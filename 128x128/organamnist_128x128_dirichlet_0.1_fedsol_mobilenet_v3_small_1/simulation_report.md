# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 08:44:06  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedsol_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSOL** = **84.17%** (R80 / R77) | **Server Global:** **FEDSOL** = **84.16%** (R80 / R77)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.1` | **84.17%** | R80 / R77 | 0.8763 / 0.7935 / 0.7939 | **80.66%** | R79 / R77 | 0.4700 | **84.16%** | R80 / R77 | 0.8762 / 0.7935 / 0.7939 | 0.4700 | 3569.3s |