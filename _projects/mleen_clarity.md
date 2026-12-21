---
layout: default
title: "Domain Fine-tuning of a Pretrained Model — Predicting Speech Intelligibility for Hearing-Aid Users"
importance: 4
category: mle-en-page
portfolio: mle-en
permalink: /mle-en/clarity/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/mle-en/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Research · Fine-tuning</div>
    <h1>Domain Fine-tuning of a Pretrained Model — Predicting Speech Intelligibility for Hearing-Aid Users</h1>
    <p class="pj-lead">I fine-tuned the pretrained speech model Whisper on hearing-aid audio, a specialized domain, and designed regression models on its representations, reducing error by about 18% over the standard metric. The system placed in the top 5 of an international challenge (CPC3).</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>Clarity Workshop 2025<br>Top 5 in CPC3 challenge<br>Ewha Womans University × Purdue University</p>
    <span class="pj-label">Authors</span>
    <p>Haeseung Jeon, Jiwoo Hong, <b><u>Saeyeon Hong</u></b>, Hosung Kang, Bona Kim, Se Eun Oh, Noori Kim</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>PyTorch</span><span>Fine-tuning</span><span>Domain Adaptation</span><span>Whisper</span><span>Transformer</span><span>CNN + Attention</span></div>
    <span class="pj-label">Links</span>
    <a href="https://www.isca-archive.org/clarity_2025/jeon25_clarity.html">Paper ↗</a>
    <a href="https://www.isca-archive.org/clarity_2025/jeon25_clarity.pdf">PDF ↗</a>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/clarity.png' | relative_url }}" alt="Clarity overview"></div>

<div class="pj-body" markdown="1">

If we could predict how well a hearing-aid user understands speech, hearing-aid processing could be tuned to the person. This project predicts a listener's word-level correctness (%) from the hearing-aid output audio alone.

## Off-the-shelf models don't fit the domain

Prior work used pretrained speech recognition models frozen, as feature extractors only. But audio that has passed through a hearing aid differs from ordinary speech, so frozen representations don't fit the domain well.

## Domain fine-tuning and model design

I fine-tuned Whisper's full encoder and decoder with next-token prediction on hearing-aid output audio (16 kHz) paired with what listeners actually transcribed (batch size 16, learning rate 1e-5). Since each ear receives different audio, I trained a separate model per channel. I then froze the fine-tuned Whisper, extracted its hidden states, and designed and compared two regression models of about 170M parameters: CNN + Self-Attention and a two-layer Transformer encoder.

## Results

| Model | Dev PCC ↑ | Dev RMSE ↓ | Eval PCC ↑ | Eval RMSE ↓ |
|---|---|---|---|---|
| HASPI v2 (standard metric) | 0.72 | 28.00 | 0.70 | 29.47 |
| CNN + Self-Attention | 0.81 | 23.37 | – | – |
| **Transformer (submitted)** | **0.82** | **22.95** | **0.78** | **25.82** |

Both models clearly beat the standard metric, and the Transformer, which sees the whole utterance's context, performed slightly better.

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/mle-en/' | relative_url }}">← Back to list</a></div>

</div>
