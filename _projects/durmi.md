---
layout: page
title: "DurMI — 음성 합성(TTS) AI가 어떤 목소리 데이터로 학습됐는지 알아내기"
description: ACM AsiaCCS 2027 게재 예정 · 국제특허(PCT) 출원
importance: 1
category: speech-ai
img: assets/img/dumi.png
permalink: /projects/durmi/
---

**저자** Bona Kim, <u><b>Saeyeon Hong</b></u>, YeonSeo Cho, Minji Jo, Se Eun Oh<br>
**소속** AISEC Lab, 이화여자대학교<br>
**특허** PCT/KR2025/018193 (출원 중)

{% include figure.liquid path="assets/img/dumi.png" class="img-fluid rounded z-depth-1" %}

### TL;DR

TTS 모델이 특정 음성 데이터를 학습에 사용했는지 알아낼 수 있는 새로운 프라이버시 공격 기법을 제안했습니다.
음소 길이(duration) 예측 오차에 학습 데이터의 흔적이 남는다는 점을 활용합니다.

### 문제

Membership Inference Attack(MIA)은 특정 데이터가 모델 학습에 사용되었는지 알아내는 공격 기법입니다.
기존 TTS 대상 공격은 duration 예측 과정에서 발생하는 정보를 충분히 활용하지 못했습니다.

### 접근

- Diffusion(Grad-TTS), Flow Matching(VoiceFlow), VAE/GAN(VITS2), E2-TTS, F5-TTS 등 **TTS 모델을 직접 학습**해 공격 대상 모델로 사용
- Non-autoregressive TTS 모델의 **Duration Predictor**에서 발생하는 duration loss를 새로운 공격 신호로 활용
- 명시적인 Duration Predictor가 없는 모델에도 적용할 수 있도록 공격 범위 확장

### 결과

- **Diffusion**(GradTTS), **Flow Matching**(VoiceFlow), **VAE/GAN**(VITS2) 기반 모델에서 기존 공격 기법 대비 높은 성능 확인
- 단일·다화자 데이터셋(**LJSpeech, LibriTTS, VCTK**) 모두에서 검증
- 최신 **E2-TTS, F5-TTS**까지 공격 확장
- 연구 성과를 PCT 국제특허로 출원

### 기술 스택

| 구분 | 내용 |
|---|---|
| 프레임워크 | PyTorch |
| 모델 학습 | Grad-TTS, VoiceFlow, VITS2, E2-TTS, F5-TTS를 단일·다화자 데이터셋으로 직접 학습 |
| 공격 대상 TTS 모델 | Grad-TTS (Diffusion), VoiceFlow (Flow Matching), VITS2 (VAE/GAN), E2-TTS, F5-TTS |
| 데이터셋 | LJSpeech (단일 화자), LibriTTS, VCTK (다화자) |
| 기법 | Membership Inference Attack, Duration Predictor / Alignment 분석 |

---

[← 돌아가기]({{ '/speech/' | relative_url }})
