# Working manuscript — not yet submitted

> **Status:** Working draft for author review. Not a final journal submission. Confirm preprocessing provenance, split-generation code, software versions, threshold-selection code, references and journal requirements before submission.

CENTRALIZED AND FEDERATED LEARNING
        FOR NETWORK INTRUSION DETECTION
Under Non-IID Client Distributions: An Empirical Evaluation of Convergence, Threshold
                    Sensitivity and Attack Detection Performance


                         Research Methodology and Results — Working Draft
              Dataset: CIC-IDS2017 | Binary intrusion detection | Eight simulated clients
              Prepared from the saved experimental artifacts and final evaluation outputs




                                  

                                                              

Document status and evidence policy
This document is a working research draft prepared from the experiment configuration, saved model summaries,
CSV result tables and the final evaluation output supplied for this project. It is not yet a submission-ready
manuscript. Before submission, the author should verify the complete data-preparation protocol, software
versions, exact split-generation procedure, citations and venue-specific formatting against the notebook and
archived configuration files.
No new model training or test-set tuning is reported here. The final test results are transcribed from the saved
evaluation outputs. Where the available evidence does not establish a causal explanation, the text uses cautious
language.



Abstract
This study empirically examines centralized and federated learning approaches for binary network intrusion
detection using the CIC-IDS2017 dataset. The experiments investigate model performance, federated convergence
over communication rounds, decision-threshold sensitivity, attack-family detection and variation across eight
simulated clients with differing class and attack-family distributions. The retained feature set contains 69 numerical
features. A centralized binary baseline (V3) was trained using a regularized scikit-learn stochastic gradient descent
classifier, while the federated experiment used a PyTorch logistic-regression model optimized through sample-
count-weighted Federated Averaging (FedAvg) over ten communication rounds. The final independent test
partitions contained 571,370 records. Centralized V3 achieved 86.07% accuracy, 71.92% precision, 49.44% recall
and an F1-score of 58.60% at its default prediction threshold. FedAvg at a zero logit threshold achieved 72.86%
accuracy and 40.06% F1. At the validation-selected threshold of +1.0, FedAvg achieved 87.15% accuracy, 89.96%
precision, 40.02% recall and 55.40% F1, with ROC-AUC of 0.7915 and average precision of 0.6027. Federated
validation loss declined from 0.6739 in round one to 0.5365 in round ten. Attack-family analysis showed relatively
stronger detection of DoS Hulk, DoS GoldenEye and DDoS, but extremely weak detection of PortScan, Bot, SSH-
Patator and several web attacks. The results demonstrate that the federated model learned useful decision
structure over the observed rounds, while also exposing substantial threshold, attack-family and client-level
performance limitations. Direct attribution of performance differences to federation alone is not possible because
the centralized and federated models use different implementations and optimization configurations. In addition,
the federated experiment uses a centrally fitted scaler and simulated clients; it therefore does not demonstrate a
fully decentralized, privacy-preserving deployment.



1. Introduction and study objectives
Network intrusion detection is a classification task in which traffic observations are assessed to distinguish benign
activity from malicious activity. Centralized learning aggregates training data within one training environment,
whereas federated learning coordinates model updates from multiple clients without requiring the clients' raw
training records to be pooled at a central server. Federated learning can therefore be relevant where data are
distributed across organizations or operational domains, although its practical benefits depend on client
distributions, optimization, communication and privacy controls.
The present experiments use CIC-IDS2017 (Sharafaldin et al., 2018) to examine a centralized binary classifier and a
simulated federated counterpart. The research focuses on empirical performance and operational trade-offs rather
than claiming a production-ready privacy-preserving system.



                                          

                                                             

1.1 Research questions
   How do centralized and federated binary intrusion-detection models perform on the same independent test
    partitions?
   How do validation metrics and loss change over ten FedAvg communication rounds?
   How sensitive are federated detection outcomes to the decision threshold?
   Which attack families are detected reliably or poorly by the federated model?
   How much does test performance vary across the eight simulated clients?
   What methodological and deployment limitations constrain interpretation of the results?



