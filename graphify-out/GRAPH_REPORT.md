# Graph Report - .  (2026-06-15)

## Corpus Check
- Corpus is ~1,857 words - fits in a single context window. You may not need a graph.

## Summary
- 24 nodes · 22 edges · 6 communities (5 shown, 1 thin omitted)
- Extraction: 68% EXTRACTED · 32% INFERRED · 0% AMBIGUOUS · INFERRED: 7 edges (avg confidence: 0.91)
- Token cost: 150 input · 300 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Project Metadata and Dependencies|Project Metadata and Dependencies]]
- [[_COMMUNITY_Card State and Operations|Card State and Operations]]
- [[_COMMUNITY_API Testing and Implementation|API Testing and Implementation]]
- [[_COMMUNITY_Project Documentation and Frontend|Project Documentation and Frontend]]
- [[_COMMUNITY_Project Scripts and Execution|Project Scripts and Execution]]
- [[_COMMUNITY_Session Deliverables Documentation|Session Deliverables Documentation]]

## God Nodes (most connected - your core abstractions)
1. `cards` - 5 edges
2. `Kanban Board Description` - 4 edges
3. `scripts` - 3 edges
4. `Missing PATCH Move Endpoint Description` - 2 edges
5. `PATCH Move Endpoint Requirements` - 2 edges
6. `dev` - 1 edges
7. `test` - 1 edges
8. `express` - 1 edges
9. `app` - 1 edges
10. `Kanban Board Frontend` - 1 edges

## Surprising Connections (you probably didn't know these)
- `addCard function` --references--> `cards`  [INFERRED]
  public/index.html → server.js
- `del function` --references--> `cards`  [INFERRED]
  public/index.html → server.js
- `load function` --references--> `cards`  [INFERRED]
  public/index.html → server.js
- `move function` --references--> `cards`  [INFERRED]
  public/index.html → server.js
- `GEMINI.md Documentation` --conceptually_related_to--> `Kanban Board Description`  [INFERRED]
  GEMINI.md → README.md

## Import Cycles
- None detected.

## Communities (6 total, 1 thin omitted)

### Community 0 - "Project Metadata and Dependencies"
Cohesion: 0.33
Nodes (5): dependencies, express, name, type, version

### Community 1 - "Card State and Operations"
Cohesion: 0.40
Nodes (5): addCard function, del function, load function, move function, cards

### Community 2 - "API Testing and Implementation"
Cohesion: 0.50
Nodes (3): Missing PATCH Move Endpoint Description, app, PATCH Move Endpoint Requirements

### Community 3 - "Project Documentation and Frontend"
Cohesion: 0.50
Nodes (4): GEMINI.md Documentation, Kanban Board Frontend, Kanban Board Description, Kanban Review Skill

### Community 4 - "Project Scripts and Execution"
Cohesion: 0.67
Nodes (3): scripts, dev, test

## Knowledge Gaps
- **15 isolated node(s):** `name`, `version`, `type`, `dev`, `test` (+10 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `cards` connect `Card State and Operations` to `API Testing and Implementation`?**
  _High betweenness centrality (0.166) - this node is a cross-community bridge._
- **Why does `Kanban Board Description` connect `Project Documentation and Frontend` to `API Testing and Implementation`?**
  _High betweenness centrality (0.130) - this node is a cross-community bridge._
- **Why does `scripts` connect `Project Scripts and Execution` to `Project Metadata and Dependencies`?**
  _High betweenness centrality (0.051) - this node is a cross-community bridge._
- **Are the 4 inferred relationships involving `cards` (e.g. with `addCard function` and `del function`) actually correct?**
  _`cards` has 4 INFERRED edges - model-reasoned connections that need verification._
- **Are the 3 inferred relationships involving `Kanban Board Description` (e.g. with `GEMINI.md Documentation` and `Kanban Board Frontend`) actually correct?**
  _`Kanban Board Description` has 3 INFERRED edges - model-reasoned connections that need verification._
- **What connects `name`, `version`, `type` to the rest of the system?**
  _15 weakly-connected nodes found - possible documentation gaps or missing edges._