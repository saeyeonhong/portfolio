# AI 리서치 엔지니어 홍세연

- email: sally99h@gmail.com 
- github: saeyeonhong.github
- portfilo: saeyeonhong.github.io/portfolio/mle


## Summary
안녕하세요. Text-to-SQL AI 챗봇 개발 경험과 생성형 모델 training 및 fine-tuning 경험이 있는, 사이버시큐리티 Core A* 급 학회 출판 경험이 있는, 한 문제를 깊게 파고들어 해결한 경험이 있는 AI 리서치 엔지니어 홍세연 입니다. 

## 핵심 역량
### 1. AI 모델 연구 및 개발 역량
- 딥러닝 모델 (CNN, RNN, Transformer, Diffusion) 숙련 및 사전 학습 경험 / 석사과정
- 데이터 정제, 레이블 설계, 모델 설계 및 개발 / 석사과정
- Text-to-SQL RAG 파이프라인 AI 챗봇 개발 경험 / FPT Software
- Clarity Challenge 5위 달성

### 2. 논문을 읽고 이해하고 모델을 구현하는 능력
- SOTA 모델 훈련 및 reproduce 경험 (Text-to-Speech 의 SOTA) 인 Grad-TTS, .... 등
- Clarity Challenge 의 모델.. ..reproduce

### 3. 논문을 발표하고 작성하는 능력
- 사이버보안 학회 A급 ACSAC 2025 에서 포스터 발표 
- 사아버보안 학회 A급 ACM AsiaCCS 2027 에 accept 됨
- 국내 사이버보안 학회 CISC-S 하계학술대회에서 발표 

