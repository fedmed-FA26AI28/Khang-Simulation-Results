# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 04:07:07  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedavg_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDAVG** = **95.50%** (R58 / R52) | **Server Global:** **FEDAVG** = **95.50%** (R58 / R52)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | **95.50%** | R58 / R52 | 0.9487 / 0.9548 / 0.9515 | **95.91%** | R46 / R52 | 0.1382 | **95.50%** | R58 / R52 | 0.9485 / 0.9548 / 0.9514 | 0.1382 | 863.7s |