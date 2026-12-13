---
id: leyline
kind: idea
title: "Leyline: an MTG rules knowledge graph for deckbuilding"
created: 2026-12-13
updated: 2026-12-13
by: ablack94
links:
  - mtg-rules
  - knowledge-graphs
tags:
  - mtg
  - knowledge-graph
  - games
status: seed
needs:
  - skill: mtg-rules
    level: 3
  - skill: knowledge-graphs
    level: 3
  - skill: parsing-and-nlp
    level: 3
  - skill: python
    level: 3
  - skill: algorithms-and-data-structures
    level: 3
  - skill: data-ingestion
    level: 2
  - skill: mtg-deckbuilding
    level: 2
owner: ablack94
wants: Ingest Scryfall bulk data and the Comprehensive Rules, and break a first handful of mechanics (e.g. Mobilize) into primitive events.
---
A system to help play, learn and build decks in Magic: The Gathering. An early prototype exists, mostly Python and JavaScript, on Andrew's private Gitea (not on GitHub yet).

Codify the rules of Magic into a knowledge graph, from the Comprehensive Rules text and Scryfall data for each card's rules text. Break complex mechanics down into primitive parts so synergies can be chained. For example, Mobilize makes attacking tokens that are sacrificed later, so it touches token creation, enters-the-battlefield, sacrifice and leaves-the-battlefield effects.

**First focus:** data ingestion, deckbuilding and finding synergies.

Also touches: JavaScript (the front end), formal methods (the rules as a formal system), probability and statistics (deck maths).