2. Dataset and preprocessing
2.1 Dataset and prediction target
The experiments use CIC-IDS2017 (Sharafaldin et al., 2018). The original multiclass attack labels were converted
into a binary target: BENIGN was encoded as 0, while any non-BENIGN label was encoded as 1 (ATTACK). Attack-
family labels were retained for post-hoc family-level analysis. The binary feature configuration contains 69
numerical features.
The original dataset contains 2,830,743 records. The reported final independent test partitions contain 571,370
records across eight clients: 457,470 BENIGN and 113,900 ATTACK records. The final test partition counts were
audited by client before evaluation.

2.2 Feature preparation and data quality
The experiment retained 69 numerical features. The source client CSVs also contained eight additional columns
that were excluded from model input because they were identified as constant features during the feature-quality
work: Bwd PSH Flags, Bwd URG Flags, Fwd Avg Bytes/Bulk, Fwd Avg Packets/Bulk, Fwd Avg Bulk Rate, Bwd Avg
Bytes/Bulk, Bwd Avg Packets/Bulk and Bwd Avg Bulk Rate. Evaluation explicitly selected the configured 69 features
and the Label field rather than relying on positional column slicing.
The prepared imputed split was used for final test evaluation. The saved audit reports no invalid retained-feature
rows in the final test partitions. The feature scaler used by both V3 and FedAvg was fitted on the V3 training
allocation and then applied to validation and test data. This training-only fitting rule is consistent with
recommended practice for avoiding preprocessing leakage (scikit-learn developers, n.d.).

2.3 Data allocation and simulated clients
The reported V3/FedAvg training allocation used 225,348 records and the validation allocation used 113,153
records, selected from the client training partitions. The stated allocation procedure used a 10% training and 5%
validation sample, with the remaining 85% of those client training partitions unused in this particular model
experiment. The final test partitions were kept separate and comprised 571,370 records.
Eight simulated clients were used. Their assigned traffic distributions were heterogeneous: client_01 included
BENIGN and DDoS; client_02 BENIGN and PortScan; client_03 BENIGN and Bot; client_04 BENIGN only; client_05
BENIGN and Infiltration; client_06 BENIGN and web-attack classes; client_07 BENIGN and FTP-/SSH-Patator; and
client_08 BENIGN, DoS classes and Heartbleed. This construction creates non-identical client data distributions, but
client identity is confounded with attack-family composition. Consequently, client-level differences cannot be
interpreted as a pure causal effect of client drift.




                                         

                                                                 

2.4 Test partition composition
 Client                       Test records                         BENIGN                     ATTACK
 client_01                    45,111                               19,525                     25,586
 client_02                    57,730                               25,809                     31,921
 client_03                    38,466                               38,060                     406
 client_04                    106,816                              106,816                    0
 client_05                    57,538                               57,528                     10
 client_06                    34,281                               33,824                     457
 client_07                    91,562                               87,984                     3,578
 client_08                    139,866                              87,924                     51,942
 Total                        571,370                              457,470                    113,900




3. Experimental models and training
3.1 Centralized baselines
The centralized experiments progressed through multiple versions. V1 is retained as a failed baseline: it predicted
every final test observation as BENIGN, yielding approximately 80.07% accuracy but zero attack recall. This
illustrates why accuracy alone is inadequate for an imbalanced intrusion-detection task.
V2 was a pilot multiclass experiment using square-root inverse class weights capped at 10. Its binary metrics were
derived by aggregating the multiclass confusion matrix and should not be described as an independently trained
binary classifier.
Centralized V3 is the main centralized binary baseline. It used scikit-learn SGDClassifier with log-loss, L2
regularization (alpha=0.0001), constant learning rate (eta0=0.001), averaged weights, three epochs and class
weights derived from the training allocation. The saved V3 scaler was fitted on training data. On the untouched test
partitions, V3 produced TN=435,485, FP=21,985, FN=57,591 and TP=56,309.

