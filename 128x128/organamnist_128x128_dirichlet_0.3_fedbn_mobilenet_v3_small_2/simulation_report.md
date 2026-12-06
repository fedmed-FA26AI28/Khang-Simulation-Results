# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 17:16:26  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedbn_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBN** = **95.26%** (R57 / R77) | **Server Global:** **FEDBN** = **94.03%** (R44 / R78)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.3` | **95.26%** | R57 / R77 | 0.9508 / 0.9420 / 0.9457 | **95.16%** | R61 / R78 | 0.2042 | **94.03%** | R44 / R78 | 0.9425 / 0.9332 / 0.9373 | 0.4954 | 2847.5s |