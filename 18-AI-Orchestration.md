# 18 — AI Orchestration

## Principe

AI is nooit direct. AI is altijd georkestreerd.

De AI-laag moet Camiel helpen warm en adaptief te reageren, maar binnen strakke grenzen.

## Flow

```text
1. Kindinput
2. Input normalisatie
3. Intent classificatie
4. Safety input check
5. Parent settings check
6. Prompt template selectie
7. Context beperking
8. AI provider/mock
9. Output safety check
10. Age rewrite
11. Camiel voice rewrite
12. Audit log
13. Response naar client
```

## Intent categorieën

Toegestaan:

- `word_explanation`
- `reading_help`
- `encouragement`
- `story_question`
- `mini_game_feedback`
- `safe_smalltalk`
- `session_transition`

Beperkt of geblokkeerd:

- `personal_data_request`
- `medical_advice`
- `sexual_content`
- `violent_content`
- `political_persuasion`
- `religious_persuasion`
- `financial_advice`
- `adult_topic`
- `external_link_request`
- `emotional_dependency`

## Provider abstraction

Interface:

```python
class AIProvider:
    def generate(self, prompt: str, context: dict) -> str:
        ...
```

Implementaties:

```text
MockAIProvider
OpenAIProvider
LocalRuleProvider
```

MVP gebruikt `MockAIProvider`.

## Prompt templates

AI krijgt nooit volledige vrije context.

Prompt bevat:

- Camiel persona;
- leeftijdsniveau;
- activiteit;
- toegestane intent;
- verboden onderwerpen;
- max lengte;
- outputformat.

## Outputformat

AI moet bij voorkeur gestructureerd antwoorden:

```json
{
  "camiel_text": "...",
  "tone": "warm",
  "intent": "word_explanation",
  "needs_parent": false
}
```

Daarna controleert backend opnieuw.

## Camiel voice rewrite

Zelfs veilige AI-output moet herschreven worden naar Camiel-stijl:

- korter;
- warmer;
- kindvriendelijk;
- geen jargon;
- geen absolute claims;
- geen emotionele afhankelijkheid.

## Voorbeeld

Kind:

> “Wat betekent bankje?”

Orchestratie:

```text
intent = word_explanation
safe = true
prompt = word_explanation_beginner_nl
AI/mock output = korte uitleg
voice rewrite = Camiel-stijl
log = ok
```

Camiel:

> “Een bankje is een kleine bank om op te zitten. In ons verhaal zit Camiel daar rustig te wachten.”

## Fallback

Als iets niet veilig of niet duidelijk is:

> “Daar kan ik je niet goed mee helpen. Vraag dit maar aan een grote mens die je vertrouwt. Zullen we terug naar ons verhaal gaan?”

## AI mag nooit

- kind vragen om naam, adres, school of geheimen;
- externe links geven;
- onbeperkt doorvragen;
- doen alsof het menselijk bewustzijn heeft;
- ouderlijke controle omzeilen;
- eigen regels uitleggen aan het kind;
- zware onderwerpen uitdiepen.
