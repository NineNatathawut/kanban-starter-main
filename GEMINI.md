# Graph Report - .  (2026-06-15)

## Corpus Check
- Corpus is ~1,136 words - fits in a single context window. You may not need a graph.

## Summary
- 21 nodes · 18 edges · 5 communities (4 shown, 1 thin omitted)
- Extraction: 72% EXTRACTED · 28% INFERRED · 0% AMBIGUOUS · INFERRED: 5 edges (avg confidence: 0.93)
- Token cost: 100 input · 200 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Project Metadata and Dependencies|Project Metadata and Dependencies]]
- [[_COMMUNITY_App Architecture and Testing|App Architecture and Testing]]
- [[_COMMUNITY_Card State and Operations|Card State and Operations]]
- [[_COMMUNITY_Project Scripts and Execution|Project Scripts and Execution]]
- [[_COMMUNITY_Session Deliverables Documentation|Session Deliverables Documentation]]

## God Nodes (most connected - your core abstractions)
1. `cards` - 5 edges
2. `scripts` - 3 edges
3. `Kanban Board Description` - 2 edges
4. `Missing PATCH Move Endpoint Description` - 2 edges
5. `dev` - 1 edges
6. `test` - 1 edges
7. `express` - 1 edges
8. `app` - 1 edges
9. `Kanban Board Frontend` - 1 edges
10. `addCard function` - 1 edges

## Surprising Connections (you probably didn't know these)
- `addCard function` --references--> `cards`  [INFERRED]
  public/index.html → server.js
- `del function` --references--> `cards`  [INFERRED]
  public/index.html → server.js
- `load function` --references--> `cards`  [INFERRED]
  public/index.html → server.js
- `move function` --references--> `cards`  [INFERRED]
  public/index.html → server.js
- `Kanban Board Frontend` --conceptually_related_to--> `Kanban Board Description`  [INFERRED]
  public/index.html → README.md

## Import Cycles
- None detected.

## Communities (5 total, 1 thin omitted)

### Community 0 - "Project Metadata and Dependencies"
Cohesion: 0.33
Nodes (5): dependencies, express, name, type, version

### Community 1 - "App Architecture and Testing"
Cohesion: 0.33
Nodes (4): Kanban Board Frontend, Kanban Board Description, Missing PATCH Move Endpoint Description, app

### Community 2 - "Card State and Operations"
Cohesion: 0.40
Nodes (5): addCard function, del function, load function, move function, cards

### Community 3 - "Project Scripts and Execution"
Cohesion: 0.67
Nodes (3): scripts, dev, test

## Knowledge Gaps
- **13 isolated node(s):** `name`, `version`, `type`, `dev`, `test` (+8 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `cards` connect `Card State and Operations` to `App Architecture and Testing`?**
  _High betweenness centrality (0.158) - this node is a cross-community bridge._
- **Why does `scripts` connect `Project Scripts and Execution` to `Project Metadata and Dependencies`?**
  _High betweenness centrality (0.068) - this node is a cross-community bridge._
- **Are the 4 inferred relationships involving `cards` (e.g. with `addCard function` and `del function`) actually correct?**
  _`cards` has 4 INFERRED edges - model-reasoned connections that need verification._
- **What connects `name`, `version`, `type` to the rest of the system?**
  _13 weakly-connected nodes found - possible documentation gaps or missing edges._