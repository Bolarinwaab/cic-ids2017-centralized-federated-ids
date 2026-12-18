# Centralized and Federated Learning for Network Intrusion Detection under Non-IID Client Distributions

**Author:** Abiodun T. Bolarinwa  
**Status:** Research repository — working manuscript and experiment documentation  
**Dataset:** CIC-IDS2017  
**Task:** Binary intrusion detection (BENIGN vs ATTACK)  
**Federated method:** Sample-count-weighted Federated Averaging (FedAvg)  
**Clients:** Eight simulated, heterogeneous data partitions

## Project website

The public project overview is published with GitHub Pages:

https://bolarinwaab.github.io/cic-ids2017-centralized-federated-ids/

The site summarises the study, headline results, limitations and links to the underlying research materials. The repository remains the authoritative source for the manuscript and experiment records.

## Overview

This repository documents an empirical study of centralized and simulated federated learning for network intrusion detection under heterogeneous (Non-IID) client data distributions. The work examines validation behaviour across ten FedAvg communication rounds, decision-threshold sensitivity, attack-family detection, and variation across the eight constructed client partitions.

The main research question is:

> How does a simulated FedAvg intrusion-detection model behave when client data distributions differ, and what performance limitations become visible when evaluation goes beyond aggregate accuracy?

## Current evidence and headline results

The retained model input contains 69 numerical features. The final held-out test allocation contains 571,370 records.

| Model / operating point | Accuracy | Precision | Attack recall | Specificity | F1 |
|---|---:|---:|---:|---:|---:|
| Centralized V3 (default) | 86.07% | 71.92% | 49.44% | 95.19% | 58.60% |
| FedAvg (logit threshold 0.0) | 72.86% | 35.78% | 45.49% | 79.68% | 40.06% |
| FedAvg (validation-selected threshold +1.0) | 87.15% | 89.96% | 40.02% | 98.89% | 55.40% |

FedAvg validation loss declined from 0.673873 in round 1 to 0.536453 in round 10.

**Interpretation:** the +1.0 threshold gives high precision and specificity but misses a substantial proportion of attacks. The centralized V3 and FedAvg pipelines use different training implementations and optimization configurations; these results do not isolate the causal effect of federation and must not be presented as a perfectly controlled head-to-head comparison.

## Repository contents

- `index.html` — public GitHub Pages project overview.
- `manuscript/WORKING_DRAFT.md` — current methodology and results draft, not yet submission-ready.
- `docs/REPRODUCIBILITY.md` — experiment configuration, data handling and known reproducibility requirements.
- `CITATION.cff` — citation metadata for the repository.

## Important limitations

- The eight clients are simulated partitions, not independent operational organisations.
- Client identity is confounded with attack-family composition.
- The StandardScaler was fitted centrally and reused by the federated clients; preprocessing is not fully decentralized.
- No secure aggregation or differential privacy was implemented or evaluated. Federated learning alone is not a formal privacy guarantee.
- Only ten FedAvg communication rounds were evaluated; full convergence was not established.
- Results are benchmark-specific to the CIC-IDS2017-derived data used in this project.
- The centralized and federated training procedures are not fully matched.
- Feature screening included earlier inspection of the test partition. A later training-only audit confirmed the eight excluded features were constant zero in every client training partition, but the earlier test-informed unsupervised screening must still be disclosed.

## Data and code availability

The CIC-IDS2017 dataset is not redistributed in this repository. Obtain it from its authoritative source and follow its terms and citation requirements. Raw traffic records, credentials, private machine paths, and large model files should not be committed.

The full experiment source code, exact split-generation scripts, configurations, trained checkpoints, and result CSVs still need to be added and audited before this repository can be described as fully reproducible. Do not treat this repository as a complete reproduction package until that work is complete.

## Planned follow-up work

1. Add the exact preprocessing and split-generation scripts and their configuration files.
2. Add the FedAvg training/evaluation code and non-sensitive result tables.
3. Implement a matched centralized PyTorch baseline with the same architecture, loss, optimizer, training budget, data splits, class weights and threshold-selection rule.
4. Run controlled Non-IID severity experiments and multiple random seeds.
5. Validate attack-family counts and the threshold-selection objective against the original experiment outputs.
6. Select a journal and prepare its required submission files.
7. Create a versioned software release and archive the final research package for a DOI after reproducibility checks.

## Manuscript status

The manuscript is a working draft. It must undergo final methodological verification, reference checking, language editing and journal-specific formatting before submission. No journal acceptance or publication is claimed.
