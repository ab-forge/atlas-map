---
id: ps5-cabinet-cooling
kind: idea
title: PS5 overheats in the media cabinet
created: 2026-12-07
updated: 2026-12-07
by: ablack94
links:
  - control-theory
  - heat-transfer
tags:
  - home
  - control-systems
  - problem
status: seed
needs:
  - skill: heat-transfer
    level: 2
  - skill: control-theory
    level: 2
  - skill: microcontrollers
    level: 2
  - skill: fabrication
    level: 2
owner: ablack94
wants: "Build the first version of the plan: two temperature sensors, two fans, one microcontroller. Log temperatures before tuning anything."
---
The PS5 lives in a closed media cabinet with no cooling or ventilation. During a gaming session the cabinet gets dangerously hot and the console overheats.

Why it's interesting: a real, practical control systems problem (keep the cabinet cool, quietly), and a good first hands-on step into control theory.

## Current plan

- Two temperature sensors: one inside the cabinet, one outside it in the room.
- An intake fan and an exhaust fan.
- A small microcontroller runs a PID loop on the fans to keep the inside temperature close to the outside temperature.

Hard parts in the fan loop:
- **Under-driving:** fans stall or won't start below a minimum duty cycle, so the low end of the output range doesn't behave like the rest.
- **Noise:** the loop shouldn't just slam the fans to full speed. Quiet matters, because it's a media cabinet.
- **Slow reaction:** the fans should start responding when the cabinet first begins to warm, not only after it's already hot.

Other approaches can go here, or in their own notes that link back, if this plan doesn't work out.

Also touches: analog electronics (driving fans, power), CAD and 3D printing (fan mounts, ducts), differential equations (if modelling the cabinet as a thermal plant).
