---
layout: page
title: DurMI
description: Duration-based membership inference attack against TTS models (AsiaCCS 2027)
importance: 1
category: speech-ai
img: assets/img/dumi.png
permalink: /projects/durmi/
---

**DurMI: An Efficient Duration-Based Membership Inference Attack against Text-to-Speech Models**
Bona Kim, **Saeyeon Hong**, YeonSeo Cho, Minji Jo, Se Eun Oh — _AsiaCCS 2027 (to appear)_
Related patent: PCT/KR2025/018193 (pending)

{% include figure.liquid path="assets/img/dumi.png" class="img-fluid rounded z-depth-1" %}

## Overview

Modern non-autoregressive TTS models learn an explicit alignment between text and speech
through a duration predictor. DurMI asks whether that duration signal leaks
which utterances were in the training set, and shows that it does.

## Research

**Motivation.** Explicit duration modeling is a core component of non-autoregressive TTS
architectures, which makes the duration loss from the alignment predictor a natural,
cheap-to-compute candidate for a privacy-sensitive membership signal.

**Method.** We use the duration loss from the alignment predictor as the membership signal
for a membership inference attack (MIA) on TTS models.

**Experiments.**

- Models with explicit duration predictors: GradTTS, VoiceFlow, VITS2
- Datasets: LJSpeech (single-speaker), LibriTTS and VCTK (multi-speaker)
- Extension to models without explicit duration predictors: E2-TTS, F5-TTS

## Results

- Duration-based attacks outperform baseline MIA on models with explicit duration predictors,
  across both single- and multi-speaker datasets.
- The attack extends to models without explicit duration predictors (E2-TTS, F5-TTS).

<!-- TODO: 주요 결과 표(AUC / TPR@low FPR 등)를 여기에 추가 -->

## My role

<!-- TODO: 본인이 맡은 부분을 구체적으로 확인/수정해 주세요 (공동 2저자) -->

- Proposed the duration loss as a membership signal and designed the attack
- Ran experiments across TTS architectures and datasets

## Links

<!-- TODO: 공개되면 링크 추가 -->

- Paper: coming soon (AsiaCCS 2027)

---

[← Back]({{ '/speech/' | relative_url }})
