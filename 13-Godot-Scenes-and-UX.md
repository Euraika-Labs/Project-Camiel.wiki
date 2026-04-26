# 13 — Godot Scenes and UX

## UX-doel

De interface moet een kind geruststellen. Een kind moet meteen begrijpen:

- waar Camiel is;
- wat het nu kan doen;
- dat fouten oké zijn;
- hoe het kan stoppen.

## Layoutprincipes

### 1. Camiel zichtbaar

Camiel moet meestal zichtbaar zijn. Hij is de interface en emotionele anker.

### 2. Eén taak per scherm

Geen menu’s vol opties tijdens het lezen.

### 3. Grote interactievlakken

Knoppen moeten groot zijn, met tekst en eventueel icoon.

### 4. Rustige achtergrond

Achtergronden moeten sfeer geven maar tekst niet hinderen.

## StartScreen

Doel: veiligheid en welkom.

Tekst:

> “Hallo, ik ben Camiel. Zullen we samen lezen?”

Knoppen:

- Begin met lezen
- Ouderhoek
- Instellingen

Camiel animatie:

- idle;
- zachte kwispel.

## StoryScreen

Doel: samen lezen.

Indeling:

```text
[verhaaltekst]
[woordhighlight]
[Camiel avatar] [dialoogbox]
[Help mij] [Lees voor] [Verder]
```

Gedrag:

- woorden kunnen aangeklikt worden;
- Camiel geeft korte uitleg;
- “Verder” pas na korte pauze om haast te vermijden;
- kind kan hulp vragen zonder straf.

## MiniGameWordPaws

Doel: woordstukken oefenen.

Voorbeeld:

Woord: “maan”

- Toon “m” en “aan” of hele letters afhankelijk niveau.
- Kind sleept naar pootvakjes.
- Camiel reageert warm.

Correct:

> “Ja. Je hebt het woord gebouwd.”

Bij fout:

> “Bijna. Kijk eens welk stukje eerst klinkt.”

## RewardScreen

Doel: afsluiten met succesgevoel.

Tekst:

> “Vandaag heb je gelezen en geoefend. Dat is een mooie pootafdruk.”

Beloning:

- pootafdruk verschijnt;
- bloem groeit;
- korte animatie.

Niet tonen:

- harde score;
- ranking;
- vergelijking met andere kinderen.

## Ouderhoek

MVP placeholder:

- toelichting dat ouders later voortgang en instellingen beheren;
- waarschuwing dat AI gecontroleerd is;
- privacy samenvatting.

Latere onderdelen:

- kindprofiel;
- niveau;
- AI-modus;
- sessielimieten;
- logs;
- data verwijderen.

## Instellingen

Instellingen:

- audio aan/uit;
- tekstgrootte;
- animaties verminderen;
- prikkelarme modus;
- taal;
- moeilijkheid.

## Microcopy

Gebruik concrete woorden.

Niet:

> “Start module”

Wel:

> “Begin met lezen”

Niet:

> “AI-reactie genereren”

Wel:

> “Camiel denkt even mee”

## Error UX

Als backend niet werkt:

> “Camiel kan de verhalenkist even niet openen. We gebruiken een verhaal dat al klaarstaat.”

Als AI niet werkt:

> “Ik weet het even niet zeker. We kiezen een veilige uitleg.”

Nooit technische foutcodes tonen aan kinderen.
