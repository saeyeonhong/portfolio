---
layout: page
permalink: /mle/
title: ML 엔지니어
description: 사전학습 모델을 파인튜닝하고 생성 모델을 직접 학습하며, GPU·벡터 검색으로 대규모 연산을 가속하고, LLM 시스템을 만듭니다.
nav: false
sitemap: false
portfolio: mle
---


<!-- Hidden page for ML engineer applications: not in the nav menu or sitemap; share the link directly. -->
<!-- Shows only bib entries in _bibliography/papers.bib that have `mle = {true}`. -->

<div class="speech-stack">
  <div class="speech-stack-row"><span class="speech-stack-label">학습·튜닝</span><div class="speech-tags"><span>Pretrained Model Fine-tuning</span><span>Domain Adaptation</span><span>생성 모델 7종 학습</span><span>Diffusion</span><span>Flow Matching</span><span>VAE/GAN</span><span>Transformer</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">GPU 가속</span><div class="speech-tags"><span>CUDA</span><span>대규모 연산 가속</span><span>추론 효율화</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">벡터 검색</span><div class="speech-tags"><span>FAISS</span><span>cuVS CAGRA</span><span>HNSW</span><span>LSH</span><span>kNN</span><span>OpenSearch kNN</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">LLM 시스템</span><div class="speech-tags"><span>LangChain</span><span>RAG</span><span>BERT Embedding</span><span>Semantic Routing</span><span>Structured Output</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">언어·도구</span><div class="speech-tags"><span>Python</span><span>PyTorch</span><span>C/C++</span><span>SQL</span><span>Docker</span><span>AWS</span><span>Linux GPU 서버</span><span>Git</span></div></div>
</div>

<div class="speech-list">

{% bibliography --group_by none --query @*[mle=true]* --template speech_bib %}

</div>

<style>
  .speech-list ol.bibliography { list-style: none; padding: 0; margin: 0; }
  .speech-list ol.bibliography > li { padding: 1.6rem 0; border-bottom: 1px solid var(--global-divider-color); }
  .speech-item { display: flex; gap: 1.6rem; align-items: flex-start; }
  .speech-thumb { flex: 0 0 38%; max-width: 38%; }
  .speech-thumb img { width: 100%; border-radius: 6px; border: 1px solid var(--global-divider-color); background: #fff; }
  .speech-body { flex: 1; min-width: 0; }
  .speech-venue { font-size: 0.85rem; font-weight: 600; letter-spacing: 0.02em; color: var(--global-theme-color); margin-bottom: 0.35rem; }
  .speech-title { display: block; font-size: 1.3rem; font-weight: 700; line-height: 1.4; color: var(--global-text-color) !important; }
  .speech-title:hover { color: var(--global-theme-color) !important; text-decoration: none; }
  .speech-oneliner { font-size: 1.02rem; line-height: 1.6; margin: 0.5rem 0 0.8rem; color: var(--global-text-color); }
  .speech-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; }
  .speech-tags span { font-size: 0.88rem; font-weight: 500; padding: 0.22rem 0.75rem; border-radius: 999px; border: 1px solid var(--global-divider-color); background: var(--global-bg-color); color: var(--global-text-color); }
  @media (max-width: 640px) {
    .speech-item { flex-direction: column; }
    .speech-thumb { flex-basis: auto; max-width: 100%; }
  }
  .speech-stack { margin: 0.5rem 0 2rem; padding: 1.1rem 1.3rem; border: 1px solid var(--global-divider-color); border-radius: 8px; }
  .speech-stack-row { display: flex; gap: 1rem; align-items: baseline; padding: 0.3rem 0; }
  .speech-stack-label { flex: 0 0 5.5rem; font-size: 0.85rem; font-weight: 700; color: var(--global-theme-color); }
  @media (max-width: 640px) { .speech-stack-row { flex-direction: column; gap: 0.3rem; } }
</style>
