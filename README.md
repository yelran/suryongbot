###### 🏆 2025 성신여대 IT 경진대회 최우수상

# 성신여대 모집요강 기반 입시 정보 · 페이지 출처 제공 RAG 챗봇

<img width="1670" height="941" alt="표지_글자 없는 버전" src="https://github.com/user-attachments/assets/d5d1f157-b48a-423f-a704-854fa96ead93" />



<br>
<br>

---

## 📌 Project Overview
> **수룡이**는 성신여자대학교 2026학년도 수시 모집요강을 기반으로,
> 사용자의 질문에 **근거 문단과 페이지 출처를 함께 제공**하는 RAG(Retrieval-Augmented Generation) 챗봇입니다.

<br>

두꺼운 모집요강 PDF를 처음부터 끝까지 읽지 않아도, 문장 하나로 질문하면
관련 내용을 찾아 답변하고 "몇 페이지 근거인지"까지 알려줍니다.

<br>

---

## 🎯 Problem & Solution

### &ensp;[Problem]
- **기능 부재** — 학교 홈페이지에는 입시 정보를 대화형으로 찾아볼 수 있는 기능이 없음
- **번거로움** — 원하는 정보가 몇 페이지에 있는지 몰라 모집요강을 처음부터 훑어야 함
- **시간 소모** — 입시 정보를 빠르게 확인하고 싶은 수험생에게는 비효율적인 탐색 과정

<br>

### &ensp;[Solution]
- **대화형 챗봇** — 문장 형태의 질문으로 자연스럽게 입시 정보 탐색
- **RAG 기반 답변** — 모집요강 원문을 검색해 답변을 생성, 환각(hallucination) 최소화
- **페이지 출처 제공** — 답변의 근거가 된 페이지를 조건 검증 후 표기해 신뢰성 확보
- **추천 검색어 리스트** — 무엇을 물어야 할지 모르는 사용자를 위한 질문 예시 제공

<br>

---

## ✨ Key Features
- **대화형 RAG 챗봇** — GPT-4o 기반, 수시 모집요강 원문에 근거한 답변 생성
- **멀티쿼리 검색** — 질문 하나를 유사 질문 3~5개로 확장해 검색 recall 향상
- **조건부 출처 표기** — 5가지 검증 조건을 모두 만족할 때만 `<출처: p.xx>` 표기, 근거 없는 추측 방지
- **추천 검색어 리스트** — 예상 질문 리스트를 별도 벡터 DB로 구축해 빠르게 추천
- **안내형 UX** — 개인정보 미수집, 답변 정확도 한계 등을 첫 화면에 명시해 신뢰 확보

<br>

---

## ⚙️ Service Flowchart

<p align="center">
  <img width="500" height="800" alt="image" src="https://github.com/user-attachments/assets/a593f910-5ac3-48a1-944b-7236024524ad" />
</p>


<br>

---

## ⚛️ RAG Pipeline

### 1. 데이터 수집 & 전처리
- 2026 수시 모집요강 PDF 1~60p를 GPT로 텍스트만 추출 (표+텍스트 혼합 구조 → 텍스트로 통합)
- 비슷한 주제의 문장을 한 문단으로 묶고, 문단 끝마다 `<출처: p.xx>` 부착
- 문단 구분은 `\n\n` 한 줄 공백 기준
- 예상 질문 리스트(`questions_candidates.txt`)를 별도로 정리해 추천 검색어로 활용

  <br>

### 2️. 벡터 데이터베이스 구축
| 용도 | 임베딩 모델 | 벡터 DB | 비고 |
| --- | --- | --- | --- |
| 답변용 문단 (`documents.txt`) | `text-embedding-3-small` | LangChain + FAISS (`index.faiss/pkl`) | 문서-인덱스 매핑 구조 |
| 추천 질문 리스트 | `text-embedding-3-small` | FAISS만 사용 (`recommend_*.npy/faiss`) | 구조가 단순해 LangChain 미사용, 코사인 유사도용 정규화 적용 |

<br>

### 3️. 멀티쿼리 검색
```python
retriever = MultiQueryRetriever.from_llm(
    retriever=vectorstore.as_retriever(search_kwargs={"k": 2}),
    llm=llm
)
```
- 사용자 질문 → LLM이 유사 질문 3~5개 생성
- (원 질문 + 유사 질문들) 각각에 대해 top-2 문단씩 검색 → 중복 제거 후 합쳐서 컨텍스트로 사용
- 단일 질문 검색보다 recall을 높여 관련 문단 누락 방지

  <br>
  

### 4️. 답변 생성
- 검색된 문단 + 제약 조건을 담은 프롬프트로 GPT 답변 생성
- 예: 학과명·전형명 없이 모집 인원을 물으면 명시해서 재질문하도록 유도 (오답 방지용 프롬프트)
- 하이퍼파라미터: `temperature=0.4`, `top_p=0.95`, `presence_penalty=0.6`, `frequency_penalty=0.3`

  
<br>

### 5️. 조건부 출처 표기
답변에 아무 문단이나 출처로 붙이지 않고, **5가지 조건을 모두 만족할 때만** 출처를 표기합니다.

| 조건 | 설명 |
| --- | --- |
| `POST_HOC_MIN_SCORE` | 후보 중 최대 코사인 유사도가 기준 미만이면 출처 미표기 |
| `POST_HOC_MIN_STD` | 상위 k개 점수의 표준편차가 기준 미만 → 랜덤 매칭으로 간주, 미표기 |
| `POST_HOC_MIN_ANSWER_LEN` | 답변 길이가 기준보다 짧으면 미표기 |
| `QDOC_MIN` / `ADOC_MIN` | 질문↔문단, 답변↔문단 최소 코사인 유사도 기준 |
| `TOP1_MARGIN` | 최고점과 2위 점수 차이가 기준 이상이어야 함 |



<br>

---

## Service Interface

<br>

<br>

| <img width="600" alt="챗봇 질문 리스트 추천" src="https://github.com/user-attachments/assets/9c702273-8149-4711-869d-ffd19d5985a8" /> | <img width="600" alt="챗봇 답변 화면" src="https://github.com/user-attachments/assets/87e277f0-dca7-4b82-9a00-61c792140dc0" /> |
|:---:|:---:|
| **질문 리스트 추천** | **챗봇 답변 화면** |

| <img width="600" alt="공통 FAQ" src="https://github.com/user-attachments/assets/3499a901-8d69-4e55-b6e7-cd4c43445a19" /> | <img width="600" alt="수시 FAQ" src="https://github.com/user-attachments/assets/02a0527e-8a11-4b8b-91b7-0cc3dc3e4239" /> |
|:---:|:---:|
| **공통 FAQ** | **수시 FAQ** |

<br>



---

## Tech Stack
<div>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white">
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white">
</div>

<br>

---

## Directory Structure
```
suryongbot/
├── data/
│   ├── documents.txt             
│   ├── questions_candidates.txt  
│   ├── index.faiss / index.pkl              
│   └── recommend_embeddings.npy / recommend_index.faiss  
├── backend/
│   ├── main.py                   
│   ├── retriever.py               
│   ├── generate.py                 
│   └── citation.py                
├── frontend/
│   └── (Figma 디자인 기반 채팅 UI)
└── README.md
```

<br>



---

