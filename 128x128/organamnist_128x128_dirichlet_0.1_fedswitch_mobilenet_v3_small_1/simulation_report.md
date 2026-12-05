# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 06:13:21  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedswitch_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSWITCH** = **90.54%** (R80 / R75) | **Server Global:** **FEDSWITCH** = **90.53%** (R80 / R75)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.1` | **90.54%** | R80 / R75 | 0.9077 / 0.8842 / 0.8898 | **87.33%** | R73 / R75 | 0.2796 | **90.53%** | R80 / R75 | 0.9076 / 0.8841 / 0.8898 | 0.2796 | 2699.1s |