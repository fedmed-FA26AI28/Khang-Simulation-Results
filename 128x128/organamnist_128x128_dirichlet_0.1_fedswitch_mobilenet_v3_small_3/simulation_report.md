# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 07:44:04  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedswitch_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSWITCH** = **90.02%** (R68 / R77) | **Server Global:** **FEDSWITCH** = **90.02%** (R68 / R77)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.1` | **90.02%** | R68 / R77 | 0.9120 / 0.8883 / 0.8974 | **89.51%** | R69 / R79 | 0.3016 | **90.02%** | R68 / R77 | 0.9121 / 0.8883 / 0.8975 | 0.3016 | 2659.4s |