# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 16:22:37  
**Run Name:** `pathmnist_128x128_practical_fedbns_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDBNS** = **93.50%** (R66 / R67) | **Server Global:** **FEDBNS** = **89.89%** (R66 / R49)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBNS** | `practical` | **93.50%** | R66 / R67 | 0.9151 / 0.9149 / 0.9145 | **92.39%** | R67 / R68 | 0.3962 | **89.89%** | R66 / R49 | 0.8804 / 0.8619 / 0.8609 | 1.3344 | 6989.4s |