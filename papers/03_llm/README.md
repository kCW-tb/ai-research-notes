# LLM

Language model의 발전 과정을 다루는 논문 목록입니다. word embedding, seq2seq, attention, Transformer, pretraining, scaling law, instruction tuning, efficient fine-tuning으로 이어지는 흐름을 이해하는 것이 목표입니다.

## Selection Rationale

- LLM의 핵심 구조인 Transformer가 나오기 전후의 맥락을 함께 볼 수 있게 구성했습니다.
- pretraining objective, scaling, alignment, fine-tuning 기법을 나누어 학습할 수 있습니다.
- 이후 VLM, agent, RLHF를 공부하기 위한 공통 기반입니다.

## Recommended Reading Order

| Order | Paper | Why It Matters |
|---|---|---|
| 1 | Mikolov et al., 2013, *word2vec* | word embedding의 대표적 시작점 |
| 2 | Sutskever et al., 2014, *Sequence to Sequence Learning with Neural Networks* | encoder-decoder sequence modeling |
| 3 | Bahdanau et al., 2014, *Neural Machine Translation by Jointly Learning to Align and Translate* | attention mechanism의 시작 |
| 4 | Vaswani et al., 2017, *Attention Is All You Need* | Transformer 원전 |
| 5 | Peters et al., 2018, *ELMo* | contextual embedding |
| 6 | Devlin et al., 2018, *BERT* | bidirectional masked language modeling |
| 7 | Radford et al., 2019, *GPT-2* | autoregressive language model scaling |
| 8 | Raffel et al., 2019/2020, *T5* | text-to-text framework |
| 9 | Brown et al., 2020, *GPT-3* | large-scale LM과 in-context learning |
| 10 | Kaplan et al., 2020, *Scaling Laws for Neural Language Models* | model/data/compute scaling 관계 |
| 11 | Ouyang et al., 2022, *InstructGPT* | instruction tuning과 RLHF |
| 12 | Hoffmann et al., 2022, *Chinchilla* | compute-optimal scaling |
| 13 | Touvron et al., 2023, *LLaMA* | open-weight LLM 흐름의 기준점 |
| 14 | Hu et al., 2021, *LoRA* | parameter-efficient fine-tuning |
| 15 | Dettmers et al., 2023, *QLoRA* | quantized low-cost fine-tuning |

