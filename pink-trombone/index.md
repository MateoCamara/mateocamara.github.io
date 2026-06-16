---
title: "Parameter Optimization for a Physical Model of the Vocal System"
eyebrow: "Pink Trombone"
authors:
  - Mateo Cámara
  - José Luis Blanco
  - Joshua D. Reiss
affiliation: "Universidad Politécnica de Madrid · Queen Mary University of London"
status:
  - Published
venue: "EURASIP J. Audio Speech Music Process."
year: 2025
links:
  paper: "https://link.springer.com/article/10.1186/s13636-025-00414-5"
  demo: "https://mateocamara.com/pink-trombone/"
  survey: "https://www.mateocamara.com/pruebas-subjetivas"
  model: "/pink-trombone/visqol_model/libsvm_svr_pinktrombone_model.txt"
abstract: >-
  We evaluate black-box and grey-box optimization of the parameters of a simplified
  physical synthesizer — the Pink Trombone — to emulate male and female vocal tracts
  for vocalic and non-speech sounds. A genetic optimizer with Mel-spectrogram
  representations infers articulatory parameters from human recordings by direct
  spectral comparison with the synthesizer's output, optimized over temporal windows
  with a modified objective metric for temporal coherence. We also study grey-box
  approaches: pYIN for fundamental-frequency prediction and a ResNet-based network to
  seed the optimization. Subjective tests confirm the synthesizer convincingly mimics
  human vocal sounds and show a marked improvement over previous state of the art.
  These evaluations also let us fine-tune the ViSQOL perceptual metric, giving a
  calibrated tool for assessing physical-synthesizer modeling.
---

## Watch

{% include youtube.html id="Nvkuxy711YY" title="Pink Trombone optimization — demo" %}

The interactive demo above the title lets you try a handful of yawns and vowels in the
browser. Every sample used in the study is collected below.

## Listen

Three comparisons, each as a grid of audio players. Drag horizontally on narrow
screens — the row labels stay pinned.

{% include audio-matrix.html matrix=site.data.pink_trombone.gender %}
{% include audio-matrix.html matrix=site.data.pink_trombone.penalization %}
{% include audio-matrix.html matrix=site.data.pink_trombone.initialization %}

## Perceptual metric — ViSQOL for the Pink Trombone

The subjective tests let us calibrate [ViSQOL](https://github.com/google/visqol) for
this domain. Download the fitted support-vector-regression model:

[Download the SVR model →](visqol_model/libsvm_svr_pinktrombone_model.txt)

After installing ViSQOL (see its [user guide](https://github.com/google/visqol)), run:

```bash
./bazel-bin/visqol \
  --reference_file ref1.wav \
  --degraded_file deg1.wav \
  --similarity_to_quality_model libsvm_svr_pinktrombone_model.txt
```

## The listening test

The subjective evaluation ran as a MUSHRA test on
[Go Listen](https://www.mateocamara.com/pruebas-subjetivas) (in Spanish — your browser
can translate it). The full questionnaire, translated to English, is documented in the
[test appendix](questionnaire/).
