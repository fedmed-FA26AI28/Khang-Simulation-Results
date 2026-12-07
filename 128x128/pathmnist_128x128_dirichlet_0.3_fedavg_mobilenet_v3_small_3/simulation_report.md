# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 09:27:34  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedavg_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDAVG** = **91.34%** (R19 / R44) | **Server Global:** **FEDAVG** = **91.34%** (R19 / R44)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | **91.34%** | R19 / R44 | 0.8867 / 0.8776 / 0.8779 | **90.75%** | R43 / R48 | 0.2999 | **91.34%** | R19 / R44 | 0.8867 / 0.8776 / 0.8779 | 0.2998 | 5751.7s |