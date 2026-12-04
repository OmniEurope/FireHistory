# PLAN-001 - Recette

Tout ce qui a été demandé et n'est pas clos, ligne par ligne. États : `[ ]` à faire, `[~]` en cours,
`[x]` fait (avec sa preuve), `[!]` bloqué (avec la raison).

## Recette

- [x] Lien de la fiche AMO dans la section Install du README (handoff 2026-11-11, « Next step »). Preuve : API AMO `addons/addon/firehistory@local` renvoie `status: public`, version 0.1.0 ; `README.md:18` pointe vers `https://addons.mozilla.org/firefox/addon/firehistory/`, qui répond HTTP 200 (2026-12-04).
- [x] Dépôt GitHub public (handoff 2026-11-11, « In progress »). Preuve : `gh repo view OmniEurope/FireHistory --json visibility` renvoie `PUBLIC` (2026-12-04).
- [x] Acceptation par AMO (handoff 2026-11-11, « annoncé, non prouvé »). Preuve : API AMO `status: public`, `is_disabled: false` (2026-12-04).
