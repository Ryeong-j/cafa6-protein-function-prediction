# TA-ESM2 (Taxonomy-Aware ESM2)

단백질 언어 모델 ESM2의 서열 표현에 생물 분류 계층 7단계를 Cross-Attention으로 결합해 GO 용어 40,122개를 예측하는 모델입니다. 팀 파이프라인의 네 갈래 중 서열 + 계통 브랜치입니다.

| 항목 | 내용 |
|---|---|
| 담당 | 홍\*승(TA-ESM2 설계), 정성령(TA-ESM2 공동 설계, ML 엔지니어링) |
| 원본 저장소 | [Hongjiseung-ROK/taxonomy_aware_ESM2](https://github.com/Hongjiseung-ROK/taxonomy_aware_ESM2)를 커밋 기록째 이 폴더로 옮겼습니다. |
| 커밋 기록 | 원본은 팀장 계정 하나로 커밋되어 있어, 커밋만으로는 파일별 작성자가 구분되지 않습니다. |

<p align="center">
  <img src="../docs/images/ta-esm2.svg" alt="TA-ESM2 모델 구조" width="880">
</p>

## 모델 구조

| 구성 | 처리 |
|---|---|
| 서열 인코더 | ESM2가 아미노산 서열(최대 1,024 토큰)을 읽습니다.<br>어텐션의 query·value에만 LoRA(rank 8, alpha 32, dropout 0.1)를 붙이고,<br>LoRA를 쓰지 않으면 백본 전체를 고정합니다. |
| 계통 인코더 | 문·강·목·과·속·종·아종 7단계 인덱스를 단계별 Embedding(128차원)으로 바꾸고<br>ESM2 은닉 크기로 투영합니다. |
| 결합 | 서열 표현을 Query, 계통 표현을 Key·Value로 하는 8-head Cross-Attention 뒤에<br>잔차 연결과 LayerNorm을 둡니다. |
| 출력 | 실제 서열 위치만 평균(Masked Mean Pooling)하고,<br>Linear 층으로 GO 40,122개의 로짓을 냅니다. |

모델 코드는 모두 `src/model.py`에 있습니다. ESM2 은닉 크기(H)는 650M 모델이 1280, 8M 모델이 320입니다.

## 학습과 평가

| 항목 | 내용 |
|---|---|
| 정답 레이블 | GO 조상 희소 행렬(`go_ancestor_matrix.npz`)로<br>주석 용어의 조상까지 정답을 넓힙니다(true path rule). |
| 손실 | 오답이 압도적으로 많은 다중 레이블 문제라<br>Asymmetric Loss(`gamma_neg 4`, `gamma_pos 0`, `clip 0.05`)를 씁니다. |
| 최적화 | AdamW, CosineAnnealingWarmRestarts(`T_0 10`),<br>AMP(autocast + GradScaler)를 씁니다. |
| 평가 | `IA.tsv`의 정보량으로 가중한 precision·recall을<br>임계값 101개(0.00–1.00)에서 GPU로 계산해 Weighted F-max를 구합니다.<br>epoch 3·10·15·20에 검증 손실이 가장 낮은 모델을 평가하고,<br>F-max가 가장 높은 모델은 따로 저장합니다. |
| 기록 | epoch마다 `train_loss`·`val_loss`·`lr`·`epoch_time`을,<br>평가 때마다 `weighted_fmax`를 MLflow에 남깁니다. |

레이블 전파는 `src/dataset.py`, 손실은 `src/model.py`, 학습·평가·기록은 `src/train.py`에 있습니다.

Azure ML에서 학습한 기록(발표 10쪽)을 보면 검증 Weighted F-max가 epoch 15에 약 0.275까지 오른 뒤 epoch 20까지 유지됐습니다. 이 값은 `train.py` 안의 GPU 근사 계산이라 공식 `cafaeval` 점수나 Kaggle 점수와 다를 수 있습니다.

<p align="center">
  <img src="../docs/images/ta-esm2-mlflow.png" alt="Azure ML에서 MLflow로 기록한 TA-ESM2 학습 지표" width="880">
</p>

## 데이터

`dataset/`의 큰 파일은 Git LFS로 관리합니다.

| 폴더 | 내용 |
|---|---|
| `learning_superset/` | 학습 서열 121,098개, 주석 666,575행 |
| `validation_superset/` | 검증 서열 10,542개, 주석 54,662행 |
| `taxon_embedding/` | `species_vectors.tsv`(TaxID 14,756개 → 정수 7개), 단계별 어휘 `vocab/` |
| `go_info/` | `go-basic.obo`, GO 조상 행렬, 용어 매핑 |
| `IA.tsv` | GO 용어별 정보량 |

## 폴더 구성

```
ta-esm2/
├── azure_ml_taxonomy_aware_submit.ipynb  # Azure ML 학습 Job 제출
├── local_train.py                        # 로컬 테스트 실행(ESM2 8M, 5 epoch)
├── model_analysis.py                     # Cross-Attention 맵 히트맵
├── requirements.txt
├── src/
│   ├── model.py                  # TaxonomyAwareESM, AsymmetricLoss
│   ├── dataset.py                # 토큰화, 계통 벡터, 레이블 전파
│   ├── train.py                  # 학습 루프, GPU Weighted F-max, MLflow 기록
│   ├── asymmetric_loss.py        # IA 가중치 로더 등 손실·평가 보조
│   ├── build_go_vocab.py         # GO OBO → go_terms.json
│   ├── build_taxonomy_vocab.py   # FASTA의 TaxID → 단계별 어휘
│   ├── vectorize_species.py      # TaxID → 정수 7개 벡터
│   ├── cafa_evaluator_driver.py  # 공식 CAFA 평가 도구 실행
│   ├── visualize_*.py            # 계층 임베딩 PCA 시각화
│   ├── go_terms.json             # GO 용어 → 인덱스(40,122개)
│   ├── mlflow.db                 # 로컬 테스트 실행 MLflow 기록
│   └── CAFA-evaluator-PK/        # CAFA 평가 도구(외부 저장소 분기본)
└── dataset/                      # 학습·검증 데이터(대용량 파일은 Git LFS)
```

## 실행 방법

아래 명령은 이 폴더(`ta-esm2/`)에서 실행합니다.

### 1. 설치와 데이터 받기

```bash
git lfs install
git lfs pull                      # dataset/ 의 대용량 파일
pip install -r requirements.txt
pip install ete3                  # 계통 어휘를 다시 만들 때만 필요(requirements.txt에 없음)
```

### 2. 로컬 테스트 (ESM2 8M)

```bash
python local_train.py
```

`src/`에서 `train.py`를 ESM2 8M(`facebook/esm2_t6_8M_UR50D`), 5 epoch, batch 64로 실행합니다. 결과는 `outputs/`, MLflow 기록은 `mlruns/`에 쌓입니다.

### 3. 전체 학습

```bash
python src/train.py \
  --data_path dataset \
  --esm_model_name facebook/esm2_t33_650M_UR50D \
  --epochs 20 --batch_size 64 --lr 1e-4 --min_lr 1e-6 \
  --T_0 10 --T_mult 1 \
  --gamma_neg 4 --gamma_pos 0 --clip 0.05 \
  --lora_rank 8 \
  --output_dir outputs --mlflow_dir mlruns

mlflow ui --backend-store-uri ./mlruns     # 학습 기록 보기
```

`outputs/`에는 검증 손실이 가장 낮은 `best_model_loss.pth`, F-max가 가장 높은 `best_model_fmax.pth`, 마지막 `latest_model.pth`와 평가 epoch별 예측·지표 TSV가 저장됩니다. 저장소에 든 로컬 테스트 기록은 `mlflow ui --backend-store-uri sqlite:///src/mlflow.db`로 볼 수 있습니다.

### 4. Azure ML로 학습 제출

`azure_ml_taxonomy_aware_submit.ipynb`를 엽니다.

- 환경변수 `AZURE_TENANT_ID`를 설정하고 브라우저 로그인으로 인증합니다.
- 노트북과 같은 폴더에 Azure ML 워크스페이스 `config.json`을 둡니다(`MLClient.from_config`, `.gitignore` 대상).
- 노트북 안의 데이터 자산, 컴퓨트 클러스터, 환경 이름을 자신의 워크스페이스에 맞게 바꿉니다.
- `azure-ai-ml`, `azure-identity` 패키지가 필요합니다(requirements.txt에 없음).

노트북은 `src/`를 코드 스냅샷으로 올리고, 데이터 자산을 입력으로 연결하고, 등록된 환경(`cafa6-torch-env`)으로 command job을 제출합니다.

### 5. 데이터 전처리 다시 만들기 (선택)

```bash
python src/build_taxonomy_vocab.py --input_fasta <FASTA 파일들> --output_dir <vocab 폴더>
python src/vectorize_species.py --vocab_dir <vocab 폴더> --output_dir <출력 폴더>
python src/build_go_vocab.py     # 현재 폴더(또는 go/)의 go-basic.obo → src/go_terms.json
```

`ete3`는 처음 실행할 때 NCBI Taxonomy DB를 내려받습니다.

### 6. 분석

```bash
python src/visualize_model.py --model_path outputs/best_model_fmax.pth \
  --vector_path dataset/taxon_embedding/species_vectors.tsv --output_dir outputs
```

## 참고

- `--use_lora`는 `argparse`의 `type=bool`이라 `False`를 넘겨도 `True`가 됩니다. LoRA를 끄려면 코드를 고쳐야 합니다.
- `src/model.py`의 `AsymmetricLoss`는 정보량 가중치를 받을 수 있지만, 현재 `train.py`는 정보량을 평가(Weighted F-max)에만 씁니다.
- `model_analysis.py`는 `TaxonomyAwareESM(..., freeze_backbone=True)`로 모델을 만드는데, 지금의 `src/model.py` 생성자에는 이 인자가 없어 고쳐야 실행됩니다.
- `cafa_evaluator_driver.py`는 정답 파일을 `<data_dir>/validation/validation_superset_term.tsv`에서 찾습니다. 이 폴더 이름(`validation_superset/`)과 다르니 맞춰서 씁니다.
- 학습 스크립트의 기본 모델은 ESM2 650M이고, 제출 노트북에는 ESM2 8M이 설정되어 있습니다.

## 출처

- 대회: [Kaggle CAFA 6 Protein Function Prediction](https://www.kaggle.com/competitions/cafa-6-protein-function-prediction)
- 사전학습 모델: ESM2(Meta AI, Hugging Face `facebook/esm2_t33_650M_UR50D`, `facebook/esm2_t6_8M_UR50D`)
- 평가 도구: `src/CAFA-evaluator-PK/`는 [BioComputingUP/CAFA-evaluator](https://github.com/BioComputingUP/CAFA-evaluator)의 분기본이며 GPL-3.0(`src/CAFA-evaluator-PK/LICENCE.md`)을 따릅니다.
- 라이선스: 원본 저장소에는 프로젝트 라이선스 파일이 없습니다(평가 도구 제외).
