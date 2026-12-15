---
id: auto-park-pay
kind: idea
title: Pay for commuter parking without the mPay2Park+ app
created: 2026-12-15
updated: 2026-12-15
by: ablack94
tags:
  - android
  - car
  - automation
status: seed
needs:
  - skill: reverse-engineering
    level: 3
  - skill: android-development
    level: 3
  - skill: computer-vision
    level: 2
owner: ablack94
wants: Proxy the mPay2Park+ Android app's traffic and see whether its API is usable from our own client, and whether it pins certificates.
---
Andrew commutes from the Toms River park and ride (NJ), which takes payment through the mPay2Park+ Android app. The app is clunky, and you have to type in the spot number from the sign in front of your car.

Two layers:

1. **Skip the app.** Is there an API we can call directly? If not, can our own Android app drive the mPay2Park+ app instead (e.g. UI automation)?
2. **Read the spot number automatically.** Andrew wants a dash cam anyway: find a model the phone can reach when parked (Wi-Fi or Bluetooth) so it can grab a frame of the sign and read the spot number.

Constraint: anything running on the phone has to work on Android.

Also touches: Kotlin/Java, HTTP APIs and auth, Wi-Fi and Bluetooth device protocols, payments, dash cam hardware.
