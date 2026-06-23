# Foundation Methods

특정 분야 하나에만 속하지 않고, 현대 AI 전반에서 반복적으로 쓰이는 핵심 기법 논문 목록입니다. attention, contrastive learning, masked modeling, diffusion, retrieval, efficient tuning, mixture-of-experts, alignment처럼 여러 모델군을 관통하는 방법론을 따로 정리합니다.

## Selection Rationale

- Vision, LLM, VLM, RL을 공부하다 보면 같은 기법이 다른 형태로 반복해서 등장합니다.
- 이 폴더는 분야별 논문을 읽은 뒤 공통 기법을 다시 묶어서 이해하기 위한 공간입니다.
- 최신 foundation model을 읽을 때 필요한 "도구 상자" 역할을 합니다.

## Recommended Reading Order

| Order | Topic | Paper | Why It Matters |
|---|---|---|---|
| 1 | Attention | Bahdanau et al., 2014, *Neural Machine Translation by Jointly Learning to Align and Translate* | attention의 원형 |
| 2 | Transformer | Vaswani et al., 2017, *Attention Is All You Need* | 현대 AI의 중심 구조 |
| 3 | Contrastive Learning | Chen et al., 2020, *SimCLR* | contrastive representation learning |
| 4 | Vision-Language | Radford et al., 2021, *CLIP* | image-text alignment |
| 5 | Self-supervised Vision | Caron et al., 2021, *DINO* | label 없이 visual feature 학습 |
| 6 | Masked Modeling | He et al., 2021, *MAE* | masked image modeling |
| 7 | Diffusion | Ho et al., 2020, *DDPM* | diffusion generative model의 대표 |
| 8 | Score-based Models | Song et al., 2021, *Score-Based Generative Modeling through SDEs* | score matching 기반 생성 모델 |
| 9 | Latent Diffusion | Rombach et al., 2021/2022, *Latent Diffusion Models* | text-to-image 실용화의 핵심 |
| 10 | Retrieval | Lewis et al., 2020, *Retrieval-Augmented Generation* | external knowledge와 generation 결합 |
| 11 | Efficient Tuning | Hu et al., 2021, *LoRA* | parameter-efficient fine-tuning |
| 12 | Quantized Tuning | Dettmers et al., 2023, *QLoRA* | 저비용 fine-tuning |
| 13 | Mixture of Experts | Fedus et al., 2021, *Switch Transformer* | sparse expert scaling |
| 14 | Alignment | Bai et al., 2022, *Constitutional AI* | RLHF 외 alignment 흐름 |

