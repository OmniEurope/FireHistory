# Handoff - 2026-11-11

## State
Branch: develop · Last commit: 87a9f51 fix: build history page without innerHTML, English README
Arbre propre. `main` et `develop` poussés sur `origin` (https://github.com/OmniEurope/FireHistory.git), tous deux à 87a9f51 ; `main` est la branche par défaut. Aucun fichier `.claude/auditsession.md` ni `.claude/challenge-session.md` (0 suivi d'audit, 0 finding de challenge).

## Mission
Après la livraison initiale : cache des visites entre deux ouvertures, bouton « Supprimer cette page », mise en ligne sur GitHub (audit de ce qui est privé, licence EUPL), préparation de la publication publique sur AMO (suppression des innerHTML, README en anglais, zips). L'utilisateur est en train de soumettre l'extension sur AMO lui-même.

## Decisions
- Cache des visites persistant en IndexedDB (store `visits`), réutilisé seulement si la dernière visite et le nombre de visites de l'URL n'ont pas changé.
- Bouton « Supprimer cette page » dans la barre de la vue d'une page, confirmation avec le nombre de visites.
- Dépôt GitHub OmniEurope/FireHistory, branches `main` (défaut) et `develop` uniquement ; travail sur develop, puis tout sur main.
- Licence EUPL-1.2 (même texte que les paquets OmniEurope).
- Aucun innerHTML dans la page (avertissement AMO) : squelette dans `src/history/index.html`, DOM construit par API.
- README en anglais ; section Install = lien vers la fiche AMO une fois publiée.
- Android impossible : Firefox pour Android n'expose pas l'API `history`.
- Publication AMO listed faite par l'utilisateur ; catégories Outils de recherche + Sécurité et vie privée.
- Tout est dans `.claude/decisions.md`.

## Done in this session
- Cache des visites : e2e `visits are saved` + `reopened page shows the saved visits without refetching them` PASS ; contrôle négatif (cache désactivé) FAIL comme attendu ; `tests/e2e/perf.mjs` sur une copie de l'historique réel : 9 s à la première ouverture, 0,7 s à la deuxième.
- Bouton « Supprimer cette page » : e2e PASS (confirmation « Ses 2 visites », retour à la liste, page absente de Places).
- Audit de ce qui est privé avant push : `git grep` sur tout l'historique ; statistiques d'historique personnel retirées de `.claude/handoff.md` par réécriture de l'historique local (rien n'était poussé) ; auteurs en adresse noreply.
- Licence : `LICENSE` EUPL-1.2, GitHub la reconnaît (`gh repo view` : `eupl-1.2`).
- Push : `gh api .../branches` montre `main` et `develop` à 87a9f51, défaut `main`.
- innerHTML supprimés : `web-ext lint` 0 erreur, plus aucun avertissement innerHTML (seul reste l'avertissement Android) ; e2e PASS ; capture Marionette relue ; aperçu dev vérifié (3 000 pages, 75 barres de timeline).
- Zips AMO : `web-ext-artifacts/firehistory-0.1.0.zip` (sans innerHTML) et `firehistory-0.1.0-source.zip` (git archive de 87a9f51), envoyés à l'utilisateur.
- Android : données MDN browser-compat-data, `history.*` et `commands` absents sur firefox_android.

### Annoncé, non prouvé
- Acceptation par AMO : soumission en cours côté utilisateur, résultat inconnu.

## In progress
- Soumission AMO par l'utilisateur (attend son retour). Si AMO refuse la version 0.1.0 déjà utilisée par le premier envoi, passer à 0.1.1.
- Dépôt GitHub encore en visibilité privée : la commande `gh repo edit --visibility public` a été refusée par le mode automatique ; l'utilisateur doit le passer en public lui-même.

## Next step
Ajouter le lien de la fiche AMO dans la section Install du README dès que l'utilisateur donne l'adresse.

## Key files
- `src/shared/db.ts` → IndexedDB v2 : stores `pages` (contenu) et `visits` (cache des visites).
- `src/history/main.ts` → cache persistant dans `visitsFor`, rendu DOM sans innerHTML (`el`, `svgEl`), bouton `focusDelete`.
- `src/history/index.html` → squelette statique de la page (ex-`layout.ts`, supprimé).
- `vite.dev.config.ts` → plugin qui injecte ce squelette dans `dev/index.html`.
- `tests/e2e/firefox.mjs`, `tests/e2e/perf.mjs` → preuves cache, suppression, deuxième ouverture.
- `README.md` (anglais), `LICENSE` (EUPL-1.2).

## Pitfalls
- Une montée de version IndexedDB peut être bloquée par une connexion ouverte : `onversionchange` ferme la connexion.
- L'identifiant `firehistory@local` est figé par la soumission AMO ; le changer ferait perdre l'index local.
- Rendre le dépôt public ou toute action qui publie est refusé par le mode automatique : à faire par l'utilisateur.

## Open questions
- Adresse de la fiche AMO (pour le README).
