---
layout: page
title: "Clarity Challenge 3 — 보청기 사용자가 말을 얼마나 알아듣는지 AI로 예측하기"
description: Clarity Workshop 2025 (Interspeech 위성 워크숍) · 챌린지 상위 5위
importance: 2
category: speech-ai
img: assets/img/clarity.png
permalink: /projects/clarity_asr/
---

**논문** Domain-Adapted Automatic Speech Recognition with Deep Neural Networks for Enhanced Speech Intelligibility Prediction<br>
**저자** Haeseung Jeon, Jiwoo Hong, <u><b>Saeyeon Hong</b></u>, Hosung Kang, Bona Kim, Se Eun Oh, Noori Kim<br>
**학회** The 6th Clarity Workshop on Improving Speech-in-Noise for Hearing Devices (Clarity-2025)<br>
**소속** 이화여자대학교 × Purdue University

{% include figure.liquid path="assets/img/clarity.png" class="img-fluid rounded z-depth-1" %}

### TL;DR

보청기를 통해 들은 문장을 청각장애인이 **몇 %의 단어를 맞게 알아들을지** 예측하는 연구입니다.
보청기 출력 음성에 맞춰 Whisper를 파인튜닝하고, 그 내부 표현으로 이해도를 예측해
기존 표준 지표(HASPI v2)보다 오차를 약 18% 줄였습니다.

### 문제

- 기존 음성 명료도 지표인 HASPI는 깨끗한 원본 음성이 함께 있어야 계산할 수 있습니다.
- ASR 모델을 활용한 기존 연구도 사전학습 모델을 **그대로(도메인 적응 없이)** 특징 추출기로만 쓰는 경우가 많았습니다.

### 접근

1. **Whisper 파인튜닝 (도메인 적응)**
   CPC3 학습 데이터의 보청기 출력 음성(16 kHz)과 청취자가 실제로 받아 적은 문장으로 Whisper의 인코더·디코더를 다음 토큰 예측 방식으로 파인튜닝했습니다.
   좌·우 채널을 분리해 채널마다 별도의 ASR 모델을 학습했습니다.
2. **이해도 예측 모델**
   파인튜닝한 Whisper를 고정하고 hidden state를 음성 표현으로 뽑아, 두 가지 예측 모델을 설계·비교했습니다.
   - CNN + Self-Attention
   - Transformer (인코더 2층)

외부 데이터 없이 CPC3 데이터만 사용했습니다.

### 결과

예측 대상은 **단어 정답률(%)**이고, RMSE는 실제 정답률과 예측값의 차이(%p)입니다.

| 모델 | Dev PCC ↑ | Dev RMSE ↓ | Eval PCC ↑ | Eval RMSE ↓ |
|---|---|---|---|---|
| HASPI v2 (기존 지표) | 0.72 | 28.00 | 0.70 | 29.47 |
| CNN + Self-Attention | 0.81 | 23.37 | – | – |
| **Transformer (제출 모델)** | **0.82** | **22.95** | **0.78** | **25.82** |

- HASPI v2 대비 RMSE **Dev 약 18%, Eval 약 12% 감소**
- 두 예측 모델 모두 HASPI v2를 크게 앞섰고, 문맥 전체를 보는 Transformer가 조금 더 좋았습니다.
- **CPC3 챌린지 상위 5위**

### 한계와 다음 단계

청력 손실 정보(audiogram)를 아직 쓰지 않습니다.
다음 단계로 audiogram 기반의 음소 단위 가중치를 반영하는 방향을 제시했습니다.

### 기술 스택

| 구분 | 내용 |
|---|---|
| 프레임워크 | PyTorch |
| 파인튜닝 | Whisper 인코더·디코더 Fine-tuning (좌·우 채널별 ASR, batch 16, lr 1e-5) |
| 예측 모델 | CNN + Self-Attention, Transformer Encoder (약 1.7억 파라미터) |
| 평가 | PCC, RMSE, HASPI v2 비교 |
| 데이터 | CPC3 (Clarity Prediction Challenge 3) |

### 링크

- [논문 페이지 (ISCA Archive)](https://www.isca-archive.org/clarity_2025/jeon25_clarity.html) · [PDF](https://www.isca-archive.org/clarity_2025/jeon25_clarity.pdf) · DOI: 10.21437/Clarity.2025-5

---

[← 돌아가기]({{ '/speech/' | relative_url }})