### 4. 고객과 직접 소통하며 실제 서비스를 만들어 배포하는 역량 (Customer-facing)
- 프리랜서 외주로 클라이언트(369 Hold'em Pub)와 직접 요구사항을 조율하고, React.js 웹사이트를 개발해 실제 서비스로 배포·운영 / 회원 50명 이상 사용
- 사용자 요구에 맞춰 회원가입·본인인증·포인트 관리 등 고객이 직접 쓰는 기능을 설계하고 구현
- 해외 기업(FPT Software)에서 다국적 팀과 영어로 소통하며, 사내 사용자가 자연어로 데이터를 조회하는 LLM 챗봇을 end-to-end로 개발
- 사용자 경험을 기준으로 병목을 찾아 개선 / 일반 대화 응답 시간 90% 단축


## 경력 
- FPT Software 머신 러닝 엔지니어 인턴 (2024.6 ~ 2024.8)
   * 근무지: 베트남 하노이
   * 주요 업무:
      * 사내 데이터베이스를 자연어로 조회하는 LLM 기반 대화형 Text-to-SQL 시스템 개발 (프로젝트 3 참고)
      * RAG 검색 파이프라인, 시맨틱 라우팅, LLM 프롬프트 설계, 데이터베이스(MSSQL, SQLite) 연동 등 시스템 핵심 구성요소 구현
      * 일반 대화를 분기하는 라우팅 레이어로 해당 질문의 응답 시간 90% 단축
      * 다국적 팀원들과 영어로 소통하며 요구사항을 조율하고 개발 결과 공유
- 369 Hold'em Pub 프론트엔드 개발자, 프리랜서 외주 (2024.5 ~ 2024.6)
   * 근무지: 서울
   * 주요 업무:
      * React.js로 고객용 웹사이트 프론트엔드 개발 (실시간 랭킹 보드, 회원 50명 이상의 포인트 관리 기능)
      * React Context API로 10개 이상 입력 항목의 조건부 검증 로직을 갖춘 회원가입 화면 개발
      * 회원가입 및 비밀번호 재설정을 위한 휴대폰 본인인증 기능 구현
      * JWT 인증으로 회원 전용 접근을 제어하고, Axios Interceptor로 액세스 토큰 자동 갱신 구현
      * 클라이언트와 직접 요구사항을 조율하고 실제 서비스 배포까지 담당

## 프로젝트

### 1. DurMI: 음성 합성(TTS) 모델의 학습 데이터 추론 공격
* 기간/인원: 2025.03 ~ 현재 (5명, 공동 제2저자)
* 개요:
   * TTS 모델이 특정 사람의 목소리를 학습에 썼는지 알아내는 멤버십 추론 공격(MIA) 연구
   * Diffusion·Flow Matching·VAE/GAN 등 서로 다른 구조의 TTS 모델 7종을 직접 학습해 검증
   * 기존 공격 대비 50~100배 빠르고 더 정확, 방어(DP-SGD) 하에서도 AUC 98% 이상 유지
   * ACM AsiaCCS 2027 게재 예정, PCT 국제특허 출원 (PCT/KR2025/018193)
* 주요 역할:
   * Grad-TTS, VoiceFlow, VITS2, FastSpeech2, WaveGrad2, E2-TTS, F5-TTS를 LJSpeech, VCTK, LibriTTS로 학습
   * 모델이 학습한 문장의 소리 길이를 유난히 정확히 재현한다는 점에 착안, duration loss를 멤버십 신호로 제안
   * 반복 denoising이 필요한 기존 방법(SecMI, PIA) 대신 단일 forward pass로 판별하도록 설계
   * Duration Predictor가 없는 F5-TTS에서 학습 데이터의 길이 오차 범위가 좁아지는 현상을 발견, 출력 길이만 쓰는 black-box 공격으로 확장
* 사용 기술:
   * PyTorch, Diffusion, Flow Matching, VAE/GAN, Transformer, TTS

### 2. Clarity Prediction Challenge 3: 보청기 사용자 음성 이해도 예측
* 기간/인원: 2025 (7명, 제3저자, 이화여대 × Purdue University 공동연구)
* 개요:
   * 보청기 출력 음성만으로 청각장애인의 단어 정답률(%)을 예측하는 모델 개발
   * 사전학습 모델(Whisper)을 보청기 음성 도메인에 맞게 파인튜닝해 활용
   * 기존 표준 지표 HASPI v2 대비 오차(RMSE) 약 18% 개선, CPC3 챌린지 상위 5위
   * Clarity Workshop 2025 (Interspeech 위성 워크숍) 논문 게재
* 주요 역할:
   * 사전학습 모델을 고정해 쓰던 기존 방식 대신, Whisper 인코더·디코더 전체를 도메인 데이터로 파인튜닝
   * 입력 특성이 다른 좌·우 채널마다 별도 ASR 모델 학습
   * 파인튜닝한 모델의 hidden state로 CNN + Self-Attention, Transformer 예측 모델 설계·비교
   * Dev PCC 0.82 / RMSE 22.95, Eval PCC 0.78 / RMSE 25.82 달성
* 사용 기술:
   * PyTorch, Whisper, Fine-tuning, Transformer, ASR

### 3. RAG 기반 대화형 Text-to-SQL AI 챗봇
* 기간/인원: 2024.06 ~ 2024.08 (O명, FPT Software 머신러닝 엔지니어 인턴)
* 개요:
   * 기업 데이터베이스에 자연어로 질문하면 LLM이 SQL을 생성·실행해 답하는 대화형 시스템
   * RAG 검색, 시맨틱 라우팅, 멀티턴 대화를 갖춘 end-to-end 파이프라인 구축
   * 일반 대화 질문의 응답 시간 90% 단축
* 주요 역할:
   * BERT 기반 임베딩과 OpenSearch kNN 검색으로 SQL 생성에 필요한 맥락을 찾는 RAG 파이프라인 개발
   * 일반 대화를 판별해 무거운 파이프라인을 건너뛰게 하는 시맨틱 라우팅 레이어 설계
   * LLM 출력을 JSON 형식으로 제한하는 프롬프트로 SQL 파싱·실행과 오류 처리 안정화
   * LangChain 메모리로 토큰 길이를 제어하며 멀티턴 대화 관리, 대화 기록은 SQLite에 저장
* 사용 기술:
   * Python, LLM, LangChain, RAG, OpenSearch, BERT, MSSQL, SQLite, Prompt Engineering

### 4. InstantCoFFEA: GPU 기반 대규모 트래픽 상관 분석 가속 (석사 학위논문)
* 기간/인원: 2025 ~ 현재 (4명, 제1저자)
* 개요:
   * 익명 네트워크(Tor)에서 입구·출구 트래픽을 짝지어 같은 사용자를 찾는 상관 분석의 대규모 가속
   * 20만 규모에서 기존 대비 14.56배 빠르면서 정확도(PR curve)도 향상
   * arXiv Preprint 공개, CISC-S 2026 발표
* 주요 역할:
   * 모든 쌍을 비교하는 기존 방식(DeepCoFFEA)의 O(N²) 연산 병목 분석
   * GPU 기반 근사 최근접 이웃 검색(cuVS CAGRA)을 결합해 가까운 후보만 찾도록 프레임워크 재설계
   * 후보 안에서 최종 판정하는 voting 방식 재설계
   * TorPS, Tor consensus, CAIDA 토폴로지 데이터로 실제 공격 환경의 데이터 규모·기저율을 추정해 실험 가정 검증
* 사용 기술:
   * CUDA, cuVS (CAGRA, HNSW), FAISS, ANN Search, PyTorch

## 학력
- 이화여자대학교 대학원(석사), 인공지능학과, (2025.3~2027.2 졸업예정)
- 이화여자대학교 휴먼기계바이오공학부, 공학사 (2019.3~2024.8)


## 스킬
* 모델 학습·파인튜닝:
   * 사전학습 모델 Fine-tuning (Whisper 인코더·디코더 전체, 도메인 적응)
   * 생성 모델 7종 직접 학습 (Diffusion, Flow Matching, VAE/GAN, Transformer 계열)
   * 예측 모델 설계 (Transformer, CNN + Self-Attention)
* 음성 AI:
   * TTS: Grad-TTS, VoiceFlow, VITS2, FastSpeech2, WaveGrad2, E2-TTS, F5-TTS
   * ASR: Whisper
   * 데이터셋: LJSpeech, LibriTTS, VCTK, CPC3
* 벡터 검색·ANN:
   * FAISS, cuVS (CAGRA, HNSW), LSH, kNN, OpenSearch kNN
   * CUDA 기반 GPU 검색 가속
* LLM 시스템:
   * LangChain, RAG, 시맨틱 라우팅, JSON 구조화 출력, 멀티턴 메모리, Prompt Engineering
* 프레임워크:
   * PyTorch, TensorFlow, CUDA, NumPy, scikit-learn, Matplotlib
* 언어·환경:
   * Python, C, C++, SQL (MSSQL, SQLite), Bash
   * Linux GPU 서버 (NVIDIA RTX A6000), AWS, Docker, Git
* 개발 도구:
   * Claude Code, Obsidian (실험 기록 관리 및 RAG 연동)
