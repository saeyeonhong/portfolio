---
layout: page
permalink: /speech/
title: Speech AI
description: Publications in speech AI (TTS, ASR, speech privacy), in reversed chronological order.
nav: false
sitemap: false
---

<!-- Hidden page for speech-AI applications: not in the nav menu or sitemap; share the link directly. -->
<!-- Shows only bib entries in _bibliography/papers.bib that have `speech = {true}`. -->

<div class="publications">

{% bibliography --query @*[speech=true]* %}

</div>

## Projects

<div class="projects">
  {% assign page_projects = site.projects | where: "category", "speech-page-projects" | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in page_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
