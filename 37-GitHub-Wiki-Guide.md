# 37 — GitHub Wiki Guide

## Doel

Deze markdownbestanden kunnen gebruikt worden als GitHub Wiki.

## Stappen

1. Maak GitHub repository voor Camiel.
2. Zet Wiki aan in repository settings.
3. Clone de wiki repo:

```bash
git clone https://github.com/Euraika-Labs/Project-Camiel.wiki.git
```

4. Kopieer alle `.md` files uit deze zip naar de wiki repo.
5. Commit en push:

```bash
git add .
git commit -m "Add Camiel project wiki context"
git push
```

## Belangrijke bestanden

- `Home.md` wordt de startpagina.
- `_Sidebar.md` wordt navigatie.
- `_Footer.md` wordt footer.

## Naming

GitHub Wiki gebruikt bestandsnamen als paginanamen.

Deze zip gebruikt genummerde namen zodat volgorde duidelijk blijft.

## Aanbevolen workflow met Codex

Vraag Codex:

```md
Use these markdown files as the GitHub Wiki source. Preserve the father-inspired origin, safety rules, product vision and Codex instructions. Generate a clean wiki navigation and ensure every page is linked from _Sidebar.md.
```

## Wiki kwaliteitscheck

Controleer:

- Home verwijst naar kernpagina’s;
- vader-verwijzing staat duidelijk in oorsprong, context en character;
- safety is makkelijk vindbaar;
- Codex prompt is makkelijk vindbaar;
- Non-negotiables zijn niet verstopt;
- alle links werken.

## Repo docs versus wiki docs

Aanbevolen:

- root `README.md` kort;
- `docs/` voor ontwikkelaars;
- wiki voor breed overzicht;
- `CONTEXT.md` als bron voor Codex.
