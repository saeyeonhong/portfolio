---
layout: page
title: Speech AI
permalink: /speech/
description: Selected work in speech AI (TTS, ASR, speech privacy).
nav: false
sitemap: false
display_categories: [speech-ai]
horizontal: false
---

<!-- Hidden page for speech-AI applications: not in the nav menu or sitemap; share the link directly. -->

I am an M.S. student in Artificial Intelligence at Ewha Womans University (AISEC Lab, advised by Prof. Se Eun Oh),
working on **speech AI and its security/privacy**: membership inference against TTS models and
ASR-based speech intelligibility prediction.

[Download CV (PDF)]({{ '/assets/pdf/Saeyeon_Hong_CV.pdf' | relative_url }})

**Speech-related publications**

- **DurMI**: An Efficient Duration-Based Membership Inference Attack against Text-to-Speech Models — _AsiaCCS 2027 (to appear)_
- Domain-Adapted ASR with Deep Neural Networks for Enhanced Speech Intelligibility Prediction — _Clarity Workshop 2025_
- Patent: Membership inference using duration loss — PCT/KR2025/018193 (pending)

<div class="projects">
{% for category in page.display_categories %}
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
{% endfor %}
</div>
