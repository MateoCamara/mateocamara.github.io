---
title: "Phase-Aware Transformations in Variational Autoencoders for Audio Effects"
eyebrow: "Audio VAEs · phase"
authors:
  - Mateo Cámara
  - José Luis Blanco
affiliation: "Universidad Politécnica de Madrid"
status:
  - Published
venue: "J. Audio Eng. Soc."
year: 2022
links:
  paper: "https://doi.org/10.17743/jaes.2022.0042"
  code: "https://github.com/MateoCamara/complex-vae"
  dataset: "https://huggingface.co/datasets/mcamara/beats-with-different-tools-and-materials"
doi: "10.17743/jaes.2022.0042"
reference: >-
  M. Cámara and J. L. Blanco, "Phase-Aware Transformations in Variational Autoencoders
  for Audio Effects," Journal of the Audio Engineering Society, vol. 70, no. 9,
  pp. 731–741, 2022.
bibtex: |
  @article{camara2022phase,
    title   = {Phase-Aware Transformations in Variational Autoencoders for Audio Effects},
    author  = {C{\'a}mara, Mateo and Blanco, Jos{\'e} Luis},
    journal = {Journal of the Audio Engineering Society},
    volume  = {70},
    number  = {9},
    pages   = {731--741},
    year    = {2022},
    doi     = {10.17743/jaes.2022.0042}
  }
abstract: >-
  This work analyzes how signal phase is handled in one of the most popular
  architectures for generative audio-effect synthesis: the Variational Autoencoder
  (VAE). Fourier-based autoencoders have routinely sidestepped phase — storing and
  reattaching it at the output, or regenerating it with Griffin–Lim. We instead
  evaluate VAEs whose latent space carries both amplitude and phase, and test the
  Modulated Complex Lapped Transform (MCLT) as an alternative to the Fourier
  Transform. Using a new database of percussive beats, we compare — objectively and
  in subjective-equivalent terms — FFT and MCLT autoencoders, Griffin–Lim phase
  regeneration, multi-channel networks, and the Complex VAE. The autoencoders learn
  to represent and handle phase holistically, reaching state-of-the-art quality for
  audio effects, while overall quality tracks the joint reconstruction of phase and
  amplitude.
data_file: phase_vae
audio_data:
  - phase_stft
  - phase_mclt
---

## Code and data

- [complex-vae](https://github.com/MateoCamara/complex-vae): the Complex VAE, with a complex-valued latent space.
- [mclt-griffin-lim](https://github.com/MateoCamara/mclt-griffin-lim): Griffin–Lim phase reconstruction on MCLT magnitudes.
- [MCLT-Spectrogram.js](https://github.com/MateoCamara/MCLT-Spectrogram.js): the forward MCLT in JavaScript, for the browser.
- [Beats database](https://huggingface.co/datasets/mcamara/beats-with-different-tools-and-materials): the percussion hits used in the study.

## The comparison

Each row is a reconstruction method; each column is one of eight percussion hits
(four rubber-mallet strikes, four wide-drumstick strikes) from the beats database.

- **2D-VAE / 3D-VAE** — autoencoders that encode amplitude and phase together in a
  latent space (2- or 3-dimensional convolutions over the time–frequency plane).
- **Griffin–Lim** — amplitude-only reconstruction with iterative phase regeneration,
  the classic baseline.
- **Complex VAE** — a network operating directly on complex spectra.

The two blocks below repeat the comparison under the **STFT** and the **MCLT**
representations, so you can hear how the transform choice affects phase recovery.
