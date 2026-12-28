---
id: artist-lora-pipeline
kind: idea
title: Artist-led LoRA style pipelines
created: 2026-12-28
updated: 2026-12-28
by: ablack94
tags:
  - ai
  - art
  - ml
status: seed
needs:
  - skill: diffusion-models
    level: 3
  - skill: visual-art
    level: 2
  - skill: python
    level: 2
  - skill: linux
    level: 2
owner: ablack94
wants: Find an artist (or a body of art you own) to work with, then train a first style LoRA on a local model and judge it against the originals.
---
Explore AI art generation the way an artist would use it: train LoRAs on an existing image model so it picks up an art style, ideally one made by a real artist, to set the tone for what gets generated. The point is to keep ownership and control over the art and avoid the generic "AI slop" look.

It is an experiment in two things: how an artist would actually use these models, and what the pipeline needs to look like to produce good LoRAs for a specific themed task.

Also touches: machine learning basics (overfitting, evaluating runs), dataset curation and captioning, GPU setup and CUDA, data pipelines.
