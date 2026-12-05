# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 01:34:19  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedswitch_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSWITCH** = **89.04%** (R69 / R70) | **Server Global:** **FEDSWITCH** = **89.04%** (R69 / R70)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.1` | **89.04%** | R69 / R70 | 0.9073 / 0.8500 / 0.8512 | **90.29%** | R69 / R70 | 0.3521 | **89.04%** | R69 / R70 | 0.9073 / 0.8500 / 0.8512 | 0.3521 | 1004.9s |