# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 11:39:41  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedbns_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBNS** = **96.65%** (R62 / R69) | **Server Global:** **FEDBNS** = **89.92%** (R67 / R62)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.1` | **96.65%** | R62 / R69 | 0.9685 / 0.9549 / 0.9605 | **95.94%** | R79 / R69 | 0.1584 | **89.92%** | R67 / R62 | 0.9116 / 0.8789 / 0.8900 | 1.0084 | 3182.8s |