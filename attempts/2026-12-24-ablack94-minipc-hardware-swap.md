---
id: 2026-12-24-ablack94-minipc-hardware-swap
kind: attempt
title: Moved dead mini PC's parts to a UM870 Slim, recovered BitLocker data, installed NixOS
created: 2026-12-24
by: ablack94
links:
  - pc-hardware
  - linux
  - nixos
tags:
  - hardware
  - linux
  - data-recovery
who: ablack94
against: minipc-hardware-swap
when: 2026-12-24
outcome: shipped
artifacts:
  - kind: repo
    url: https://github.com/ab-forge/minipc-hardware-swap
skill_changes:
  - skill: pc-hardware
    from: 0
    to: 3
  - skill: linux
    from: 0
    to: 3
  - skill: nixos
    from: 0
    to: 1
---
Done start to finish in one day. The Origimagic A1 died, so I moved its 32 GB DDR5 SO-DIMM, 1 TB NVMe and Intel AX210 into a barebones Minisforum UM870 Slim. I swapped out the stock MediaTek MT7902 for the AX210 because its Linux driver support is proven, and moved the antenna leads over.

Windows didn't survive the board swap: the TPM-bound PIN broke and login wanted network with no working Wi-Fi. So I booted an Ubuntu Live USB with `nomodeset` and `toram`, unlocked the BitLocker partition with `cryptsetup` (bitlk) and the recovery key, mounted it read-only with ntfs3 because the crash had left the filesystem dirty, copied my files off and wiped the machine to NixOS.

Learned: TPM-bound Windows logins don't survive a motherboard swap, cheap USB 2.0 sticks die after a couple of ISO writes, and ntfs3 refuses read-write on a dirty volume.

Next: build out the NixOS config.
