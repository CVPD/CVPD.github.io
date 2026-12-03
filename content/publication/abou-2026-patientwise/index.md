---
title: A Patient-Wise Residual CNN Framework for Multi-Label ECG Classification with
  Explainable Predictions
authors:
- Mohamad Abou Ali
- Sana Yassine
- Wael Mozahem
- Fadi Dornaika
- Ali Cherry
- Lara Hamawy
- Mohamad Hajj-Hassan
- Abdallah Kassem
date: '2026-10-01'
publishDate: '2026-12-03T09:53:15.075649Z'
publication_types:
- paper-conference
publication: '*2026 IEEE International Conference on Intelligent Computing and Next-Generation
  Technologies (ICONET)*'
doi: https://doi.org/10.1109/iconet71383.2026.11794598
abstract: Automated electrocardiogram (ECG) interpretation can benefit from deep learning,
  but reliable evaluation is difficult when multiple diagnostic labels coexist and
  recordings from the same patient are distributed across data partitions. This paper
  presents a focused conference study of a residual one-dimensional convolutional
  neural network for patient-wise multi-label ECG classification on PTB-XL. The model
  operates directly on preprocessed 12-lead signals and combines residual feature
  extraction with cost-sensitive learning to address class imbalance. Three independently
  trained models are averaged at inference, and class-specific decision thresholds
  are optimized on the validation set rather than fixed at 0.5. The resulting system
  achieves a macro F1-score of 0.7406, macro AUROC of 0.9278, MCC of 0.7014, and Hamming
  loss of 0.1111 on an independent patient-disjoint test set. An ablation study shows
  that residual learning provides the largest individual improvement, while weighted
  loss, ensemble prediction, and threshold optimization provide additional gains.
  A compact Grad-CAM analysis further illustrates that the network can highlight diagnostically
  relevant ECG regions. The conference paper deliberately concentrates on the classification
  methodology and its empirical behavior; the broader multi-method explainability
  validation and trustworthiness analysis are reserved for the associated journal
  study.
tags:
- Residual CNN
- Multi-label ECG classification
- Explainable AI
- Grad-CAM
- Cost-sensitive learning
- Class imbalance
- Patient-wise evaluation
- PTB-XL
links:
- name: URL
  url: https://doi.org/10.1109/iconet71383.2026.11794598
---
