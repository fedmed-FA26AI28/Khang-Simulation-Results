# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 12:33:46  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedbns_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBNS** = **97.53%** (R59 / R76) | **Server Global:** **FEDBNS** = **88.33%** (R67 / R75)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.1` | **97.53%** | R59 / R76 | 0.9771 / 0.9634 / 0.9690 | **96.99%** | R67 / R76 | 0.1348 | **88.33%** | R67 / R75 | 0.9019 / 0.8694 / 0.8821 | 1.4310 | 3203.2s |