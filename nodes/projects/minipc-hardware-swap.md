---
id: minipc-hardware-swap
kind: project
title: Mini PC hardware transplant and Linux BitLocker recovery
created: 2026-12-23
updated: 2026-12-23
by: ablack94
links:
  - pc-hardware
  - linux
  - nixos
tags:
  - hardware
  - linux
  - data-recovery
status: done
needs:
  - skill: pc-hardware
    level: 2
  - skill: linux
    level: 3
owner: ablack94
repos:
  - ab-forge/minipc-hardware-swap
---
Andrew's Origimagic A1 mini PC (Ryzen 7 7840HS) died abruptly, leaving 32 GB of DDR5 SO-DIMM RAM, a 1 TB Kingston PCIe Gen4 NVMe SSD, and an Intel `AX210NGW` Wi-Fi 6E card intact. Rather than rebuying RAM and storage in another prebuilt, he transplanted the parts into a barebones Minisforum UM870 Slim (Ryzen 7 8745H), pulled his files off the BitLocker-encrypted Windows drive from an Ubuntu Live USB, and wiped the machine to NixOS.

Writeup and teardown photos: https://github.com/ab-forge/minipc-hardware-swap

## Notes from the build and recovery

- **Stacked M.2 slots and Wi-Fi swap:** The UM870 Slim ships with a MediaTek `MT7902BEN` card under the primary M.2 NVMe slot (mainline support only landed in Linux 7.1, so the battle-tested Intel `AX210` was worth moving over). The primary M.2 slot clamps the SSD notch under a threaded hex standoff that took a `5mm` socket to back out.
- **Why Windows wasn't salvaged:** Moving the drive to a new motherboard broke the TPM-bound Windows Hello PIN, and even after forcing the password prompt back, Windows login demanded internet while failing to detect the Wi-Fi card.
- **Live USB flashing and `toram` + `nomodeset`:** Flashed ISOs reliably from Windows with [balenaEtcher](https://etcher.io/), though cheap bulk swivel USB 2.0 drives died outright after two ISO writes (buy real flash). Booted Ubuntu 26.10 Live with `nomodeset` to avoid Radeon 780M KMS black-screen hangs and `toram` to run the entire live image out of DDR5 RAM instead of hammering a sketchy thumb drive.
- **BitLocker + dirty NTFS read-only mount:** Unlocked `nvme0n1p4` via `cryptsetup`/`bitlk` using the Microsoft account recovery key (including hyphens), then mounted the unlocked mapper device read-only (`mount -t ntfs3 -o ro`) because `ntfs3` refuses default read-write mounts when an abrupt crash leaves the NTFS dirty/hibernation bit set.

Also touches: NixOS (replacement OS after backup), Windows TPM/BitLocker failure modes, and MHF4 antenna handling.
