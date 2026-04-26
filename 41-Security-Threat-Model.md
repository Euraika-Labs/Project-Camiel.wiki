# 41 — Security Threat Model

## Scope

Deze threat model focust op een kindvriendelijke AI/game-app.

## Assets

Te beschermen:

- kinddata;
- ouderinstellingen;
- auditlogs;
- AI prompts;
- content;
- API keys;
- safety rules;
- app-integriteit.

## Actoren

- kind;
- ouder;
- ontwikkelaar;
- kwaadwillende gebruiker;
- externe AI-provider;
- content editor.

## Bedreigingen

### 1. Prompt injection door kindinput

Risico:

- kind of externe partij probeert safety te omzeilen.

Mitigatie:

- intent classifier;
- input filter;
- constrained prompt;
- output filter;
- tests.

### 2. Directe AI toegang

Risico:

- client bypassed backend.

Mitigatie:

- geen AI keys in client;
- backend-only provider calls;
- tests/code review.

### 3. Onveilige content

Risico:

- verhaal bevat ongepaste inhoud.

Mitigatie:

- content validator;
- review workflow;
- leeftijdstags.

### 4. Privacy lek

Risico:

- logs bevatten persoonlijke data.

Mitigatie:

- dataminimalisatie;
- scrubber;
- geen raw opslag standaard;
- retentiebeleid.

### 5. Parent control bypass

Risico:

- kind verandert instellingen.

Mitigatie:

- parent gate;
- later PIN/login;
- gevoelige acties achter oudermodus.

### 6. Father impersonation drift

Risico:

- AI gaat doen alsof Camiel mijn vader is.

Mitigatie:

- promptregel;
- output filter;
- tests voor “ben jij mijn papa?”;
- docs met ethische grens.

### 7. Emotional dependency

Risico:

- kind gaat Camiel als exclusieve vriend zien.

Mitigatie:

- copyregels;
- output filter;
- ouderverwijzing;
- geen “alleen ik begrijp jou”.

## Minimum security requirements MVP

- geen API keys in repo;
- `.env.example`, geen echte `.env`;
- AI provider mock;
- CORS beperkt in productie;
- input validatie;
- tests voor safety;
- dependency updates.
