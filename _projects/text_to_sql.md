---
layout: default
title: "Text-to-SQL — 말로 물어보면 회사 데이터베이스에서 답을 찾아주는 AI 챗봇"
description: FPT Software 인턴 프로젝트 · 2024
importance: 1
category: speech-page-projects
img: assets/img/txt-to-sql.png
permalink: /projects/text_to_sql/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/speech/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Industry · Internship</div>
    <h1>Text-to-SQL — 말로 물어보면 회사 데이터베이스에서 답을 찾아주는 AI 챗봇</h1>
    <p class="pj-lead">기업 데이터베이스에 평소 말투로 질문하면, LLM이 필요한 정보를 검색해 SQL을 만들고 직접 실행해 답하는 대화형 시스템입니다. 일반 대화는 따로 분기해 응답 시간을 90% 줄였습니다.</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>2024.06 – 2024.08<br>FPT Software (Hanoi, Vietnam)<br>Machine Learning Engineer Intern</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>Python</span><span>LLM</span><span>LangChain</span><span>RAG</span><span>OpenSearch</span><span>BERT</span><span>MSSQL</span><span>SQLite</span></div>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/txt-to-sql.png' | relative_url }}" alt="Text-to-SQL architecture"></div>

<div class="pj-body" markdown="1">

회사 데이터를 확인하려면 보통 SQL을 쓸 줄 알거나 담당자에게 요청해야 합니다. 이 프로젝트는 그 과정을 대화로 바꾸는 시스템입니다. 사용자가 질문하면 시스템이 질문을 이해하고, 필요한 SQL을 만들어 실행한 뒤 결과를 답으로 돌려줍니다.

## 모든 질문이 SQL일 필요는 없다

사용자는 데이터 질문만 하지 않습니다. 인사나 간단한 대화까지 전체 Text-to-SQL 파이프라인을 거치면 응답이 불필요하게 느려집니다. 그래서 질문이 들어오면 시맨틱 라우터가 먼저 종류를 판별해, 일반 대화는 LLM이 바로 답하도록 분기했습니다. 이 분기로 일반 대화 질문의 응답 시간을 90% 줄였습니다.

## 검색으로 맥락을 붙이고, JSON으로 묶는다

데이터 질문은 RAG 파이프라인으로 넘어갑니다. BERT 기반 임베딩과 OpenSearch의 kNN 검색으로 SQL 생성에 필요한 맥락을 찾아 LLM에 함께 전달합니다. LLM의 출력은 프롬프트로 JSON 형식으로 제한해, 생성된 SQL을 안정적으로 파싱하고 MSSQL과 SQLite에서 자동으로 실행하며 오류도 처리하도록 했습니다.

## 대화가 이어지도록

"그럼 지난달은?"처럼 앞의 대화를 이어받는 질문도 이해할 수 있도록, LangChain 메모리로 대화 맥락을 관리했습니다. 대화가 길어져도 모델의 컨텍스트 한도를 넘지 않게 토큰 길이를 제어했고, 대화 기록은 SQLite에 저장했습니다.

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/speech/' | relative_url }}">← 목록으로 돌아가기</a></div>

</div>
