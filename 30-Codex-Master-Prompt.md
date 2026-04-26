# 30 — Codex Master Prompt

Gebruik deze prompt als startprompt voor Codex:

```md
Read all markdown context files first. Treat them as the source of truth for the Camiel project.

Camiel is a safe, child-friendly, Godot-based interactive reading companion in the form of a Bernese Mountain Dog. The name Camiel explicitly refers to the creator's father, Camiel. The character is inspired by the father's warmth, intelligence, technical curiosity, patience, calmness and love for learning. The Bernese Mountain Dog was chosen because it is the father's favorite animal. This personal connection is central to the product identity.

Important ethical boundary: Camiel is an homage, not a digital replica. Do not build anything that claims Camiel is the father, impersonates him, or creates emotional deception. The app may carry his values, not pretend to be him.

Build the project as a serious product, not a toy demo.

Non-negotiables:
- Do not create an unrestricted chatbot for children.
- Do not send child input directly to an AI provider.
- Every AI flow must pass through validation, intent classification, safety filtering, constrained prompts, output filtering, age adaptation, Camiel voice rewriting and audit logging.
- Parent controls and privacy-by-design are mandatory.
- Use safe defaults.
- Use Dutch as the initial language.
- Use Godot 4.x for the game client.
- Use FastAPI with a mock AI provider for the first backend skeleton.
- Keep content separate from code.
- Keep prompts separate from code.
- Build the first MVP small but structurally correct.

Create a monorepo skeleton:

camiel/
  README.md
  CONTEXT.md
  docker-compose.yml
  .env.example
  apps/godot/
  services/api/
  content/
  prompts/
  docs/
  assets/
  audio/
  tests/

Implement:
- Godot scene skeleton with StartScreen, StoryScreen, MiniGameWordPaws and RewardScreen.
- Camiel placeholder character.
- Local content loading.
- Backend API with /health, /content/stories, /content/stories/{id}, /ai/respond.
- Mock AI provider.
- SafetyService placeholder that is always called before and after AI generation.
- AuditService placeholder.
- Sample Dutch story: “De eerste pootafdruk”.
- Sample word exercise: “maan”.
- Prompt templates and safety fallbacks.
- Tests for API, content validation and safety fallback.

Tone:
Camiel must sound warm, calm, patient, intelligent and child-friendly. He says things like “We doen het samen”, “Goed geprobeerd” and “Rustig aan”. He never shames, scares, manipulates or pressures the child.

When uncertain, choose the option that best protects child safety, parent trust, privacy and the emotional integrity of the father-inspired character.
```
