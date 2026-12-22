<h1 align="center">CAFA 6 단백질 기능 예측</h1>

<p align="center">3D 구조·서열·도메인·상동성 근거를 결합한 단백질 기능 예측</p>

<p align="center">
  <img src="docs/images/pipeline.svg" alt="팀 예측 파이프라인" width="880">
</p>

| 수상 | 기간 | 인원 | 구분 |
|:---:|:---:|:---:|:---:|
| 🥈 Kaggle CAFA 6 은메달 (92위 / 2,259팀) | 2025.11 ~ 2026.01 | 5명 | MS AI School 8기 2차 프로젝트 |

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [시스템 구조](#2-시스템-구조)
3. [브랜치별 상세](#3-브랜치별-상세)
4. [앙상블](#4-앙상블)
5. [Azure 활용](#5-azure-활용)
6. [담당 역할](#6-담당-역할)
7. [기술 스택](#7-기술-스택)
8. [프로젝트 구조](#8-프로젝트-구조)
9. [실행 방법](#9-실행-방법)
10. [성과](#10-성과)

---

## 1. 프로젝트 개요

- [목차로 돌아가기](#목차)

[Kaggle CAFA 6](https://www.kaggle.com/competitions/cafa-6-protein-function-prediction)는 단백질의 아미노산 서열로 Gene Ontology(GO) 기능 용어를 예측하는 국제 대회입니다. 기능은 생물학적 과정(BP), 분자 기능(MF), 세포 내 위치(CC)의 세 갈래로 나뉩니다.

| 문제 | 설명 |
|---|---|
| 정답 희소 | 예측할 GO 용어는 40,122개입니다.<br>팀 학습 데이터에서 단백질 하나의 정답은 평균 5.5개뿐입니다. |
| GO 계층 | GO 용어는 부모·자식 관계(유향 비순환 그래프)로 이어집니다.<br>자식 기능을 예측하면 부모 기능도 함께 맞아야 합니다. |
| 미완성 정답지 | 제출 뒤 실험으로 새로 밝혀진 기능으로 채점합니다.<br>아직 알려지지 않은 기능까지 맞혀야 합니다. |
| 평가 가중치 | 구체적인 하위 기능을 맞힐수록 점수가 높습니다.<br>정보량으로 가중한 Weighted F-max로 평가합니다. |

팀은 한 가지 근거만으로는 놓치는 기능을 서로 보완하도록 네 갈래로 예측하고, 그 결과를 하나의 확률로 결합했습니다. 네 갈래는 3D 구조가 비슷한 단백질(Foldseek), 서열과 생물 계통(TA-ESM2), 도메인 데이터베이스(InterPro), 서열이 비슷한 단백질(DIAMOND)입니다. 학습과 대규모 검색은 Azure Machine Learning에서 코드·환경·데이터를 버전으로 묶어 실행했습니다.

### 팀 구성

| 이름 | 담당 |
|---|---|
| **정성령** (본인) | TA-ESM2 공동 설계, ML 엔지니어링, 구조 설계 |
| 홍\*승 (팀장) | 데이터 전처리 및 검증, TA-ESM2 설계, 데이터 역방향 분석, 벤치마킹 파이프라인 설계 |
| 고\*름 | 바이오 데이터 분석, InterPro 파이프라인 설계, 데이터 신뢰도 지표 변환, 앙상블 전략 구성 |
| 이\*현 | 3D 구조 데이터 분석 및 파이프라인 설계, 앙상블 전략 수립 및 구현 |
| 조\*아 | 앙상블 컴포넌트 구현 |

역할은 발표자료 11쪽을 따랐습니다.

---

## 2. 시스템 구조

- [목차로 돌아가기](#목차)

맨 위 그림은 발표 18쪽의 팀 파이프라인을 다시 그린 것입니다. 단백질 서열과 종 인덱스(NCBI Taxonomy ID)를 받아 네 브랜치가 각자 GO를 예측하고, 브랜치마다 반영 방식을 달리해 최종 확률로 합칩니다.

| 브랜치 | 근거 | 결과 반영 | 담당 |
|---|---|---|---|
| Foldseek | 3D 구조가 비슷한 단백질 | 0.99 이상만 반영 | 이\*현 |
| TA-ESM2 | 서열 + 생물 계통 7단계 | 예측값 | 홍\*승, 정성령 |
| InterPro | 도메인 데이터베이스 일치 | 전체 | 고\*름 |
| DIAMOND + LMDB | 서열이 비슷한 단백질 | 전체 | 조\*아 |

종 인덱스는 TA-ESM2만 씁니다. 코드는 [ta-esm2/](ta-esm2/)와 [structure-foldseek/](structure-foldseek/)에 있습니다. InterPro와 DIAMOND는 실행 코드의 공개본이 없어, 발표자료에 남은 설계와 수치만 정리했습니다.

---

## 3. 브랜치별 상세

- [목차로 돌아가기](#목차)

### 3-1. Foldseek 3D 구조

서열이 달라도 3D 구조가 비슷하면 같은 기능을 할 수 있습니다(원거리 상동성, 발표 29–30쪽). 이 브랜치는 AlphaFold DB에 공개된 구조로 모양이 비슷한 단백질을 찾고, 그 단백질에 알려진 GO를 옮겨 옵니다.

| 단계 | 처리 | 사용 기술 |
|---|---|---|
| 구조 수집 | AlphaFold DB에서 기존 3D 구조(mmCIF)를 내려받습니다. | AlphaFold DB API |
| 구조 검색 | 5,000개씩 배치로, 단백질마다 비슷한 구조를 20개까지 찾습니다. | Foldseek |
| GO 전이 | 찾은 단백질의 GO를 구조 정렬 점수로 가중해 더합니다. | alntmscore |
| 정규화 | 단백질별 최댓값으로 나누고 상위 50개(0.2 이상)를 남깁니다. | pandas |
| 상향 전파 | 자식 GO 점수를 조상 GO로 올려 계층 모순을 없앱니다. | GO 조상 행렬 |
| 제출 형식 | BP·MF·CC마다 단백질당 상위 500개를 남깁니다. | pandas |

구조 검색은 Azure ML의 CPU 환경에서 배치로 돌렸습니다. 발표에서는 14만 개가 넘는 데이터를 32개 병렬 코어로 처리했다고 소개했고(발표 32쪽), 저장된 노트북 출력에는 검색 배치 30개와 hit 2,488,745행이 남아 있습니다.

<p align="center">
  <img src="structure-foldseek/assets/images/go-propagation.png" alt="GO 상향 전파 설명(발표 33쪽)" width="720">
</p>

### 3-2. TA-ESM2 (서열 + 계통)

같은 단어도 누가 말하느냐에 따라 뜻이 달라지듯, 단백질도 어떤 생물의 것이냐에 따라 기능이 달라집니다(발표 44쪽). TA-ESM2는 ESM2가 읽은 서열의 의미를 생물 계통 7단계에 비춰 다시 해석하는 모델입니다.

<p align="center">
  <img src="docs/images/ta-esm2.svg" alt="TA-ESM2 모델 구조" width="880">
</p>

| 구성 | 처리 |
|---|---|
| 서열 인코더 | ESM2가 아미노산 서열(최대 1,024 토큰)을 읽습니다.<br>어텐션의 query·value에만 LoRA(rank 8)를 붙여 미세조정합니다. |
| 계통 인코더 | 문·강·목·과·속·종·아종 인덱스를 단계별 Embedding(128차원)으로 바꾸고<br>ESM2 은닉 크기로 투영합니다. |
| 결합 | 서열을 Query, 계통을 Key·Value로 하는 8-head Cross-Attention 뒤에<br>잔차 연결과 LayerNorm을 둡니다. |
| 출력 | 실제 서열 위치만 평균(Masked Mean Pooling)해<br>GO 40,122개의 로짓을 냅니다. |
| 학습 | 정답을 GO 조상까지 넓히고 Asymmetric Loss로 학습합니다.<br>AdamW, CosineAnnealingWarmRestarts, AMP를 함께 씁니다. |
| 평가 | 정보량 가중 precision·recall을 임계값 101개에서 GPU로 계산해<br>Weighted F-max를 구합니다(epoch 3·10·15·20). |

Azure ML GPU 클러스터에서 학습하며 지표를 MLflow로 남겼습니다. 검증 Weighted F-max는 epoch 15에 약 0.275까지 오른 뒤 epoch 20까지 유지됐습니다. 이 값은 학습 코드 안의 근사 계산이라 Kaggle 점수와는 다릅니다.

<p align="center">
  <img src="docs/images/ta-esm2-mlflow.png" alt="Azure ML에서 MLflow로 기록한 TA-ESM2 학습 지표(발표 10쪽)" width="880">
</p>

계통 인코더가 계층을 의도대로 나누는지 학습된 임베딩을 PCA로 확인했습니다. 같은 목(영장목)인 사람·오랑우탄·긴팔원숭이는 목 벡터를 공유했고, 같은 과(사람과)인 사람·오랑우탄은 과 벡터도 공유했습니다. 속부터는 세 종의 벡터가 모두 갈라졌습니다(발표 54–56쪽).

<p align="center">
  <img src="docs/images/ta-esm2-pca.png" alt="계층별 계통 임베딩 PCA(목·과·속)" width="880">
</p>

### 3-3. InterPro (도메인 데이터베이스)

InterPro는 유럽 생물정보학 연구소(EMBL-EBI)가 여러 단백질 데이터베이스를 묶어 제공하는 공개 데이터베이스입니다. 데이터베이스와 일치하지 않으면 답하지 않고 여러 분석 엔진의 결과를 교차 검증하는 증거 기반 방식이라, 오답을 줄이는 보수적인 예측값으로 썼습니다(발표 19쪽).

InterPro 결과를 점수로 바꾸는 시그모이드 설정(15.0/0.5, 15.0/0.3, 12.0/0.3)을 바꿔 가며 만든 제출 파일은 Azure ML 데이터 자산의 버전으로 남겼습니다(발표 6·9쪽).

### 3-4. DIAMOND + LMDB (서열 상동성)

DIAMOND는 BLAST의 정확도를 유지하면서 최대 20,000배 빠르게 서열이 비슷한 단백질을 찾는 정렬 도구입니다. 모델이 놓칠 수 있는 ‘이미 알려진 정답’을 찾는 안전장치로 썼습니다(발표 22–26쪽).

DIAMOND 데이터베이스의 헤더에 GO를 담으면 저장 길이 제한 때문에 GO가 많을 때 잘릴 수 있습니다. 그래서 단백질 ID를 키로, GO 목록을 값으로 LMDB에 따로 적재하고 검색된 단백질의 GO를 바로 조회했습니다.

| 측정 (단백질 50,075개) | DIAMOND만 | LMDB 연동 | SQLite 연동 |
|---|:---:|:---:|:---:|
| 전체 처리 시간 | 13.96초 | 15.92초 | 15.18초 |
| GO 매핑 시간 | – | 0.126초 | 0.177초 |

속도 차이는 작았지만, SQLite의 매개변수 900개 제한이 없고 전파된 GO 목록을 통째로 저장할 수 있어 LMDB를 골랐습니다.

| 서열 일치도 | BP 정밀도 | CC 정밀도 | MF 정밀도 |
|---|:---:|:---:|:---:|
| pident 10 | 0.480 | 0.590 | 0.658 |
| pident 50 | **0.482** | **0.593** | 0.657 |
| pident 70 | 0.472 | 0.587 | 0.640 |

가중 정밀도는 pident 50에서 BP·CC가 가장 높아 이 기준을 썼습니다. MF는 다른 브랜치가 더 잘 맞혀, DIAMOND는 BP·CC 보완에 무게를 뒀습니다.

### 3-5. 서열 기준 모델 실험

계통 정보를 서열 모델에 넣는 방식은 여러 모델로 실험했습니다(발표 36–43쪽). TA-ESM2는 그중 계통을 별도 입력으로 두고 Cross-Attention으로 결합한 방식입니다. 팀장이 작성한 실험 코드는 [structure-foldseek/models/sequence_baselines/](structure-foldseek/models/sequence_baselines/)에 보존되어 있습니다.

| 실험 | 내용 | 코드 |
|---|---|:---:|
| ESM2 임베딩 | 650M·3B 모델로 긴 서열을 청크 단위로 임베딩 | 포함 |
| 1D CNN | 잔차 합성곱 블록을 쌓은 계층형 분류기 | 포함 |
| Attention MIL | 청크 임베딩을 Gated Attention으로 모아 예측 | 포함 |
| Gated Residual MLP | 상위 90개 종을 원핫으로 결합<br>학습 0.51이 Kaggle 제출에서 0.16으로 떨어져 과적합으로 판단 | 없음 |
| FC-MIL | 계통을 문맥으로 쓰는 청크 MIL<br>검증 손실이 수렴하지 않음 | 제출 기록만 |

Gated Residual MLP와 FC-MIL의 결과는 발표 41·43쪽 기준입니다.

---

## 4. 앙상블

- [목차로 돌아가기](#목차)

네 브랜치의 예측은 반영 방식을 달리해 하나의 확률로 합쳤습니다. 결합 코드는 [ensemble.py](structure-foldseek/src/cafa_pipeline/ensemble.py)에 있습니다.

| 단계 | 처리 |
|---|---|
| 고득점 패치 | 구조 예측 중 점수 0.99 이상인 (단백질, GO) 쌍만<br>다른 예측에 덮어쓰거나 새로 채웁니다. |
| 순위 평균 | 두 예측의 점수를 전체 행 기준 백분위 순위로 바꿔 평균합니다.<br>한쪽에만 있는 쌍은 다른 쪽 점수를 0으로 채웁니다. |
| 전체 반영 | InterPro와 DIAMOND 결과는 기준을 두지 않고 모두 반영합니다. |

0.99 기준은 확실한 구조 근거만 보조로 쓰기 위한 점수 임계값이며, 통계적 신뢰구간이 아닙니다(발표 34쪽).

---

## 5. Azure 활용

- [목차로 돌아가기](#목차)

모델 학습과 대규모 구조 검색은 Azure Machine Learning의 Job으로 실행했습니다. 실행에 쓰는 코드·환경·데이터를 모두 버전으로 등록해, 어떤 실험이든 같은 조건으로 다시 돌릴 수 있게 했습니다.

<p align="center">
  <img src="docs/images/azure.svg" alt="Azure ML 학습·실험 구조" width="880">
</p>

| 리소스 | 설정 | 왜 이렇게 썼나 |
|---|---|---|
| Azure ML SDK | 로컬 Python 코드로 Job 제출 | 실험을 코드로 반복 제출 |
| Job | 제출 때 코드·설정 스냅샷 자동 업로드 | 실험마다 같은 코드·조건 재현 |
| Environment | `cafa6-torch-env`를 버전으로 등록 | 모든 작업이 같은 환경 사용 |
| Data Asset | 데이터·제출 파일을 버전으로 등록 | 버전별 데이터 이력 추적 |
| Blob 마운트 | Compute 노드에 읽기 전용 직접 마운트 | 수십 GB를 매번 내려받지 않음<br>내부 마운트라 추가 비용 없음 |
| Compute Cluster | GPU A100·T4, CPU<br>최소 노드 0, 유휴 2분 뒤 축소 | 쓰지 않을 때 과금 0원 |
| MLflow | loss·lr·Weighted F-max 기록 | 20회 넘는 실험을 같은 지표로 비교 |
| Storage Explorer | 로컬 PC에서 Blob 직접 접근 | 대용량 데이터를 포털 없이 관리 |

- 실행 흐름은 ‘클러스터에 작업 명령 → 스냅샷 데이터 마운트 → 작업 실행’입니다(발표 7·9쪽).
- GPU 노드는 `Standard_NC24ads_A100_v4`(A100)와 `Standard_NC8as_T4_v3`(T4)입니다(발표 4쪽).
- 환경 `cafa6-torch-env`에는 Python 3.10, PyTorch 2, CUDA 11.8을 담았습니다(발표 8쪽).
- 팀원이 각자 제출 파일을 넣고 버전을 올리는 공유 데이터 자산은 버전 45까지 쌓였습니다(발표 6·9쪽).
- GPU가 필요 없는 Foldseek 구조 검색은 CPU 환경에서 배치로 돌렸습니다.
- 당시 Azure 계정과 리소스는 대회 뒤 폐기되어, 저장소에 남은 제출 코드는 참고용입니다.

---

## 6. 담당 역할

- [목차로 돌아가기](#목차)

발표자료 11쪽에 적힌 역할은 TA-ESM2 공동 설계, ML 엔지니어링, 구조 설계입니다.

| 역할 | 한 일 |
|---|---|
| TA-ESM2 공동 설계 | 팀장과 함께 ESM2 서열 표현에 생물 계통 7단계를<br>Cross-Attention으로 결합하는 구조를 설계했습니다. |
| ML 엔지니어링 | Azure ML GPU 클러스터에서 TA-ESM2를 학습하고,<br>20회가 넘는 하이퍼파라미터 실험을 MLflow로 추적했습니다. |
| 학습 결과 검증 | 계통 임베딩을 PCA로 시각화해 목·과에서는 같은 벡터를 공유하고<br>속부터 종이 갈라지는 것을 확인했습니다. |

TA-ESM2 원본 저장소는 팀장 계정 하나로 커밋되어 있어, 커밋만으로는 파일별 작성자가 구분되지 않습니다.

---

## 7. 기술 스택

- [목차로 돌아가기](#목차)

| 분류 | 기술 | 용도 |
|---|---|---|
| 언어 | Python, Java | 모델·파이프라인 구현 |
| 딥러닝 | PyTorch, Transformers(ESM2), PEFT(LoRA) | TA-ESM2·서열 모델 학습 |
| 단백질 도구 | Foldseek, AlphaFold DB, InterPro, DIAMOND | 구조·도메인·상동성 근거 |
| 데이터 | pandas, NumPy, SciPy, Biopython<br>goatools, ete3, LMDB, h5py | 전처리, GO 계층, 계통 어휘 |
| 평가 | CAFA-evaluator(cafaeval) | Weighted F-max |
| 클라우드 | Azure ML(Job·Environment·Data Asset·Compute)<br>Azure Blob Storage, Storage Explorer | 학습·검색 실행, 버전 관리 |
| 실험 관리 | MLflow | 학습 지표 비교 |
| 시각화 | matplotlib, seaborn, scikit-learn(PCA) | 계통 임베딩·어텐션 분석 |

---

## 8. 프로젝트 구조

- [목차로 돌아가기](#목차)

```
cafa6-protein-function-prediction/
├── README.md
├── docs/images/                    # README 그림, 은메달 증서
├── ta-esm2/                        # TA-ESM2 (원본: 홍*승 저장소)
│   ├── src/                        # 모델·데이터셋·학습·평가
│   ├── dataset/                    # 학습·검증 데이터 (Git LFS)
│   └── azure_ml_taxonomy_aware_submit.ipynb   # Azure ML 학습 Job 제출
└── structure-foldseek/             # Foldseek 구조 브랜치·앙상블 (원본: 이*현 저장소)
    ├── src/cafa_pipeline/          # 구조 수집·검색·GO 전이·전파·앙상블
    ├── azureml/                    # Azure ML 작업 제출
    ├── models/sequence_baselines/  # 서열 기준 모델 실험 (홍*승 작성)
    └── tests/                      # 단위 테스트
```

두 폴더는 원본 저장소를 커밋 기록째 가져온 것입니다. 원본은 [Hongjiseung-ROK/taxonomy_aware_ESM2](https://github.com/Hongjiseung-ROK/taxonomy_aware_ESM2)와 [juhyun302/cafa6-protein-function](https://github.com/juhyun302/cafa6-protein-function)입니다. InterPro와 DIAMOND 실행 코드는 공개본이 없어 넣지 않았습니다.

---

## 9. 실행 방법

- [목차로 돌아가기](#목차)

폴더마다 따로 실행합니다. 자세한 명령은 각 폴더의 README에 있습니다.

| 폴더 | 해 볼 수 있는 것 | 안내 |
|---|---|---|
| ta-esm2 | ESM2 8M으로 5 epoch 로컬 테스트 학습 | [README](ta-esm2/README.md) |
| structure-foldseek | 합성 예제로 전이·전파·앙상블 데모, 단위 테스트 | [README](structure-foldseek/README.md) |

```bash
# 구조 브랜치 데모 (네트워크·GPU·Azure 없이 실행)
cd structure-foldseek
python -m pip install -r requirements.txt
python scripts/cafa.py demo

# TA-ESM2 로컬 테스트 학습 (ESM2 8M, 5 epoch)
cd ../ta-esm2
git lfs pull
pip install -r requirements.txt
python local_train.py
```

---

## 10. 성과

- [목차로 돌아가기](#목차)

Kaggle CAFA 6 Protein Function Prediction에서 2,259팀 중 92위로 은메달을 받았습니다. 팀 최종 제출의 Private 점수는 0.38737입니다.

<p align="center">
  <img src="docs/images/cafa6_silver_medal_certificate.png" alt="Kaggle CAFA 6 은메달 증서(92위 / 2,259팀)" width="640">
</p>
