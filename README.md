# Les Moustiques — CampusConnect-like Agile Project

Projet fil rouge réalisé dans le cadre des TD1 à TD5 (gestion de projet Agile avec Jira, Confluence et GitHub). Notre équipe a adapté le mini-projet "CampusConnect" proposé en cours en un projet concret : **Les Moustiques**, une application de suivi de compte et d'expérience de jeu pour les joueurs de Roblox et de Valorant.

## Présentation et objectifs

Les Moustiques permet à un joueur de :
- gérer son compte (création, connexion, mot de passe, profil, déconnexion, abonnement) ;
- vivre une meilleure expérience de jeu (parties équilibrées, signalement des comportements abusifs, communication d'équipe).

## État réel du projet

**Conception / cadrage Agile.** Ce dépôt documente le pilotage Agile (Jira, Sprint, Confluence) du projet. Aucune application n'est développée dans ce dépôt : conformément aux consignes des TD, seuls des fichiers de documentation et de petites pages HTML de démonstration (sans logique applicative réelle) y sont ajoutés.

## Équipe

| Membre | Rôle |
|---|---|
| Mathis Fortin-Correia | Développeur / Scrum |
| Raphael Berthurel | Développeur / Scrum |
| Melvin Davitian | Développeur / Scrum |
| Maroua Tikat | Développeuse / Scrum |

## Sprint Goal (Sprint 1)

> Permettre à un joueur de gérer son compte de façon autonome (connexion, mot de passe, profil) et de vivre une première expérience de jeu fiable, avec des parties équilibrées et des outils pour signaler les comportements abusifs.

## Fonctionnalités envisagées

- Consulter / gérer son compte (création, connexion, mot de passe, profil, déconnexion, abonnement)
- Rechercher des parties équilibrées (matchmaking par niveau)
- Signaler un joueur suspect
- Communiquer avec son équipe pendant une partie

## Outils

- **Jira Software** (Scrum) — Product Backlog, Sprints, suivi : https://efrei-team-m58rvtigjyhgfhjgfhjghjgg.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog
- **Confluence** — documentation fonctionnelle et technique : https://efrei-team-m58rvtigjyhgfhjgfhjghjgg.atlassian.net/wiki/spaces/LM/overview
- **GitHub** — ce dépôt (traçabilité du développement, Pull Requests, GitHub Projects)

## Liens vers la documentation

- Diagrammes UML : voir le dossier [`docs/uml`](./docs/uml) et la section "03 — Documentation technique" sur Confluence
- Spécifications fonctionnelles : section "02 — Documentation fonctionnelle" sur Confluence
- Suivi de sprint : [`SPRINT_NOTES.md`](./SPRINT_NOTES.md) et section "04 — Gestion Agile" sur Confluence

## Consignes de contribution

1. Ne jamais pousser directement sur `main`.
2. Créer une branche par fonctionnalité, nommée avec la clé Jira concernée (ex. `feature/SCRUM-19-acces-compte`).
3. Faire un commit clair mentionnant la clé Jira (ex. `SCRUM-19: ajoute le formulaire de connexion`).
4. Ouvrir une Pull Request vers `main` avec la clé Jira dans le titre, une description (objectif, changements, tests, critères d'acceptation vérifiés) et demander une revue à un autre membre de l'équipe.
5. Ne jamais publier de mots de passe, jetons ou secrets.
