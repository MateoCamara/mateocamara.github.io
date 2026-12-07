---
title: "Open-Source System for Multilingual Translation and Cloned Speech Synthesis"
eyebrow: "Speech-to-speech"
authors:
  - Mateo Cámara
  - Juan Gutiérrez
  - María Pilar Daza
  - José Luis Blanco
affiliation: "Universidad Politécnica de Madrid"
status:
  - Published
  - Open source
venue: "Forum Acusticum / EuroNoise"
year: 2025
links:
  paper: "https://doi.org/10.61782/fa.2025.0659"
  arxiv: "https://arxiv.org/abs/2507.02530"
  code: "https://github.com/MateoCamara/speech-translator-with-voice-cloning"
doi: "10.61782/fa.2025.0659"
reference: >-
  M. Cámara, J. Gutiérrez, M. P. Daza and J. L. Blanco, "Open-Source System for
  Multilingual Translation and Cloned Speech Synthesis," in Proceedings of the 11th
  Convention of the European Acoustics Association, Forum Acusticum / EuroNoise 2025,
  pp. 2129–2136, 2025.
bibtex: |
  @inproceedings{camara2025opensource,
    title     = {Open-Source System for Multilingual Translation and Cloned Speech Synthesis},
    author    = {C{\'a}mara, Mateo and Guti{\'e}rrez, Juan and Daza, Mar{\'i}a Pilar and Blanco, Jos{\'e} Luis},
    booktitle = {Proceedings of the 11th Convention of the European Acoustics Association, Forum Acusticum / EuroNoise 2025},
    publisher = {European Acoustics Association},
    pages     = {2129--2136},
    year      = {2025},
    doi       = {10.61782/fa.2025.0659}
  }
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

The full pipeline is open source:
[speech-translator-with-voice-cloning](https://github.com/MateoCamara/speech-translator-with-voice-cloning).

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
