# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 03:33:43  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedbns_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBNS** = **98.48%** (R53 / R58) | **Server Global:** **FEDBNS** = **85.36%** (R65 / R65)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.1` | **98.48%** | R53 / R58 | 0.9851 / 0.9820 / 0.9834 | **90.12%** | R53 / R61 | 0.0661 | **85.36%** | R65 / R65 | 0.8805 / 0.8321 / 0.8255 | 1.7620 | 1143.1s |