# Rapport - Jenkins Multibranch Pipeline

## Objectif

Ce TP configure un job Jenkins Multibranch qui decouvre les branches Git et execute le `Jenkinsfile` present dans chaque branche.

## Application

Le depot contient une calculatrice Java construite avec Maven et cinq tests JUnit 5. Les tests tournent sur chaque branche. La creation du JAR est limitee a `main` et `develop`; l'application s'execute uniquement sur `main`.

## Etapes du pipeline

1. **Branch info** affiche le nom de branche et le dernier commit.
2. **Build** compile le projet.
3. **Test** execute et publie les rapports JUnit.
4. **Package** produit et archive le JAR sur `main` et `develop`.
5. **Run** execute le JAR sur `main` uniquement.

## Configuration Jenkins

Creer un job **Multibranch Pipeline**, ajouter le depot Git comme source de branches et lancer **Scan Multibranch Pipeline Now**. Le depot doit contenir ce `Jenkinsfile` sur `main`, `develop` et la branche de demonstration `feature/add-multiplication`. Les captures de la decouverte des branches et des executions seront placees dans `captures/` apres un scan et des builds Jenkins reels.

## Verification locale

Depuis `maven/`, executer `mvn -B clean verify`, puis `java -jar target/calculator.jar`. Jenkins utilise le nom de branche fourni par l'environnement Multibranch pour appliquer les conditions `when`.

## Exposition du webhook

Suivre la methode ngrok du guide : enregistrer son propre jeton avec `ngrok config add-authtoken <VOTRE_TOKEN_NGROK>`, puis lancer `ngrok http 8080`. Dans **GitHub > Settings > Webhooks**, configurer `https://<URL_NGROK>/github-webhook/` avec `application/json`, evenement push et verification SSL active. Dans Jenkins, utiliser **GitHub Branch Source** pour la decouverte des branches et le plugin **GitHub** pour la reception du webhook. Ne jamais ajouter un jeton ou une URL temporaire au depot.
