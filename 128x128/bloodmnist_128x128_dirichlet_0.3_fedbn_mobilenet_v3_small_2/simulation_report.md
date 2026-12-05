# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 05:11:14  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedbn_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBN** = **97.63%** (R71 / R72) | **Server Global:** **FEDBN** = **95.24%** (R56 / R76)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.3` | **97.63%** | R71 / R72 | 0.9752 / 0.9718 / 0.9735 | **97.51%** | R71 / R72 | 0.0902 | **95.24%** | R56 / R76 | 0.9471 / 0.9566 / 0.9503 | 0.4326 | 983.1s |