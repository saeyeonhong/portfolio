---
layout: default
title: "DurMI — 생성 모델 7종을 직접 학습하고, 한 번의 추론으로 학습 데이터를 판별하기"
importance: 3
category: mle-page
portfolio: mle
permalink: /mle/durmi/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/mle/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Research · Model Training</div>
    <h1>DurMI — 생성 모델 7종을 직접 학습하고, 한 번의 추론으로 학습 데이터를 판별하기</h1>
    <p class="pj-lead">Diffusion, Flow Matching, VAE/GAN 등 서로 다른 구조의 음성 합성(TTS) 모델 7종을 직접 학습하고, 반복 연산 없이 단일 forward pass만으로 특정 데이터가 학습에 쓰였는지 판별해 기존 방법보다 50~100배 빠른 기법을 만들었습니다.</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>ACM AsiaCCS 2027 게재 예정<br>국제특허(PCT) 출원<br>AISEC Lab, 이화여자대학교</p>
    <span class="pj-label">Authors</span>
    <p>Bona Kim, <b><u>Saeyeon Hong</u></b>, YeonSeo Cho, Minji Jo, Se Eun Oh</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>PyTorch</span><span>Grad-TTS</span><span>VoiceFlow</span><span>VITS2</span><span>FastSpeech2</span><span>WaveGrad2</span><span>E2-TTS</span><span>F5-TTS</span><span>DP-SGD</span></div>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/dumi.png' | relative_url }}" alt="DurMI overview"></div>

<div class="pj-body" markdown="1">

생성 모델은 학습 데이터를 기억하는 경향이 있고, 그래서 어떤 데이터로 학습됐는지가 외부에서 드러날 수 있습니다. DurMI는 음성 합성 모델에서 이 위험을 측정하는 멤버십 추론 공격(Membership Inference Attack)입니다.

## 서로 다른 구조의 모델 7종을 직접 학습

기법이 특정 모델에만 통하는지 확인하려면 다양한 구조에서 검증해야 합니다. Grad-TTS(Diffusion), WaveGrad2(파형 생성), VoiceFlow(Flow Matching), FastSpeech2(Transformer), VITS2(VAE/GAN), 그리고 E2-TTS와 F5-TTS(Flow Matching + DiT)를 LJSpeech, VCTK, LibriTTS로 직접 학습해 실험 대상으로 삼았습니다.

## 반복 연산 대신, 한 번의 추론으로

기존 방법(SecMI, PIA)은 diffusion의 노이즈 제거 과정을 여러 번 반복해야 해서 샘플 하나를 판별하는 데도 비용이 컸습니다. DurMI는 모델이 학습한 문장의 소리 길이(duration)를 유난히 정확하게 맞힌다는 점에 주목해, Duration Predictor의 오차를 한 번의 forward pass로 계산해 판별합니다. 길이 예측 장치가 없는 F5-TTS에서는 출력 음성의 길이만으로 판별하는 black-box 방식을 설계했습니다.

## 결과

DurMI는 기존 최고 성능 공격을 일관되게 앞섰고, 샘플당 속도는 SecMI보다 약 100배, PIA보다 약 50배 빨랐습니다. 대표적인 방어 기법인 DP-SGD를 적용해도 AUC 98% 이상을 유지했습니다. 이 연구는 PCT 국제특허(PCT/KR2025/018193)로 출원했습니다.

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/mle/' | relative_url }}">← 목록으로 돌아가기</a></div>

</div>
