# devops-projet

API de gestion de tâches (Node.js, Express) fournie pour le projet DevOps en binôme.
L'application est complète et testée : votre travail porte uniquement sur le pipeline CI/CD
et sur la façon de travailler à deux avec GitHub.

![CI/CD](https://github.com/jasmintawe283-glitch/devops-projet/actions/workflows/ci-cd.yml/badge.svg)

**Binôme** : Jasmin (@jasmintawe283-glitch) et Sydney (@sydneynzouzi)

## Pipeline CI/CD

Le workflow .github/workflows/ci-cd.yml tourne sur chaque pull request vers main et après chaque fusion.

| Job | Où | Ce qu'il fait |
| --- | --- | --- |
| ci (22), ci (24) | GitHub (ubuntu-latest) | Lint, tests avec seuil de couverture de 80 %, en parallèle sur Node.js 22 et 24. La version 24 fabrique app.zip. |
| deploy-staging | Runner auto-hébergé (Codespace) | Déploie sur le port 3001, puis test de fumée : /health, commit affiché, création et relecture d'une tâche. |
| deploy-production | Runner auto-hébergé | Après approbation de l'autre membre : port 3002, test de fumée en lecture seule. |
| release | GitHub | Crée une release v1.0.(numéro du run) après chaque mise en production. |

Le workflow .github/workflows/rollback.yml, lancé à la main, remet une ancienne release en production après approbation.

## Règles de travail

- Personne ne pousse sur main : ruleset protection-main (pull request obligatoire, 1 approbation, checks ci (22) et ci (24) verts, push forcé bloqué).
- Une issue et une pull request par mission et par livraison, relue et approuvée par l'autre membre.
- Environnement production : relecteurs requis (les deux membres), auto-approbation interdite.
- Dependabot propose chaque semaine les mises à jour npm et GitHub Actions.

## Démarrer

Prérequis : Node.js 22 ou plus (déjà installé dans GitHub Codespaces).

```bash
npm ci          # installe exactement les versions du package-lock.json
npm run lint    # vérifie le style du code
npm test        # lance les 12 tests
npm start       # démarre l'API sur http://localhost:3000
```

## Routes

| Route | Rôle | Réponses |
| --- | --- | --- |
| `GET /` | Message et version déployée | 200 |
| `GET /health` | État de l'application | 200 |
| `GET /tasks` | Liste des tâches | 200 |
| `POST /tasks` | Crée une tâche à partir de `{ "title": "..." }` | 201, 400 |
| `GET /tasks/:id` | Lit une tâche | 200, 404 |
| `PATCH /tasks/:id` | Modifie `done` à partir de `{ "done": true }` | 200, 400, 404 |
| `DELETE /tasks/:id` | Supprime une tâche | 204, 404 |

Les tâches sont gardées en mémoire : la liste repart à zéro à chaque redémarrage.
La version affichée par `GET /` vient de la variable d'environnement `APP_VERSION`.

## Exemples

```bash
curl -s localhost:3000/tasks
curl -s -X POST localhost:3000/tasks -H 'Content-Type: application/json' -d '{"title":"Préparer la démo"}'
curl -s -X PATCH localhost:3000/tasks/1 -H 'Content-Type: application/json' -d '{"done":true}'
curl -s -X DELETE localhost:3000/tasks/1 -o /dev/null -w '%{http_code}\n'
```
