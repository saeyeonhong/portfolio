---
layout: default
title: "Clarity Challenge 3 — 보청기 사용자가 말을 얼마나 알아듣는지 AI로 예측하기"
description: Clarity Workshop 2025 · 챌린지 상위 5위
importance: 2
category: speech-ai
img: assets/img/clarity.png
permalink: /projects/clarity_asr/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/speech/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Research · Challenge</div>
    <h1>Clarity Challenge 3 — 보청기 사용자가 말을 얼마나 알아듣는지 AI로 예측하기</h1>
    <p class="pj-lead">보청기를 통해 들은 문장에서 청각장애인이 단어를 몇 % 알아들을지 예측하는 모델입니다. 보청기 음성에 맞춰 파인튜닝한 Whisper로 기존 표준 지표보다 오차를 약 18% 줄였고, 챌린지 상위 5위를 기록했습니다.</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>Clarity Workshop 2025<br>CPC3 챌린지 상위 5위<br>이화여자대학교 × Purdue University</p>
    <span class="pj-label">Authors</span>
    <p>Haeseung Jeon, Jiwoo Hong, <b><u>Saeyeon Hong</u></b>, Hosung Kang, Bona Kim, Se Eun Oh, Noori Kim</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>PyTorch</span><span>Whisper</span><span>Fine-tuning</span><span>ASR</span><span>Transformer</span><span>CNN + Attention</span></div>
    <span class="pj-label">Links</span>
    <a href="https://www.isca-archive.org/clarity_2025/jeon25_clarity.html">논문 페이지 ↗</a>
    <a href="https://www.isca-archive.org/clarity_2025/jeon25_clarity.pdf">PDF ↗</a>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/clarity.png' | relative_url }}" alt="Clarity overview"></div>

<div class="pj-body" markdown="1">

보청기를 낀 사람이 어떤 소리를 얼마나 알아듣는지 미리 알 수 있다면, 보청기의 음성 처리를 사람에게 맞춰 개선할 수 있습니다. Clarity Prediction Challenge 3(CPC3)는 보청기 출력 음성만 보고 청취자의 단어 정답률을 예측하는 국제 챌린지이고, 저희 팀은 이 과제에 참가해 Clarity Workshop 2025에서 결과를 발표했습니다.

## 원본 음성 없이 이해도를 재야 한다

기존 표준 지표인 HASPI는 깨끗한 원본 음성이 함께 있어야 계산할 수 있습니다. 음성 인식(ASR) 모델을 활용한 기존 연구도 사전학습 모델을 그대로 가져와 특징 추출기로만 쓰는 경우가 많아, 보청기를 거친 음성의 특성을 충분히 반영하지 못했습니다.

## 보청기 음성에 맞춘 Whisper

먼저 보청기 출력 음성과 청취자가 실제로 받아 적은 문장으로 Whisper의 인코더와 디코더를 파인튜닝했습니다. 좌·우 귀에 들어가는 소리가 다르기 때문에 채널마다 별도의 ASR 모델을 학습했습니다. 이어서 파인튜닝한 Whisper의 내부 표현(hidden state)을 뽑아, CNN + Self-Attention과 Transformer 두 가지 예측 모델을 비교했습니다. 외부 데이터 없이 CPC3 데이터만 사용했습니다.

## 기존 지표보다 18% 정확하게

예측 대상은 단어 정답률(%)이고, RMSE는 실제값과 예측값의 차이(%p)입니다.

| 모델 | Dev PCC ↑ | Dev RMSE ↓ | Eval PCC ↑ | Eval RMSE ↓ |
|---|---|---|---|---|
| HASPI v2 (기존 지표) | 0.72 | 28.00 | 0.70 | 29.47 |
| CNN + Self-Attention | 0.81 | 23.37 | – | – |
| **Transformer (제출)** | **0.82** | **22.95** | **0.78** | **25.82** |

두 모델 모두 HASPI v2를 크게 앞섰고, 문장 전체의 맥락을 보는 Transformer가 조금 더 좋았습니다. 다만 청력 손실 정보(audiogram)는 아직 쓰지 않아, 다음 단계로 audiogram 기반의 음소 단위 가중치를 제시했습니다.

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/speech/' | relative_url }}">← 목록으로 돌아가기</a></div>

</div>
