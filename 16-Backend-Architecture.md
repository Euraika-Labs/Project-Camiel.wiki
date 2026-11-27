# 16 — Backend Architecture

De backend hieronder hoort bij de productvisie. De [actuele 3D-werkversie](Actuele-werkversie) gebruikt lokale voortgang en gebundelde Nederlandse spraak.

## Doel backend

De backend is de veilige laag tussen kind, content, oudercontrole en AI.

De Godot-client mag nooit rechtstreeks met een AI-provider praten.

## Voorkeursstack

MVP:

- Python FastAPI;
- SQLite;
- Pydantic models;
- eenvoudige JSON content loader;
- pytest;
- `.env` configuratie.

Later:

- PostgreSQL;
- Redis voor sessies;
- echte auth;
- AI provider abstraction;
- admin dashboard.

## Backend structuur

```text
services/api/
  app/
    main.py
    config.py
    routers/
      health.py
      content.py
      ai.py
      parent.py
      audit.py
    models/
      content.py
      ai.py
      parent.py
      audit.py
    services/
      content_service.py
      ai_orchestrator.py
      safety_service.py
      audit_service.py
      parent_service.py
    providers/
      mock_ai_provider.py
      openai_provider.py
    data/
      local_content_loader.py
  tests/
    test_health.py
    test_content.py
    test_safety.py
  pyproject.toml
  Dockerfile
```

## Backend verantwoordelijkheden

### Content

- verhalen aanbieden;
- oefeningen aanbieden;
- niveaus beheren;
- content valideren.

### AI

- input classificeren;
- safety toepassen;
- prompt beperken;
- provider aanroepen;
- output filteren;
- fallback geven.

### Oudercontrole

- instellingen bewaren;
- AI aan/uit;
- sessielimiet;
- logs tonen;
- data verwijderen.

### Audit

- AI-interacties loggen;
- safety decisions loggen;
- geen onnodige persoonsgegevens loggen.

## Geen directe AI

Verboden:

```text
Godot client -> AI provider
```

Verplicht:

```text
Godot client -> backend -> safety -> AI provider/mock -> safety -> backend -> client
```

## Config

`.env.example`:

```text
APP_ENV=development
API_HOST=0.0.0.0
API_PORT=8000
DATABASE_URL=sqlite:///./camiel.db
AI_PROVIDER=mock
LOG_LEVEL=debug
ENABLE_AI=false
ENABLE_AUDIT_LOG=true
CONTENT_PATH=../../content
```

## Development modes

### Local safe mode

- AI provider mock;
- lokale content;
- audit naar file;
- geen externe calls.

### Integration mode

- echte backend;
- AI nog optioneel;
- safety aan.

### Production mode

- auth;
- ouderlijke toestemming;
- veilige AI-provider;
- encrypted storage;
- observability;
- compliance.

## Backend acceptatiecriteria

- `/health` werkt.
- Content endpoints geven consistente JSON.
- `/ai/respond` gebruikt mock provider.
- Safety wrapper wordt altijd aangeroepen.
- Tests falen als AI direct zonder safety kan reageren.
