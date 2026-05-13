# Re:Space

**멀티모달 가구 추천과 실제 가구 기반 인테리어 이미지 생성을 통합한 개인화 인테리어 생성 시스템**

> 사용자의 추상적인 취향을 텍스트로 입력받아  
> 실제 존재하는 가구를 추천하고,  
> 선택된 가구가 그대로 반영된 인테리어 이미지를 생성함으로써  
> 인테리어 의사결정을 직관적으로 지원하는 end-to-end AI 파이프라인

---

## 📑 Presentation

프로젝트 전체 흐름과 결과는 아래 발표 자료에서 확인할 수 있습니다.

👉 [View Slides](./assets/ReSpace.pdf)

---

## 1. 프로젝트 개요 (Overview)

### 배경
- 1·2인 가구 증가와 함께 개인 취향을 반영한 인테리어 수요가 급증
- 기존 인테리어 서비스의 구조적 한계
  - 가구 커머스 플랫폼: 실제 가구 추천은 가능하나 배치 결과를 시각적으로 확인 불가
  - 생성형 인테리어 서비스: 분위기 이미지는 생성 가능하지만 실제 존재하지 않는 가구 사용
- 이로 인해 사용자는  
  **어떤 가구를 골라야 할지**와 **배치하면 어떤 분위기가 될지**를 동시에 판단하기 어려움

### 목표
- 사용자의 자연어 취향 입력을 기반으로  
  → 취향에 맞는 실제 가구를 추천하고  
  → 선택된 가구가 그대로 반영된 인테리어 이미지를 생성
- 입력 → 처리 → 출력 관점의 목표
  - **입력**: 방 타입, 분위기(mood), 가구 카테고리, 색상 선호
  - **처리**: 텍스트·이미지 임베딩 기반 멀티모달 가구 검색 및 하이브리드 유사도 계산
  - **출력**: 추천 가구 리스트 + 실제 가구 기반 인테리어 이미지

---

## 2. 문제 정의 (Problem Statement)

- 해결하고자 하는 문제  
  **추상적인 취향을 실제 가구 선택과 공간 배치로 연결하지 못하는 기존 인테리어 서비스의 단절**

- 대상
  - 인테리어 전문 지식이 없는 일반 사용자
  - 취향은 있지만 가구 선택과 배치 결과를 상상하기 어려운 사용자

- 핵심 문제
  1. 추상적 취향(예: cozy한 침실, 모던한 거실)을 기존 카테고리/필터로 표현하기 어려움
  2. 가구 추천과 인테리어 시각화가 분리되어 있어 의사결정으로 이어지지 않음
  3. 생성 이미지에 등장하는 가구가 실제 구매 가능한 가구가 아님

- 정량적 목표
  - 멀티모달 하이브리드 가구 추천 방식이 단일 모달 대비 추천 정확도 향상
  - 실제 가구 기반 이미지 생성으로 인테리어 의사결정 효용 증대

---

## 3. 전체 시스템 구조 (System Architecture)

## 3. System Architecture

### Overall Pipeline

![Workflow](./assets/workflow.png)

```text
┌──────────────────────────────┐
│          User Input          │
│ ───────────────────────────  │
│ • Room Type                  │
│ • Mood / Style (Text)        │
│ • Furniture Category & Color │
└───────────────┬──────────────┘
                │
                ▼
┌──────────────────────────────┐
│        Preprocessing         │
│ ───────────────────────────  │
│ • Natural language query     │
│   construction               │
│ • Style & constraint parsing │
└───────────────┬──────────────┘
                │
                ▼
┌──────────────────────────────┐
│     Model / Core Logic       │
│ ───────────────────────────  │
│ • Text Embedding             │
│   (text-embedding-3-large)   │
│ • Image Embedding (CLIP)     │
│ • Hybrid Similarity          │
│   (z-score + weighted fusion)│
│ • Top-k Retrieval (FAISS)    │
└───────────────┬──────────────┘
                │
                ▼
┌──────────────────────────────┐
│        Post-processing       │
│ ───────────────────────────  │
│ • User furniture selection   │
│ • Prompt construction        │
│   with constraints           │
└───────────────┬──────────────┘
                │
                ▼
┌──────────────────────────────┐
│            Output            │
│ ───────────────────────────  │
│ • Furniture recommendation   │
│   list                       │
│ • Interior image with        │
│   selected real furniture    │
│   (GPT-image-1)              │
└──────────────────────────────┘
```

### 주요 컴포넌트
- **Dataset**
  - IKEA Dataset 기반 실제 가구 이미지
  - GPT 기반 description 자동 생성으로 멀티모달 데이터 확장
