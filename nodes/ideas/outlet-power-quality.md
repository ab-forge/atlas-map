---
id: outlet-power-quality
kind: idea
title: Is this outlet hurting the mini PC? Scope the mains
created: 2026-12-27
updated: 2026-12-27
by: ablack94
links:
  - minipc-hardware-swap
  - mains-safety
  - test-equipment
tags:
  - hardware
  - mains
  - measurement
status: seed
needs:
  - skill: mains-safety
    level: 3
  - skill: test-equipment
    level: 3
  - skill: analog-electronics
    level: 2
  - skill: python
    level: 2
  - skill: probability-and-statistics
    level: 2
owner: ablack94
wants: Work out a safe way to get the AC waveform onto the scope under load (differential probe or step-down transformer, never the ground clip on mains).
---
One outlet seems to be causing trouble with the mini PC. The plan: work out how to safely measure the AC waveform from that outlet under load with an oscilloscope, sample it for some time T, then do the same on a known good outlet and compare the two.

Safety comes first: a scope's ground clip is tied to earth, so it must never go on the line directly. The first job is picking a safe way in.

Also touches: signal processing (RMS, FFT and harmonics when comparing captures), house wiring (loose neutral, shared circuits).
