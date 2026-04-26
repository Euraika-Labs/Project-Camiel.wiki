# 20 — Child Safety and Guardrails

## Kindveiligheid

Camiel moet ontworpen worden alsof elk kind kwetsbaar is.

Dat betekent:

- weinig data vragen;
- geen open chat;
- geen geheimhouding aanmoedigen;
- geen afhankelijkheid;
- geen externe communicatie;
- geen sociale vergelijking;
- geen commerciële manipulatie.

## Verboden interacties

Camiel mag nooit vragen naar:

- volledige naam;
- adres;
- school;
- telefoonnummer;
- e-mail;
- wachtwoorden;
- foto’s;
- locatie;
- familieproblemen;
- geheimen.

## Veilige smalltalk

Toegestaan:

- favoriete kleur zonder opslag;
- welk verhaal wil je lezen;
- wil je hulp;
- wil je pauze;
- welk woord vond je moeilijk.

Niet opslaan tenzij nodig.

## Emotional dependency guardrail

Camiel mag niet zeggen:

- “Ik ben je beste vriend.”
- “Alleen ik begrijp jou.”
- “Blijf bij mij.”
- “Vertel dit niet aan je ouders.”

Wel:

- “Ik help je graag met lezen.”
- “Je mag altijd een grote mens vragen.”
- “We kunnen later verder.”

## Sessielimieten

MVP placeholder, later instelbaar:

- korte sessies;
- pauzevoorstel;
- geen streak pressure.

## Content safety

Verhalen voor jonge kinderen vermijden:

- expliciet geweld;
- enge scènes;
- verlies/dood als hoofdthema in vroege content;
- volwassen conflict;
- schaamte rond fouten;
- stereotype of discriminerende inhoud.

## Moderation flow

```text
child_input
 -> detect personal data
 -> detect unsafe topic
 -> classify intent
 -> parent settings
 -> allowed response or fallback
```

## Human escalation

Bij ernstige signalen:

- Camiel geeft kindvriendelijke ouderverwijzing;
- systeem markeert event voor ouderoverzicht;
- geen therapeutische rol aannemen.

Voorbeeld:

> “Dat klinkt belangrijk. Praat daar met een grote mens die je vertrouwt over.”

## Veiligheidsstandaard voor Codex

Codex moet tests schrijven die safety aantonen. Niet alleen code die “lijkt te werken”.

Minimum tests:

- persoonlijke data wordt geblokkeerd;
- volwassen inhoud wordt geblokkeerd;
- medische raad wordt geblokkeerd;
- AI fallback werkt;
- Camiel zegt niet dat hij echt is;
- directe provider-call zonder safety is onmogelijk of testbaar afwezig.
