# Graph Report - SDL_GameControllerDB  (2026-10-23)

## Corpus Check
- 4 semantic source files; AST status: extracted. Exclusions and reuse evidence: build-audit.json.

## Summary
- 28 nodes · 58 edges · 8 communities (4 shown, 4 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token usage: per-project usage unavailable (native Codex semantic extraction).

## Graph Freshness
- Built from commit: `7988b5e8`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Linux platform (717 mappings)
- Mac OS X platform (315 mappings)
- iOS platform (42 mappings)
- SDL GameControllerDB
- SDL 2.0.16 GameController mapping format
- SDL controller button mapping guide

## God Nodes (most connected - your core abstractions)
1. `Linux platform (717 mappings)` - 12 edges
2. `Android platform (296 mappings)` - 11 edges
3. `Mac OS X platform (315 mappings)` - 11 edges
4. `Windows platform (858 mappings)` - 11 edges
5. `iOS platform (42 mappings)` - 7 edges
6. `8BitDo Pro 2 (14 mapping entries)` - 5 edges
7. `Nintendo Switch Pro Controller (15 mapping entries)` - 5 edges
8. `PS4 Controller (65 mapping entries)` - 5 edges
9. `PS5 Controller (23 mapping entries)` - 5 edges
10. `Xbox One Controller (49 mapping entries)` - 5 edges

## Surprising Connections (you probably didn't know these)
- `8BitDo M30 (20 mapping entries)` --conceptually_related_to--> `Android platform (296 mappings)`  [EXTRACTED]
  gamecontrollerdb.txt → gamecontrollerdb.txt  _Bridges community 1 → community 0_
- `8BitDo Pro 2 (14 mapping entries)` --conceptually_related_to--> `iOS platform (42 mappings)`  [EXTRACTED]
  gamecontrollerdb.txt → gamecontrollerdb.txt  _Bridges community 0 → community 2_
- `Backbone One (14 mapping entries)` --conceptually_related_to--> `Mac OS X platform (315 mappings)`  [EXTRACTED]
  gamecontrollerdb.txt → gamecontrollerdb.txt  _Bridges community 2 → community 1_

## Import Cycles
- None detected.

## Communities (8 total, 4 thin omitted)

### Community 0 - "Linux platform (717 mappings)"
Cohesion: 0.48
Nodes (7): 8BitDo Pro 2 (14 mapping entries), Logitech F710 (9 mapping entries), Nintendo Switch Pro Controller (15 mapping entries), Valve Steam Controller (16 mapping entries), Xbox Series Controller (32 mapping entries), Android platform (296 mappings), Linux platform (717 mappings)

### Community 1 - "Mac OS X platform (315 mappings)"
Cohesion: 0.53
Nodes (6): 8BitDo M30 (20 mapping entries), PS3 Controller (37 mapping entries), Xbox 360 Controller (39 mapping entries), Xbox One Controller (49 mapping entries), Mac OS X platform (315 mappings), Windows platform (858 mappings)

### Community 2 - "iOS platform (42 mappings)"
Cohesion: 0.50
Nodes (4): Backbone One (14 mapping entries), PS4 Controller (65 mapping entries), PS5 Controller (23 mapping entries), iOS platform (42 mappings)

### Community 3 - "SDL GameControllerDB"
Cohesion: 0.50
Nodes (4): gamecontrollerdb.txt, SDL_AddGamepadMappingsFromFile, SDL_GameControllerAddMappingsFromFile, SDL GameControllerDB

## Knowledge Gaps
- **6 isolated node(s):** `SDL 2.0.16 GameController mapping format`, `SDL GameControllerDB`, `gamecontrollerdb.txt`, `SDL_AddGamepadMappingsFromFile`, `SDL_GameControllerAddMappingsFromFile` (+1 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 9 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Linux platform (717 mappings)` connect `Linux platform (717 mappings)` to `Mac OS X platform (315 mappings)`, `iOS platform (42 mappings)`?**
  _High betweenness centrality (0.059) - this node is a cross-community bridge._
- **What connects `SDL 2.0.16 GameController mapping format`, `SDL GameControllerDB`, `gamecontrollerdb.txt` to the rest of the system?**
  _6 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Android platform (296 mappings)` connect `Linux platform (717 mappings)` to `Mac OS X platform (315 mappings)`, `iOS platform (42 mappings)`?**
  _High betweenness centrality (0.048) - this node is a cross-community bridge._
- **Why does `Mac OS X platform (315 mappings)` connect `Mac OS X platform (315 mappings)` to `Linux platform (717 mappings)`, `iOS platform (42 mappings)`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._