3.2 Federated model and FedAvg configuration
The federated model was a PyTorch logistic-regression network consisting of a single linear layer with 69 inputs and
one output logit. Its aggregation approach follows the iterative model-averaging principle introduced by McMahan
et al. (2017). Training used weighted binary cross-entropy with logits, stochastic gradient descent, learning rate
0.001, batch size 512, one local epoch per communication round, eight participating clients per round and ten
communication rounds. Client model parameters were aggregated using sample-count-weighted FedAvg. Training
was performed on CPU.
The same 69-feature configuration, V3 scaler and class-weight values were used for the federated experiment. The
final Round 10 global checkpoint was saved and later reconstructed using the original module structure, with
parameter keys linear.weight and linear.bias. The final evaluation used raw model logits and compared them
against the preselected thresholds.

3.3 Important comparability limitation
Although the centralized and federated experiments used the same data allocation, feature set, scaler and class
weights, they did not use identical model-training implementations. Centralized V3 used scikit-learn SGDClassifier
with L2 regularization and averaged weights, whereas FedAvg used a PyTorch linear model trained with minibatch
SGD and federated aggregation. The experiments therefore provide an empirical comparison of these two
configured pipelines, not a controlled estimate of the isolated causal effect of federation.


                                             

                                                                

4. Evaluation protocol
4.1 Metrics
Evaluation reports accuracy, attack precision, attack recall, specificity, F1-score and balanced accuracy. Because
attack detection is an imbalanced classification problem, precision and recall are interpreted alongside ROC-AUC
rather than relying on accuracy alone (Saito & Rehmsmeier, 2015; Fawcett, 2006). ROC-AUC and average precision
were also calculated for FedAvg from its continuous test logits. Confusion-matrix terms are defined with ATTACK as
the positive class: TP is correctly detected attack traffic, FN is missed attack traffic, FP is benign traffic incorrectly
flagged as attack, and TN is correctly identified benign traffic.

4.2 Validation threshold selection
Threshold analysis was performed on validation data before final test evaluation. For FedAvg, the threshold +1.0
was selected as the validation threshold with the highest F1 among the evaluated candidates. A threshold of -0.5
produced the highest validation balanced accuracy but also an exceptionally high false-positive rate. The final test
set was not used to select or tune the primary threshold. The final test analysis reports the preselected +1.0
threshold alongside -0.5, 0.0 and +0.5 as sensitivity points.

4.3 Final independent test evaluation
The final evaluation processed all eight imputed test partitions in chunks of 10,000 records. The saved Round 10
checkpoint and V3 scaler were loaded, the exact 69-feature order was checked, and the model was evaluated in
inference mode. All 571,370 test records were processed. Four principal output files were saved: threshold metrics,
client-level metrics, attack-family recall and a JSON evaluation summary.



5. Results
5.1 Centralized V3 and FedAvg overall performance
Centralized V3 achieved 86.07% accuracy, 71.92% precision, 49.44% recall, 95.19% specificity, 58.60% F1 and
72.32% balanced accuracy at its default SGDClassifier prediction threshold.
FedAvg at logit threshold 0.0 achieved 72.86% accuracy, 35.78% precision, 45.49% recall, 79.68% specificity, 40.06%
F1 and 62.58% balanced accuracy. At the validation-selected threshold +1.0, FedAvg achieved 87.15% accuracy,
89.96% precision, 40.02% recall, 98.89% specificity, 55.40% F1 and 69.45% balanced accuracy. FedAvg's test ROC-
AUC was 0.7915 and average precision was 0.6027.
                                Centralized V3                    FedAvg                     FedAvg
 Metric
                                (default)                         (threshold 0)              (threshold +1)
 Accuracy                       86.07%                            72.86%                     87.15%
 Precision                      71.92%                            35.78%                     89.96%
 Recall                         49.44%                            45.49%                     40.02%
 Specificity                    95.19%                            79.68%                     98.89%
 F1-score                       58.60%                            40.06%                     55.40%
 Balanced accuracy              72.32%                            62.58%                     69.45%



