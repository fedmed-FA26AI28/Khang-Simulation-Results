# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 14:24:49  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedbn_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBN** = **92.41%** (R77 / R78) | **Server Global:** **FEDBN** = **90.96%** (R77 / R78)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.3` | **92.41%** | R77 / R78 | 0.9070 / 0.9038 / 0.9025 | **92.10%** | R77 / R78 | 0.3737 | **90.96%** | R77 / R78 | 0.8848 / 0.8782 / 0.8775 | 1.1252 | 5882.2s |