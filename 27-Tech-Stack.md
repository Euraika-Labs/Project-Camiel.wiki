# 27 — Tech Stack

Dit is de oorspronkelijk voorgestelde stack. De [actuele werkversie](Actuele-werkversie) draait in Godot 4.7.2 met 3D-scènes en de Compatibility-renderer.

## Gameclient

- Godot 4.x
- GDScript
- 2D scenes
- JSON content loader
- local audio playback

## Backend

Aanbevolen MVP:

- Python 3.12+
- FastAPI
- Pydantic
- SQLite
- pytest
- uvicorn

Alternatief later:

- Node/NestJS kan, maar FastAPI is eenvoudiger voor MVP.

## AI

MVP:

- MockAIProvider
- rule-based fallbacks

Later:

- provider-agnostic AI abstraction;
- safety middleware;
- prompt templates;
- output filter;
- audit logs.

## Content

- JSON voor machineleesbare content;
- Markdown voor docs en verhaalontwikkeling;
- content validator;
- Git versioning.

## DevOps

- Docker Compose;
- `.env.example`;
- local dev scripts;
- tests;
- linting.

## Repository

Monorepo:

```text
camiel/
  apps/godot/
  services/api/
  content/
  prompts/
  docs/
  tests/
  assets/
  audio/
```

## Waarom deze stack?

- Godot houdt game laag controleerbaar.
- FastAPI maakt safety/backend snel testbaar.
- JSON content maakt uitbreiding eenvoudig.
- Mock AI voorkomt dat safety later pas wordt toegevoegd.

## Geen shortcuts

Niet doen:

- AI direct vanuit Godot aanroepen;
- content hardcoden in scenes;
- parent controls overslaan;
- safety pas later bouwen;
- privacy pas later bedenken.
