# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 12:46:08  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedbn_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBN** = **92.41%** (R72 / R77) | **Server Global:** **FEDBN** = **90.10%** (R55 / R50)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.3` | **92.41%** | R72 / R77 | 0.9011 / 0.8934 / 0.8916 | **90.97%** | R62 / R77 | 0.6088 | **90.10%** | R55 / R50 | 0.8613 / 0.8627 / 0.8555 | 1.3930 | 6086.8s |