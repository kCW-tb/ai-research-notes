# Reinforcement Learning

Reinforcement Learning의 기본 알고리즘부터 deep RL, policy optimization, RLHF까지 이어지는 논문 목록입니다. agent, environment, reward, value function, policy를 중심으로 의사결정 학습의 큰 흐름을 이해하는 것이 목표입니다.

## Selection Rationale

- Q-learning과 policy gradient부터 시작해 deep RL의 대표 알고리즘으로 확장합니다.
- PPO, SAC는 현재도 실무와 연구에서 자주 등장하는 핵심 방법입니다.
- RLHF는 LLM alignment와 직접 연결되므로 LLM 이후에 다시 읽으면 이해가 깊어집니다.

## Recommended Reading Order

| Order | Paper | Why It Matters |
|---|---|---|
| 1 | Watkins & Dayan, 1992, *Q-learning* | value-based RL 기본 |
| 2 | Williams, 1992, *REINFORCE* | policy gradient 기본 |
| 3 | Sutton et al., 1999, *Policy Gradient Methods for Reinforcement Learning with Function Approximation* | policy gradient 이론 |
| 4 | Mnih et al., 2013/2015, *DQN* | deep RL의 시작점 |
| 5 | Silver et al., 2016, *AlphaGo* | RL과 search의 결합 |
| 6 | Schulman et al., 2015, *TRPO* | stable policy optimization |
| 7 | Schulman et al., 2017, *PPO* | 가장 널리 쓰이는 policy optimization 계열 |
| 8 | Haarnoja et al., 2018, *Soft Actor-Critic* | entropy-regularized off-policy RL |
| 9 | Christiano et al., 2017, *Deep RL from Human Preferences* | human preference 기반 reward learning |
| 10 | Ouyang et al., 2022, *InstructGPT* | LLM alignment에서 RLHF 사용 |

