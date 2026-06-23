# VLM

Vision-Language Model 논문 목록입니다. image encoder와 language model을 연결하는 방식, image-text alignment, multimodal instruction tuning, visual reasoning 흐름을 이해하는 것이 목표입니다.

## Selection Rationale

- CLIP류 contrastive learning에서 LLaVA류 instruction-following VLM으로 넘어가는 흐름을 담았습니다.
- 2D Vision과 LLM을 연결하는 bridge 논문들입니다.
- image retrieval, captioning, VQA, multimodal chat model을 공부하기 위한 기본 경로입니다.

## Recommended Reading Order

| Order | Paper | Why It Matters |
|---|---|---|
| 1 | Radford et al., 2021, *CLIP* | image-text contrastive pretraining의 핵심 |
| 2 | Li et al., 2022, *BLIP* | vision-language understanding/generation 통합 |
| 3 | Alayrac et al., 2022, *Flamingo* | large multimodal few-shot learning |
| 4 | Li et al., 2023, *BLIP-2* | frozen image encoder와 frozen LLM 연결 |
| 5 | Zhu et al., 2023, *MiniGPT-4* | vision encoder와 LLM alignment |
| 6 | Liu et al., 2023, *LLaVA* | visual instruction tuning 대표 |
| 7 | OpenAI, 2023, *GPT-4V System Card* | multimodal model의 평가와 안전성 관점 |
| 8 | Google, 2023, *Gemini Technical Report* | large-scale native multimodal model |

