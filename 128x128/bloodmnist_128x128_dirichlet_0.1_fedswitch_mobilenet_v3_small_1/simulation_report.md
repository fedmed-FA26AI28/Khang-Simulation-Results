# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 01:17:05  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedswitch_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSWITCH** = **93.89%** (R37 / R53) | **Server Global:** **FEDSWITCH** = **93.92%** (R43 / R53)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.1` | **93.89%** | R37 / R53 | 0.9354 / 0.9341 / 0.9342 | **94.06%** | R43 / R43 | 0.2206 | **93.92%** | R43 / R53 | 0.9356 / 0.9346 / 0.9346 | 0.2208 | 916.7s |