# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 01:50:19  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedswitch_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSWITCH** = **64.45%** (R14 / R14) | **Server Global:** **FEDSWITCH** = **64.48%** (R14 / R14)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.1` | **64.45%** | R14 / R14 | 0.8083 / 0.6464 / 0.5960 | **71.27%** | R14 / R14 | 1.0229 | **64.48%** | R14 / R14 | 0.8086 / 0.6468 / 0.5964 | 1.0228 | 930.9s |