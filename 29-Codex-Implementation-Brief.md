# 29 — Codex Implementation Brief

## Rol van Codex

Codex moet dit project behandelen als een professioneel product in vroege fase.

Niet als demo.

Niet als hackathon.

Niet als open chatbot.

## Wat Codex eerst moet doen

1. Lees alle contextbestanden.
2. Maak repo skeleton.
3. Maak Godot app skeleton.
4. Maak backend API skeleton.
5. Maak contentstructuur.
6. Maak promptstructuur.
7. Maak safety wrapper placeholder.
8. Maak mock AI provider.
9. Maak tests.
10. Documenteer setup.

## Belangrijkste interpretatie

Camiel is:

- een Berner Sennenhond;
- een kindvriendelijk leermaatje;
- geïnspireerd op mijn vader Camiel;
- warm, rustig, intelligent;
- privacy- en safety-first.

## Codex mag aannemen

Als details ontbreken:

- kies Nederlands als default taal;
- kies Godot 4.x;
- kies FastAPI;
- kies SQLite;
- kies mock AI;
- kies lokale JSON content;
- kies veilige defaults.

## Codex mag niet aannemen

- dat open chat toegestaan is;
- dat kinderen direct met AI mogen praten;
- dat privacy later komt;
- dat oudercontrole optioneel is;
- dat vader-inspiratie betekent dat app hem imiteert;
- dat commerciële tracking oké is.

## Eerste deliverable

Een repo met:

```text
camiel/
  README.md
  CONTEXT.md
  apps/godot/...
  services/api/...
  content/...
  prompts/...
  docs/...
  docker-compose.yml
  .env.example
```

## Backend deliverable

- FastAPI app;
- `/health`;
- `/content/stories`;
- `/content/stories/{id}`;
- `/ai/respond`;
- safety service;
- mock AI provider;
- audit service placeholder;
- pytest tests.

## Godot deliverable

- startscene;
- storyscene;
- mini-game placeholder;
- Camiel placeholder sprite;
- content loader;
- dialogue box;
- API client stub.

## Content deliverable

- first story JSON;
- word paws exercise JSON;
- dialogue lines JSON;
- safety fallback JSON.

## Tests deliverable

- content schema test;
- safety fallback test;
- API endpoint test;
- mock AI test.

## Quality bar

Codex moet duidelijke namen gebruiken, kleine functies, veilige defaults en documentatie.

Geen overengineering, maar wel architectuur die later niet weggegooid moet worden.
