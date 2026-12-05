# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 02:55:50  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedsol_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSOL** = **32.86%** (R10 / R10) | **Server Global:** **FEDSOL** = **32.89%** (R10 / R10)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.1` | **32.86%** | R10 / R10 | 0.5583 / 0.3916 / 0.2785 | **40.98%** | R10 / R10 | 1.5141 | **32.89%** | R10 / R10 | 0.5586 / 0.3918 / 0.2788 | 1.5139 | 1257.0s |