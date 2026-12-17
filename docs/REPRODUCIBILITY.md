# Reproducibility and experiment record

## Dataset and task

- Dataset: CIC-IDS2017-derived network-flow records.
- Original dataset size reported in the project: 2,830,743 records and 78 columns.
- Prediction target: BENIGN = 0; all non-BENIGN labels = 1 (ATTACK).
- Retained numerical input features: 69.
- Eight excluded constant-zero features: Bwd PSH Flags, Bwd URG Flags, Fwd Avg Bytes/Bulk, Fwd Avg Packets/Bulk, Fwd Avg Bulk Rate, Bwd Avg Bytes/Bulk, Bwd Avg Packets/Bulk, Bwd Avg Bulk Rate.
- Final independent test allocation: 571,370 records (457,470 BENIGN; 113,900 ATTACK).
- Feature-group split reported in the project audit: 2,017,794 training groups and 503,870 test groups, after grouping identical feature vectors before splitting; 698 feature-level label conflicts were retained.
- Two retained numeric fields required median imputation; the exact preprocessing notebook and artifact provenance must be added to this repository.

## Client construction

Eight simulated clients were used. Their attack-family composition differed:

- client_01: BENIGN and DDoS
- client_02: BENIGN and PortScan
- client_03: BENIGN and Bot
- client_04: BENIGN only
- client_05: BENIGN and Infiltration
- client_06: BENIGN and web-attack classes
- client_07: BENIGN and FTP-/SSH-Patator
- client_08: BENIGN, DoS classes and Heartbleed

Client identity is therefore confounded with attack-family composition. Client-level differences cannot be interpreted as a pure causal effect of client drift.

## Centralized V3

- Implementation: scikit-learn SGDClassifier with log-loss.
- L2 alpha: 0.0001.
- Constant learning rate eta0: 0.001.
- Averaged weights enabled.
- Epochs: 3.
- Training allocation: 225,348 records.
- Validation allocation: 113,153 records.
- Test allocation: 571,370 records.
- Confusion matrix (TN, FP, FN, TP): 435,485; 21,985; 57,591; 56,309.
- Metrics: accuracy 86.07%; precision 71.92%; recall 49.44%; specificity 95.19%; F1 58.60%; balanced accuracy 72.32%.

## FedAvg

- Framework: PyTorch.
- Model: linear layer with 69 inputs and one output logit.
- Clients: 8; all participated in each round.
- Communication rounds: 10.
- Local epochs per round: 1.
- Batch size: 512.
- Optimizer: SGD, learning rate 0.001.
- Loss: weighted binary cross-entropy with logits.
- Aggregation: sample-count-weighted FedAvg.
- Random seed: 42.
- Device: CPU.
- Feature scaler and class weights: reused from the centralized V3 training setup.
- Validation loss: 0.673873 (round 1) to 0.536453 (round 10).

## FedAvg evaluation

At logit threshold 0.0:
- Accuracy 72.86%; precision 35.78%; recall 45.49%; specificity 79.68%; F1 40.06%; balanced accuracy 62.58%.
- Confusion matrix (TN, FP, FN, TP): 364,490; 92,980; 62,091; 51,809.

At validation-selected logit threshold +1.0:
- Accuracy 87.15%; precision 89.96%; recall 40.02%; specificity 98.89%; F1 55.40%; balanced accuracy 69.45%.
- ROC-AUC 0.7915; average precision 0.6027.
- Confusion matrix (TN, FP, FN, TP): 452,384; 5,086; 68,316; 45,584.
- The working draft states +1.0 was selected by highest validation F1 among evaluated candidates. Verify this against the original threshold-selection script before publication.

## Software environment reported

- Python 3.13.17
- NumPy 2.5.4
- pandas 3.1.0
- scikit-learn 1.9.1
- PyTorch 2.15.0+cpu

These versions should be checked against environment files and execution logs before a formal reproducibility claim.

## Known threats to validity

1. Centralized V3 and FedAvg use different training implementations and optimization details.
2. StandardScaler statistics were fitted centrally and reused in federated training.
3. The eight clients are simulated data partitions, not independent organisations.
4. Client identity is confounded with attack-family composition.
5. Some attack-family/client test samples are small; family-level percentages can be unstable.
6. Only ten FedAvg rounds were evaluated.
7. No secure aggregation or differential privacy was implemented.
8. The dataset and split are benchmark-specific; live and temporal generalisation were not tested.
9. Feature screening included earlier test-partition inspection. The eight excluded features were later confirmed constant-zero in all client training partitions, but the test-informed screening step must be transparently reported.

## Artifacts still required for a reproducible release

- Preprocessing and split-generation source code.
- Exact ordered 69-feature list.
- Full FedAvg training and aggregation source.
- Exact centralized V3 training source and configuration.
- Threshold-selection script and validation candidate table.
- Non-sensitive client allocation manifests and hashes.
- Per-round validation metrics and attack-family/client result CSVs.
- Dependency lock file or complete environment export.
- Instructions to download and prepare CIC-IDS2017 without redistributing the dataset.

Do not upload private paths, raw dataset files, secrets, or checkpoints until their contents and licensing implications have been checked.
