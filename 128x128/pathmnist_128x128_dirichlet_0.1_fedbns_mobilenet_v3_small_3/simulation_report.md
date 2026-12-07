# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 11:13:24  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedbns_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBNS** = **96.45%** (R76 / R76) | **Server Global:** **FEDBNS** = **84.03%** (R57 / R59)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.1` | **96.45%** | R76 / R76 | 0.9516 / 0.9549 / 0.9528 | **95.32%** | R55 / R74 | 0.1451 | **84.03%** | R57 / R59 | 0.8146 / 0.7668 / 0.7801 | 2.2597 | 6819.6s |