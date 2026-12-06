# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 13:26:48  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedbns_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBNS** = **97.32%** (R55 / R76) | **Server Global:** **FEDBNS** = **83.96%** (R26 / R26)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.1` | **97.32%** | R55 / R76 | 0.9754 / 0.9667 / 0.9705 | **96.65%** | R63 / R78 | 0.1314 | **83.96%** | R26 / R26 | 0.8871 / 0.8333 / 0.8480 | 1.1212 | 3140.6s |