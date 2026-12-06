# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 14:11:32  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedavg_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDAVG** = **93.32%** (R37 / R74) | **Server Global:** **FEDAVG** = **93.31%** (R37 / R74)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | **93.32%** | R37 / R74 | 0.9378 / 0.9269 / 0.9313 | **93.22%** | R31 / R79 | 0.2273 | **93.31%** | R37 / R74 | 0.9376 / 0.9268 / 0.9312 | 0.2273 | 2649.8s |