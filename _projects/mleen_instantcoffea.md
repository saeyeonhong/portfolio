---
layout: default
title: "InstantCoFFEA — Matching the Same User across 200K Network Flows, 14× Faster on GPU"
importance: 1
category: mle-en-page
portfolio: mle-en
permalink: /mle-en/instantcoffea/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/mle-en/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Research · GPU Acceleration</div>
    <h1>InstantCoFFEA — Matching the Same User across 200K Network Flows, 14× Faster on GPU</h1>
    <p class="pj-lead">I replaced an O(N²) all-pairs comparison with GPU-based approximate nearest neighbor search, building a traffic correlation framework that is 14.56× faster at 200K flows while also being more accurate than the prior method.</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>M.S. Thesis (2026)<br>arXiv:2611.28653 · CISC-S 2026<br>AISEC Lab, Ewha Womans University</p>
    <span class="pj-label">Thesis</span>
    <p>Scalable Flow Correlation Attacks on Tor under Realistic Adversary Conditions</p>
    <span class="pj-label">Authors</span>
    <p><b><u>Saeyeon Hong</u></b>, Hyewon Kim, Md Saidur Rahman, Se Eun Oh</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>CNN Embedding</span><span>CUDA</span><span>cuVS CAGRA</span><span>ANN Search</span><span>Candidate Retrieval</span><span>PyTorch</span><span>Simulation</span></div>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/instantcoffea.png' | relative_url }}" alt="InstantCoFFEA"></div>

<div class="pj-body" markdown="1">

Tor is an anonymity network that hides a user's route by relaying traffic through several servers. Yet by comparing traffic patterns at the network's entry and exit, an observer can still match two flows to the same user. This is called flow correlation, and the deep-learning model DeepCoFFEA is the leading approach.

## Accurate but too slow for the real world

DeepCoFFEA compares every possible pair of entry and exit flows. With N flows, the number of comparisons grows as N², which quickly becomes intractable at realistic network scale. Prior work also never estimated how many flows a real adversary could observe or how rare true matches are (the base rate), so its experimental setup was far from reality.

## Search for close candidates instead of every pair

I changed how the comparison works. First, a CNN-based embedding network turns each entry and exit flow into a vector, placing flows from the same user close together. Then cuVS CAGRA, a GPU graph-based approximate nearest neighbor index, retrieves only the closest candidates, and I redesigned the voting scheme to make the final decision among those candidates alone. At N = 200K, this is 14.56× faster than the prior approach and outperforms DeepCoFFEA on the precision–recall curve.

This is the same structure as search and recommendation systems: embed a large pool of items, narrow it down with vector search (candidate retrieval), then make the precise decision only among those candidates (ranking).

<div class="pj-figure" style="margin: 0.5rem 0 1.6rem;"><img src="{{ '/assets/img/instantcoffea_system_overview.png' | relative_url }}" alt="InstantCoFFEA system overview"></div>

## Grounding the experiments in reality

I simulated both relay-operating and network-level adversaries. By combining TorPS, Tor consensus documents, Tor measurement studies, and CAIDA internet topology data, I estimated the number of flows an adversary could actually observe and the resulting base rate, then validated the framework under those conditions.

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/mle-en/' | relative_url }}">← Back to list</a></div>

</div>
