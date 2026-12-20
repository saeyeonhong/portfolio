---
layout: page
title: Conversational Text-to-SQL with RAG
description: LLM-based natural-language querying over enterprise databases (FPT Software, ML Engineer Intern)
importance: 1
category: speech-page-projects
img: assets/img/txt-to-sql.png
permalink: /projects/text_to_sql/
---

**FPT Software** · Machine Learning Engineer Intern · Hanoi, Vietnam · Jun 2024 – Aug 2024

{% include figure.liquid path="assets/img/txt-to-sql.png" class="img-fluid rounded z-depth-1" %}

## Overview

A conversational Text-to-SQL system that lets users query enterprise databases in natural language.
The system retrieves relevant context with a RAG pipeline, generates SQL with an LLM, executes it automatically,
and keeps track of multi-turn conversations.

## Architecture

```text
User question
   │
   ▼
Semantic router ──(general conversation)──► LLM direct answer   (fast path)
   │
   │ (database question)
   ▼
RAG retrieval: BERT embeddings + kNN search on OpenSearch
   │
   ▼
LLM SQL generation  ──►  SQL execution (MSSQL / SQLite)  ──►  Answer
   ▲
   └── Conversation memory (LangChain, token-length control; history stored in SQLite)
```

## Engineering

**RAG pipeline.** Built retrieval with BERT-based embeddings and kNN search on OpenSearch to supply the LLM
with relevant context for SQL generation.
<!-- TODO: 무엇을 인덱싱했는지 적어주세요 (예: 테이블 스키마/컬럼 설명, 예시 질문-SQL 쌍) -->

**Semantic routing.** Added a decision layer that detects general conversation queries and routes them away
from the full Text-to-SQL pipeline, cutting response time for those queries by **90%**.

**Multi-turn dialogue.** Managed conversation context with LangChain memory, with token-length control to keep
prompts within the model's context budget; conversation histories are persisted in SQLite.

**Structured output & execution.** Engineered prompts to constrain the LLM's output to a JSON format, so generated SQL
could be parsed, executed automatically against enterprise databases (MSSQL, SQLite), and handled on errors.

## Results

- 90% lower response time for general conversation queries via semantic routing
- End-to-end natural-language querying and automated SQL execution over enterprise databases
<!-- TODO: 정확도(execution accuracy 등)나 사용자 피드백이 있으면 추가 -->

## Tech stack

LLM · LangChain · OpenSearch (kNN) · BERT embeddings · MSSQL · SQLite · Python

---

[← Back]({{ '/speech/' | relative_url }})
