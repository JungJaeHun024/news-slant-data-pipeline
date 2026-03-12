# 📰 News Slant Data Pipeline (뉴스 정치 편향성 분석 데이터 파이프라인)

## 📌 프로젝트 개요
비정형 텍스트 데이터(뉴스 기사)를 분석하여 정치적 편향성(Slant)을 수치화하고, 이를 비즈니스 의사결정에 활용할 수 있는 **SQL 기반 데이터 마트(Data Mart)**로 구축하는 End-to-End 데이터 파이프라인 프로젝트입니다.

단순한 모델링에 그치지 않고, 데이터 추출(Extract), 가공(Transform), 데이터베이스 적재(Load) 및 최종 마트 생성까지 데이터 엔지니어링(AE) 관점의 전체 워크플로우를 자동화했습니다.

## 🏗️ 아키텍처 및 파이프라인 흐름 (Data Flow)

본 파이프라인은 크게 3단계의 프로세스로 구성되어 있습니다.

1. **Step 01: 형태소 분석 및 통계 기반 지수 산출 (`logodds_pipeline`)**
   - **Bareun(바른)** 형태소 분석기를 활용한 명사 추출 및 불용어 처리
   - **Log-Odds Ratio**를 활용하여 진보/보수 배경 코퍼스 대비 단어 등장 확률비 계산
2. **Step 02: 딥러닝 문맥 임베딩 및 유사도 연산 (`kosbert_pipeline`)**
   - **KoSBERT** 모델을 활용하여 기사 본문을 768차원 벡터로 임베딩 (512 토큰 청킹)
   - 국회의원 발언 코퍼스 기준점과의 **Cosine Similarity(코사인 유사도)** 측정
3. **Step 03: 데이터 정규화 및 SQL 데이터 마트 구축 (`slant_integration_mart`)**
   - 두 가지 지수를 `QuantileTransformer`로 동일한 스케일(-1 ~ 1)로 정규화 후 가중합(Ensemble)
   - 처리된 데이터를 **SQLite DB**에 적재하고, **SQL 쿼리**를 통해 성향별 기사 통계 마트(View) 생성

## 🛠️ 기술 스택 (Tech Stack)
- **Data Engineering:** Python, SQLite, SQL, Pandas
- **NLP & ML:** KoSBERT (Sentence-Transformers), Bareun(바른), Scikit-learn
- **Environment:** Google Colab (Linux 기반 백그라운드 서버 가동 및 API 연동)

## 📁 디렉토리 구조 (Directory Structure)
```text
News-Slant-Pipeline/
├── data/
│   ├── raw/                 # 원본 뉴스 기사 데이터
│   ├── reference/           # 불용어 사전, 배경 빈도수, 의원 발언 코퍼스
│   └── processed/           # 단계별 산출물 및 최종 SQLite DB (news_slant_warehouse.db)
├── models/                  # 사전 학습된 Quantile Scaler 모델 (pkl)
├── notebooks/
│   ├── 01_logodds_pipeline.ipynb
│   ├── 02_kosbert_pipeline.ipynb
│   └── 03_slant_integration_mart.ipynb
├── requirements.txt         # 패키지 의존성 명세서
└── README.md