---
id: deadweight
kind: project
title: "Deadweight: a co-op/betrayal diving bell browser game"
created: 2027-01-02
updated: 2027-01-02
by: ablack94
tags:
  - game
  - browser
  - multiplayer
  - vibe-coded
status: active
needs:
  - skill: game-design
    level: 3
  - skill: ai-assisted-coding
    level: 3
  - skill: multiplayer-networking
    level: 2
  - skill: javascript
    level: 2
repos:
  - ab-forge/deadweight
owner: ablack94
wants: "Play a few rounds with 2 to 6 friends and say what felt off: the air, the votes, the quota."
---
*One bell. One tank of air. Your friends are the problem.*

**Play it:** https://play-deadweight.ablack94.dev/?k=YU47ZQfX96gxI8qFGoT98BtR

A browser game for 2 to 6 players. Everyone rides one diving bell and shares one air tank. Players grab loot and vote on whether the bell goes up or down. Together you have to bank the Company's quota over three dives. If you make it, the richest diver wins. If you miss it, nobody wins.

Andrew is vibe coding it with an AI coding agent. It's already pretty playable, and it's one of his candidates for a vibe-coded game. The current build is in the repo and hosted from his tailnet.

**Why these levels:** the game is the tension between the shared quota and each player's own haul, so getting the air, the votes and the quota balanced takes real playtesting (game design 3). Keeping a multi-file multiplayer codebase coherent through an agent takes steering, not just prompting (AI-assisted coding 3).

Also touches: visual art and art direction, TypeScript, probability (loot and air odds).
