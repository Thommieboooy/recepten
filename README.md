# recepten.thomvdveen.nl

Statische receptensite (GitHub Pages). Recepten staan in `data/recipes.json`.

## Maandelijkse update
1. Voeg nieuwe recepten toe aan `data/recipes.json` (zelfde structuur) en zet `"month"` en `"updated"` op de nieuwe maand.
2. Commit naar `main`. GitHub Pages publiceert automatisch binnen een minuut.

## Thema
Donker/licht wisselen met de knop rechtsboven; de keuze wordt onthouden in de browser.

## DNS (Cloudflare)
CNAME `recepten` → `<github-gebruiker>.github.io` (proxy uit, grijze wolk), en in GitHub Pages het custom domain `recepten.thomvdveen.nl` instellen, dan "Enforce HTTPS" aanzetten.