At the common zero decision threshold for FedAvg versus the centralized model's default prediction threshold,
Centralized V3 outperformed FedAvg on all reported measures. At FedAvg's validation-selected +1.0 threshold,
precision and specificity increased substantially, while recall decreased. This operating point yielded higher
accuracy than Centralized V3 but lower F1 and balanced accuracy. Because the threshold policies differ, the
threshold +1 comparison is not a like-for-like threshold comparison.
                                            

                                                                         

5.2 Confusion matrices
 Model / threshold            TN                             FP                          FN                      TP
 Centralized V3 default       435,485                        21,985                      57,591                  56,309
 FedAvg threshold 0.0         364,490                        92,980                      62,091                  51,809
 FedAvg threshold +1.0        452,384                        5,086                       68,316                  45,584



5.3 FedAvg convergence over ten rounds
FedAvg validation loss declined at every observed communication round, from 0.673873 in round one to 0.536453
in round ten. Over the same period, validation accuracy increased from 0.690083 to 0.736790, F1 increased from
0.343959 to 0.421947, and balanced accuracy increased from 0.585603 to 0.643159. The trajectory showed slower
metric improvement over approximately rounds two through eight, followed by further improvement in rounds
nine and ten.
 Validation measure                   Round 1                              Round 10                        Change
 Loss                                 0.673873                             0.536453                        -0.137420
 Accuracy                             69.01%                               73.68%                          +4.67 pp
 Precision                            29.44%                               37.11%                          +7.67 pp
 Recall                               41.35%                               48.89%                          +7.54 pp
 Specificity                          75.77%                               79.74%                          +3.97 pp
 F1-score                             34.40%                               42.19%                          +7.80 pp
 Balanced accuracy                    58.56%                               64.32%                          +5.76 pp



These observations support the conclusion that the global model improved over the ten rounds observed. They do
not establish that training had fully converged; no rounds beyond ten were evaluated.

5.4 Threshold sensitivity on the final test set
 Threshold                Precision              Recall                    Specificity            F1                   Balanced accuracy
 -0.5                     32.15%                 99.93%                    47.50%                 48.65%               73.71%
 0.0                      35.78%                 45.49%                    79.68%                 40.06%               62.58%
 +0.5                     70.32%                 43.20%                    95.46%                 53.52%               69.33%
 +1.0                     89.96%                 40.02%                    98.89%                 55.40%               69.45%



The lowest threshold (-0.5) detected nearly all attacks but classified many benign records as attacks: 240,173 false
positives. At +1.0, false positives fell to 5,086, but false negatives rose to 68,316. The +1.0 threshold achieved the
highest F1 among the four final-test operating points, while -0.5 achieved the highest test balanced accuracy. These
test observations are descriptive only; the primary threshold remains the one selected on validation data.

5.5 Attack-family detection performance
At the primary threshold +1.0, FedAvg's strongest non-trivial attack-family recall was observed for DoS Hulk
(62.40%), DoS GoldenEye (61.80%) and DDoS (55.70%). DoS Slowhttptest recall was 15.07%, while DoS slowloris
recall was 5.96%. PortScan recall was 0.285%; FTP-Patator was 0.052%; Web Attack - Brute Force was 0.31%; Web
Attack - XSS was 0.76%; and Infiltration was 10.00%. Bot, SSH-Patator and Web Attack - SQL Injection had zero
detected test records.
 Attack family                        Test records                         Detected                        Recall
 DoS Hulk                             47,645                               29,730                          62.40%
 DoS GoldenEye                        2,055                                1,270                           61.80%
 DDoS                                 25,586                               14,252                          55.70%
 DoS Slowhttptest                     1,115                                168                             15.07%
 DoS slowloris                        1,125                                67                              5.96%

                                                     

                                                             
 PortScan                      31,921                          91                         0.285%
 FTP-Patator                   1,940                           1                          0.052%
 Web Attack - Brute Force      321                             1                          0.31%
 Web Attack - XSS              131                             1                          0.76%
 Infiltration                  10                              1                          10.00%
 Web Attack - SQL              5                               0                          0.00%
 Injection
 SSH-Patator                   1,638                           0                          0.00%
 Bot                           406                             0                          0.00%
 Heartbleed                    2                               2                          100.00%



