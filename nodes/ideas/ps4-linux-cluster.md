---
id: ps4-linux-cluster
kind: idea
title: Linux on a PS4 for the homelab
created: 2026-12-27
updated: 2026-12-27
by: ablack94
status: seed
needs:
  - skill: reverse-engineering
    level: 3
  - skill: linux
    level: 4
  - skill: c
    level: 3
  - skill: pc-hardware
    level: 2
owner: ablack94
wants: Figure out firmware version and whether a usable jailbreak/exploit exists for it, then try to boot a Linux kernel.
---
Take an old PS4 and see whether it can run Linux well enough to join the homelab as a compute node.

Mostly a research task: find out if it's possible at all on this console's firmware, not yet a finished cluster build. Steps roughly: check the firmware version, find whether a jailbreak/exploit chain exists for it, get a Linux kernel booting (likely leaning on fail0verflow's PS4 Linux work), see what hardware actually works, then judge whether it's worth wiring into the homelab.

Also touches: distributed-systems and nixos if it ever gets far enough to join the cluster.
