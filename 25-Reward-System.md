# 25 — Reward System

## Doel

Beloningen moeten motiveren zonder te manipuleren.

## Principes

- Geen verslavende loops.
- Geen streak pressure.
- Geen lootboxes.
- Geen betaalde voortgang.
- Geen vergelijking met andere kinderen.
- Geen straf bij stoppen.

## Goede beloningen

- pootafdrukken;
- bloemen in de Verhalentuin;
- blaadjes aan de Verhalenboom;
- halsdoekkleuren voor Camiel;
- rustige stickers;
- nieuwe boekhoekjes;
- Camiel-animaties.

## Slechte beloningen

- dagelijkse streaks met schuldgevoel;
- countdown timers;
- advertenties kijken voor beloning;
- random loot;
- ranking;
- “je verliest alles als je stopt”.

## MVP beloning

Na eerste verhaal:

- één pootafdruk;
- tekst:

> “Deze pootafdruk is voor jouw eerste stap.”

Camiel zegt:

> “Beginnen is knap. Je hebt vandaag gelezen.”

## Groei in de tuin

Elke afgeronde leessessie laat iets groeien:

- bloem;
- blaadje;
- klein lichtje;
- padsteen.

Dit versterkt het idee dat leren groeit.

## Feedback op proces

Beloon niet alleen goede antwoorden. Beloon:

- proberen;
- opnieuw proberen;
- hulp vragen;
- rustig blijven;
- afronden.

Voorbeeld:

> “Je vroeg hulp bij een moeilijk woord. Dat is slim.”

## Parent view

Ouders zien niet alleen scores, maar proces:

- geoefende woorden;
- voltooide verhalen;
- hulp gevraagd;
- positieve inzet.

## Reward schema

```json
{
  "id": "first_pawprint",
  "type": "pawprint",
  "title": "Eerste pootafdruk",
  "description": "Voor je eerste leessessie met Camiel.",
  "trigger": "complete_story:first-pawprint"
}
```
