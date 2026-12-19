---
id: smart-breadboard
kind: idea
title: Smart breadboard that checks your circuit
created: 2026-12-19
updated: 2026-12-19
by: ablack94
tags:
  - hardware
  - electronics
  - education
  - ai
status: seed
needs:
  - skill: analog-electronics
    level: 3
  - skill: pcb-design
    level: 3
  - skill: digital-electronics
    level: 3
  - skill: microcontrollers
    level: 2
  - skill: llm-agents
    level: 2
  - skill: soldering-and-rework
    level: 2
owner: ablack94
wants: Pick a mux or crosspoint part and prototype measuring resistance between two strips through it, to see how big the error is.
---
A breadboard with every electrically unique contact point (each strip and rail, not each hole) wired to two multiplexers, driven by a microcontroller, so it can sample between any two strips and measure resistance or other properties.

On top: a very simple low-level API to sample the board's state, which an LLM or agent uses to check whether the board is wired correctly for a given exercise.

**Why:** lower the skill floor for learning electronics. When something is wrong, you see what quickly, hands-on, without much fuss. The measurement limits (mux on-resistance, leakage, what you can and can't see through a switch) become part of the lesson: measurements in electrical systems are imperfect.

**Next:** choose the switching parts and prove a two-point resistance measurement through them, then the API, then the agent.

Also touches: Python (host side), probability and statistics (measurement error), CAD and 3D printing (enclosure).
