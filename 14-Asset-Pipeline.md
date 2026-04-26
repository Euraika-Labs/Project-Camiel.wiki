# 14 — Asset Pipeline

## Doel

Assets moeten geschikt zijn voor een 2D Godot game, consistent, kindvriendelijk en uitbreidbaar.

## Character asset: Camiel

Camiel is een Berner Sennenhond.

Vereisten:

- herkenbare zwarte, witte en bruine vacht;
- vriendelijk gezicht;
- zachte ogen;
- duidelijke silhouet;
- niet te realistisch;
- niet eng;
- goed leesbaar op kleine schermen;
- transparante achtergrond voor sprites;
- geschikt voor animatie.

## Persoonlijke details

Camiel mag een halsdoek of halsband dragen met subtiele naam “Camiel”.

Dit versterkt de verwijzing naar mijn vader zonder zwaar te worden voor kinderen.

## Eerste placeholder

MVP mag starten met eenvoudige placeholder:

```text
assets/sprites/camiel_placeholder.png
```

Maar code moet voorbereid zijn op echte spritesheets.

## Sprite sets

Latere assets:

```text
assets/sprites/camiel/
  idle.png
  talk.png
  listen.png
  happy.png
  thinking.png
  encourage.png
  reading.png
  paw_point.png
  sleep.png
  success.png
```

## Animaties

### Idle

- rustig ademen;
- trage staart;
- knipperen.

### Talk

- subtiele mondbeweging;
- geen overdreven beweging.

### Happy

- kwispelen;
- ogen blij;
- poot omhoog.

### Thinking

- hoofd schuin;
- oor beweegt;
- poot bij kin.

### Encourage

- zachte glimlach;
- poot richting kind/boek.

## Achtergronden

MVP:

- Leesbankje;
- Verhalentuin achtergrond;
- Reward weide.

Latere uitbreidingen:

- Woordenpad;
- Denkhut;
- Werkplaats van Woorden;
- Rustplekje.

## UI assets

- pootafdruk icoon;
- boek icoon;
- bloem/blaadje beloningen;
- grote knoppen;
- dialoogbox;
- woordkaartjes;
- ouderhoek icoon.

## Bestandsregels

- Gebruik lowercase bestandsnamen.
- Gebruik underscores.
- Geen spaties in bestandsnamen.
- Houd assets logisch gegroepeerd.

Voorbeeld:

```text
camiel_idle_01.png
camiel_talk_01.png
ui_button_primary.png
reward_paw_bronze.png
```

## Toegankelijkheid

Assets moeten:

- genoeg contrast hebben;
- niet afhankelijk zijn van kleur alleen;
- rustig blijven bij reduced-motion instelling;
- geen flitsende effecten bevatten.
