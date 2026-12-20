---
layout: page
permalink: /speech/
title: 포트폴리오
description: 신뢰할 수 있는 음성 AI를 연구합니다 — TTS 모델의 프라이버시, 강건한 음성 인식, 그리고 실무에서 구축한 LLM 시스템.
nav: false
sitemap: false
---

<!-- Hidden page for speech-AI applications: not in the nav menu or sitemap; share the link directly. -->
<!-- Shows only bib entries in _bibliography/papers.bib that have `speech = {true}`. -->

<div class="speech-stack">
  <div class="speech-stack-row"><span class="speech-stack-label">음성 AI</span><div class="speech-tags"><span>TTS 모델 학습</span><span>Grad-TTS</span><span>VoiceFlow</span><span>VITS2</span><span>FastSpeech2</span><span>WaveGrad2</span><span>E2-TTS</span><span>F5-TTS</span><span>ASR</span><span>Whisper</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">딥러닝</span><div class="speech-tags"><span>PyTorch</span><span>CUDA</span><span>Model Training</span><span>Fine-tuning</span><span>Transformer</span><span>Diffusion</span><span>Flow Matching</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">LLM</span><div class="speech-tags"><span>LangChain</span><span>RAG</span><span>OpenSearch</span><span>BERT Embedding</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">언어·도구</span><div class="speech-tags"><span>Python</span><span>C/C++</span><span>Bash</span><span>Git</span><span>Docker</span><span>Linux</span><span>MSSQL</span><span>SQLite</span></div></div>
</div>

<div class="speech-list">

{% bibliography --group_by none --query @*[speech=true]* --template speech_bib %}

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
