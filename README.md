# MARS: Multi-scale Auxiliary Reconstruction and Self-distillation for Multi-Object Tracking

### Feilong Bi

### Nanjing University of Information Science and Technology 

This repository is the official implementation of MARS: Multi-scale Auxiliary Reconstruction and Self-distillation for Multi-Object Tracking.

## 🔔 News

- [ ] **Incoming:** We will release our code soon. Stay tuned.
- [ ] **[Date TBD]:** Our paper is under review.

---

## Abstract

Transformer-based multi-object tracking methods have achieved significant progress through end-to-end temporal modeling, but the ID decoders of existing approaches still face insufficient representation capability when handling long-term occlusions, appearance similarities, and complex motion patterns. We identify that this limitation primarily stems from sparse supervision signals in intermediate decoder layers and over-reliance on single temporal scales. To address this, we propose MARS (Multi-scale Auxiliary Reconstruction and Self-distillation), a joint optimization framework that operates only during training with zero inference overhead.

Specifically, we design a self-supervised multimodal reconstruction mechanism that constructs dual-path supervision signals for occluded targets: the geometric reconstruction path recovers bounding boxes from ID embeddings to enhance spatial perception, while the semantic reconstruction path recovers high-dimensional appearance features to maintain identity integrity. Meanwhile, we propose a multi-scale hierarchical self-distillation framework that uses the final decoder layer as a teacher to guide shallow layers through dual-modality knowledge transfer in both prediction and feature spaces, enforcing consistency constraints across multi-granularity temporal resolutions.

Extensive experiments on public benchmarks such as DanceTrack demonstrate that MARS achieves significant improvements in key metrics including HOTA, AssA, and IDF1, effectively enhancing tracking robustness and accuracy while maintaining real-time inference speed.

---

## Acknowledgment

This work is built upon [MOTIP](https://github.com/MCG-NJU/MOTIP). We sincerely thank the authors for their excellent work and open-source contribution.

```bibtex
@article{gao2024motip,
  title={MOTIP: A Unified Framework for Multi-Object Tracking via In-context Prediction},
  author={Gao, Ruopeng and Huang, Jiacheng and others},
  journal={arXiv preprint},
  year={2024}
}
```
