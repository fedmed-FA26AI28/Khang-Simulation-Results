# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 20:19:51  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedbn_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBN** = **95.81%** (R58 / R70) | **Server Global:** **FEDBN** = **64.08%** (R70 / R70)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.1` | **95.81%** | R58 / R70 | 0.9441 / 0.9424 / 0.9429 | **95.19%** | R70 / R75 | 0.1883 | **64.08%** | R70 / R70 | 0.6639 / 0.6298 / 0.5756 | 4.4193 | 6631.8s |