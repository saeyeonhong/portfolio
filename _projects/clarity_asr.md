---
layout: page
title: "Clarity Challenge 3 — 보청기 사용자가 말을 얼마나 알아듣는지 AI로 예측하기"
description: Clarity Workshop 2025 (Interspeech 위성 워크숍) · 챌린지 상위 5위
importance: 2
category: speech-ai
img: assets/img/clarity.png
permalink: /projects/clarity_asr/
---

**저자** H. Jeon, J. Hong, <u><b>Saeyeon Hong</b></u> (제3저자), H. Kang, B. Kim, S. E. Oh, N. Kim<br>
**소속** 이화여자대학교 × Purdue University

{% include figure.liquid path="assets/img/clarity.png" class="img-fluid rounded z-depth-1" %}

### TL;DR

보청기를 통해 전달된 음성을 청각장애인이 얼마나 잘 이해하는지 예측하는 연구입니다.
단어별 청취 평가 점수를 정답으로 활용해, 보청기 출력 음성만으로 음성 이해도를 예측하는 모델을 개발했습니다.

### 문제

- 기존 음성 명료도 평가 지표인 HASPI는 깨끗한 원본 음성이 필요하다는 한계가 있습니다.
- 기존 ASR 기반 연구도 사전학습 모델을 동결해 특징 추출기로만 활용하는 데 머물렀습니다.

### 접근

1. **Whisper**를 보청기 출력 음성에 맞게 파인튜닝하고, 좌·우 채널별 ASR 모델 학습
2. 파인튜닝한 Whisper의 hidden state를 음성 표현으로 추출하고, **CNN+Self-Attention**과 **Transformer** 기반 예측 모델을 설계·비교

### 결과

| | PCC ↑ | RMSE ↓ |
|---|---|---|
| HASPI v2 (dev) | 0.72 | 28.00 |
| **Ours (dev)** | **0.82** | **22.95** |
| **Ours (eval)** | **0.78** | **25.82** |

- dev 셋에서 HASPI v2 대비 RMSE **약 18% 개선**
- **CPC3 챌린지 상위 5위** 달성
- Transformer가 청력 손실 주파수의 전역적 분포를 포착하는 데 더 효과적임을 확인

### 기여

CPC3 데이터셋 구조·특성 분석과 실험 환경 구축을 담당했습니다.
청각장애인의 단어별 응답 정보까지 활용하는 추가 침습적(intrusive) 평가 시나리오를 설계·테스트했습니다.

### 기술 스택

| 구분 | 내용 |
|---|---|
| 프레임워크 | PyTorch |
| 음성 인식 모델 | Whisper (보청기 음성에 맞춰 파인튜닝, 좌·우 채널별 학습) |
| 예측 모델 | CNN + Self-Attention, Transformer |
| 평가·비교 | PCC, RMSE, HASPI v2 (기존 지표) |
| 데이터 | CPC3 (Clarity Prediction Challenge 3) |

---

[← 돌아가기]({{ '/speech/' | relative_url }})
