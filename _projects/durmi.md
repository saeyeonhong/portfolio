---
layout: default
title: "DurMI — 음성 합성(TTS) AI가 어떤 목소리 데이터로 학습됐는지 알아내기"
description: ACM AsiaCCS 2027 게재 예정 · 국제특허(PCT) 출원
importance: 1
category: speech-ai
img: assets/img/dumi.png
permalink: /projects/durmi/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/speech/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Research · Paper</div>
    <h1>DurMI — 음성 합성(TTS) AI가 어떤 목소리 데이터로 학습됐는지 알아내기</h1>
    <p class="pj-lead">TTS 모델이 특정 사람의 목소리를 학습에 썼는지 알아내는 공격 기법입니다. 모델은 학습한 문장의 소리 길이(duration)를 유난히 정확하게 재현한다는 점을 이용해, 기존 공격보다 50~100배 빠르게 판별합니다.</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>ACM AsiaCCS 2027 게재 예정<br>국제특허(PCT) 출원<br>AISEC Lab, 이화여자대학교</p>
    <span class="pj-label">Authors</span>
    <p>Bona Kim, <b><u>Saeyeon Hong</u></b>, YeonSeo Cho, Minji Jo, Se Eun Oh</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>PyTorch</span><span>Grad-TTS</span><span>WaveGrad2</span><span>VoiceFlow</span><span>FastSpeech2</span><span>VITS2</span><span>E2-TTS</span><span>F5-TTS</span><span>Membership Inference</span><span>DP-SGD</span></div>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/dumi.png' | relative_url }}" alt="DurMI overview"></div>

<div class="pj-body" markdown="1">

AI가 사람처럼 말하게 된 만큼, 그 AI가 무엇으로 학습했는지도 중요해졌습니다. TTS 모델의 학습 데이터에는 목소리뿐 아니라 건강 상태나 억양 같은 민감한 정보가 담길 수 있고, 특정 데이터가 학습에 쓰였다는 사실이 드러나는 것 자체가 프라이버시 위험입니다. DurMI는 이 위험을 측정하는 멤버십 추론 공격(Membership Inference Attack)입니다.

## 기존 공격은 음성의 '시간'을 보지 않았다

PIA, SecMI 같은 기존 공격은 TTS를 이미지 생성 모델과 똑같이 다뤘습니다. 음성만의 핵심인 시간 정보, 즉 각 소리를 얼마나 길게 내는지를 활용하지 못했고, diffusion의 노이즈 제거 과정을 여러 번 반복해야 해서 계산 비용도 컸습니다.

## 외운 문장은 길이까지 정확하다

학생이 외운 문제는 풀이 시간까지 정확히 맞히듯, TTS 모델도 학습한 문장은 소리 길이를 거의 정확히 재현하고 처음 보는 문장에서는 더 흔들립니다. DurMI는 이 차이를 모델 구조에 맞춰 두 가지 방식으로 잡아냅니다.

Grad-TTS나 VITS2처럼 길이를 예측하는 Duration Predictor가 있는 모델에서는, 그 예측 오차(duration loss)를 신호로 써서 모델에 한 번만 입력해 보고 판별합니다. F5-TTS처럼 이런 장치가 없는 모델에서는 학습 데이터일수록 생성 길이의 오차 범위가 눈에 띄게 좁아지는 현상을 새로 발견했고, 출력 음성의 길이만으로 판별하는 black-box 공격으로 이어졌습니다.

## 더 빠르고, 방어에도 강하다

Grad-TTS, WaveGrad2, VoiceFlow, FastSpeech2, VITS2, E2-TTS, F5-TTS 7종을 LJSpeech, VCTK, LibriTTS로 직접 학습해 검증했습니다. DurMI는 기존 최고 성능 공격을 일관되게 앞섰고, 샘플당 속도는 SecMI보다 약 100배, PIA보다 약 50배 빨랐습니다. 기존 방법이 무작위 수준으로 떨어지는 파형 생성 모델(WaveGrad2)에서도 정확도를 유지했습니다.

대표적인 방어 기법인 DP-SGD를 적용해도 AUC 98% 이상을 유지해, 지금의 방어만으로는 음성에 남은 길이의 흔적을 감출 수 없다는 점도 보였습니다. 이 연구는 PCT 국제특허(PCT/KR2025/018193)로 출원했습니다.

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/speech/' | relative_url }}">← 목록으로 돌아가기</a></div>

</div>
