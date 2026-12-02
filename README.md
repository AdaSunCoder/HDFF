
# HDFF: A Heterogeneous Decision Fusion Framework for Teacher Promotion Prediction

This repository accompanies the paper **A Heterogeneous Decision Fusion Framework via Domain-Adaptive Transformer for Teacher Promotion Prediction**.

**Authors:** Zhengjun Jing, Mingyi Sun, Jian Yu, Yujian Feng, and Weizhi Meng.

## Overview

HDFF addresses teacher promotion prediction across heterogeneous university domains. It consists of two main components:

- **Hierarchical Representation Learning Module (HRLM):** learns shared promotion patterns and domain-specific characteristics through value-level adaptation, feature-level calibration, and logit-level adjustment.
- **Complementary Decision Fusion Module (CDFM):** combines predictions from HRLM and CatBoost through validation-based probability-level fusion.

The framework is evaluated under known-domain and leave-one-domain-out (LODO) settings.

## Cross-Domain Teacher Promotion Dataset (CTPD)

CTPD contains academic promotion application records from universities of the same institutional category and geographical region. Each university is treated as a distinct domain. The records cover teaching performance, research achievements, professional experience, and institutional evaluation indicators.

| Domain | Record period | Samples | Promoted | Non-promoted |
| :--- | :--- | ---: | ---: | ---: |
| A | 2019–2025 | 350 | 269 | 81 |
| B | 2022–2025 | 228 | 188 | 40 |
| C | 2023–2025 | 275 | 167 | 108 |
| **CTPD (A–C)** | **2019–2025** | **853** | **624** | **229** |
| D (additional LODO domain) | 2024–2025 | 161 | 147 | 14 |
| **Extended dataset (A–D)** | **2019–2025** | **1,014** | **771** | **243** |

The known-domain experiments use a unified space of 35 predefined promotion-related features, obtained through domain-specific Spearman correlation analysis on the complete labeled records of each domain and subsequent feature union before data partitioning. Institutional identity is included as an additional categorical attribute (`school_id`).

Each sample represents a promotion application rather than a unique teacher. Duplicate applications from the same teacher within the same year are removed, while applications submitted in different years are retained separately. Teachers' names are removed, and universities are represented by alphabetical domain identifiers.

## Evaluation Protocol

### Known-Domain Evaluation

Samples from Domains A, B, and C are pooled and stratified by promotion outcome at the record level into training and test sets at a ratio of 8:2, with 20% of the training partition reserved for validation. All compared methods use identical feature sets and data partitions.

Given the feature selection on the complete labeled dataset before data partitioning and teacher overlap across splits, the reported results should be interpreted within the adopted known-domain evaluation protocol.

### Unseen-Domain Evaluation

The LODO evaluation involves four university domains. In each setting, three domains are used for training and validation, while the remaining domain is held out for testing.

The four evaluation settings are:

- B + C + D → A
- A + C + D → B
- A + B + D → C
- A + B + C → D

Feature selection, feature union, and preprocessing are performed using source-domain training data only. No target-domain labels are used for feature selection, model training, or parameter selection within each LODO setting.

Two extended prediction strategies, HDFF-Shared and HDFF-Transfer, are introduced to accommodate unseen university domains without requiring newly trained domain-specific parameters for the target university.

The LODO evaluation characterizes cross-domain transfer during method development rather than independent external validation.

## Dataset Access

### Public Test Subset

The authorized CTPD test subset is publicly available in the [`dataset/test`](./dataset/test) directory of this repository.

The complete CTPD dataset is not publicly distributed due to institutional data-sharing restrictions and personnel data privacy requirements.

### Restricted Access to the Full Dataset

Researchers interested in accessing the full CTPD dataset for scientific research may submit an access request:

1. Download the [CTPD Dataset Release Agreement](./CTPD_Release_Agreement.docx).
2. Complete the agreement with your institutional information and research purpose, and sign it. Students must also obtain their supervisor's signature.
3. Submit the signed agreement to the corresponding author, Jian Yu, at **yujian_928@163.com**.
4. Requests will be reviewed, and access may be granted subject to institutional authorization, applicable ethical requirements, and data privacy considerations.

Signing the agreement does not guarantee access. The scope of any approved release will be determined according to the relevant institutional permissions.

## Data Use and Privacy

Access to the restricted dataset is governed by the [CTPD Dataset Release Agreement](./CTPD_Release_Agreement.docx).

The dataset is intended for scientific research only. Unauthorized redistribution, commercial use, attempts to re-identify individuals or institutions, and use in actual personnel evaluation or promotion decisions are prohibited under the agreement. Researchers must protect the restricted data and comply with applicable ethical and data protection requirements.

Institutional authorization was obtained for research use and partial test data release. No formal ethical approval or exemption was obtained for the original study. Applicants are responsible for obtaining any approvals required for their own research.

## Code Availability

The full implementation code of HDFF will be released upon publication of the paper.

The reported experiments were conducted in the following environment:

| Item | Configuration |
| :--- | :--- |
| Operating system | Windows 10 |
| CPU | AMD Ryzen 7 5800U |
| Python | 3.10.19 |
| PyTorch | 2.10.0 (CPU) |
| scikit-learn | 1.7.2 |
| CatBoost | 1.2.10 |
| Random seeds | 42–51 |
| Repeated runs | 10 |

## Citation

If you use CTPD or HDFF in your research, please cite the following manuscript:

Zhengjun Jing, Mingyi Sun, Jian Yu, Yujian Feng, and Weizhi Meng. *A Heterogeneous Decision Fusion Framework via Domain-Adaptive Transformer for Teacher Promotion Prediction.*

```bibtex
@unpublished{jing_hdff,
  title = {A Heterogeneous Decision Fusion Framework via Domain-Adaptive Transformer for Teacher Promotion Prediction},
  author = {Jing, Zhengjun and Sun, Mingyi and Yu, Jian and Feng, Yujian and Meng, Weizhi},
  note = {Manuscript},
  url = {https://github.com/AdaSunCoder/HDFF}
}
```

The citation will be updated with the official publication information when available.

## Contact

For questions about HDFF, CTPD, or dataset access, please contact the corresponding author:

**Jian Yu**  
School of Computer Engineering, Jiangsu University of Technology, Changzhou, China  
Email: [yujian_928@163.com](mailto:yujian_928@163.com)
