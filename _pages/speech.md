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
  .speech-tags span { font-size: 0.8rem; padding: 0.15rem 0.65rem; border-radius: 999px; background: var(--global-code-bg-color, rgba(0,0,0,0.05)); color: var(--global-text-color-light); }
  @media (max-width: 640px) {
    .speech-item { flex-direction: column; }
    .speech-thumb { flex-basis: auto; max-width: 100%; }
  }
</style>
