---
title: "Open-source multilingual translation & cloned speech synthesis"
eyebrow: "Speech-to-speech"
authors:
  - Mateo Cámara
  - Juan Gutiérrez
  - María Pilar Daza
  - José Luis Blanco
affiliation: "Universidad Politécnica de Madrid"
status:
  - Open source
venue: "Forum Acusticum / Euronoise"
year: 2025
links:
  arxiv: "https://arxiv.org/abs/2507.02530"
abstract: >-
  We present an open-source system for multilingual translation and speech
  regeneration. Whisper handles speech recognition, with Voice Activity Detection to
  find speaking intervals, followed by a pipeline of large language models: one segments
  speech into coherent sentences, a second translates them. A text-to-speech module with
  voice cloning then regenerates the speech in the original speaker's voice, preserving
  naturalness and identity. Components run locally or via APIs, enabling cost-effective
  deployment — real-time translation in video calls, regeneration for broadcasts,
  Bluetooth multilingual playback — while a detailed analysis of latency and word
  accuracy demonstrates its potential for inclusive, real-world communication.
---

## Pipeline

Audio in → **Whisper** transcription with voice-activity detection → an **LLM** that
segments the transcript into complete sentences → a second **LLM** that translates them
→ a **voice-cloning TTS** that regenerates speech in the original speaker's voice. Every
stage can run locally or through an API, so the system scales from a laptop to a server.

## Results

Subjects scored the system sentence by sentence:

<div class="figure-grid">
{% include figure.html src="figs/sentence1.png" alt="Subject scores, sentence 1" caption="Sentence 1" %}
{% include figure.html src="figs/sentence2.png" alt="Subject scores, sentence 2" caption="Sentence 2" %}
{% include figure.html src="figs/sentence3.png" alt="Subject scores, sentence 3" caption="Sentence 3" %}
{% include figure.html src="figs/sentence4.png" alt="Subject scores, sentence 4" caption="Sentence 4" %}
</div>

## Listen

Standalone outputs presented to listeners:

{% include audio-player.html src="audios/1.wav" caption="Sample 1" %}
{% include audio-player.html src="audios/2.wav" caption="Sample 2" %}

And the paired test-vs-reference comparisons:

{% include audio-matrix.html matrix=site.data.s2s.paired %}
