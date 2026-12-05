# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 03:52:12  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedbns_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBNS** = **98.16%** (R67 / R71) | **Server Global:** **FEDBNS** = **75.42%** (R55 / R56)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.1` | **98.16%** | R67 / R71 | 0.9813 / 0.9767 / 0.9788 | **98.26%** | R69 / R71 | 0.0690 | **75.42%** | R55 / R56 | 0.8845 / 0.7490 / 0.7800 | 3.2602 | 1077.8s |