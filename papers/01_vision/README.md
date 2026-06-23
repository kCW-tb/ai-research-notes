# 2D Vision

2D 이미지 인식, detection, segmentation, self-supervised learning, Vision Transformer 흐름을 다루는 논문 목록입니다. CNN 기반 feature extractor에서 Transformer 기반 vision model로 넘어가는 큰 변화를 이해하는 것이 목표입니다.

## Selection Rationale

- classification, detection, segmentation의 대표 문제를 모두 포함했습니다.
- ResNet 이후 대부분의 vision backbone이 어떤 방식으로 발전했는지 보기 좋게 구성했습니다.
- ViT, DETR, DINO, MAE는 이후 VLM과 foundation model을 이해하는 데 중요한 연결점입니다.

## Recommended Reading Order

| Order | Paper | Why It Matters |
|---|---|---|
| 1 | Krizhevsky et al., 2012, *AlexNet* | ImageNet 기반 deep vision의 시작 |
| 2 | Simonyan & Zisserman, 2014, *VGG* | 단순하고 깊은 CNN 구조의 기준점 |
| 3 | Szegedy et al., 2014, *GoogLeNet/Inception* | multi-scale convolution 구조 |
| 4 | He et al., 2015, *ResNet* | 현대 vision backbone의 핵심 |
| 5 | Ren et al., 2015, *Faster R-CNN* | two-stage object detection의 대표 |
| 6 | Redmon et al., 2015/2016, *YOLO* | real-time one-stage detection 흐름 |
| 7 | Ronneberger et al., 2015, *U-Net* | segmentation과 medical vision의 기본 구조 |
| 8 | He et al., 2017, *Mask R-CNN* | instance segmentation 대표 |
| 9 | Dosovitskiy et al., 2020, *Vision Transformer* | Transformer를 image patch에 적용 |
| 10 | Carion et al., 2020, *DETR* | detection을 set prediction 문제로 재정의 |
| 11 | Liu et al., 2021, *Swin Transformer* | vision에 맞춘 hierarchical Transformer |
| 12 | Caron et al., 2021, *DINO* | self-supervised visual representation |
| 13 | He et al., 2021, *Masked Autoencoders Are Scalable Vision Learners* | masked image modeling의 대표 |

