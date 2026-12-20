---
layout: page
permalink: /speech/
title: 음성 AI
description: 신뢰할 수 있는 음성 AI를 연구합니다 — TTS 모델의 프라이버시, 강건한 음성 인식, 그리고 실무에서 구축한 LLM 시스템.
nav: false
sitemap: false
---

<!-- Hidden page for speech-AI applications: not in the nav menu or sitemap; share the link directly. -->
<!-- Shows only bib entries in _bibliography/papers.bib that have `speech = {true}`. -->

<div class="publications">

{% bibliography --query @*[speech=true]* %}

</div>

<style>
  .publications .pub-oneliner { margin: 0.15rem 0 0.35rem; color: var(--global-text-color); font-size: 0.95rem; }
  .publications .pub-tags { margin: 0.4rem 0 0.2rem; display: flex; flex-wrap: wrap; gap: 0.35rem 0.9rem; }
  .publications .pub-tag { font-size: 0.68rem; letter-spacing: 0.12em; text-transform: uppercase; color: var(--global-text-color-light); }
</style>
