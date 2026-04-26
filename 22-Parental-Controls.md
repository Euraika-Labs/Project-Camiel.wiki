# 22 — Parental Controls

## Doel

Ouders moeten vertrouwen hebben in Camiel. Ze moeten zien en kunnen bepalen hoe de app werkt.

## MVP ouderhoek

MVP toont een placeholder met:

- uitleg over veiligheid;
- AI-status;
- privacybelofte;
- kindprofiel placeholder;
- sessieoverzicht placeholder.

## Latere ouderfuncties

### Kindprofiel

- nickname of pseudoniem;
- leeftijdscategorie;
- leesniveau;
- taal;
- prikkelarme modus;
- audio voorkeur.

### AI-instellingen

Opties:

- AI uit;
- alleen vooraf goedgekeurde reacties;
- beperkte uitleg-AI;
- meer adaptieve AI met logging.

Default:

- veiligste modus.

### Contentniveau

Ouders kunnen kiezen:

- beginner;
- gemiddeld;
- gevorderd;
- thema’s aan/uit.

### Tijd

- sessieduur;
- pauzeherinnering;
- geen streaks.

### Inzicht

Ouders zien:

- gelezen verhalen;
- geoefende woorden;
- algemene voortgang;
- safety fallback events;
- geen onnodig volledige conversaties.

### Datarechten

Ouders kunnen:

- data verwijderen;
- export aanvragen;
- toestemming intrekken.

## Parent gate

Ouderhoek moet niet zomaar toegankelijk zijn voor heel jonge kinderen.

MVP:

- simpele “voor grote mensen” gate.

Later:

- PIN;
- login;
- magic link.

## Copy voor ouderhoek

> Camiel is ontworpen als veilige leesvriend. AI is beperkt en wordt gefilterd. U kunt later instellen hoeveel hulp Camiel mag geven en welke gegevens worden bewaard.

## Codex implementatie

Codex moet vanaf MVP minstens deze structuur voorzien:

```text
parent_settings = {
  "ai_mode": "mock_only",
  "audio_enabled": true,
  "reduced_motion": false,
  "max_session_minutes": 10,
  "content_level": "beginner"
}
```

## Default settings

Veilige defaults:

```json
{
  "ai_mode": "approved_or_mock_only",
  "store_raw_inputs": false,
  "external_analytics": false,
  "audio_enabled": true,
  "session_limit_minutes": 10
}
```
