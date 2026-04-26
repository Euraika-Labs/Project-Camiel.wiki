# 15 — Audio and Voice Strategy

## Rol van audio

Audio is belangrijk omdat Camiel een warme aanwezigheid moet voelen.

Maar audio mag safety niet ondermijnen.

## Twee lagen

### 1. Vooraf opgenomen audio

Voorkeur voor MVP en vroege productie.

Gebruik voor:

- begroetingen;
- aanmoedigingen;
- standaardfeedback;
- succesreacties;
- foutvriendelijke correcties;
- korte instructies.

Voordeel:

- veilig;
- consistent;
- emotioneel sterker;
- goedkoper;
- controleerbaar.

### 2. Dynamische TTS

Later, alleen via safety wrapper.

Gebruik voor:

- aangepaste uitleg;
- nieuwe content;
- persoonlijke maar veilige feedback.

## Stemkarakter

Camiel klinkt:

- warm;
- rustig;
- lager tempo;
- vriendelijk;
- helder;
- niet clownesk;
- niet robotisch.

## Verwijzing naar mijn vader

De stemrichting mag geïnspireerd zijn door de warme, rustige, intelligente energie van mijn vader Camiel.

Harde grens:

- geen stemkloon zonder expliciete toestemming en ethische beoordeling;
- geen claim dat de stem mijn vader is;
- geen misleiding richting kinderen.

## MVP audio

MVP gebruikt placeholders:

```text
audio/placeholders/
  greeting_01.wav
  encouragement_01.wav
  success_01.wav
  try_again_01.wav
  story_intro_01.wav
```

Als er geen audio is, toont de app gewoon tekst.

## Audio manager

Godot moet `audio_manager.gd` hebben voor:

- afspelen;
- stoppen;
- volume;
- mute;
- reduced audio mode;
- fallback bij ontbrekend bestand.

## Voorbeeldzinnen voor opname

- “Hallo. Ik ben Camiel.”
- “We lezen rustig samen.”
- “Goed geprobeerd.”
- “Dat was een moeilijk woord.”
- “We hakken het in stukjes.”
- “Ik ben trots dat je bleef proberen.”
- “Klaar voor het volgende stukje?”
- “Vandaag heb je mooi geoefend.”

## Veiligheid

Dynamische audio mag alleen gegenereerd worden nadat tekst door output filter is goedgekeurd.

Geen pipeline:

```text
AI -> TTS -> kind
```

Wel:

```text
AI -> output safety -> age rewrite -> approved text -> TTS -> playback
```
