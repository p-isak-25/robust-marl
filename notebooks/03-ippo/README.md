# 03 · IPPO 기준선과 개선 실험

| 버전 | 구성 | 공유 대화에서 확인된 상태 |
| --- | --- | --- |
| v1 | 에이전트별 actor·critic을 사용하는 Vanilla IPPO, 200K 스텝 | 평가 결과 기록 |
| v2 | 동일 기준선의 연장 학습, 약 500K 스텝 | 평가 결과 기록 |
| v3 | 파라미터 공유 | 평가 결과 기록 |
| v4 | v3 + 보상 셰이핑 | 평가 결과 기록 |
| v5 | v4 + 고정 커리큘럼 | 노트북 작성 |
| v6 | v4 + 적응형 커리큘럼 | 실험 후보 |
| v7 | v6 + 추가 충돌 페널티 | 실험 후보 |
| v8 | v7 + 에이전트 ID 원-핫 인코딩, 200K 스텝 | 평가 결과 기록 |
| v9 | v8 + 엔트로피 계수 감소 | 실험 후보 |

| Colab 원본 파일 | 노트북 내용 |
| --- | --- |
| [02_IPPO_SimpleSpread.ipynb](02_IPPO_SimpleSpread.ipynb) | v1 기준선 |
| [03_IPPO_Extended_Training.ipynb](03_IPPO_Extended_Training.ipynb) | v2 연장 학습 |
| [04_IPPO_V3.ipynb](04_IPPO_V3.ipynb) | v3 파라미터 공유 |
| [05_IPPO_V4.ipynb](05_IPPO_V4.ipynb) | v4 보상 셰이핑 |
| [06_IPPO_V5.ipynb](06_IPPO_V5.ipynb) | v5 고정 커리큘럼, 200,000스텝 |

학습된 체크포인트의 25·50·100스텝 재평가는 평가 길이 변화 실험으로 기록하고, 학습 길이를 바꾼 실험에는 별도 실행 이름을 붙입니다.