Heartbleed recall was 100%, but this result is based on only two test records and cannot support a claim of robust
Heartbleed detection. Similarly, results for SQL Injection (five records) and Infiltration (ten records) are based on
very small samples.

5.6 Client-level performance
At threshold +1.0, recall varied substantially across clients. Client_01 achieved 55.70% recall and client_08 achieved
60.14%. Client_02 achieved 0.285%, client_03 and client_04 had no detected attacks (client_04 contained no attack
test records), client_05 achieved 10% on ten attack records, client_06 achieved approximately 0.44%, and client_07
achieved approximately 0.028%.
These differences are consistent with uneven performance across the simulated client partitions. They should not
be attributed solely to client-level non-IID effects because the client partitions contain different attack-family
mixtures and some clients have very small or zero attack samples.



6. Discussion
6.1 Centralized and federated performance
The centralized V3 baseline produced stronger results than FedAvg at the common zero-threshold comparison. The
federated model nevertheless improved consistently on validation metrics over the ten observed rounds and
achieved useful ranking performance, as indicated by its test ROC-AUC of 0.7915. The high precision at threshold
+1.0 indicates that the model can operate conservatively with relatively few false alerts, but this comes at the cost
of missing a substantial proportion of attacks.
The comparison must remain qualified because the training algorithms differ. The current design does not isolate
federation as the only experimental variable. A controlled follow-up study would need matched model
architecture, loss, regularization, optimizer, learning-rate schedule, initialization and training budget, with
centralized and federated optimization differing only in data aggregation strategy.

6.2 Thresholds and operational implications
The threshold results illustrate that intrusion detection cannot be evaluated using accuracy alone. A security-
monitoring system may prioritize recall to avoid missed attacks, while an operational security team may also need
to control alert volume. Threshold -0.5 provides very high recall but creates a large false-positive burden. Threshold
+1.0 greatly reduces false positives but misses approximately 60% of attacks. Threshold selection should therefore
be tied to an explicit operational cost function and validated on data representative of deployment conditions.


                                         

                                                                     

6.3 Attack-family and client heterogeneity
The strongest FedAvg results were concentrated in selected DoS and DDoS families. PortScan, Bot, SSH-Patator and
multiple web attacks remained difficult. The weak PortScan result is particularly important because the test
partition contains 31,921 PortScan records, so the poor recall is not explained only by a tiny sample. However, the
experiment does not establish why PortScan is difficult; explanations such as feature overlap, optimization, client
allocation or threshold calibration require separate controlled investigation.



7. Limitations and threats to validity
      Different model implementations: Centralized V3 used scikit-learn SGDClassifier with L2 regularization and
       averaged weights; FedAvg used a PyTorch linear model with minibatch SGD. The observed performance gap
       cannot be attributed exclusively to federated learning.
      Centralized preprocessing: the StandardScaler was fitted centrally on the V3 training allocation and reused by
       federated clients. The pipeline is therefore not fully decentralized end-to-end.
      Simulated clients: the eight clients represent constructed partitions of CIC-IDS2017, not independent real
       organizations or operational network sites.
      Client composition confounding: client identity is associated with attack-family composition. Client-level metric
       differences do not isolate pure statistical heterogeneity or causal client drift.
      Uneven and small attack samples: some client partitions contain very few attack records, while client_04 has
       none. Some family-level recall estimates are unstable because their test sample counts are very small.
      Limited communication rounds: only ten FedAvg rounds were evaluated. Improvement was observed, but full
       convergence was not established.
      Privacy mechanisms not evaluated: differential privacy and secure aggregation were not implemented or
       measured. Federated training alone does not prove privacy protection.
      Threshold operating point: the selected +1.0 threshold favors precision and specificity over recall. Operational
       conclusions depend on the cost of false negatives and false positives.
      Dataset scope: results are based on CIC-IDS2017 and should not be assumed to generalize to other datasets,
       contemporary traffic, encrypted traffic or live production networks.



