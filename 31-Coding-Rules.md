# 31 — Coding Rules

## Algemene regels

- Schrijf leesbare code.
- Gebruik duidelijke namen.
- Houd functies klein.
- Scheid verantwoordelijkheden.
- Bouw safety als aparte laag.
- Bouw content los van code.
- Voeg tests toe voor kritieke logica.

## Verboden

- Hardcoded AI responses verspreid in UI-code.
- Directe AI-provider calls vanuit Godot.
- Parent settings negeren.
- Raw child input onnodig opslaan.
- Safety overslaan “voor MVP”.
- Ongeteste safety flows.

## Backend regels

- Routers dun houden.
- Services bevatten logica.
- Pydantic voor request/response models.
- Config centraal.
- Provider abstraction voor AI.
- Tests voor elke router.

## Godot regels

- Scenes overzichtelijk houden.
- Scripts niet alles laten doen.
- Content loader apart.
- API client apart.
- Dialogue controller apart.
- Geen grote logica in knop callbacks.

## Content regels

- JSON valideren.
- IDs stabiel houden.
- Geen content zonder niveau.
- Geen zware thema’s in beginner content.

## Prompt regels

- Prompts in bestanden.
- Prompt templates beperkt houden.
- Outputformat specificeren.
- Safetyregels herhalen.
- Prompt tests voorzien.

## Naming

Bestanden:

```text
lowercase_with_underscores.ext
```

Classes:

```text
PascalCase
```

Functions:

```text
snake_case
```

Godot signals:

```text
snake_case
```

## Logging

Log technisch genoeg, maar privacybewust.

Nooit:

- volledige child personal data;
- geheimen;
- adres;
- raw gevoelige input.

## Error handling

Kinderen zien kindvriendelijke errors.

Developers zien technische logs.

## Tests eerst voor safety

Safety tests zijn belangrijker dan polish.
