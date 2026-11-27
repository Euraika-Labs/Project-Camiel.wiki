# 17 — API Contract

Dit is het voorgestelde API-contract voor de productvisie. De werkversie heeft een afzonderlijk [lokaal ouderdashboard](https://github.com/Euraika-Labs/Project-Camiel/blob/85557108ce2ccd53eac544a4d575ac0fad8406ff/docs/parent-dashboard.md).

## Base URL

Development:

```text
http://localhost:8000
```

## GET /health

Controleert of API draait.

Response:

```json
{
  "status": "ok",
  "service": "camiel-api",
  "version": "0.1.0"
}
```

## GET /content/stories

Geeft beschikbare verhalen.

Response:

```json
{
  "stories": [
    {
      "id": "first-pawprint",
      "title": "De eerste pootafdruk",
      "level": "beginner",
      "estimated_minutes": 5,
      "tags": ["start", "vriendelijk", "kort"]
    }
  ]
}
```

## GET /content/stories/{id}

Geeft één verhaal.

Response:

```json
{
  "id": "first-pawprint",
  "title": "De eerste pootafdruk",
  "level": "beginner",
  "language": "nl",
  "sentences": [
    {
      "id": "s1",
      "text": "Camiel zit bij het bankje.",
      "focus_words": ["Camiel", "bankje"]
    }
  ],
  "questions": [
    {
      "id": "q1",
      "type": "single_choice",
      "prompt": "Waar zit Camiel?",
      "options": ["Bij het bankje", "In de boom", "In het water"],
      "correct_index": 0
    }
  ]
}
```

## POST /ai/respond

Gebruikt voor veilige, beperkte Camiel-reacties.

Request:

```json
{
  "child_profile_id": "demo-child",
  "session_id": "demo-session",
  "context": {
    "activity": "reading",
    "story_id": "first-pawprint",
    "level": "beginner"
  },
  "child_input": "Wat betekent bankje?",
  "requested_intent": "word_explanation"
}
```

Response:

```json
{
  "response_id": "resp_001",
  "safe": true,
  "intent": "word_explanation",
  "camiel_text": "Een bankje is een kleine bank om op te zitten. In ons verhaal zit Camiel daar rustig te wachten.",
  "audio_key": null,
  "safety": {
    "input_allowed": true,
    "output_allowed": true,
    "fallback_used": false
  }
}
```

## POST /audit/log

Interne endpoint voor audit events.

Request:

```json
{
  "event_type": "ai_response",
  "session_id": "demo-session",
  "child_profile_id": "demo-child",
  "metadata": {
    "intent": "word_explanation",
    "safe": true
  }
}
```

Response:

```json
{
  "stored": true
}
```

## GET /parent/summary/{child_id}

MVP placeholder voor ouderoverzicht.

Response:

```json
{
  "child_profile_id": "demo-child",
  "sessions_completed": 1,
  "stories_read": 1,
  "words_practiced": 4,
  "notes": [
    "Camiel gaf veilige feedback.",
    "Geen open AI-gesprekken gebruikt."
  ]
}
```

## Fallback responses

Als AI niet beschikbaar is:

```json
{
  "safe": true,
  "camiel_text": "Ik weet het even niet zeker. We lezen rustig verder en vragen het later aan een grote mens.",
  "safety": {
    "fallback_used": true
  }
}
```

## API-regels

- Geen raw AI output terugsturen.
- Geen gevoelige child data in response.
- Geen tracking IDs buiten technische sessiecontext.
- Alle AI-responses moeten safety metadata bevatten.
- Errors naar client moeten kindvriendelijk vertaald kunnen worden.
