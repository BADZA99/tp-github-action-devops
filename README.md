# TP GitHub Actions

## Objectif

Mettre en place une pipeline GitHub Actions pour un projet Java Spring Boot :
- build Maven
- tests unitaires
- publication Docker optionnelle

## Structure du projet

- `pom.xml`
- `Dockerfile`
- `src/main/java/...`
- `src/test/java/...`
- `.github/workflows/build.yml`

## Workflow GitHub Actions

Fichier : `.github/workflows/build.yml`

Le workflow se déclenche sur :
- push sur `main`
- push sur `release`

Et exécute :
1. checkout du code
2. setup Java 17
3. `mvn clean package`
4. `mvn test`
5. build/push Docker (si secrets définis)

## Secrets GitHub (optionnels pour Docker)

Dans le repo GitHub :
`Settings > Secrets and variables > Actions`

Ajouter :
- `DOCKER_USER`
- `DOCKER_TOKEN`

Si ces secrets ne sont pas définis, la partie Docker est ignorée automatiquement.

## Lancer en local avant push

```bash
mvn clean package -DskipTests
mvn test
```

## Push vers GitHub

```bash
git add .
git commit -m "Add project and GitHub Actions workflow"
git push
```

## Vérifier l'exécution du workflow

Dans GitHub :
- onglet `Actions`
- ouvrir le workflow `build`
- vérifier que les jobs sont en vert

## Test applicatif local (optionnel)

```bash
mvn spring-boot:run
```

Tester :
- `http://localhost:8080/api/health`

Réponse attendue :

```json
{"status":"UP","project":"tp-github-action"}
```

## Dépannage rapide

### Erreur Maven
Vérifier la version Java locale et relancer :

```bash
java -version
mvn -version
```

### Échec Docker dans Actions
Vérifier :
- secrets `DOCKER_USER` et `DOCKER_TOKEN`
- nom du repo Docker Hub

### Workflow ne se lance pas
Vérifier :
- push sur `main` ou `release`
- emplacement du fichier : `.github/workflows/build.yml`
