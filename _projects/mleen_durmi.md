---
layout: default
title: "DurMI — Training 7 Generative Models and Detecting Training Data in a Single Forward Pass"
importance: 3
category: mle-en-page
portfolio: mle-en
permalink: /mle-en/durmi/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/mle-en/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Research · Model Training</div>
    <h1>DurMI — Training 7 Generative Models and Detecting Training Data in a Single Forward Pass</h1>
    <p class="pj-lead">I trained seven text-to-speech (TTS) models spanning Diffusion, Flow Matching, and VAE/GAN architectures, and built a method that tells whether a sample was in the training set using a single forward pass, 50–100× faster than prior methods.</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>ACM AsiaCCS 2027 (to appear)<br>PCT patent filed<br>AISEC Lab, Ewha Womans University</p>
    <span class="pj-label">Authors</span>
    <p>Bona Kim, <b><u>Saeyeon Hong</u></b>, YeonSeo Cho, Minji Jo, Se Eun Oh</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>PyTorch</span><span>Grad-TTS</span><span>VoiceFlow</span><span>VITS2</span><span>FastSpeech2</span><span>WaveGrad2</span><span>E2-TTS</span><span>F5-TTS</span><span>DP-SGD</span></div>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/dumi.png' | relative_url }}" alt="DurMI overview"></div>

<div class="pj-body" markdown="1">

Generative models tend to memorize their training data, which means outsiders may be able to tell what data a model was trained on. DurMI is a membership inference attack that measures this risk for speech synthesis models.

## Training seven models across different architectures

To show the method isn't tied to one model, it has to be tested across many architectures. I trained Grad-TTS (Diffusion), WaveGrad2 (waveform generation), VoiceFlow (Flow Matching), FastSpeech2 (Transformer), VITS2 (VAE/GAN), and E2-TTS and F5-TTS (Flow Matching + DiT) on LJSpeech, VCTK, and LibriTTS, and used them as targets.

## One forward pass instead of repeated sampling

Prior methods (SecMI, PIA) repeat the diffusion denoising process many times, making each decision expensive. DurMI builds on the observation that a model reproduces the sound durations of its training sentences unusually accurately. It computes the duration predictor's error in a single forward pass. For F5-TTS, which has no explicit duration predictor, I designed a black-box variant that uses only the length of the generated audio.

## Results

DurMI consistently outperformed the strongest prior attacks and ran about 100× faster than SecMI and 50× faster than PIA per sample. It kept an AUC above 98% even under DP-SGD, a standard privacy defense. The work has been filed as a PCT patent (PCT/KR2025/018193).

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/mle-en/' | relative_url }}">← Back to list</a></div>

</div>
