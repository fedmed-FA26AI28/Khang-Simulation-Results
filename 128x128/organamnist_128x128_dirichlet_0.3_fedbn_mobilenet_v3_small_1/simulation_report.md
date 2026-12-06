# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 16:28:20  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedbn_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBN** = **95.38%** (R62 / R78) | **Server Global:** **FEDBN** = **93.56%** (R19 / R73)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.3` | **95.38%** | R62 / R78 | 0.9541 / 0.9401 / 0.9460 | **95.21%** | R63 / R79 | 0.2102 | **93.56%** | R19 / R73 | 0.9403 / 0.9268 / 0.9327 | 0.5594 | 3041.0s |