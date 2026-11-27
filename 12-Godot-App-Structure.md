# 12 — Godot App Structure

Deze pagina bewaart de oorspronkelijk voorgestelde projectindeling. De huidige broncode opent rechtstreeks vanuit `project.godot` in de repository. [Actuele werkversie](Actuele-werkversie)

## Engine

Gebruik Godot 4.x.

## Projectmap

```text
apps/godot/
  project.godot
  scenes/
    Main.tscn
    StartScreen.tscn
    ParentGate.tscn
    StoryScreen.tscn
    MiniGameWordPaws.tscn
    RewardScreen.tscn
    SettingsScreen.tscn
  scripts/
    main.gd
    app_state.gd
    content_loader.gd
    api_client.gd
    dialogue_controller.gd
    camiel_controller.gd
    audio_manager.gd
    safety_client.gd
  components/
    DialogueBox.tscn
    CamielAvatar.tscn
    StoryTextPanel.tscn
    BigChoiceButton.tscn
    ProgressPaw.tscn
  assets/
    sprites/
    audio/
    fonts/
  config/
    app_config.json
```

## Belangrijkste scripts

### app_state.gd

Beheert globale staat:

- huidige child profile placeholder;
- gekozen verhaal;
- voortgang;
- settings;
- oudermodusstatus.

### content_loader.gd

Laadt content uit lokaal JSON of backend.

MVP-regel:

- lokale content eerst;
- backend optioneel;
- game mag niet crashen als backend offline is.

### api_client.gd

Praat met backend.

Verantwoordelijk voor:

- `/health`;
- content ophalen;
- mock AI response;
- audit log.

### dialogue_controller.gd

Toont Camiel-zinnen in juiste stijl.

Moet ondersteunen:

- typing effect optioneel;
- skip knop;
- audio sync placeholder;
- fallback message.

### camiel_controller.gd

Stuurt animaties:

- idle;
- talk;
- listen;
- happy;
- thinking;
- encourage.

### safety_client.gd

Client-side safety placeholder.

Belangrijk: client-side safety is nooit voldoende. Backend blijft bron van safety.

## Scene detail

### Main.tscn

Root scene met:

- scene router;
- app state;
- audio manager;
- API client.

### StartScreen.tscn

Elementen:

- Camiel avatar;
- titel;
- knop “Begin met lezen”;
- knop “Ouderhoek”;
- knop “Instellingen”.

### ParentGate.tscn

MVP placeholder.

Doel:

- tonen dat oudercontrole architecturaal bestaat;
- simpele vraag zoals “Voor grote mensen”.

Later:

- PIN;
- account;
- toestemming;
- kindprofielen.

### StoryScreen.tscn

Elementen:

- Camiel links of onderaan;
- dialoogbox;
- verhaaltekst;
- woordhighlight;
- knop “Help mij”;
- knop “Lees voor”;
- knop “Verder”.

### MiniGameWordPaws.tscn

Elementen:

- woordstukjes;
- dropzones;
- Camiel feedback;
- succesanimatie.

### RewardScreen.tscn

Elementen:

- pootafdruk;
- korte positieve samenvatting;
- knop “Nog een verhaal”;
- knop “Stoppen”.

## UX-regels

- Grote knoppen.
- Geen kleine tekst.
- Geen overladen schermen.
- Maximaal één primaire actie tegelijk.
- Geen rood voor fouten, tenzij heel zacht en niet strafachtig.
- Fouten worden visueel neutraal behandeld.
- Animaties mogen nooit voortgang blokkeren.

## Offline-first

MVP moet lokaal kunnen werken:

- verhaalcontent in project;
- audio placeholders;
- mock AI bij backend offline;
- geen internet nodig voor basisflow.

## Godot/Codex taken

Codex moet:

1. Godot folder aanmaken.
2. Scenes skeleton maken.
3. Scripts stubben met duidelijke functies.
4. Lokaal contentbestand kunnen laden.
5. Dummy sprite gebruiken.
6. Knoppen werkend maken.
7. Geen complexe polish toevoegen voor basisstructuur klaar is.
