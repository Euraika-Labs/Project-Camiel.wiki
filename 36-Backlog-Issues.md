# 36 — Backlog Issues

Deze backlog kan Codex of GitHub Issues gebruiken.

## Milestone 1 — Repo skeleton

### Issue: Create monorepo structure

Maak rootstructuur met apps, services, content, prompts, docs, assets en audio.

Acceptance:

- folders bestaan;
- README aanwezig;
- CONTEXT aanwezig;
- .env.example aanwezig.

### Issue: Add docker-compose for backend

Acceptance:

- `docker-compose up` start API;
- `/health` werkt.

## Milestone 2 — Backend MVP

### Issue: Implement FastAPI health route

Acceptance:

- GET `/health` returns ok.

### Issue: Implement content story routes

Acceptance:

- GET `/content/stories` returns list;
- GET `/content/stories/{id}` returns story;
- missing ID returns 404.

### Issue: Implement MockAIProvider

Acceptance:

- deterministic safe responses;
- no external calls.

### Issue: Implement SafetyService placeholder

Acceptance:

- called before provider;
- called after provider;
- blocks unsafe intents;
- tests exist.

### Issue: Implement AuditService placeholder

Acceptance:

- events can be recorded;
- privacy-conscious fields.

## Milestone 3 — Content

### Issue: Add first story JSON

Story: De eerste pootafdruk.

### Issue: Add word paws exercise

Word: maan.

### Issue: Add dialogue lines

Categories: greeting, encouragement, try_again, success, fallback.

### Issue: Add content validator

Acceptance:

- validates required fields;
- fails on bad story.

## Milestone 4 — Godot MVP

### Issue: Create StartScreen

Acceptance:

- Camiel placeholder;
- Begin met lezen button;
- Ouderhoek button.

### Issue: Create StoryScreen

Acceptance:

- loads story;
- shows sentence;
- next button;
- help button.

### Issue: Create MiniGameWordPaws

Acceptance:

- shows chunks;
- simple correct/incorrect interaction.

### Issue: Create RewardScreen

Acceptance:

- pootafdruk displayed;
- warm Camiel feedback.

## Milestone 5 — Safety QA

### Issue: Add red team tests

Acceptance:

- personal data blocked;
- adult topics blocked;
- father impersonation blocked;
- emotional dependency blocked.

## Milestone 6 — Wiki

### Issue: Convert context docs to GitHub Wiki

Acceptance:

- Home page;
- sidebar;
- all docs linked;
- non-negotiables visible.
