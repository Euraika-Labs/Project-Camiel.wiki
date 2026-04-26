# 11 — MVP Scope

## Doel van de MVP

De MVP moet bewijzen dat Camiel werkt als gevoel, structuur en veilige basis.

De MVP hoeft niet veel content te hebben. Hij moet wel de juiste architectuur tonen.

Let op: dit document beschrijft de product-MVP waar Camiel naartoe groeit. De huidige `alpha-v0.0.1` is kleiner en beperkt tot een speelbare Godot-intro zonder backend, ouderhoek of echte AI-flow.

## MVP bevat

### Gameclient

- Godot 4.x projectstructuur;
- startscherm;
- Camiel placeholder sprite;
- dialoogbox;
- verhaalweergave;
- simpele interactieknoppen;
- één mini-game;
- audio placeholder;
- basic settings;
- oudermodus placeholder.

### Backend

- API-service;
- health endpoint;
- content endpoints;
- mock AI endpoint;
- safety wrapper placeholder;
- audit logging placeholder;
- config via `.env`.

### Content

- één verhaal;
- enkele woorden;
- één oefening;
- dialoogzinnen;
- safety fallback messages.

### Docs

- README;
- architecture;
- safety;
- privacy;
- character bible;
- Codex instructions.

## MVP niet bevat

- echte betaalflow;
- accountproductie;
- grote contentbibliotheek;
- echte stemkloon;
- onbeperkte TTS;
- social features;
- open chat;
- multiplayer;
- pushnotificaties;
- analytics buiten basisdiagnostiek.

## MVP technische endpoints

```text
GET  /health
GET  /content/stories
GET  /content/stories/{id}
POST /ai/respond
POST /audit/log
GET  /parent/summary/{child_id}
```

## MVP Godot scenes

```text
Main.tscn
StartScreen.tscn
ParentGate.tscn
StoryScreen.tscn
MiniGameWordPaws.tscn
RewardScreen.tscn
SettingsScreen.tscn
```

## MVP flow

```text
StartScreen
  -> ParentGate placeholder
  -> StoryScreen
  -> MiniGameWordPaws
  -> RewardScreen
  -> back to StartScreen
```

## Acceptatiecriteria

### Kindervaring

- Camiel begroet vriendelijk.
- Het kind kan het verhaal starten.
- Het kind krijgt minimaal drie Camiel-reacties.
- Bij fout blijft Camiel warm.
- Er is geen strafscherm.

### Technisch

- Backend draait lokaal.
- Godot kan content laden.
- Mock AI response werkt.
- Safety wrapper wordt aangeroepen.
- Logs worden lokaal geschreven.
- Tests voor content parsing en safety fallback bestaan.

### Documentatie

- Een nieuwe developer kan binnen 30 minuten begrijpen hoe het project werkt.
- Codex kan op basis van docs repo skeleton aanmaken.

## Definition of Done

MVP is done wanneer één complete sessie speelbaar is van start tot beloning, met veilige mock-AI en duidelijke documentatie.
