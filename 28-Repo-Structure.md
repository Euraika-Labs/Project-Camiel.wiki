# 28 — Repo Structure

De doelstructuur hieronder hoort bij de oorspronkelijke productvisie. De huidige projectindeling staat in de [broncode](https://github.com/Euraika-Labs/Project-Camiel/tree/04eff8368144aa5aa561b369f9953940730d274e).

## Doelstructuur

```text
camiel/
  README.md
  CONTEXT.md
  docker-compose.yml
  .env.example

  docs/
    wiki/
    architecture/
    safety/
    product/

  apps/
    godot/
      project.godot
      scenes/
      scripts/
      components/
      assets/
      config/

  services/
    api/
      app/
      tests/
      pyproject.toml
      Dockerfile

  content/
    stories/
    exercises/
    vocabulary/
    dialogue/
    rewards/
    safety/

  prompts/
    system/
    templates/
    safety/
    examples/

  assets/
    sprites/
    ui/
    backgrounds/

  audio/
    placeholders/
    recorded/

  tests/
    integration/
    content_validation/
```

## Root README

Moet bevatten:

- wat Camiel is;
- persoonlijke oorsprong;
- setup instructies;
- safety waarschuwing;
- links naar docs.

## CONTEXT.md

Moet de hoogste bron van waarheid zijn.

Codex moet deze eerst lezen.

## docs/wiki

Kan alle wiki markdown bevatten.

## content

Content is niet hetzelfde als docs.

Content is wat app gebruikt.

## prompts

Prompts staan los van code.

Elke prompt moet:

- doel hebben;
- inputformat;
- outputformat;
- safetyregels;
- voorbeelden.

## Tests

Minimaal:

- backend health;
- content schema;
- safety filters;
- mock AI;
- Godot content loading indien mogelijk.

## Codex eerste taak

Codex moet deze structuur aanmaken, zelfs als veel bestanden eerst placeholders zijn.
