# 33 — Data Logging and Audit

## Doel

Audit logging moet veiligheid en transparantie ondersteunen zonder kinderen onnodig te surveilleren.

## Wat loggen?

Minimaal:

- timestamp;
- session id;
- child profile pseudoniem/id;
- activity;
- intent;
- safety decision;
- fallback gebruikt;
- content id;
- AI provider type.

## Wat niet loggen?

- volledige naam;
- adres;
- exacte locatie;
- school;
- telefoonnummers;
- raw gevoelige input;
- audio-opnames zonder noodzaak;
- volledige gesprekken standaard.

## Event types

```text
session_started
story_started
story_completed
exercise_started
exercise_completed
ai_request
ai_response
safety_fallback
parent_setting_changed
```

## Voorbeeld event

```json
{
  "event_type": "safety_fallback",
  "session_id": "demo-session",
  "child_profile_id": "demo-child",
  "intent": "personal_data_request",
  "fallback_used": true,
  "raw_input_stored": false,
  "timestamp": "2026-04-26T12:00:00Z"
}
```

## Ouderweergave

Ouders krijgen samenvattingen, geen technische dumps.

Voorbeeld:

> “Camiel heeft vandaag één keer gekozen voor een veilige standaardreactie.”

## Developer logs

Technische logs mogen details bevatten over services, maar geen kindprivédata.

## Retentie

MVP:

- lokale logs;
- korte retentie;
- duidelijke delete mogelijkheid later.

Productie:

- retentiebeleid;
- versleuteling;
- toegang beperkt;
- audit op toegang.

## Codex taak

Implementeer `AuditService` als placeholder met duidelijke interface, zodat latere opslag eenvoudig kan worden vervangen.
