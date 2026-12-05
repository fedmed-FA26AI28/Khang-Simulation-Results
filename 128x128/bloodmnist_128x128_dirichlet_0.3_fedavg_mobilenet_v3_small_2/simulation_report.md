# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 04:22:52  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedavg_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDAVG** = **94.74%** (R55 / R56) | **Server Global:** **FEDAVG** = **94.74%** (R55 / R56)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | **94.74%** | R55 / R56 | 0.9387 / 0.9545 / 0.9452 | **95.59%** | R56 / R63 | 0.1698 | **94.74%** | R55 / R56 | 0.9388 / 0.9545 / 0.9453 | 0.1698 | 914.9s |