8. Reproducibility and artifact record
The experiment artifacts are stored under C:\CyberSecurityResearch\experimental. The final FedAvg checkpoint,
per-round checkpoints, configuration, round metrics, client metrics, score-distribution files, convergence figures
and final test outputs were inventoried. The consolidated research outputs were saved under C:
\CyberSecurityResearch\experimental\research_documentation.
    Artifact                                                           Purpose
    fedavg_experiment_config.json                                      Federated experiment configuration
    fedavg_round_metrics.csv                                           Validation metrics across ten communication rounds
    fedavg_global_round_01.pt … round_10.pt                            Saved global checkpoints by round
    fedavg_final_global_model.pt                                       Final Round 10 global model
    fedavg_final_test_threshold_metrics.csv                            Final test metrics at four thresholds
    fedavg_final_test_client_metrics.csv                               Client-level final test metrics
    fedavg_final_test_attack_family_recall.csv                         Attack-family recall at threshold +1.0
    fedavg_final_test_summary.json                                     Final test summary, ROC-AUC and average precision
    centralized_vs_fedavg_final_test.csv                               Consolidated final test comparison
    master_research_results.json                                       Master summary of consolidated results




                                                 

                                                             

9. Conclusion
This empirical study compared a centralized binary intrusion-detection baseline with a simulated FedAvg pipeline
on CIC-IDS2017. The centralized V3 model achieved stronger performance than FedAvg at the common zero-
threshold comparison. FedAvg showed consistent validation improvement across ten communication rounds and
achieved a test ROC-AUC of 0.7915. At the validation-selected threshold +1.0, FedAvg reached 89.96% precision
and 98.89% specificity, but recall was 40.02%, demonstrating a substantial missed-attack trade-off.
Attack-family results showed stronger detection of DoS Hulk, DoS GoldenEye and DDoS than of PortScan, Bot, SSH-
Patator and several web attacks. Client-level results also varied widely, although the constructed client distributions
confound client identity with attack-family composition. Overall, the results support the feasibility of learning a
useful global model through the tested FedAvg configuration, but they do not demonstrate parity with the
centralized baseline, full convergence, end-to-end decentralized preprocessing or formal privacy protection.
Future work should conduct a matched centralized-versus-federated comparison, test more communication
rounds, investigate class- and client-aware optimization, evaluate threshold policies against explicit operational
costs, test on additional datasets and assess secure aggregation and differential privacy where privacy guarantees
are required.



10. Items to verify before manuscript submission
   Confirm exact CIC-IDS2017 source release, original file list and any data licensing/citation requirements.
   Confirm the exact feature-selection and imputation procedure, including the training-only fitting rules and
    treatment of missing/infinite values.
   Confirm and document the precise split-generation and client-assignment algorithm, random seeds and
    hash/manifests.
   Check the exact Centralized V1 and V2 model configurations and ensure V2 is described as a pilot rather than
    an independently trained binary baseline.
   Confirm FedAvg local optimizer details, initialization procedure, aggregation implementation and whether all
    clients participated in every round.
   Add citations for CIC-IDS2017, FedAvg, intrusion-detection evaluation and any methodological choices.
   Decide whether to include V1/V2 in the main results or present them as development-stage baselines in an
    appendix.
   Select a target journal or conference and apply its required structure, reference style, word limits and figure
    specifications.


                                              END OF WORKING DRAFT




                                         

                                                              

