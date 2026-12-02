# Projet DevSecOps – OWASP Juice Shop

## 1. Présentation du projet

Ce projet consiste à mettre en place une chaîne DevSecOps pour l'application OWASP Juice Shop, en intégrant les pratiques d'intégration continue, de tests, de sécurité, de conteneurisation, de déploiement et de monitoring.

## 2. Intégration Continue – CI/CD

**Responsable : Membre 1**

Cette partie concerne la gestion du dépôt GitHub et l'intégration des workflows GitHub Actions afin d'automatiser les différentes étapes du projet.

*État : En cours.*

## 3. Tests et Qualité du Code

**Responsable : Membre 2**

Cette partie concerne l'exécution des tests de l'application et l'analyse de la qualité du code avec SonarQube.

*État : En attente des informations du membre 2.*

## 4. Sécurité

**Responsable : Membre 3**

Cette partie concerne l'analyse de sécurité de l'application et de ses composants à l'aide de Trivy et OWASP ZAP.

*État : En attente des informations du membre 3.*

## 5. Conteneurisation

## 5. Conteneurisation & Registry

**Responsable : Membre 4**

### 5.1 Outils utilisés

- Podman
- GitHub Container Registry (GHCR)

### 5.2 Principe

L'application OWASP Juice Shop est conteneurisée à l'aide du Dockerfile officiel, basé sur une architecture multi-stage. L'image finale utilise une image distroless et un utilisateur non-root, avec le port 3000.

L'image est ensuite publiée sur GitHub Container Registry (GHCR) afin de permettre son analyse de sécurité et son déploiement.

### 5.3 Construction de l'image en local

```bash
podman build -t juice-shop:latest -f Dockerfile .
```

### 5.4 Lancement de l'application

```bash
podman pull ghcr.io/soufianekhalil/juice-shop:latest
podman run -d --name juice-shop -p 3000:3000 ghcr.io/soufianekhalil/juice-shop:latest
```

L'application est accessible à l'adresse suivante :

http://localhost:3000

### 5.5 Arrêt du conteneur

```bash
podman stop juice-shop
podman rm juice-shop
```

### 5.6 Intégration dans le pipeline CI/CD

Les commandes suivantes permettent d'automatiser la construction, l'analyse et la publication de l'image :

**Build de l'image :**

```bash
podman build -t ghcr.io/youngdbih14/juice-shop:latest -f Dockerfile .
```

**Analyse de sécurité avec Trivy :**

```bash
trivy image ghcr.io/youngdbih14/juice-shop:latest
```

**Authentification à GHCR :**

```bash
echo "${{ secrets.GITHUB_TOKEN }}" | podman login ghcr.io -u ${{ github.actor }} --password-stdin
```

**Publication de l'image :**

```bash
podman push ghcr.io/youngdbih14/juice-shop:latest
```

### 5.7 Points importants

- Le nom de l'image doit être entièrement en minuscules.
- Le workflow nécessite la permission `packages: write`.
- Le token `GITHUB_TOKEN` est utilisé pour l'authentification.
- Le package GHCR doit être public pour permettre le téléchargement sans authentification.
- Podman doit être installé sur la machine de déploiement.

### 5.8 Livrables

- Dockerfile officiel multi-stage.
- Image publiée sur GHCR : `ghcr.io/soufianekhalil/juice-shop:latest`.
- Instructions de lancement dans `README-containers.md`.

## 6. Déploiement et Monitoring

**Responsable : Membre 5**

Cette partie concerne le déploiement de l'application avec Ansible et la mise en place du monitoring à l'aide de Prometheus et Grafana.

*État : En attente des informations du membre 5.*

## 7. Conclusion

Cette documentation présente les différentes étapes de réalisation du projet DevSecOps appliqué à OWASP Juice Shop. Elle sera complétée au fur et à mesure de l'avancement et de la validation des travaux de chaque membre.