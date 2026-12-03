---
title: Multi-View Contrastive Graph Convolutional Networks with Adaptive Fusion for
  Semi-Supervised Classification
authors:
- Huaiyuan Xiao
- Fadi Dornaika
- Jingjun Bi
- Denis Hamad
- Vinh Truong Hoang
date: '2027-03-01'
publishDate: '2026-12-03T09:53:15.059853Z'
publication_types:
- article-journal
publication: '*Pattern Recognition*'
doi: https://doi.org/10.1016/j.patcog.2026.115211
abstract: As real-world data grows increasingly complex and heterogeneous, integrating Graph Convolutional Networks (GCNs) into multi-view learning frameworks has become an effective strategy for improving representation quality and model performance. However, ensuring consistency and complementarity across views remains a major challenge that limits the full potential of GCN-based multi-view learning. To address this, we propose the Multi-View Contrastive Graph Convolutional Network with Adaptive Fusion (MVC-GAF), a unified framework that enhances structural understanding and feature integration. First, two complementary graph construction mechanisms — K-Nearest Neighbors (KNN) and a semi-supervised graph approach — capture diverse structural relationships within each view. Second, an adaptive weighted multi-view fusion strategy dynamically assigns weights to multiple views by leveraging graph Laplacian characteristics and feature smoothness, thereby promoting cross-view complementarity. Third, a shared GCN layer generates node embeddings from the fused graph, effectively aggregating latent information from all views. Finally, dynamic pseudo labels guide the Cross-Entropy and Contrastive losses to improve intra-class compactness and inter-class separability. By concatenating multi-view embeddings and integrating both topological and feature-based cues, MVC-GAF produces richer node representations, mitigates overfitting, and stabilizes learning through classifier diversity. Extensive experiments on semi-supervised graph classification tasks demonstrate that MVC-GAF consistently outperforms state-of-the-art baselines, validating the effectiveness of adaptive fusion and contrastive learning in multi-view graph modeling.
tags:
- Multi-view learning
- Graph convolutional networks
- Contrastive learning
- Adaptive fusion
- Pseudo-labeling
- Semi-supervised classification
links:
- name: URL
  url: https://doi.org/10.1016/j.patcog.2026.115211
---