11. Literature review and theoretical framing
11.1 CIC-IDS2017 as an intrusion-detection benchmark
Sharafaldin et al. (2018) introduced CIC-IDS2017 as a labelled network-traffic dataset intended to support intrusion-
detection research. Its use in this study provides a documented benchmark containing benign traffic and multiple
attack categories, allowing both binary detection and post-hoc attack-family analysis. The dataset should not,
however, be treated as a flawless representation of contemporary operational traffic.
Subsequent work by Rosay et al. (2021) proposed LYCOS-IDS2017 as a corrected alternative and discussed
problems in the original CIC-IDS2017 flow-feature generation pipeline. This is relevant to the interpretation of the
present results: the experiments reported here use the CIC-IDS2017-derived files described in the project's data-
preparation records, not the LYCOS-IDS2017 corrected dataset. Accordingly, the findings should be understood as
benchmark-specific empirical results. The manuscript should disclose the exact source files, preprocessing and
feature construction used, and should avoid implying that the benchmark is error-free.

11.2 Federated learning and FedAvg
Federated learning coordinates model training across multiple clients while keeping their raw training records at
the client side. McMahan et al. (2017) introduced Federated Averaging (FedAvg), in which clients perform local
optimization and a server aggregates their model parameters, commonly using client data volume as the
aggregation weight. The present experiment adopts sample-count-weighted aggregation across eight simulated
clients, with all clients participating in each of ten communication rounds.
Federated learning is not itself a formal privacy guarantee. Kairouz et al. (2021) describe privacy, robustness,
statistical heterogeneity and communication as important open challenges in the field. Since this experiment does
not implement differential privacy or secure aggregation, it evaluates federated optimization behaviour rather than
providing a demonstrated privacy guarantee.

11.3 Non-IID client distributions and statistical heterogeneity
In federated settings, client data may differ in class proportions, feature distributions or the relationship between
features and labels. Zhu et al. (2021) survey the effects of non-IID data on federated learning and describe how
statistical heterogeneity can complicate collaborative optimization. In this study, the eight simulated clients have
deliberately different attack-family compositions, including benign-only client_04 and clients dominated by
particular attack groups.
This design creates heterogeneous client partitions, but client identity is confounded with attack-family
composition. Therefore, the observed variation in client-level performance is evidence of performance
heterogeneity across these constructed partitions; it is not an isolated causal estimate of non-IID effects or a clean
measurement of client drift. This distinction is retained throughout the interpretation.

11.4 Evaluation under class imbalance and threshold-dependent decisions
Intrusion-detection datasets commonly contain unequal numbers of benign and attack observations, and a high
overall accuracy can conceal poor detection of the minority attack class. Saito and Rehmsmeier (2015) show why
precision-recall analysis can be more informative than ROC analysis when evaluating imbalanced binary
classification. Fawcett (2006) provides a broader treatment of ROC analysis and the interpretation of classifier
operating characteristics. Consistent with this literature, the present study reports precision, recall, specificity, F1,
balanced accuracy, ROC-AUC and average precision, and examines multiple decision thresholds.
A decision threshold is an operating choice rather than an intrinsic property of a classifier. A lower threshold can
increase attack recall while producing more false alerts; a higher threshold can improve precision and specificity
                                          

                                                              

while missing more attacks. The validation-selected FedAvg threshold of +1.0 is therefore reported as the primary
operating point, while the zero-threshold result is retained for the common default-threshold comparison with
Centralized V3. Test-set threshold results are descriptive sensitivity analyses and are not used to retune the model.

11.5 Preprocessing discipline and data leakage
Preprocessing transformations must be learned from training data and then applied unchanged to validation and
test data. The scikit-learn documentation identifies fitting transformations using test data as a source of data
leakage and recommends fitting on the training subset only (scikit-learn developers, n.d.). The saved experiment
records state that the StandardScaler was fitted on the V3 training allocation and reused for validation and test
processing. In the federated experiment, those centrally estimated scaling statistics were also supplied to clients;
this avoids test-set fitting but means preprocessing was not fully decentralized.
The exact fitting provenance of every upstream imputation and feature-selection operation should be checked
against the preprocessing notebook before submission. The manuscript should not make a blanket claim that all
preprocessing was training-only unless the saved pipeline confirms this for each transformation.



