# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 19:51:15  
**Run Name:** `pathmnist_128x128_practical_fedbns_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDBNS** = **94.74%** (R80 / R80) | **Server Global:** **FEDBNS** = **88.55%** (R73 / R60)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBNS** | `practical` | **94.74%** | R80 / R80 | 0.9349 / 0.9338 / 0.9332 | **91.78%** | R80 / R80 | 0.2844 | **88.55%** | R73 / R60 | 0.8391 / 0.8460 / 0.8378 | 1.5867 | 6215.2s |