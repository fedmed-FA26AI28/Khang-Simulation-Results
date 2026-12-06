# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 01:10:18  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedbns_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBNS** = **92.28%** (R68 / R78) | **Server Global:** **FEDBNS** = **89.39%** (R68 / R50)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.3` | **92.28%** | R68 / R78 | 0.9019 / 0.8965 / 0.8939 | **91.70%** | R69 / R78 | 0.6815 | **89.39%** | R68 / R50 | 0.8573 / 0.8482 / 0.8455 | 1.9452 | 5944.7s |