12. Research gap and contribution statement
Prior work establishes the CIC-IDS2017 benchmark, the FedAvg optimization framework, the challenges posed by
non-IID client data, and the need for evaluation metrics suited to imbalanced classification. These strands motivate
a more operationally detailed comparison than a single aggregate accuracy score or one selected threshold can
provide.
This study contributes an empirical, benchmark-specific examination that brings together (i) centralized and
simulated eight-client FedAvg binary intrusion detection on a common held-out test allocation; (ii) validation
performance trajectories across ten communication rounds; (iii) validation-based threshold selection and test-set
operating-point sensitivity; and (iv) attack-family and client-partition analyses. The results expose where the tested
federated model performs comparatively well and where it fails, particularly for PortScan, Bot, SSH-Patator and
several web-attack categories.
The contribution is not a claim that federated learning is inherently inferior to centralized learning, nor that non-IID
data alone caused the observed performance differences. The centralized and federated pipelines use different
optimization implementations and regularization, and client identity is confounded with attack composition. The
defensible contribution is a transparent empirical characterization of these specific configurations, their
convergence behaviour, their threshold trade-offs and their uneven attack-family performance, together with
explicit limitations that inform better-controlled follow-up experiments.



13. References
Fawcett, T. (2006). An introduction to ROC analysis. Pattern Recognition Letters, 27(8), 861–874.
   https://doi.org/10.1016/j.patrec.2005.10.010

Kairouz, P., McMahan, H. B., Avent, B., Bellet, A., Bennis, M., Bhagoji, A. N., Bonawitz, K., Charles, Z., Cormode, G.,
    Cummings, R., D'Oliveira, R. G. L., Eichner, H., El Rouayheb, S., Evans, D., Gardner, J., Garrett, Z., Gascón, A.,
    Ghazi, B., Gibbons, P. B., ... Zhao, S. (2021). Advances and open problems in federated learning. Foundations
    and Trends in Machine Learning, 14(1–2), 1–210. https://doi.org/10.1561/2200000083




                                          

                                                             

McMahan, B., Moore, E., Ramage, D., Hampson, S., & Agüera y Arcas, B. (2017). Communication-efficient learning
   of deep networks from decentralized data. Proceedings of the 20th International Conference on Artificial
   Intelligence and Statistics, 54, 1273–1282. https://proceedings.mlr.press/v54/mcmahan17a.html

Rosay, A., Carlier, F., Cheval, E., & Leroux, P. (2021). From CIC-IDS2017 to LYCOS-IDS2017: A corrected dataset for
    better performance. Proceedings of the IEEE/WIC/ACM International Conference on Web Intelligence and
    Intelligent Agent Technology, 570–575. https://doi.org/10.1145/3486622.3493973

Saito, T., & Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when
    evaluating binary classifiers on imbalanced datasets. PLOS ONE, 10(3), e0118432.
    https://doi.org/10.1371/journal.pone.0118432

scikit-learn developers. (n.d.). Common pitfalls and recommended practices: Data leakage. scikit-learn
     documentation. https://scikit-learn.org/stable/common_pitfalls.html

Sharafaldin, I., Habibi Lashkari, A., & Ghorbani, A. A. (2018). Toward generating a new intrusion detection dataset
    and intrusion traffic characterization. Proceedings of the 4th International Conference on Information Systems
    Security and Privacy, 108–116. https://doi.org/10.5220/0006639801080116

Zhu, H., Xu, J., Liu, S., & Jin, Y. (2021). Federated learning on non-IID data: A survey. Neurocomputing, 465, 371–
    390. https://doi.org/10.1016/j.neucom.2021.07.098



14. Literature integration status and final checks
The references above were checked against publisher, proceedings or official documentation records at the time of
preparation. The Kairouz et al. entry uses APA 7's long-author-list convention (first 19 authors, ellipsis, and final
author). Before submission, verify the exact CIC-IDS2017 release and preprocessing provenance, check every in-text
citation against the final reference list, and apply the target venue's citation and formatting rules.
The manuscript remains a working draft. No additional model training or test-set tuning was performed as part of
this literature integration.
