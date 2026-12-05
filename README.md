# TP Jenkins Multibranch Pipeline

Depot de l'exercice **Multibranch Pipeline** de Najim Badr Eddine.

## Contenu

- `Jenkinsfile` : pipeline declaratif adapte au nom de branche.
- `maven/` : application Java Maven avec tests JUnit 5.
- `RAPPORT.md` : objectif, regles par branche et configuration Jenkins.
- `captures/` : captures a ajouter apres une execution reelle.

## Regles par branche

| Etape | `main` | `develop` | `feature/*` |
|---|---:|---:|---:|
| Compilation | Oui | Oui | Oui |
| Tests JUnit | Oui | Oui | Oui |
| Archive du JAR | Oui | Oui | Non |
| Execution du JAR | Oui | Non | Non |

## Configuration

Creer un job **Multibranch Pipeline** dans Jenkins, connecter le depot Git, activer la decouverte des branches et lancer un scan. Conserver le meme `Jenkinsfile` sur `main`, `develop` et `feature/add-multiplication` pour montrer les conditions propres a chaque branche.

## Verification locale

```bash
cd maven
mvn -B clean verify
java -jar target/calculator.jar
```


## Webhook GitHub avec ngrok

Jenkins doit repondre sur le port 8080. Installer ngrok, enregistrer votre propre jeton localement avec `ngrok config add-authtoken <VOTRE_TOKEN_NGROK>`, puis lancer `ngrok http 8080`. Ne copiez aucun jeton dans Git.

Dans GitHub, ouvrir **Settings > Webhooks > Add webhook** et definir Payload URL sur `https://<URL_NGROK>/github-webhook/`, Content type sur `application/json`, et l'evenement **Just the push event**. Garder SSL verification active. Installer dans Jenkins les plugins **GitHub** et **GitHub Branch Source**, puis creer un job **Multibranch Pipeline** avec une source GitHub pointant vers ce depot et `Jenkinsfile` comme script. Apres le premier scan, verifier une livraison push recente dans GitHub et l'evenement de scan dans Jenkins.
