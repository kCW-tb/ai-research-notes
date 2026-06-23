# AI Paper Study Workflow

AI 기초부터 Vision, 3D Vision, LLM, VLM, RL까지 논문 중심으로 공부하고 GitHub에 정리하기 위한 개인 연구 노트 저장소입니다.

> Note: `RF_learning`은 여기서는 `RL(Reinforcement Learning, 강화학습)`로 해석했습니다. 만약 `Radiance Fields`를 의미한 것이라면 3D Vision의 NeRF 트랙을 더 깊게 확장하면 됩니다.

## 0. 목표

- 논문을 단순히 읽는 것이 아니라, 아이디어, 수식, 구현, 실험을 연결해서 이해한다.
- 각 분야의 대표 논문을 시간순/개념순으로 따라가며 "왜 이 방법이 나왔는가"를 기록한다.
- GitHub에 재사용 가능한 형태로 논문 요약, 코드 실험, 그림, 개념 노트를 축적한다.

## 1. 추천 저장소 구조

```text
ai-paper-study/
├─ README.md
├─ papers/
│  ├─ 00_foundation/
│  ├─ 01_vision/
│  ├─ 02_3d_vision/
│  ├─ 03_llm/
│  ├─ 04_vlm/
│  └─ 05_rl/
├─ notes/
│  ├─ math/
│  ├─ pytorch/
│  └─ experiments/
├─ implementations/
│  ├─ from_scratch/
│  └─ paper_reproduction/
├─ assets/
│  ├─ figures/
│  └─ diagrams/
└─ templates/
   └─ paper_note_template.md
```

## 2. Git 설치 및 환경 설정

현재 이 PC에서는 `git` 명령이 인식되지 않았습니다. Windows 기준으로 아래 순서로 설치합니다.

### 2.1 Git 다운로드

1. 공식 Git for Windows 다운로드 페이지 접속: <https://git-scm.com/install/windows>
2. `Git for Windows/x64 Setup` 설치 파일 다운로드
   - 2026-06-23 확인 기준 최신 버전: `2.54.0`
   - 공식 페이지 기준 릴리스일: `2026-04-20`
3. 설치 중 대부분 기본값 유지
4. 중요한 선택지만 권장값:
   - Default editor: VS Code 또는 본인이 쓰는 에디터
   - PATH environment: `Git from the command line and also from 3rd-party software`
   - HTTPS transport: `Use the OpenSSL library`
   - Line endings: `Checkout Windows-style, commit Unix-style line endings`
   - Terminal emulator: `Use MinTTY`

설치 후 PowerShell을 새로 열고 확인합니다.

```powershell
git --version
```

### 2.2 최초 사용자 설정

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf true
git config --global pull.rebase false
```

확인:

```powershell
git config --global --list
```

### 2.3 GitHub 업로드 흐름

GitHub에서 새 repository를 만든 뒤, 로컬 폴더에서:

```powershell
cd B:\cwkim
git init
git add README.md
git commit -m "Add AI paper study workflow"
git branch -M main
git remote add origin https://github.com/YOUR_ID/ai-paper-study.git
git push -u origin main
```

## 3. 논문 읽기 기본 루틴

논문 하나당 2회독을 기본으로 합니다.

### 1회독: 지도 그리기

- 문제: 이 논문이 해결하려는 문제는 무엇인가?
- 기존 한계: 이전 방법은 무엇이 부족했나?
- 핵심 아이디어: 한 문장으로 요약하면?
- 결과: 어떤 데이터셋/벤치마크에서 무엇이 좋아졌나?
- 모르는 개념: 수식, 구조, 용어를 체크만 한다.

### 2회독: 구조 뜯기

- 모델 구조를 직접 그림으로 다시 그린다.
- loss/objective를 한 줄씩 해석한다.
- ablation study에서 저자가 중요하다고 주장하는 요소를 찾는다.
- 구현 가능한 최소 단위를 정한다.
- "내가 이 논문을 개선한다면?" 질문을 1개 남긴다.

## 4. 논문 노트 템플릿

```markdown
# Paper Title

- Authors:
- Year / Venue:
- Link:
- Code:
- Tags:

## One-line Summary

## Problem

## Key Idea

## Method

## Loss / Objective

## Experiments

## Strengths

## Weaknesses

## Things I Did Not Understand

## Implementation Notes

