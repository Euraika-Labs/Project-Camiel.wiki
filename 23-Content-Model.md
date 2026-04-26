# 23 — Content Model

## Doel

Content moet los staan van code zodat verhalen, oefeningen en dialogen veilig beheerd kunnen worden.

## Contenttypes

- stories;
- exercises;
- dialogue lines;
- vocabulary;
- rewards;
- safety fallbacks;
- audio mapping.

## Story schema

```json
{
  "id": "first-pawprint",
  "title": "De eerste pootafdruk",
  "language": "nl",
  "level": "beginner",
  "estimated_minutes": 5,
  "summary": "Camiel wacht bij het leesbankje en nodigt het kind uit om samen te lezen.",
  "sentences": [
    {
      "id": "s1",
      "text": "Camiel zit bij het bankje.",
      "focus_words": ["Camiel", "bankje"],
      "audio_key": "story_first_pawprint_s1"
    }
  ],
  "questions": [],
  "rewards": []
}
```

## Exercise schema

```json
{
  "id": "word-paws-maan",
  "type": "word_paws",
  "level": "beginner",
  "word": "maan",
  "chunks": ["m", "aan"],
  "correct_order": [0, 1],
  "feedback": {
    "success": "Ja. Je hebt het woord gebouwd.",
    "try_again": "Bijna. Luister naar het eerste stukje."
  }
}
```

## Dialogue line schema

```json
{
  "id": "encouragement_try_again_01",
  "category": "try_again",
  "text": "Bijna. We doen het samen nog eens.",
  "age_band": "5-7",
  "audio_key": "try_again_01"
}
```

## Vocabulary schema

```json
{
  "word": "bankje",
  "level": "beginner",
  "explanation": "Een bankje is een kleine bank om op te zitten.",
  "syllables": ["bank", "je"],
  "example_sentence": "Camiel zit op het bankje."
}
```

## Safety fallback schema

```json
{
  "id": "fallback_unsafe_topic_default",
  "category": "unsafe_topic",
  "text": "Daar kan ik je niet goed mee helpen. Vraag dit maar aan een grote mens die je vertrouwt. Zullen we terug naar ons verhaal gaan?"
}
```

## Contentregels

- Nederlands vanaf start ondersteunen.
- Korte zinnen voor beginners.
- Geen zware thema’s in vroege content.
- Geen schaamte rond fouten.
- Geen commerciële content.
- Geen externe links voor kinderen.

## Niveaus

### Beginner

- korte woorden;
- korte zinnen;
- veel herhaling;
- concrete onderwerpen.

### Midden

- langere zinnen;
- eenvoudige verhaallijn;
- meer vragen.

### Gevorderd

- begrijpend lezen;
- oorzaak/gevolg;
- woordenschat.

## Contentvalidatie

Codex moet een validator voorzien die controleert:

- verplichte velden;
- taal;
- lege teksten;
- niveau;
- vraagopties;
- geen verboden woordenlijst hits;
- audio keys optioneel maar consistent.
