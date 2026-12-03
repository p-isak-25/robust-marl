# Study Notes

Robust Cooperative Multi-Agent Navigation을 진행하면서 구현과 실험에 필요한 개념을 공부한 노트입니다.

| 순서 | 학습 노트 | 핵심 내용 | 프로젝트에서 연결되는 부분 |
| --- | --- | --- | --- |
| 1 | [PPO](ppo.pdf) | DQN과 PPO의 차이, actor–critic, advantage, GAE, clipped objective | [CartPole-v1 PPO 구현과 검증](../../notebooks/01-cartpole-ppo/) |
| 2 | [IPPO](ippo.pdf) | 로컬 관측을 사용하는 actor와 critic, 에이전트별 네트워크와 파라미터 공유, IPPO와 MAPPO의 critic 입력 비교 | [Simple Spread IPPO 기준선과 파라미터 공유 실험](../../notebooks/03-ippo/) |
| 3 | [CTDE](ctde.pdf) | Simple Spread의 협력 과제, 다른 에이전트의 정책 변화로 생기는 비정상성, 중앙집중형 학습과 분산 실행 | [후속 MAPPO 비교 실험 설계](../../notebooks/04-mappo/) |
