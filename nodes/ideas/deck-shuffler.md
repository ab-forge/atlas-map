---
id: deck-shuffler
kind: idea
title: MTG deck shuffling machine
created: 2026-12-26
updated: 2026-12-26
by: ablack94
links:
  - leyline
  - mtg-deckbuilding
tags:
  - mtg
  - hardware
  - 3d-printing
status: seed
needs:
  - skill: mechanism-design
    level: 3
  - skill: cad
    level: 3
  - skill: microcontrollers
    level: 2
  - skill: 3d-printing
    level: 3
  - skill: probability-and-statistics
    level: 2
owner: ablack94
wants: Prototype a single-card feed that pulls one card at a time off a stack without damage or double-feeds, unsleeved first.
---
Shuffling a 100-card Commander deck by hand is slow and a pain. A machine that shuffles the deck for you.

It has to work with sleeved cards in the end; a proof of concept on unsleeved cards is fine if that is much easier. Manufacturing is not the problem (good 3D printer on hand). The hard parts are the card-handling mechanism, guaranteeing it never damages a card, and making sure the shuffle is actually properly randomised.

**Approach:** don't mimic a riffle. Pick a uniform random permutation in software, then have the machine put the deck into that order, either by pulling cards from arbitrary positions or by moving the deck through a fixed set of operations that produces the target order.

**Assumption:** cards go in normalised (all upright, same side facing). Handling arbitrary orientation would make the machine much more complicated, so for now that's a separate, earlier step, not the shuffler's job.

Also touches: digital electronics (motor drivers, sensors), algorithms (turning a permutation into a sequence of machine moves), MTG deckbuilding (the use case).
