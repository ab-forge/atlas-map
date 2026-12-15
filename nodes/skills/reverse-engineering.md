---
id: reverse-engineering
kind: skill
title: Reverse engineering (apps and protocols)
created: 2026-12-15
updated: 2026-12-15
by: ablack94
tags:
  - software
  - security
parent: computer-science
levels:
  "1": Has watched an app's traffic in a proxy or opened a binary in a decompiler once.
  "2": Intercepts HTTPS traffic (mitmproxy, Charles) and replays simple API calls by hand.
  "3": Decompiles an APK or firmware, bypasses cert pinning or simple obfuscation (Frida, jadx), and rebuilds a working client.
  "4": Reverses custom auth, signed requests and undocumented binary protocols reliably.
  "5": Handles heavy obfuscation and anti-tamper; could teach it and write the tooling.
---
Working out how an undocumented app, device or protocol talks, well enough to write your own client for it: traffic interception, APK and firmware decompiling, dynamic instrumentation, replaying and rebuilding requests.
