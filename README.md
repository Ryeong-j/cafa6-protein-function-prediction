# TA-ESM2 (Taxonomy-Aware ESM2) — 생물 계통 정보를 결합한 단백질 기능(GO) 예측 모델

> 🏆 Kaggle CAFA 6 Silver Medal (2,259팀 중 92위) · 📅 최종 발표 2026-01-05 · 🏫 MS AI School 8기 2차 프로젝트 · 👥 팀 「Az의 마법사」 5명

## 프로젝트 소개

[Kaggle CAFA 6](https://www.kaggle.com/competitions/cafa-6-protein-function-prediction)는 단백질의 아미노산 서열에서 Gene Ontology(GO) 용어(BP·CC·MF)를 예측하는 대회입니다. GO 용어는 4만 개가 넘고 서로 부모·자식 관계(DAG)로 이어져 있으며, 단백질 하나의 후보 용어 중 99.5% 이상이 오답일 만큼 정답이 드뭅니다. 평가는 희귀한 용어에 가중치를 주는 Weighted F-max로 합니다.

같은 서열이라도 어떤 생물의 단백질인지에 따라 기능이 달라질 수 있습니다. 그래서 이 프로젝트는 서열과 함께 **생물 계통(Taxonomy) 정보**를 모델에 넣었습니다. 단백질 언어 모델 ESM2가 만든 서열 임베딩을 Query로, 7단계 분류 계층 임베딩을 Key/Value로 쓰는 **Cross-Attention**으로 둘을 결합한 모델이 TA-ESM2입니다.

팀 전체로는 Diamond + LMDB 상동성 검색, InterPro, Foldseek 3D 구조 검색 같은 여러 구성 요소를 앙상블로 묶는 전략을 썼습니다. 이 저장소에는 그중 **TA-ESM2의 데이터 준비, 학습, 평가, 분석 코드**가 들어 있습니다.

## 주요 기능

- **계통 인지 모델** (`src/model.py`): 문·강·목·과·속·종·아종 7개 계층마다 따로 둔 임베딩(128차원)을 ESM2 은닉 크기로 투영합니다. 그다음 8-head Cross-Attention, 잔차 연결과 LayerNorm, Masked Mean Pooling을 거쳐 GO 용어 40,122개의 로짓을 냅니다.
- **LoRA 미세조정**: ESM2 어텐션의 `query`·`value`에만 LoRA 어댑터(rank 8, alpha 32, dropout 0.1)를 붙입니다. LoRA를 쓰지 않으면 백본 전체를 고정합니다.
- **GO 계층 레이블 전파** (`src/dataset.py`): 조상 관계 희소 행렬(`go_ancestor_matrix.npz`, CSR)로, 주석된 용어의 조상 용어까지 정답 레이블을 넓힙니다(true path rule).
- **불균형 대응 손실**: 오답이 압도적으로 많은 다중 레이블 문제라서 Asymmetric Loss(`γ_neg=4`, `γ_pos=0`, `clip=0.05`)를 씁니다.
- **CAFA 방식 평가** (`src/train.py`): `IA.tsv`의 정보량(IC)으로 가중한 precision·recall을 임계값 0.00~1.00(101단계)에서 GPU로 스트리밍 계산해 Weighted F-max를 구합니다. epoch 3·10·15·20마다 검증 손실이 가장 낮은 모델을 평가하고, F-max가 가장 높은 모델은 따로 저장합니다. 공식 평가 도구(`src/CAFA-evaluator-PK`)를 실행하는 드라이버도 들어 있습니다.
- **Azure ML 학습 파이프라인** (`azure_ml_taxonomy_aware_submit.ipynb`): `src/`를 코드 스냅샷으로 올려 command job을 제출하고, 데이터는 data asset으로 마운트합니다. 발표자료 5쪽에 따르면 Compute Cluster는 최소 노드 0, 유휴 2분 뒤 자동 축소로 설정해 쓰지 않을 때는 비용이 들지 않게 했습니다. loss, lr, weighted F-max는 MLflow로 기록합니다.
- **해석 도구**: 계층별 임베딩 PCA 시각화(`src/visualize_model.py` 등)와 Cross-Attention 맵 히트맵(`model_analysis.py`)을 제공합니다.

## 시스템 구조

```mermaid
flowchart TB
    subgraph DATA["① 데이터 준비"]
        FASTA["UniProt FASTA<br/>헤더의 OX=TaxID"] --> TAXV["build_taxonomy_vocab.py<br/>NCBI Taxonomy(ete3) → 계층별 어휘"]
        TAXV --> VEC["vectorize_species.py<br/>species_vectors.tsv: TaxID → 정수 7개"]
        OBO["go-basic.obo"] --> GOV["build_go_vocab.py<br/>go_terms.json (40,122개)"]
        ANC["go_ancestor_matrix.npz"] --> PROP["dataset.py<br/>조상 용어로 레이블 전파"]
    end

    subgraph MODEL["② TaxonomyAwareESM (src/model.py)"]
        SEQ["아미노산 서열<br/>(최대 1,024 토큰)"] --> ESM["ESM2 + LoRA<br/>(query·value, r=8)"]
        TAX["계통 벡터 (B, 7)"] --> EMB["계층별 Embedding ×7 (128차원)<br/>→ Linear 투영 (H)"]
        ESM -->|"Query (B, L, H)"| XATT["Cross-Attention (8 heads)"]
        EMB -->|"Key / Value (B, 7, H)"| XATT
        XATT --> NORM["Residual + Dropout + LayerNorm"]
        NORM --> POOL["Masked Mean Pooling"]
        POOL --> HEAD["Linear → GO 40,122개 로짓"]
    end

    subgraph TRAIN["③ 학습·평가 (Azure ML Job)"]
        LOSS["Asymmetric Loss<br/>AMP · AdamW · CosineAnnealingWarmRestarts"]
        EVAL["IC 가중 Weighted F-max<br/>(epoch 3·10·15·20)"]
        LOG["MLflow 기록 · 체크포인트 저장"]
    end

    VEC --> TAX
    GOV -.->|"출력 차원"| HEAD
    PROP -->|"정답 레이블"| LOSS
    HEAD --> LOSS --> EVAL --> LOG
```

`H`는 ESM2 은닉 크기입니다(650M 모델은 1280, 8M 모델은 320).

## 기술 스택

| 구분 | 기술 |
|---|---|
| 언어 | Python |
| 모델 | PyTorch, Hugging Face Transformers(ESM2 `facebook/esm2_*`), PEFT(LoRA) |
| 데이터 처리 | Biopython, pandas, NumPy, SciPy(희소 행렬), goatools(GO OBO), ete3(NCBI Taxonomy) |
| 학습 | AMP(`autocast` + `GradScaler`), AdamW, CosineAnnealingWarmRestarts |
| 평가 | CAFA-evaluator(`cafaeval`), IC 가중 Weighted F-max |
| 실험 관리 | MLflow |
| 클라우드 | Azure Machine Learning(Compute Cluster, Data Asset, Environment, Job), Azure Blob Storage, Azure Storage Explorer |
| 시각화 | matplotlib, seaborn, scikit-learn(PCA), adjustText |

## 결과

- 🥈 **Kaggle CAFA 6 Protein Function Prediction — Silver Medal, 2,259팀 중 92위** (2026-06-02 수여, 팀 최종 제출 기준)

<p align="center">
  <img src="docs/images/cafa6_silver_medal_certificate.png" alt="Kaggle CAFA 6 Protein Function Prediction 은메달 증서 — 2,259팀 중 92위" width="640">
</p>

- **TA-ESM2 학습 기록**: Azure ML에서 MLflow로 남긴 기록을 보면, 검증 Weighted F-max가 epoch 3부터 계속 올라 epoch 15에 약 0.275에 이른 뒤 epoch 20까지 그 값을 유지했습니다. 같은 기간 검증 손실도 줄었습니다(발표자료 10쪽 그래프를 읽은 값). 이 F-max는 `train.py` 안에서 GPU로 계산한 근사값이라, 공식 `cafaeval` 점수나 Kaggle 점수와 다를 수 있습니다.
- **계통 임베딩 분석**: 학습된 계층별 임베딩을 PCA로 보면, 인간·오랑우탄처럼 같은 목(Order)에 속하는 종은 목 벡터가 가깝게 모였습니다. 같은 사람과(Hominidae)인 인간과 오랑우탄은 과 벡터가 일치했고, 속(Genus)부터는 종마다 벡터가 분리됐습니다. 임베딩이 무작위가 아니라 실제 계통 구조를 학습했다는 뜻입니다(발표자료 52~56쪽).

## 나의 역할 (정성령)

팀에서 **AI 엔지니어(모델 설계·학습)**를 맡았습니다.

- **TA-ESM2 공동 설계**: 팀장과 함께, ESM2 서열 임베딩에 7단계 생물 계통 정보를 Cross-Attention으로 결합하는 구조를 설계했습니다.
- **ML 엔지니어링**: Azure ML GPU 클러스터에서 학습을 돌리고, 20회가 넘는 하이퍼파라미터 실험을 MLflow로 추적했습니다.
- **학습 결과 검증**: 잠재 임베딩을 PCA로 시각화해, 과(Family)·속(Genus) 수준에서 종이 나뉘는 것을 확인했습니다.

> 원본 저장소는 팀장 계정 하나로 커밋되어 있어, 커밋 기록만으로는 파일별 작성자가 구분되지 않습니다.

## 폴더 구조

```
├── azure_ml_taxonomy_aware_submit.ipynb  # Azure ML 학습 Job 제출 노트북
├── local_train.py                        # 로컬 테스트 실행(ESM2 8M, 5 epoch)
├── model_analysis.py                     # Cross-Attention 맵 히트맵 분석
├── requirements.txt
├── src/
│   ├── model.py                  # TaxonomyAwareESM, AsymmetricLoss
│   ├── dataset.py                # ProteinTaxonomyDataset (토큰화, 계통 벡터, 레이블 전파)
│   ├── train.py                  # 학습 루프, GPU Weighted F-max 평가, MLflow 기록
│   ├── asymmetric_loss.py        # IA 가중치 로더(load_ia_weights) 등 손실·평가 보조 모듈
│   ├── build_go_vocab.py         # GO OBO → go_terms.json
│   ├── build_taxonomy_vocab.py   # FASTA의 TaxID → 계층별 어휘
│   ├── vectorize_species.py      # TaxID → 7개 정수 벡터(species_vectors.tsv)
│   ├── cafa_evaluator_driver.py  # 공식 CAFA 평가 도구 실행 드라이버
│   ├── visualize_*.py            # 계층 임베딩 PCA 시각화
│   ├── go_terms.json             # GO 용어 → 인덱스(40,122개)
│   ├── mlflow.db                 # 로컬 테스트 실행 MLflow 기록
│   └── CAFA-evaluator-PK/        # CAFA 평가 도구(외부 저장소 분기본)
├── dataset/                      # 학습 데이터(대용량 파일은 Git LFS)
│   ├── learning_superset/        # 학습: 서열 121,098개, 주석 666,575행
│   ├── validation_superset/      # 검증: 서열 10,542개, 주석 54,662행
│   ├── taxon_embedding/          # species_vectors.tsv(TaxID 14,756개), vocab/
│   ├── go_info/                  # go-basic.obo, 조상 행렬, 용어 매핑
│   └── IA.tsv                    # GO 용어별 정보량(IC)
└── docs/images/                  # 대회 증서 이미지
```

## 실행 방법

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

저장소에 들어 있는 로컬 테스트 기록(`src/mlflow.db`)은 `mlflow ui --backend-store-uri sqlite:///src/mlflow.db`로 볼 수 있습니다.

`outputs/`에는 `best_model_loss.pth`(검증 손실 최저), `best_model_fmax.pth`(F-max 최고), `latest_model.pth`, epoch별 예측과 지표 TSV가 저장됩니다.

### 4. Azure ML로 학습 제출

`azure_ml_taxonomy_aware_submit.ipynb`를 엽니다.

- 환경변수 `AZURE_TENANT_ID`를 설정합니다. 브라우저 로그인으로 인증합니다.
- 노트북과 같은 폴더에 Azure ML 워크스페이스 `config.json`을 둡니다(`MLClient.from_config`, `.gitignore` 대상).
- 노트북 안의 데이터 자산, 컴퓨트 클러스터, 환경 이름을 자신의 워크스페이스에 맞게 바꿉니다.
- `azure-ai-ml`, `azure-identity` 패키지가 필요합니다(requirements.txt에 없음).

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

### 참고

- `--use_lora`는 `argparse`의 `type=bool`이라 `False`를 넘겨도 `True`가 됩니다. LoRA를 끄려면 코드를 고쳐야 합니다.
- `src/model.py`의 `AsymmetricLoss`는 IC 가중치를 받을 수 있지만, 현재 `train.py`는 IC 가중치를 평가(Weighted F-max)에만 씁니다.
- `model_analysis.py`는 `TaxonomyAwareESM(..., freeze_backbone=True)`로 모델을 만드는데, 지금의 `src/model.py` 생성자에는 이 인자가 없어 수정해야 실행됩니다.
- `cafa_evaluator_driver.py`는 정답 파일을 `<data_dir>/validation/validation_superset_term.tsv`에서 찾습니다. 이 저장소의 폴더 이름(`validation_superset/`)과 다르니 맞춰서 쓰세요.

## 팀 & 크레딧

**MS AI School 8기 2차 프로젝트 · 팀 「Az의 마법사」** (역할은 발표자료 11쪽 기준)

| 이름 | 역할 |
|---|---|
| 홍*승 (팀장) | 데이터 전처리 및 검증, TA-ESM2 설계, 데이터 역방향 분석, 벤치마킹 파이프라인 설계 |
| 고*름 | 바이오 데이터 분석, InterPro 파이프라인 설계, 데이터 신뢰도 지표 변환, 앙상블 전략 구성 |
| **정성령** | **TA-ESM2 공동 설계, ML 엔지니어링, 구조 설계** |
| 이*현 | 3D 구조 데이터 분석 및 파이프라인 설계, 앙상블 전략 수립 및 구현 |
| 조*아 | 앙상블 컴포넌트 구현 |

- **원본 저장소**: [Hongjiseung-ROK/taxonomy_aware_ESM2](https://github.com/Hongjiseung-ROK/taxonomy_aware_ESM2) (홍*승). 이 저장소는 원본을 커밋 기록째 가져와 README를 다시 정리한 사본입니다.
- **대회**: [Kaggle — CAFA 6 Protein Function Prediction](https://www.kaggle.com/competitions/cafa-6-protein-function-prediction)
- **사전학습 모델**: ESM2(Meta AI, Hugging Face `facebook/esm2_t33_650M_UR50D`, `facebook/esm2_t6_8M_UR50D`)
- **평가 도구**: `src/CAFA-evaluator-PK/`는 [BioComputingUP/CAFA-evaluator](https://github.com/BioComputingUP/CAFA-evaluator)의 분기본이며 GPL-3.0 라이선스(`src/CAFA-evaluator-PK/LICENCE.md`)를 따릅니다.
- **라이선스**: 원본 저장소에는 프로젝트 라이선스 파일이 없습니다(위 평가 도구는 제외).
