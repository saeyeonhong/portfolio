---
layout: page
title: "DurMI — 음성 합성(TTS) AI가 어떤 목소리 데이터로 학습됐는지 알아내기"
description: ACM AsiaCCS 2027 게재 예정 · 국제특허(PCT) 출원
importance: 1
category: speech-ai
img: assets/img/dumi.png
permalink: /projects/durmi/
---

**논문** DurMI: An Efficient Duration-Based Membership Inference Attack against Text-to-Speech Models<br>
**저자** Bona Kim, <u><b>Saeyeon Hong</b></u>, YeonSeo Cho, Minji Jo, Se Eun Oh<br>
**학회** ACM AsiaCCS 2027 (게재 예정)<br>
**소속** AISEC Lab, 이화여자대학교<br>
**특허** PCT/KR2025/018193 (출원 중)

{% include figure.liquid path="assets/img/dumi.png" class="img-fluid rounded z-depth-1" %}

### TL;DR

TTS 모델이 **특정 사람의 목소리 데이터를 학습에 썼는지** 알아내는 공격 기법입니다.
모델이 학습한 문장은 "각 소리를 얼마나 길게 낼지(duration)"를 유난히 정확하게 맞힌다는 점을 이용합니다.
모델에 **한 번만 입력해 보면** 판별할 수 있어, 기존 공격보다 **50~100배 빠릅니다.**

### 왜 중요한가

TTS 모델은 대량의 음성 데이터로 학습되는데, 여기에는 개인의 목소리·건강 상태·억양 같은 민감한 정보가 섞여 있을 수 있습니다.
음성 비서나 의료용 음성 합성처럼 민감한 분야일수록, "이 모델이 내 목소리로 학습됐는가"를 확인할 수 있는지가 곧 프라이버시 위험의 크기입니다.

### 문제

- **Membership Inference Attack(MIA)**은 특정 데이터가 모델 학습에 쓰였는지 알아내는 공격으로, 모델의 프라이버시 위험을 측정하는 대표적인 방법입니다.
- 기존 TTS 대상 공격(PIA, SecMI 등)은 TTS를 일반적인 생성 모델로만 보고, 음성의 핵심인 **시간 정보(duration)를 무시**했습니다.
- 또 diffusion의 노이즈 제거 과정을 여러 번 반복해야 해서 **계산 비용이 컸습니다.**

### 핵심 아이디어

**직관:** 학생이 외운 문제는 풀이 시간까지 정확히 맞히듯, TTS 모델도 학습한 문장은 소리의 길이를 거의 정확히 재현합니다. 처음 보는 문장은 길이 예측이 더 흔들립니다.

모델 구조에 따라 두 가지 방식으로 이 차이를 잡아냅니다.

| 대상 모델 | 방식 | 필요한 접근 권한 |
|---|---|---|
| Duration Predictor가 있는 모델 (Grad-TTS, VITS2 등) | Duration Predictor의 **duration loss**를 멤버십 신호로 사용 | 모델에 한 번 입력 (single forward pass) |
| Alignment-free 모델 (F5-TTS 등) | 학습 데이터는 생성 길이의 오차 범위가 **눈에 띄게 좁아지는 현상**(distributional constriction)을 발견해 신호로 사용 | 출력 음성의 길이만 필요 (black-box) |

### 결과

- **6가지 TTS 구조**(Grad-TTS, WaveGrad2, VoiceFlow, FastSpeech2, VITS2, F5-TTS)와 **3개 데이터셋**(LJSpeech, VCTK, LibriTTS)에서 검증
- 기존 최고 성능 공격(SecMI, PIA)을 일관되게 능가
- 샘플당 속도 **SecMI 대비 약 100배, PIA 대비 약 50배 빠름**
- 기존 방법이 거의 무작위 수준으로 떨어지는 파형 생성 모델(WaveGrad2)에서도 높은 정확도 유지
- 대표적인 방어 기법인 **DP-SGD를 적용해도 AUC 98% 이상** 유지 → 기존 방어로는 duration 흔적을 감출 수 없음을 보임
- 연구 성과를 **PCT 국제특허로 출원**

### 기술 스택

| 구분 | 내용 |
|---|---|
| 프레임워크 | PyTorch |
| TTS 모델 학습 | Grad-TTS (Diffusion), WaveGrad2 (Waveform), VoiceFlow (Flow Matching), FastSpeech2 (Transformer), VITS2 (VAE/GAN), E2-TTS, F5-TTS |
| 데이터셋 | LJSpeech (단일 화자), VCTK, LibriTTS (다화자) |
| 기법 | Membership Inference Attack, Duration Predictor / Alignment 분석, Black-box Attack |
| 비교·평가 | SecMI, PIA (기존 공격), DP-SGD (방어), AUC |

---

[← 돌아가기]({{ '/speech/' | relative_url }})
