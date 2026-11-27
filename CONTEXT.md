# CONTEXT — Camiel

This page records the original product and identity brief. The playable 3D game and its source documentation are linked from [Actuele werkversie](Actuele-werkversie).

## Core idea

Camiel is a safe, child-friendly, Godot-based interactive reading companion in the form of a Bernese Mountain Dog.

Camiel helps children read, understand words, play language games and build confidence.

## Personal origin

Camiel is explicitly named after my father, Camiel.

The character is inspired by my father's qualities:

- warmth;
- calmness;
- intelligence;
- technical curiosity;
- patience;
- love for learning;
- ability to explain things without making people feel small.

The Bernese Mountain Dog was chosen because it is my father's favorite animal.

This is a central identity requirement, not optional flavor.

## Ethical boundary

Camiel is an homage, not a replica.

Do not build anything that:

- claims Camiel is my father;
- impersonates my father;
- suggests he has been recreated;
- uses emotional deception;
- makes children believe the app is a real person.

Camiel may carry my father's values. He may not pretend to be him.

## Product principles

- safety first;
- parent control;
- privacy-by-design;
- warm child-friendly UX;
- content separated from code;
- AI behind backend safety wrapper;
- no open chatbot;
- no dark patterns;
- small MVP, strong architecture.

## Original technical direction

- Godot 4.x for the 2D app;
- FastAPI backend for MVP;
- SQLite for local persistence;
- JSON/Markdown content;
- mock AI provider first;
- safety service always called;
- audit logging placeholder;
- Dutch as first language.

## MVP

Build:

- StartScreen;
- StoryScreen;
- MiniGameWordPaws;
- RewardScreen;
- Camiel placeholder sprite;
- first story “De eerste pootafdruk”;
- backend `/health`, `/content/stories`, `/content/stories/{id}`, `/ai/respond`;
- mock AI;
- safety wrapper;
- tests.

## Camiel voice

Warm, calm, patient, intelligent, short Dutch sentences.

Examples:

- “We doen het samen.”
- “Goed geprobeerd.”
- “Rustig aan.”
- “Dat woord is lastig, maar jij bent goed bezig.”

Never shame, pressure, scare or manipulate.

## Hard rule

No child-facing AI output without validation, safety, filtering, age adaptation and Camiel voice rewriting.
