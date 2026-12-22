# Foldseek 3D 구조 브랜치

팀 예측 파이프라인의 네 갈래 중 3D 구조 브랜치와 최종 앙상블 코드입니다. AlphaFold DB에 공개된 구조를 모아 Foldseek로 모양이 비슷한 단백질을 찾고, 그 단백질의 GO 기능을 옮겨 와 팀 예측과 결합합니다.

| 항목 | 내용 |
|---|---|
| 담당 | 이\*현<br>3D 구조 데이터 분석·파이프라인 설계, 앙상블 전략 수립·구현 |
| 원본 저장소 | [juhyun302/cafa6-protein-function](https://github.com/juhyun302/cafa6-protein-function)<br>커밋 기록째 이 폴더로 가져왔습니다. |
| 코드 시점 | 원작성자가 대회 뒤(2026-11) 당시 스크립트와 노트북을<br>패키지·CLI·테스트로 정리한 판입니다. 처리 방식은 당시 코드를 따릅니다. |

## 처리 흐름

| 단계 | 처리 | 코드 |
|---|---|---|
| 1. 구조 수집 | FASTA에서 UniProt ID를 뽑아 AlphaFold DB에서<br>mmCIF 구조를 받습니다. 받아 둔 파일은 건너뜁니다. | `download.py` |
| 2. 구조 검색 | Foldseek로 5,000개씩 나눠 검색하고(max-seqs 20),<br>결과를 7열 TSV로 합칩니다. | `search.py` |
| 3. GO 전이 | 자기 자신 hit를 빼고 alntmscore를 가중치로 GO 점수를 더한 뒤,<br>단백질별 최댓값으로 나눕니다. | `structure.py` |
| 4. 상향 전파 | 자식 GO 점수를 조상 GO에 max로 올리고,<br>BP·MF·CC마다 단백질당 상위 500개를 남깁니다. | `structure.py` |
| 5. 앙상블 | 점수 0.99 이상인 구조 예측으로 팀 예측을 덮어쓰거나 채운 뒤,<br>전체 행의 백분위 순위를 평균합니다. | `ensemble.py` |

당시 검색은 Azure ML의 CPU 환경에서 배치로 실행했습니다. 저장된 노트북 출력에는 배치 파일 30개와 검색 hit 2,488,745행이 남아 있습니다([실험 기록](docs/experiments.md)).

<p align="center">
  <img src="assets/images/go-propagation.png" alt="GO 상향 전파 설명(발표 33쪽)" width="720">
</p>

## 폴더 구성

```
structure-foldseek/
├── src/cafa_pipeline/          # 구조 수집·검색·GO 전이·전파·앙상블과 CLI
├── scripts/cafa.py             # 설치 없이 CLI 실행
├── azureml/                    # Azure ML 작업 제출(submit.py), FC-MIL 제출 기록
├── models/sequence_baselines/  # 서열 기준 모델 실험(홍*승 작성): ESM2 임베딩, 1D CNN, Attention MIL
├── notebooks/                  # 데이터 탐색, 서열 실험 분석
├── examples/                   # 합성 예제 입력
├── configs/                    # Azure 설정 템플릿(값은 비어 있음)
├── environments/               # conda 환경(구조 처리, 서열 실험)
├── docs/                       # 실행 순서·데이터 형식·방법·실험 기록
└── tests/                      # 처리 로직 단위 테스트
```

## 실행 방법

Python 3.10 이상이 필요하며, 이 폴더에서 실행합니다.

```bash
cd structure-foldseek
python -m pip install -r requirements.txt
python scripts/cafa.py demo                                            # 합성 예제로 전이 → 전파 → 앙상블
python scripts/cafa.py validate --input artifacts/demo/submission.tsv  # 제출 형식 검사
python -m unittest discover -s tests                                   # 단위 테스트
```

데모는 네트워크·GPU·Azure 없이 실행됩니다. 실제 데이터로 단계별로 실행하는 명령은 아래 문서에 있습니다.

| 문서 | 내용 |
|---|---|
| [docs/setup.md](docs/setup.md) | 단계별 실행 명령 |
| [docs/structure-method.md](docs/structure-method.md) | 점수 계산, 상향 전파, 앙상블의 의미 |
| [docs/data-and-glossary.md](docs/data-and-glossary.md) | 파일 형식과 용어 |
| [docs/experiments.md](docs/experiments.md) | 발표 수치와 공개 범위 |
| [azureml/README.md](azureml/README.md) | Azure ML 작업 제출 |
| [models/sequence_baselines/README.md](models/sequence_baselines/README.md) | 서열 기준 모델 실험 |

당시 Azure 계정과 리소스는 대회 뒤 폐기되었습니다. Azure 제출 코드는 참고용으로 남겨 두었습니다.
