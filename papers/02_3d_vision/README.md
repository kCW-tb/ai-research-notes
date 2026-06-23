# 3D Vision

3D geometry, point cloud, 3D reconstruction, implicit representation, neural rendering을 다루는 논문 목록입니다. 2D 이미지에서 3D 구조를 추정하거나, 3D scene을 학습 가능한 representation으로 표현하는 흐름을 이해하는 것이 목표입니다.

## Selection Rationale

- 전통적인 multi-view geometry에서 deep learning 기반 3D representation까지 이어지는 계보를 담았습니다.
- point cloud, voxel, implicit field, radiance field, Gaussian representation을 비교할 수 있게 구성했습니다.
- NeRF와 3D Gaussian Splatting은 최근 3D vision/neural rendering을 이해하기 위한 핵심 논문입니다.

## Recommended Reading Order

| Order | Paper | Why It Matters |
|---|---|---|
| 1 | Longuet-Higgins, 1981, *A Computer Algorithm for Reconstructing a Scene from Two Projections* | epipolar geometry의 고전 |
| 2 | Hartley, 1997, *In Defense of the Eight-Point Algorithm* | camera geometry 기본 |
| 3 | Wu et al., 2015, *3D ShapeNets* | voxel 기반 3D deep learning |
| 4 | Choy et al., 2016, *3D-R2N2* | single/multi-view 3D reconstruction |
| 5 | Qi et al., 2017, *PointNet* | point cloud deep learning의 시작 |
| 6 | Qi et al., 2017, *PointNet++* | local structure를 반영한 PointNet 확장 |
| 7 | Qi et al., 2018, *Frustum PointNets* | 2D detection과 3D detection 연결 |
| 8 | Park et al., 2019, *DeepSDF* | implicit 3D shape representation |
| 9 | Mescheder et al., 2019, *Occupancy Networks* | occupancy 기반 implicit surface learning |
| 10 | Mildenhall et al., 2020, *NeRF* | neural radiance field와 differentiable volume rendering |
| 11 | Muller et al., 2022, *Instant Neural Graphics Primitives* | 빠른 neural field 학습 |
| 12 | Kerbl et al., 2023, *3D Gaussian Splatting* | 실시간급 high-quality novel view synthesis |

