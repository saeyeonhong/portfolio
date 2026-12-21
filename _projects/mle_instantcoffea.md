---
layout: default
title: "InstantCoFFEA — 20만 개 네트워크 흐름에서 같은 사용자를 GPU로 14배 빠르게 찾아내기"
importance: 1
category: mle-page
portfolio: mle
permalink: /mle/instantcoffea/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/mle/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Research · GPU Acceleration</div>
    <h1>InstantCoFFEA — 20만 개 네트워크 흐름에서 같은 사용자를 GPU로 14배 빠르게 찾아내기</h1>
    <p class="pj-lead">모든 쌍을 하나하나 비교하던 O(N²) 연산을 GPU 기반 근사 최근접 이웃 검색으로 바꿔, 20만 규모에서 기존 방법보다 14.56배 빠르면서도 더 정확한 트래픽 상관 분석 프레임워크를 만들었습니다.</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>석사 학위논문 (2026)<br>arXiv:2611.28653 · CISC-S 2026<br>AISEC Lab, 이화여자대학교</p>
    <span class="pj-label">Thesis</span>
    <p>Scalable Flow Correlation Attacks on Tor under Realistic Adversary Conditions</p>
    <span class="pj-label">Authors</span>
    <p><b><u>Saeyeon Hong</u></b>, Hyewon Kim, Md Saidur Rahman, Se Eun Oh</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>CNN Embedding</span><span>CUDA</span><span>cuVS CAGRA</span><span>ANN Search</span><span>Candidate Retrieval</span><span>PyTorch</span><span>Simulation</span></div>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/instantcoffea.png' | relative_url }}" alt="InstantCoFFEA"></div>

<div class="pj-body" markdown="1">

Tor는 사용자의 접속 경로를 여러 번 감춰 주는 익명 네트워크입니다. 하지만 네트워크의 입구와 출구에서 오가는 트래픽의 패턴을 비교하면, 두 흐름이 같은 사용자의 것인지 짝지을 수 있습니다. 이를 트래픽 상관 분석(flow correlation)이라고 하며, 딥러닝 기반의 DeepCoFFEA가 대표적인 방법입니다.

## 정확해도, 느리면 현실에서 쓸 수 없다

DeepCoFFEA는 입구와 출구의 모든 흐름 쌍을 하나하나 비교합니다. 흐름 수가 N개면 비교 횟수가 N²으로 늘어나, 실제 네트워크 규모에서는 계산이 감당되지 않습니다. 또 기존 연구는 공격자가 실제로 몇 개의 흐름을 관측할 수 있는지, 그중 진짜 짝은 얼마나 되는지(기저율)를 추정하지 않아, 실험 조건이 현실과 동떨어져 있었습니다.

## 모든 쌍 대신, 가까운 후보만

<div class="pj-figure" style="margin: 0.5rem 0 1.6rem;"><img src="{{ '/assets/img/instantcoffea_system_overview.png' | relative_url }}" alt="InstantCoFFEA system overview"></div>


비교 방식 자체를 바꿨습니다. 먼저 입구와 출구의 각 트래픽 흐름을 CNN 기반 임베딩 네트워크로 벡터로 바꿔, 같은 사용자의 흐름일수록 가까운 위치에 놓이게 했습니다. 그다음 GPU 기반 그래프 근사 최근접 이웃 검색인 cuVS CAGRA로 가까운 후보만 빠르게 찾고, 그 후보들 안에서만 최종 판정(voting)을 내리도록 방식을 다시 설계했습니다. 이렇게 해서 N = 20만 규모에서 기존 대비 14.56배 빨라졌고, PR curve 기준 정확도도 DeepCoFFEA를 앞섰습니다.

이 구조는 검색·추천 시스템과 같습니다. 수많은 아이템을 임베딩한 뒤 벡터 검색으로 후보를 추리고(candidate retrieval), 추린 후보 안에서만 정밀하게 판단하는(ranking) 2단계 파이프라인입니다.

## 실험 조건도 현실에 맞게

릴레이를 운영하는 공격자와 네트워크 경로를 관측하는 공격자를 시뮬레이션했습니다. TorPS, Tor consensus 문서, Tor 측정 연구, CAIDA 인터넷 토폴로지 데이터를 통합해 공격자가 실제로 관측할 수 있는 흐름 수와 기저율을 추정하고, 이 조건에서 프레임워크를 검증했습니다.

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/mle/' | relative_url }}">← 목록으로 돌아가기</a></div>

</div>
