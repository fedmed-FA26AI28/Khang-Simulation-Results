# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 14:52:55  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedavg_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDAVG** = **93.49%** (R25 / R66) | **Server Global:** **FEDAVG** = **93.49%** (R25 / R66)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | **93.49%** | R25 / R66 | 0.9334 / 0.9287 / 0.9306 | **93.58%** | R25 / R66 | 0.2464 | **93.49%** | R25 / R66 | 0.9333 / 0.9288 / 0.9306 | 0.2464 | 2449.4s |