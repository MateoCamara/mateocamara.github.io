---
title: "Expanding the Frontiers of Web Audio With Autoencoders and JavaScript"
eyebrow: "Audio Intellimixer"
authors:
  - Mateo Cámara
  - José Luis Blanco
affiliation: "Universidad Politécnica de Madrid"
status:
  - Published
venue: "J. Audio Eng. Soc."
year: 2022
links:
  demo: "https://mateocamara.com/os/intellimixer/"
  paper: "https://doi.org/10.17743/jaes.2022.0046"
  code: "https://github.com/MateoCamara/Audio-intellimixer"
  video: "https://www.youtube.com/watch?v=qaBuuZhWuqA"
doi: "10.17743/jaes.2022.0046"
reference: >-
  M. Cámara and J. L. Blanco, "Expanding the Frontiers of Web Audio With Autoencoders
  and JavaScript," Journal of the Audio Engineering Society, vol. 70, no. 11,
  pp. 979–989, 2022.
bibtex: |
  @article{camara2022expanding,
    title   = {Expanding the Frontiers of Web Audio With Autoencoders and {JavaScript}},
    author  = {C{\'a}mara, Mateo and Blanco, Jos{\'e} Luis},
    journal = {Journal of the Audio Engineering Society},
    volume  = {70},
    number  = {11},
    pages   = {979--989},
    year    = {2022},
    doi     = {10.17743/jaes.2022.0046}
  }
summary: >-
  A browser application that generates new sounds by sampling the latent space of a
  Variational Autoencoder, fed live by Freesound queries.
---

Audio Intellimixer generates new sounds by sampling the latent space of a Variational
Autoencoder, entirely in the browser. Launch it from the **Live demo** button above. The
code is on [GitHub](https://github.com/MateoCamara/Audio-intellimixer).

## Watch

{% include youtube.html id="qaBuuZhWuqA" title="Audio Intellimixer walkthrough" %}

## How it works

The app loads default encoder/decoder models, then lets you query
[Freesound](https://freesound.org). Retrieved sounds are converted to spectrograms and
passed through the encoder (optionally one you've uploaded), producing a *D*-dimensional
latent space. Two of those dimensions are plotted; clicking a point samples a new latent
vector — its position read as a Euclidean blend of the source sounds — which the decoder
turns back into a spectrogram and, finally, an audible, downloadable waveform.

## Quick guide

The live demo opens on a bundled map of Freesound clips.

- **Click** a point to hear the clip.
- **Drag** across the map to morph between sounds.
- **Scroll** to zoom. **Space + drag** pans.
- **New map** builds a map from a few comma-separated words. Each word pulls a random set
  of Freesound clips.

The walkthrough video shows the original version described in the paper, with a
Freesound query box, latent-axis selectors and the option to upload your own
autoencoder. The paper describes advanced usage in detail.

## Notes

Tested in Google Chrome. If you hit problems, check the walkthrough video and get in
touch through the contact links below.
