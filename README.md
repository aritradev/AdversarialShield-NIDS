# AdversarialShield: A Domain-Constrained Two-Stage Defense for Adversarially Robust and Cross-Dataset Generalizable Network Intrusion Detection

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.11.0%2Bcu130-EE4C2C.svg)](https://pytorch.org/)
[![Venue](https://img.shields.io/badge/Target-IEEE%20Access-00629B.svg)](https://ieeeaccess.ieee.org/)

Official implementation, reproducible notebooks, diagnostic audit tables, and reproducibility manifest for **AdversarialShield**, a leak-free, domain-constrained two-stage defense for flow-based Network Intrusion Detection Systems (NIDS) evaluated across **CIC-IDS-2017** (i.i.d. and strict chronological Thursday–Friday zero-day splits) and zero-shot **CSE-CIC-IDS2018** ($N = 1{,}000{,}000$ flows).

![AdversarialShield Architecture](assets/architecture.png)

---

## Key Contributions & Verified Results

- **Conflict-Aware Hygiene & Exact Float64 Projection ($\Pi_{\mathrm{domain}}$):** Removes 82,704 label-conflicting feature collisions and 546,786 exact duplicates from CIC-IDS-2017 (yielding 2,198,386 clean flows), scales heavy-tailed flow attributes via an invertible `SignedLog1pMinMaxScaler`, selects 25 consensus features (`FS_A`), and enforces protocol mutability masks and post-rounding relational invariants ($\mathrm{min} \le \mathrm{mean} \le \mathrm{max}$, $\mathrm{total} \ge \mathrm{max}$) in `float64` via Straight-Through Estimation (STE).
- **Anti-Confounding 1%-FPR Stage-1 Gate + Hardened Stage-2 Classifiers:** Pairs a 50/50 Benign+Malicious balanced Stage-1 LightGBM adversarial gate (non-circular out-of-sample 1% FPR calibration) with adversarially hardened Stage-2 classifiers (Constrained Madry PGD-10 1D-CNN or Robust LightGBM).
- **Comprehensive Q1 Reviewer Audits:** Includes 5-seed independent retraining ($\mathcal{S} = \{42, 100, 2026, 777, 999\}$, $df = 4$), problem-space packet-sequence realizability simulation ($\mathrm{MTU} \le 1500	ext{ B}$), prevalence-matched 4:1 cross-dataset fairness (AUC/PR-AUC/MCC), zero-day 1-Wasserstein geometry & LightGBM split-drift diagnostics, and feature-selection / epoch saturation audits.

| Benchmark | Primary Defense | 5-Seed Clean Macro-F1 | 5-Seed Transfer-Adaptive F1 | Strong Sparse-$L_0$ (300q) F1 | FPR |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **CIC-IDS-2017 `Test_A`** (i.i.d., $N=329{,}758$) | Full Shield LightGBM | `0.9827 ± 0.0016` | **`0.9827 ± 0.0036`** (`0.08%` Cond. ASR) | `0.9474 ± 0.0145` ($p_{	ext{holm}}=0.0005$) | `1.04%` |
| **CIC-IDS-2017 `Test_A`** (i.i.d., $N=329{,}758$) | Full Shield 1D-CNN | `0.9750 ± 0.0017` | `0.9721 ± 0.0055` (`1.02%` Cond. ASR) | **`0.9659 ± 0.0050`** ($p_{	ext{holm}}=0.0098$) | `1.18%` |
| **CIC-IDS-2017 `Test_B`** (Unseen Thu–Fri, $N=800{,}867$) | Full Shield 1D-CNN | **`0.8365 ± 0.0067`** | **`0.7852 ± 0.0391`** | **`0.8020 ± 0.0190`** | `1.58%` |
| **CSE-CIC-IDS2018** (Zero-Shot, $N=1{,}000{,}000$) | Full Shield 1D-CNN | **`0.6844 ± 0.0347`** (`0.7142` @ $s_0=42$) | **`0.6829 ± 0.0415`** ($p_{	ext{holm}}=0.0047$) | — | `5.84%` |

- **Packet-Sequence Realizability ($arepsilon \le 0.05$, 80q, $N=500$):** `0.00%` Conditional ASR (Full Shield 1D-CNN) and `1.60%` (Full Shield LightGBM).
- **Operational Footprint:** `0.5955 MB` total model memory and `0.00351 ms/flow` batched inference (`284,947 flows/s`; `1.2235 ms/flow` analytical end-to-end estimate including CICFlowMeter extraction and I/O).

---

## Datasets

Both benchmark corpora are publicly available and are **not** redistributed in this repository. Download or mount them directly via Kaggle before running the notebooks:

1. **CIC-IDS-2017 (`MachineLearningCVE`, 8 CSV files):**
   - Kaggle Mirror: [Network Intrusion Dataset (CIC-IDS-2017)](https://www.kaggle.com/datasets/chethuhn/network-intrusion-dataset)
   - Official Source: [UNB Canadian Institute for Cybersecurity (CIC-IDS-2017)](https://www.unb.ca/cic/datasets/ids-2017.html)
2. **CSE-CIC-IDS2018 (10 Parquet captures):**
   - Kaggle Mirror: [CSE-CIC-IDS2018 (Parquet)](https://www.kaggle.com/datasets/dhoogla/csecicids2018)
   - Official Source: [UNB Canadian Institute for Cybersecurity (CSE-CIC-IDS2018)](https://www.unb.ca/cic/datasets/ids-2018.html)

---

## Repository Structure

```text
AdversarialShield-NIDS/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── reproducibility_manifest.json              # Full hardware, seed, dataset & artifact manifest
├── assets/
│   ├── architecture.png                       # End-to-end two-stage defense diagram (Fig. 1)
│   └── Figure_R5_Saturation_Curves.png        # Epoch & data-size convergence curves (Fig. 8)
├── notebooks/
│   ├── 01_main_pipeline_phases0_to_5.ipynb    # Phases 0–5: Hygiene, Scaling, FS_A, Pi_domain, Stage-1/2, Test_A/B & 2018
│   ├── 02_adaptive_sparseL0_xai_overhead.ipynb# Strong Sparse-L0 (300q), Apples-to-Apples Ablations, IG/TreeSHAP XAI, Overhead
│   └── 03_audits_5seed_realizability.ipynb    # 5-Seed Retraining, Packet Realizability, 4:1 Fairness, Drift & Saturation Audits
└── results/
    ├── manifest_all.json                      # Checksum/file inventory of Patch-3 revision outputs
    ├── tables/                                # All 14 verified CSV audit tables (Table_R1 – Table_R5B)
    └── checkpoints/                           # Per-seed JSON evaluation summaries
```

---

## Reproducing the Experiments

All experiments were executed on a **Kaggle Tesla T4 GPU** (`PyTorch 2.11.0+cu130`, deterministic CUDA enabled, fixed global seeds `{42, 100, 2026, 777, 999}`). You can run the notebooks directly on Kaggle (recommended, with datasets pre-mounted under `/kaggle/input/`) or locally:

### Option A: Run Directly on Kaggle (Exact Published Notebooks)
1. **Notebook 1 (Phases 0–5 Main Pipeline):** [aritradev/01-main-pipeline-phases0-to-5](https://www.kaggle.com/code/aritradev/01-main-pipeline-phases0-to-5)
2. **Notebook 2 (Strong Sparse-$L_0$, XAI & Operational Overhead):** [aritradev/02-adaptive-sparsel0-xai-overhead](https://www.kaggle.com/code/aritradev/02-adaptive-sparsel0-xai-overhead)
3. **Notebook 3 (5-Seed Retraining, Packet Realizability & Diagnostic Audits):** [aritradev/03-audits-5seed-realizability](https://www.kaggle.com/code/aritradev/03-audits-5seed-realizability)

### Option B: Local Execution
```bash
git clone https://github.com/<your-username>/AdversarialShield-NIDS.git
cd AdversarialShield-NIDS
pip install -r requirements.txt
```
Place the CIC-IDS-2017 CSVs and CSE-CIC-IDS2018 Parquet files in your configured input directory and execute the three notebooks sequentially (`01` → `02` → `03`).

---

## Citation

If you find this code or our domain-constrained two-stage defense useful in your research, please cite:

```bibtex
@article{tirtha2026adversarialshield,
  author  = {Tirtha, Aritra Dev},
  title   = {AdversarialShield: A Domain-Constrained Two-Stage Defense for Adversarially Robust and Cross-Dataset Generalizable Network Intrusion Detection},
  journal = {IEEE Access},
  year    = {2026},
  note    = {Submitted / Under Review}
}
```

## License

This project is released under the [MIT License](LICENSE).
