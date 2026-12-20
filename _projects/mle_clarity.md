---
layout: default
title: "사전학습 모델 도메인 파인튜닝 — 보청기 사용자의 음성 이해도 예측하기"
importance: 4
category: mle-page
portfolio: mle
permalink: /mle/clarity/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/mle/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Research · Fine-tuning</div>
    <h1>사전학습 모델 도메인 파인튜닝 — 보청기 사용자의 음성 이해도 예측하기</h1>
    <p class="pj-lead">사전학습 음성 인식 모델 Whisper를 보청기 음성이라는 특수 도메인으로 파인튜닝하고, 그 표현 위에 회귀 모델을 설계해 기존 표준 지표보다 오차를 약 18% 줄였습니다. 국제 챌린지(CPC3)에서 상위 5위를 기록했습니다.</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>Clarity Workshop 2025<br>CPC3 챌린지 상위 5위<br>이화여자대학교 × Purdue University</p>
    <span class="pj-label">Authors</span>
    <p>Haeseung Jeon, Jiwoo Hong, <b><u>Saeyeon Hong</u></b>, Hosung Kang, Bona Kim, Se Eun Oh, Noori Kim</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>PyTorch</span><span>Fine-tuning</span><span>Domain Adaptation</span><span>Whisper</span><span>Transformer</span><span>CNN + Attention</span></div>
    <span class="pj-label">Links</span>
    <a href="https://www.isca-archive.org/clarity_2025/jeon25_clarity.html">논문 페이지 ↗</a>
    <a href="https://www.isca-archive.org/clarity_2025/jeon25_clarity.pdf">PDF ↗</a>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/clarity.png' | relative_url }}" alt="Clarity overview"></div>

<div class="pj-body" markdown="1">

보청기를 낀 사람이 어떤 소리를 얼마나 알아듣는지 미리 알 수 있다면, 보청기의 음성 처리를 사람에게 맞춰 개선할 수 있습니다. 이 프로젝트는 보청기 출력 음성만 보고 청취자의 단어 정답률(%)을 예측하는 모델입니다.

## 사전학습 모델을 그대로 쓰면 도메인이 맞지 않는다

기존 연구는 사전학습 ASR 모델을 고정한 채 특징 추출기로만 썼습니다. 하지만 보청기를 거친 음성은 일반 음성과 특성이 달라, 그대로 쓰면 표현이 도메인에 맞지 않습니다.

## 도메인 파인튜닝과 회귀 모델 설계

보청기 출력 음성(16 kHz)과 청취자가 실제로 받아 적은 문장으로 Whisper의 인코더와 디코더를 다음 토큰 예측 방식으로 파인튜닝했습니다(batch 16, learning rate 1e-5). 좌·우 귀에 들어가는 소리가 달라 채널마다 별도의 모델을 학습했습니다. 이어서 파인튜닝한 Whisper를 고정하고 hidden state를 뽑아, CNN + Self-Attention과 Transformer(인코더 2층) 두 가지 회귀 모델을 약 1.7억 파라미터 규모로 설계·비교했습니다.

## 결과

| 모델 | Dev PCC ↑ | Dev RMSE ↓ | Eval PCC ↑ | Eval RMSE ↓ |
|---|---|---|---|---|
| HASPI v2 (기존 지표) | 0.72 | 28.00 | 0.70 | 29.47 |
| CNN + Self-Attention | 0.81 | 23.37 | – | – |
| **Transformer (제출)** | **0.82** | **22.95** | **0.78** | **25.82** |

두 모델 모두 기존 지표를 크게 앞섰고, 문장 전체의 맥락을 보는 Transformer가 조금 더 좋았습니다.

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/mle/' | relative_url }}">← 목록으로 돌아가기</a></div>

</div>
