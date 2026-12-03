---
title: Enhancing semi-supervised multi-view graph convolutional networks via supervised
  contrastive learning and self-training
authors:
- Huaiyuan Xiao
- Fadi Dornaika
- Jinan Charafeddine
- Jingjun Bi
date: '2026-06-18'
publishDate: '2026-12-03T09:53:15.027256Z'
publication_types:
- article-journal
projects:
- tosbi-2025
- aim-net-2025
publication: '*Knowledge-Based Systems*'
doi: https://doi.org/10.1016/j.knosys.2026.116500
abstract: The advent of graph convolutional network (GCN)-based multi-view learning
  provides a powerful framework for integrating structural information from heterogeneous
  views, enabling effective modeling of complex multi-view data. However, existing
  methods often fail to fully exploit the complementary information across views,
  leading to suboptimal feature representations and limited performance. To address
  this, we propose MV-SupGCN, a semi-supervised GCN model that integrates several
  complementary components with clear motivations and mutual reinforcement. First,
  to better capture discriminative features and improve model generalization, we design
  a joint loss function that combines Cross-Entropy loss with Supervised Contrastive
  loss, encouraging the model to simultaneously minimize intra-class variance and
  maximize inter-class separability in the latent space. Second, recognizing the instability
  and incompleteness of single graph construction methods, we combine both KNN-based
  and semi-supervised graph construction approaches on each view, thereby enhancing
  the robustness of the data structure representation and reducing generalization
  error. Third, to effectively utilize abundant unlabeled data and enhance semantic
  alignment across multiple views, we propose a unified framework that integrates
  contrastive learning in order to enforce consistency among multi-view embeddings
  and capture meaningful inter-view relationships, together with pseudo-labeling,
  which provides additional supervision applied to both the cross-entropy and contrastive
  loss functions to enhance model generalization. Extensive experiments demonstrate
  that MV-SupGCN consistently surpasses state-of-the-art methods across multiple benchmarks,
  validating the effectiveness of our integrated approach. 1
tags:
- Semi-supervised learning
- Supervised contrastive learning
- Self-training
- Pseudo-labeling
- Multi-view graph convolutional networks
- Graph construction
- Joint loss
links:
- name: URL
  url: https://doi.org/10.1016/j.knosys.2026.116500
---
