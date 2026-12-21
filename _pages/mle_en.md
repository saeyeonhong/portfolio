---
layout: page
permalink: /mle-en/
title: Machine Learning Engineer
description: I fine-tune pretrained models, train generative models from scratch, accelerate large-scale search with GPUs and vector indexes, and build LLM systems.
nav: false
sitemap: false
portfolio: mle-en
---



<!-- Hidden page for ML engineer applications (English): not in the nav menu or sitemap; share the link directly. -->
<!-- Shows only bib entries in _bibliography/papers.bib that have `mle_en = {true}`. -->

<div class="speech-stack">
  <div class="speech-stack-row"><span class="speech-stack-label">Training</span><div class="speech-tags"><span>Pretrained Model Fine-tuning</span><span>Domain Adaptation</span><span>7 Generative Models Trained</span><span>Diffusion</span><span>Flow Matching</span><span>VAE/GAN</span><span>Transformer</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">Vector Search</span><div class="speech-tags"><span>FAISS</span><span>cuVS CAGRA</span><span>HNSW</span><span>LSH</span><span>kNN</span><span>OpenSearch kNN</span><span>CUDA</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">LLM Systems</span><div class="speech-tags"><span>LangChain</span><span>RAG</span><span>BERT Embedding</span><span>Semantic Routing</span><span>Structured Output</span></div></div>
  <div class="speech-stack-row"><span class="speech-stack-label">Languages</span><div class="speech-tags"><span>Python</span><span>PyTorch</span><span>TensorFlow</span><span>C/C++</span><span>SQL</span><span>Docker</span><span>AWS</span><span>Linux GPU Server</span><span>Git</span></div></div>
</div>

<div class="speech-list">

{% bibliography --group_by none --query @*[mle_en=true]* --template speech_bib %}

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
  .speech-stack-label { flex: 0 0 7rem; font-size: 0.85rem; font-weight: 700; color: var(--global-theme-color); }
  @media (max-width: 640px) { .speech-stack-row { flex-direction: column; gap: 0.3rem; } }
</style>
