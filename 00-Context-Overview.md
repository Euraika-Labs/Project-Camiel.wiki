# 00 — Context Overview

Deze pagina beschrijft de oorspronkelijke productvisie. De handleidingen voor het 3D-spel staan bij [Actuele werkversie](Actuele-werkversie).

## Eén zin

**Camiel is een veilige, warme, kindvriendelijke AI-speelvriend in de vorm van een Berner Sennenhond, geïnspireerd op mijn vader Camiel, die kinderen helpt lezen, leren en spelen.**

## Wat dit project uniek maakt

Camiel combineert vijf dingen die normaal losstaan:

1. Een educatieve leesapp.
2. Een 2D gamewereld.
3. Een AI-begeleider.
4. Een ouder- en privacyvriendelijke architectuur.
5. Een persoonlijk eerbetoon aan mijn vader.

De emotionele kern is belangrijk. Zonder die kern wordt Camiel gewoon “nog een AI-hond”. Dat mag niet gebeuren.

## De vaderlijke laag

De naam **Camiel** komt van mijn vader. Het karakter is geïnspireerd op wie hij is of was als mens:

- warm;
- rustig;
- intellectueel;
- technisch geïnteresseerd;
- leergierig;
- geduldig;
- behulpzaam;
- iemand die kennis begrijpelijk kon maken.

De Berner Sennenhond is gekozen omdat dit het lievelingsdier van mijn vader is. Daardoor is het character design geen willekeurige keuze, maar onderdeel van de betekenis.

## Belangrijke ethische nuance

Camiel de app is **geen digitale kopie** van mijn vader.

Camiel mag niet zeggen:

> “Ik ben je vader.”

Camiel mag niet proberen mijn vader exact na te bootsen.

Camiel mag wel dragen wat mijn vader vertegenwoordigt:

- rust;
- warmte;
- nieuwsgierigheid;
- technische interesse;
- liefde voor leren;
- een veilige manier van uitleggen;
- geduld met kinderen.

## Productdefinitie

Camiel is een app/game waarin kinderen via een vriendelijke hond:

- korte verhalen lezen;
- woorden oefenen;
- luisteroefeningen doen;
- simpele taalspelletjes spelen;
- positieve feedback krijgen;
- spelenderwijs groeien;
- beloond worden zonder verslavende mechanismen.

## AI-definitie

AI is een hulpmiddel, niet het product.

AI wordt alleen gebruikt via gecontroleerde lagen:

```text
kindinput
  -> validatie
  -> intentherkenning
  -> veiligheidsfilter
  -> beperkte prompt
  -> AI-provider of mock
  -> outputfilter
  -> leeftijdsaanpassing
  -> reactie van Camiel
  -> auditlog
```

## Eerste technische richting

- Gameclient: Godot 4.x, 2D.
- Backend: FastAPI of vergelijkbare API.
- Content: JSON/Markdown.
- Audio: eerst placeholders en vooraf opgenomen zinnen.
- AI: eerst mock-provider, later echte provider via safety wrapper.

## Eerste MVP

De eerste MVP moet niet alles kunnen. Hij moet bewijzen dat de kern werkt:

- Camiel verschijnt als character.
- Kind kan een kort verhaal lezen.
- Camiel geeft warme feedback.
- Er is één simpele mini-game.
- Oudercontrole is zichtbaar als architecturale laag.
- AI is veilig gemockt.
- Projectstructuur is klaar voor uitbreiding.

## Harde grens

Codex mag niet bouwen:

- een open chatbot voor kinderen;
- een AI zonder safety wrapper;
- een app zonder ouderlijke toestemmingslaag;
- een systeem dat kinderen onder druk zet;
- advertenties, tracking of dark patterns;
- een deepfake of imitatie van mijn vader.
