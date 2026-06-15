---
name: kanban-review
description: "Guidelines and instructions for reviewing, testing, and developing the Bun + Express Kanban board, specifically for implementing the PATCH /api/cards/:id/move endpoint and validating with TDD."
---

# Kanban Review Skill

This skill provides the review checklist, architecture guide, and test verification workflow for the Bun + Express Kanban Board API and frontend.

## Codebase Architecture

The project consists of:
- [server.js](file:///C:/Users/riffe/Downloads/kanban-starter-main/kanban-starter-main/server.js): Bun/Express backend with an in-memory card store.
- [public/index.html](file:///C:/Users/riffe/Downloads/kanban-starter-main/kanban-starter-main/public/index.html): Vanilla HTML + CSS frontend client.
- [test/cards.test.js](file:///C:/Users/riffe/Downloads/kanban-starter-main/kanban-starter-main/test/cards.test.js): API tests verifying GET, POST, and PATCH endpoints.

## Implementation Guide: PATCH /api/cards/:id/move

The target of the Session 2 TDD lab is implementing the card movement endpoint.

### Requirements

1. **Route**: `PATCH /api/cards/:id/move`
2. **Request Body**: `{ "column": "todo" | "in-progress" | "done" }`
3. **Response**:
   - `200 OK` with the updated card JSON object on success:
     ```json
     { "id": 3, "title": "Add dark mode", "column": "in-progress" }
     ```
   - `400 Bad Request` if the `column` value is invalid or missing.
   - `404 Not Found` if the card `id` does not exist.
4. **Behavior**:
   - Parse `id` as an integer.
   - Find the card in the in-memory array.
   - Update its `column` field.
   - Return the updated card.

### Verification Workflow

1. Start the server:
   ```bash
   bun run dev
   ```
2. Run the test suite:
   ```bash
   bun test
   ```
3. All tests should pass (3/3).
