# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 15:36:59  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedavg_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDAVG** = **92.81%** (R20 / R79) | **Server Global:** **FEDAVG** = **92.81%** (R20 / R79)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | **92.81%** | R20 / R79 | 0.9293 / 0.9224 / 0.9253 | **93.34%** | R30 / R79 | 0.2701 | **92.81%** | R20 / R79 | 0.9293 / 0.9224 / 0.9253 | 0.2701 | 2609.8s |