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
