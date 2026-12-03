# Experiment Results

Google Drive의 Robust_MARL에서 확인한 실행 폴더와 원본 파일 목록입니다. 폴더명과 파일명을 유지하면 기존 Colab 노트북의 체크포인트 경로와 대응시킬 수 있습니다.

### 01_PPO

- `evaluation_results.csv`
- `training_results.csv`
- `critic.pth`
- `actor.pth`

### 02_IPPO

- `config.json`
- `evaluation_results.csv`
- `training_results.csv`
- `agent_2.pth`
- `agent_1.pth`
- `agent_0.pth`

### 03_IPPO_Extended_500K

- `comparison.csv`
- `detailed_evaluation.csv`
- `random_evaluation.csv`
- `learning_curve.png`
- `config.json`
- `training_results.csv`
- `agent_2.pth`
- `agent_1.pth`
- `agent_0.pth`

### IPPO_v5_seed42_steps200000

- `baseline_evaluation.csv`
- `curriculum.csv`
- `config.json`
- `evaluation.csv`
- `training.csv`
- `model.pt`

## 평가 지표
최종 점유율은 마지막 스텝에 점유한 랜드마크 비율입니다. 평균 점유율은 이 비율을 에피소드 전체 스텝에 걸쳐 평균한 값입니다. 최종 성공률은 마지막 스텝에 모든 랜드마크를 점유한 에피소드 비율이며, 에피소드 중 성공률(ever success)은 종료 전 어느 스텝에서든 모든 랜드마크를 점유한 에피소드 비율입니다. 평균 거리(mean distance)는 마지막 스텝에서 랜드마크별로 가장 가까운 에이전트까지의 거리를 평균한 값입니다. 충돌 횟수는 에피소드의 매 스텝에서 충돌한 에이전트 쌍을 합산합니다.

## 원본 기록 확인

- 연장 학습은 `config.json` 기준 503,137스텝에서 종료했습니다. 계획은 1,000,000스텝이었습니다.
- v5 폴더의 `config.json`에는 고정 커리큘럼, 시드 42, 200,000스텝으로 기록되어 있으며 `curriculum.csv`에는 헤더만 있습니다.
- 같은 폴더의 `evaluation.csv`에서 greedy 100회를 집계하면 평균 보상 −19.5461, 최종 점유율 8.33%, 최종 성공률 0%입니다. 공유 대화의 v8 수치와 일치하므로 원본 이름을 보존하고, 별개의 v5 결과로 집계하기 전에 파일 출처를 확인해야 합니다.

로컬 [06_IPPO_V5.ipynb](../notebooks/03-ippo/06_IPPO_V5.ipynb)는 v5 고정 커리큘럼 설정입니다. 위 CSV는 기존 Drive 결과이며, 이 노트북을 다시 실행해 얻은 결과는 아직 없습니다.
