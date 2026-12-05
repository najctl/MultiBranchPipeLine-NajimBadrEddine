# TP Jenkins Multibranch Pipeline

Dépôt du TP Multibranch Pipeline de Najim Badr Eddine.

Le Jenkinsfile adapte les étapes à main, develop et feature/*. Le projet Java Maven contient cinq tests JUnit 5. Le rapport court est dans RAPPORT.md.

## Branches détectées

![Jenkins découvre les trois branches](docs/screenshots/branches-desktop.png)

## Builds par branche

![Étapes du build main](docs/screenshots/main-stages-desktop.png)

![Étapes du build develop](docs/screenshots/develop-stages-desktop.png)

![Étapes du build feature add-multiplication](docs/screenshots/feature-stages-desktop.png)

## Résultat des tests

![Rapport de tests Jenkins de main](docs/screenshots/main-tests.jpg)

Le webhook GitHub passe par ngrok. Le jeton reste dans la configuration locale et n'est pas stocké dans le dépôt.
