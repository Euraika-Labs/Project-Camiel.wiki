# 21 — Privacy and GDPR

## Privacyprincipe

Verzamel zo weinig mogelijk data.

Omdat Camiel voor kinderen is, moet privacy vanaf het begin in de architectuur zitten.

## Data die MVP nodig heeft

MVP kan werken met minimale lokale data:

- demo child id;
- gekozen verhaal;
- voortgang per sessie;
- aantal geoefende woorden;
- safety events zonder ruwe privédata.

## Data die niet nodig is

Niet verzamelen in MVP:

- volledige naam kind;
- geboortedatum;
- adres;
- school;
- foto;
- stemopnames;
- exacte locatie;
- marketingprofiel.

## Oudercontrole

Ouders moeten later kunnen:

- toestemming geven;
- data bekijken;
- data exporteren;
- data verwijderen;
- AI uitschakelen;
- loggingniveau kiezen.

## GDPR-by-design

Principes:

- dataminimalisatie;
- doelbinding;
- transparantie;
- bewaarbeperking;
- beveiliging;
- ouderlijke toestemming;
- rechten op inzage/verwijdering.

## Logging

Log nooit meer dan nodig.

Goed:

```json
{
  "event_type": "safety_fallback",
  "intent": "personal_data_request",
  "timestamp": "...",
  "raw_input_stored": false
}
```

Slecht:

```json
{
  "child_full_name": "...",
  "home_address": "...",
  "full_conversation": "..."
}
```

## Analytics

MVP:

- geen externe analytics.

Later alleen privacyvriendelijk:

- geaggregeerd;
- opt-in;
- geen advertenties;
- geen verkoop van data.

## AI data

Als echte AI-provider gebruikt wordt:

- geen persoonlijke data doorsturen;
- providerinstellingen voor dataretentie controleren;
- contractueel borgen waar nodig;
- logging scrubben;
- ouderlijke toestemming vereisen.

## Privacycopy voor ouders

> Camiel verzamelt zo weinig mogelijk gegevens. De app is ontworpen voor kinderen en gebruikt geen advertenties of marketingtracking. AI-reacties worden beperkt en gecontroleerd. Ouders houden controle over instellingen en data.

## Harde grens

Geen commerciële exploitatie van kinddata.