- **Retrieval Engine**
  - 텍스트 임베딩 + 이미지 임베딩 결합
  - 정규화 및 가중치 기반 Hybrid Similarity
- **Image Generation**
  - 선택된 모든 가구의 형태·재질·색상을 유지한 채 인테리어 장면 생성
  - reference shot 기반 조명·톤·카메라 시점 제어
- **Service**
  - Frontend: React / Vite
  - Backend: FastAPI (가구 추천 API, 이미지 생성 API)

---

## 4. 기술 스택 (Tech Stack)

### Backend / Core
- **Language**: Python
- **Framework**: FastAPI
- **Model / Algorithm**:
  - Text Embedding: OpenAI `text-embedding-3-large`
  - Image Embedding: CLIP (ViT-based)
  - Retrieval: FAISS (Top-k similarity search)
  - Similarity Fusion: z-score normalization + weighted fusion
  - Image Generation: OpenAI `GPT-image-1`

### System / Infra
- **OS**: Linux (Ubuntu 22.04)
- **Hardware (CPU / GPU)**:
  - CPU-based inference for retrieval
  - GPU-based image generation (external API)
- **Container / Deployment**:
  - Backend API: FastAPI
  - Frontend: React + Vite
  - RESTful API communication (HTTP / JSON)

### Data / Storage
- **Dataset**:
  - IKEA Dataset (real furniture images)
- **DB / File Format**:
  - FAISS vector index
  - Image files (PNG/JPG)
  - Metadata (JSON)

---

## 5. 데이터 설명 (Dataset)

### 데이터 출처
- IKEA Dataset  
  https://github.com/valexande/IKEA-Dataset

### 데이터 규모
- 총 **11,499개**의 실제 가구 이미지
- 각 가구는 고유 ID를 가지며 단일 이미지 기반으로 구성

### 입력 / 출력 형태
- **입력**
  - 가구 이미지 (단일 뷰)
  - 사용자 자연어 쿼리 `{mood} + {color} + {category}`
- **출력**
  - Top-k 추천 가구 이미지
  - 선택된 가구를 반영한 인테리어 이미지

### 전처리 방식
1. GPT 기반 자동 description 생성  
   - Overall impression
   - Category
   - Style
   - Materials & Color
2. Text description → 텍스트 임베딩 변환
3. 가구 이미지 → CLIP 이미지 임베딩 변환
4. 텍스트 / 이미지 임베딩을 동일 index로 정렬하여 저장

| 항목 | 설명 |
|----|----|
| 데이터 수 | 11,499 가구 이미지 |
| 입력 형태 | 가구 이미지, 자연어 텍스트 |
| 출력 형태 | 추천 가구 리스트, 인테리어 이미지 |
| 전처리 | GPT description 생성 + 임베딩 + FAISS 인덱싱 |

---

## 6. 핵심 방법론 (Methodology)

### 핵심 아이디어
- **추상적인 텍스트 취향을 실제 가구 선택으로 연결**
- 텍스트 기반 의미 유사성과 이미지 기반 시각적 유사성을 **멀티모달로 결합**
- 추천된 *실제 가구*를 그대로 제약 조건으로 사용해 이미지 생성

---

### 1) Multimodal Furniture Representation
- 각 가구에 대해 두 가지 표현을 동시에 사용
  - **Text embedding**: 스타일, 분위기, 의미적 속성
  - **Image embedding**: 형태, 재질, 색감 등 시각적 속성

---

### 2) Hybrid Similarity Computation
- 텍스트 유사도와 이미지 유사도의 분포 차이를 해결하기 위해
  - z-score 정규화 적용
  - sigmoid scaling으로 score 안정화
- 최종 유사도는 가중합으로 계산

\[
S(q, i) = w_{text} \cdot \hat{S}_{text}(q, i) + w_{img} \cdot \hat{S}_{img}(q, i)
\]

- 기본 가중치 설정:  
  - Text: 0.4  
  - Image: 0.6  

---

### 3) Top-k Retrieval
- FAISS 기반 벡터 검색으로 대규모 가구 데이터셋에서
  빠른 Top-k 추천 수행
- 유사도 하한(threshold)을 설정하여
  조건과 무관한 가구 추천을 방지

---

### 4) Constraint-based Interior Image Generation
- 사용자가 선택한 모든 가구를 **필수 제약 조건**으로 사용
- 다음 조건을 프롬프트에 명시
  - 모든 가구 포함
  - 원본 형태·재질·색상 유지
  - 자연스러운 배치
  - reference shot 기반 조명·톤·카메라 시점
- 이를 통해 단순 스타일 이미지가 아닌
  **실제 의사결정에 활용 가능한 인테리어 이미지** 생성

