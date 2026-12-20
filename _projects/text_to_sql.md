---
layout: page
title: "Text-to-SQL — 말로 물어보면 회사 데이터베이스에서 답을 찾아주는 AI 챗봇"
description: FPT Software 머신러닝 엔지니어 인턴 프로젝트 · 2024.06 – 2024.08 · 하노이
importance: 1
category: speech-page-projects
img: assets/img/txt-to-sql.png
permalink: /projects/text_to_sql/
---

**소속** FPT Software (Machine Learning Engineer Intern, Hanoi, Vietnam)<br>
**기간** 2024년 6월 – 2024년 8월

{% include figure.liquid path="assets/img/txt-to-sql.png" class="img-fluid rounded z-depth-1" %}

### TL;DR

기업 데이터베이스를 자연어로 질문하면, LLM이 관련 정보를 검색(RAG)해 SQL을 생성하고 자동으로 실행해 답하는 대화형 시스템입니다.

### 구조

```text
사용자 질문
   │
   ▼
시맨틱 라우터 ──(일반 대화)──► LLM 직접 응답 (빠른 경로)
   │
   │ (데이터 질문)
   ▼
RAG 검색: BERT 임베딩 + OpenSearch kNN
   │
   ▼
LLM SQL 생성 (JSON 출력) ──► SQL 실행 (MSSQL / SQLite) ──► 답변
   ▲
   └── 대화 메모리 (LangChain, 토큰 길이 제어, SQLite에 기록 저장)
```

### 구현

- **RAG 파이프라인**: BERT 기반 임베딩과 OpenSearch kNN 검색으로 SQL 생성에 필요한 맥락을 LLM에 제공
  <!-- TODO: 무엇을 인덱싱했는지 적어주세요 (예: 테이블 스키마/컬럼 설명, 예시 질문-SQL 쌍) -->
- **시맨틱 라우팅**: 일반 대화 질문을 판별해 전체 Text-to-SQL 파이프라인을 거치지 않도록 분기, 해당 질문의 **응답 시간 90% 단축**
- **멀티턴 대화**: LangChain 메모리로 대화 맥락을 관리하고, 토큰 길이를 제어해 컨텍스트 한도 내로 유지. 대화 기록은 SQLite에 저장
- **구조화 출력과 실행**: 프롬프트로 LLM 출력을 JSON 형식으로 제한해, 생성된 SQL을 파싱·자동 실행하고 오류를 처리

### 결과

- 일반 대화 질문 응답 시간 **90% 단축**
- 자연어 질의부터 SQL 자동 실행까지 end-to-end 동작

### 기술 스택

| 구분 | 내용 |
|---|---|
| 언어 | Python |
| LLM 프레임워크 | LangChain (대화 메모리, 토큰 길이 제어) |
| 검색 (RAG) | OpenSearch kNN 검색, BERT 기반 임베딩 |
| 라우팅 | Semantic Routing (일반 대화 / 데이터 질문 분기) |
| 데이터베이스 | MSSQL, SQLite |
| 출력 제어 | JSON 구조화 출력 프롬프트, SQL 오류 처리 |

---

[← 돌아가기]({{ '/speech/' | relative_url }})