## Follow-up Papers
```

## 5. 24주 학습 로드맵

주당 3편을 기준으로 합니다.

- 1편: 핵심 논문 정독
- 1편: 관련 후속 논문 스캔
- 1편: survey 또는 구현 중심 자료

### Phase 1. AI/ML 기초

기간: 1-4주

목표:

- 머신러닝의 큰 그림, optimization, generalization, neural network 기본기를 잡는다.
- 이후 논문에서 반복해서 등장하는 loss, gradient, regularization, representation 개념을 익힌다.

대표 주제:

- Supervised learning
- Gradient descent / backpropagation
- Overfitting / regularization
- Representation learning
- CNN, RNN, attention의 기본 구조

읽을 논문/자료:

- Rumelhart et al., 1986, Learning representations by back-propagating errors
- LeCun et al., 1998, Gradient-Based Learning Applied to Document Recognition
- Srivastava et al., 2014, Dropout
- Ioffe and Szegedy, 2015, Batch Normalization
- He et al., 2015, Deep Residual Learning for Image Recognition

실습:

- PyTorch로 MLP/CNN 직접 구현
- MNIST/CIFAR-10 학습
- activation, normalization, optimizer 변경 실험

### Phase 2. Computer Vision

기간: 5-8주

목표:

- CNN 기반 인식에서 Transformer 기반 Vision으로 넘어가는 흐름을 이해한다.
- classification, detection, segmentation의 대표 문제를 구분한다.

읽을 논문:

- Krizhevsky et al., 2012, AlexNet
- Simonyan and Zisserman, 2014, VGG
- He et al., 2015, ResNet
- Ren et al., 2015, Faster R-CNN
- He et al., 2017, Mask R-CNN
- Dosovitskiy et al., 2020, Vision Transformer
- Caron et al., 2021, DINO
- He et al., 2021, Masked Autoencoders

실습:

- ResNet block 구현
- pretrained model fine-tuning
- Grad-CAM으로 feature 해석
- ViT attention map 시각화

### Phase 3. 3D Vision

기간: 9-12주

목표:

- 2D 이미지에서 3D 구조를 추정하는 문제를 이해한다.
- multi-view geometry, point cloud, voxel, implicit representation, NeRF 계열을 연결한다.

읽을 논문:

- Longuet-Higgins, 1981, Essential matrix
- Qi et al., 2017, PointNet
- Qi et al., 2017, PointNet++
- Choy et al., 2016, 3D-R2N2
- Mildenhall et al., 2020, NeRF
- Park et al., 2019, DeepSDF
- Kerbl et al., 2023, 3D Gaussian Splatting

실습:

- Open3D로 point cloud 로딩/시각화
- camera projection 코드 작성
- NeRF의 volume rendering 식 정리
- COLMAP 또는 Gaussian Splatting 데모 재현

### Phase 4. LLM

기간: 13-16주

목표:

- Transformer, pretraining, instruction tuning, alignment의 흐름을 이해한다.
- 모델 구조뿐 아니라 tokenization, scaling, data, evaluation까지 본다.

읽을 논문:

- Vaswani et al., 2017, Attention Is All You Need
- Devlin et al., 2018, BERT
- Radford et al., 2019, GPT-2
- Brown et al., 2020, GPT-3
- Kaplan et al., 2020, Scaling Laws
- Ouyang et al., 2022, InstructGPT
- Touvron et al., 2023, LLaMA
- Dettmers et al., 2023, QLoRA

실습:

- tiny Transformer 구현
- tokenizer 비교
- small language model fine-tuning
- LoRA/QLoRA 개념 정리 및 실습

### Phase 5. VLM

기간: 17-20주

목표:

- Vision encoder와 Language model을 연결하는 방식의 변화를 이해한다.
- contrastive learning, image-text alignment, instruction tuning, multimodal reasoning을 구분한다.

읽을 논문:

- Radford et al., 2021, CLIP
- Li et al., 2022, BLIP
- Li et al., 2023, BLIP-2
- Alayrac et al., 2022, Flamingo
- Liu et al., 2023, LLaVA
- Zhu et al., 2023, MiniGPT-4
- Team et al., 2023, Gemini technical report

실습:

- CLIP embedding으로 image retrieval
- image captioning 모델 사용
- VQA 예제 실험
- LLaVA류 구조를 encoder/projector/LLM으로 분해해서 정리

### Phase 6. RL

기간: 21-24주

목표:

- agent, environment, reward, policy, value function을 이해한다.
- classic RL에서 deep RL, RLHF까지 이어지는 흐름을 본다.

읽을 논문:

- Watkins and Dayan, 1992, Q-learning
- Williams, 1992, REINFORCE
- Mnih et al., 2013/2015, DQN
- Schulman et al., 2015, TRPO
- Schulman et al., 2017, PPO
- Haarnoja et al., 2018, Soft Actor-Critic
- Christiano et al., 2017, Deep RL from Human Preferences
- Ouyang et al., 2022, InstructGPT

실습:

- GridWorld 직접 구현
- CartPole DQN 구현
- PPO 코드 읽기
- RLHF를 reward model, policy optimization, preference data 관점으로 정리

## 6. 주간 루틴

월요일:

- 이번 주 논문 3편 선정
- 읽을 이유와 선행 지식 체크

화요일-수요일:

- 핵심 논문 1회독/2회독
- 구조 그림 작성

목요일:

- 수식과 구현 포인트 정리
- 관련 코드 repo 읽기

금요일:

- 후속 논문 또는 survey 읽기
- 논문 간 차이점 표 작성

토요일:

- 최소 구현 또는 재현 실험
- 실패 로그까지 기록

일요일:

- 주간 요약 작성
- 다음 주 질문 3개 남기기

## 7. 논문 정리 기준

각 논문마다 반드시 남길 것:

- 한 줄 요약
- 핵심 그림 1개
- 핵심 수식 1개
- 이전 논문 대비 차이
- 실험 결과의 의미
- 내가 구현할 수 있는 최소 단위
- 아직 이해하지 못한 점

## 8. GitHub 커밋 규칙

커밋 메시지는 짧고 일관되게 작성합니다.

```text
Add ResNet paper note
Summarize CLIP architecture
Implement tiny transformer attention
Update 3D vision reading list
Add PPO experiment log
```

추천 브랜치:

```text
main
notes/vision
notes/llm
impl/tiny-transformer
impl/dqn
```

## 9. 공부할 때 피해야 할 함정

- 논문 목록만 늘리고 요약이 얕아지는 것
- 수식을 모두 이해하기 전에는 구현하면 안 된다고 생각하는 것
- 최신 논문만 보고 기초 논문을 건너뛰는 것
- benchmark 숫자만 보고 방법의 가정을 놓치는 것
- 코드를 실행만 하고 구조를 설명하지 못하는 것

## 10. 최종 산출물

24주 후 목표 산출물:

- 분야별 핵심 논문 노트 60개 이상
- 직접 그린 구조도 20개 이상
- PyTorch 구현/재현 실험 10개 이상
- Vision, 3D Vision, LLM, VLM, RL 각각의 흐름을 설명하는 summary 문서
- 관심 분야를 정한 뒤 읽을 다음 논문 리스트
