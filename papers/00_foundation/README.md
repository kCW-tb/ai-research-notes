# AI Foundations

AI와 딥러닝의 기반이 되는 핵심 개념을 다루는 논문 목록입니다. 인공 뉴런, perceptron, backpropagation, CNN, optimization, normalization, regularization처럼 이후 모든 분야에서 반복해서 등장하는 기본 도구들을 먼저 익히는 것이 목적입니다.

## Selection Rationale

- 현대 딥러닝 모델을 이해하는 데 필요한 최소 공통 배경입니다.
- Vision, LLM, RL 논문을 읽을 때 반복해서 나오는 training, gradient, representation, generalization 개념을 잡기 위해 선정했습니다.
- 오래된 논문도 포함했지만, 역사 공부가 아니라 "현재 방법들이 어떤 문제를 해결하며 발전했는가"를 보기 위한 순서입니다.

## Recommended Reading Order

| Order | Paper | Why It Matters |
|---|---|---|
| 1 | McCulloch & Pitts, 1943, *A Logical Calculus of the Ideas Immanent in Nervous Activity* | 인공 뉴런 개념의 출발점 |
| 2 | Rosenblatt, 1958, *The Perceptron* | 학습 가능한 선형 분류기의 시작 |
| 3 | Rumelhart et al., 1986, *Learning representations by back-propagating errors* | backpropagation의 핵심 |
| 4 | LeCun et al., 1998, *Gradient-Based Learning Applied to Document Recognition* | CNN/LeNet의 고전 |
| 5 | Hinton et al., 2006, *Reducing the Dimensionality of Data with Neural Networks* | deep learning 부활의 상징 |
| 6 | Krizhevsky et al., 2012, *ImageNet Classification with Deep Convolutional Neural Networks* | 현대 딥러닝 붐의 시작 |
| 7 | Srivastava et al., 2014, *Dropout* | regularization 기본 |
| 8 | Kingma & Ba, 2014, *Adam: A Method for Stochastic Optimization* | 지금도 널리 쓰이는 optimizer |
| 9 | Ioffe & Szegedy, 2015, *Batch Normalization* | 안정적인 deep network 학습의 핵심 |
| 10 | He et al., 2015, *Deep Residual Learning for Image Recognition* | 매우 깊은 network 학습을 가능하게 한 residual connection |

