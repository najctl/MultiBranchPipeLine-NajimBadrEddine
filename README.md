# TP Jenkins Multibranch Pipeline

Dépôt de l’exercice **Multibranch Pipeline** de Najim Badr Eddine.

## Contenu

- `Jenkinsfile` : pipeline déclaratif adapté au nom de branche.
- `maven/` : application Java Maven avec tests JUnit 5.
- `RAPPORT.md` : objectif, règles par branche et configuration Jenkins.
- `docs/screenshots/` : captures réelles des builds Jenkins.

## Règles par branche

| Étape | `main` | `develop` | `feature/*` |
|---|---:|---:|---:|
| Compilation | Oui | Oui | Oui |
| Tests JUnit | Oui | Oui | Oui |
| Archive du JAR | Oui | Oui | Non |
| Exécution du JAR | Oui | Non | Non |

## Jenkins et ngrok

Le job **Multibranch Pipeline** découvre les branches et utilise le `Jenkinsfile` de chacune. Un webhook GitHub sur les pushes pointe vers `/github-webhook/` à travers le tunnel ngrok. Le jeton ngrok reste dans la configuration locale, jamais dans Git. Pour refaire la configuration, utilisez `ngrok config add-authtoken <VOTRE_TOKEN_NGROK>`, puis `ngrok http 8080`.

## Captures de l’exécution Jenkins

Les builds Jenkins de `main`, `develop` et `feature/add-multiplication` sont réussis. Le build `main` a cinq tests réussis.

### Branches découvertes

![Builds des trois branches dans Jenkins](docs/screenshots/branches.jpg)

### Étapes du build `main`

![Checkout et informations de branche](docs/screenshots/main-stages.jpg)

![Build, tests, package et fin du pipeline](docs/screenshots/main-stages-completion.jpg)

### Tests JUnit

![Les cinq tests de main passent](docs/screenshots/main-tests.jpg)

### Builds des autres branches

![Étapes de la branche develop](docs/screenshots/develop-stages.jpg)

![Étapes de la branche feature](docs/screenshots/feature-stages.jpg)
