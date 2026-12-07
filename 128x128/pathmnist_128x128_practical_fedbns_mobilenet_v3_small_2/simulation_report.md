# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 18:07:00  
**Run Name:** `pathmnist_128x128_practical_fedbns_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDBNS** = **94.32%** (R80 / R72) | **Server Global:** **FEDBNS** = **88.58%** (R45 / R72)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBNS** | `practical` | **94.32%** | R80 / R72 | 0.9236 / 0.9271 / 0.9239 | **91.85%** | R72 / R72 | 0.3003 | **88.58%** | R45 / R72 | 0.8498 / 0.8504 / 0.8460 | 1.6324 | 6221.5s |