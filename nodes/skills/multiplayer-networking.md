---
id: multiplayer-networking
kind: skill
title: Multiplayer game networking
created: 2027-01-02
updated: 2027-01-02
by: ablack94
tags:
  - games
  - software
  - web
parent: distributed-systems
levels:
  "1": Has run a multiplayer demo or tutorial, such as a WebSocket chat.
  "2": "Builds a small lobby-based multiplayer game: rooms, joining, server-held state broadcast to clients."
  "3": "Builds an authoritative game server that survives real play: reconnects, late joins, desyncs, clients that lie."
  "4": Handles latency properly (client prediction, interpolation, rollback) and runs many rooms across servers.
  "5": Could teach it; designs netcode for fast competitive games.
---
Keeping several players in one shared game: lobbies and rooms, WebSockets or WebRTC, who holds the true state, syncing it, and coping with lag, drops and cheating.