---

## 7. 실험 및 결과 (Experiments & Results)

### 결과
- TestSet: 50 query (Style-Color-Category)
- 평가 시나리오
  1) CLIP 이미지 임베딩 기반 단일 모달(unimodal image) 추천
  2) 텍스트 임베딩(OpenAI text-embedding-3-large) 기반 단일 모달(unimodal text) 추천
  3) 텍스트·이미지 임베딩 병합(multi-modal) 추천 (정규화 X)
  4) 텍스트·이미지 임베딩 병합(multi-modal) 추천 (정규화 O, z-score + scaling)

| Metric | ① (Image) | ② (Text) | ③ (Multi-modal, no norm) | ④ (Multi-modal, z-score + scaling) |
|------|-----------|----------|--------------------------|------------------------------------|
| Accuracy | 67.4% | 51.5% | 73.2% | 79.1% |

- 인사이트: 텍스트·이미지 임베딩을 정규화 후 병합(z-score + scaling)한 ④가 최상 정확도(79.1%)를 기록해 멀티모달 + 정규화 전략이 효과적임을 확인


---

## 8. 프로젝트 구조 (Directory Structure)

```
.
├── dataset/                  # 가구 이미지·텍스트 원본 데이터
├── embeddings/               # 생성된 임베딩/인덱스 산출물
│   ├── file_mapping.json
│   ├── text_embeddings.npy
│   ├── text_index.faiss
│   ├── image_embeddings.npy
│   └── image_index.faiss
├── backend/                  # FastAPI 백엔드 (main.py, search_engine.py, image_gen.py)
├── frontend/                 # Vite + React 웹 UI (src/App.jsx, src/pages/*)
├── scripts/                  # 데이터 준비/임베딩 생성 유틸
│   ├── text_embedding.py
│   ├── image_embedding.py
│   ├── build_image_index.py
│   ├── image_description.py
│   └── setup_conda.sh
├── shot/                     # 이미지 생성 시 참고용 샘플 샷
├── requirements.txt
├── QUICK_START.md
└── README.md
```

---

## 9. 한계점 및 향후 계획 (Limitations & Future Work)

### 한계점 (Limitations)

- **공간 구조 이해의 한계**  
  현재 시스템은 사용자의 텍스트 입력과 가구의 시각적 특성을 중심으로 동작하며,  
  실제 방의 크기, 도면, 치수, 창문·문 위치 등 **정확한 공간 구조 정보는 반영하지 못함**.  
  이로 인해 현실적인 배치 제약(동선, 크기 충돌 등)을 완전히 고려하기 어렵다.

- **단일 이미지 기반 가구 표현**  
  IKEA Dataset은 각 가구당 단일 이미지로 구성되어 있어,  
  다양한 각도나 실제 사용 환경에서의 모습까지 반영하는 데 한계가 있다.


- **2D 이미지 결과에 한정**  
  최종 결과물은 2D 인테리어 이미지로 제공되며,  
  사용자가 공간을 자유롭게 탐색하거나 실제 배치감을 체험하기에는 제약이 있다.

---

### 향후 개선 방향 (Future Work)

- **공간 도면 및 치수 정보 반영**  
  평면도 이미지 또는 방 크기 입력을 받아 공간 구조를 인식하고,  
  가구 크기·비율·동선을 고려한 현실적인 자동 배치로 확장할 계획이다.

- **데이터셋 확장 및 정교화**  
  IKEA 외 다양한 브랜드와 가격대의 가구를 포함하고,  
  크기, 재질, 가격, 스타일 태그 등 세부 메타데이터를 추가하여  
  추천 정확도와 실용성을 강화할 수 있다.

- **사용자 피드백 기반 추천 고도화**  
  사용자의 선택 기록과 선호도를 반영한 개인화 학습을 통해  
  반복 사용 시 점점 정교해지는 추천 시스템으로 발전 가능하다.


---

### 확장 아이디어 (Extension Ideas)

- **3D / AR 기반 인테리어 시각화**  
  2D 이미지 생성에서 나아가 3D 모델 또는 AR을 활용해  
  사용자가 실제 공간에서 가구 배치를 체험할 수 있는 기능으로 확장 가능하다.

- **커머스 플랫폼 연동**  
  추천 가구를 바로 구매로 연결하거나,  
  다양한 가구 플랫폼과 연계하여 실질적인 비즈니스 가치 창출이 가능하다.

- **대규모 공간 AI로의 확장**  
  주거 공간을 넘어 오피스, 상업 공간, 전시 공간 등  
  더 큰 규모의 공간 설계 및 자동 배치 문제로 확장할 수 있다.
