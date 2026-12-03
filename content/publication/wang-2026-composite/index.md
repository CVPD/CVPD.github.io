---
title: Composite multi-exit contrastive learning for causal disentangling of deep
  representations
authors:
- Bin Wang
- Fadi Dornaika
- Jinan Charafeddine
date: '2026-08-17'
publishDate: '2026-12-03T09:53:15.021506Z'
publication_types:
- article-journal
projects:
- tosbi-2025
- aim-net-2025
publication: '*Engineering Applications of Artificial Intelligence*'
doi: https://doi.org/10.1016/j.engappai.2026.115967
abstract: 'Supervised contrastive learning has become a key technique in artificial
  intelligence systems for image analysis and classification, offering highly discriminative
  representations from labeled data. However, two critical limitations hinder its
  practical deployment in engineering applications. First, traditional approaches
  such as Supervised Contrastive Learning (SupCon) heavily rely on multi-view data
  augmentation, incurring substantial computational and memory overhead. Second, recent
  single-view alternatives either neglect explicit feature interactions across multiple
  network exits or fail to disentangle class-relevant (common) and class-agnostic
  (style) features through explicit causal constraints. To address these challenges,
  we propose a Composite Multi-Exit Contrastive Learning framework integrated with
  causal disentangling (CD-Con). CD-Con jointly exploits three tightly coupled components:
  (i) a multi-exit architecture for single-view contrastive learning, (ii) a composite
  sub-network that promotes cross-exit feature interaction through concatenation and
  hierarchical fusion, and (iii) a causal disentangling loss that explicitly reduces
  mutual information between common and style features using a contrastive surrogate.
  Extensive experiments on five benchmark datasets—including CIFAR-10, CIFAR-100,
  Tiny-ImageNet, CUB200-2011, and Stanford Dogs—demonstrate that CD-Con consistently
  surpasses state-of-the-art methods, including SupCon, Self-Contrastive Learning
  (SelfCon), and Common-and-Style Supervised Contrastive Learning (CS-SupCon), with
  accuracy gains of up to 3.3% on Stanford Dogs. Component-wise ablations, quantitative
  disentanglement analyses, and training stability evaluations further confirm the
  effectiveness and reliability of the proposed framework. The single-view multi-exit
  design and improved robustness to intra-class variation make CD-Con particularly
  attractive for resource-constrained engineering systems, such as embedded visual
  inspection and intelligent transportation, where both computational efficiency and
  robustness to acquisition variations are essential.'
tags:
- Supervised contrastive learning
- Multi-exit networks
- Causal disentanglement
- Hierarchical feature fusion
- Image classification
links:
- name: URL
  url: https://doi.org/10.1016/j.engappai.2026.115967
---
