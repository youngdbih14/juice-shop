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

**Responsable : Membre 4**

### 5.1 Objectif

Conteneuriser l'application OWASP Juice Shop à l'aide de Podman et automatiser la construction, l'analyse et la publication de l'image.

### 5.2 Workflow de conteneurisation

Le workflow GitHub Actions comprend les étapes suivantes :

1. **Checkout :** récupération du code source depuis le dépôt GitHub.
2. **Build image :** construction de l'image avec Podman à partir du Dockerfile.
3. **Scan image :** analyse de l'image avec Trivy afin de détecter les vulnérabilités.
4. **Login to GHCR :** authentification auprès de GitHub Container Registry.
5. **Push image :** publication de l'image sur GHCR.

### 5.3 Image utilisée

`ghcr.io/youngdbih14/juice-shop:latest`

*État : En attente de confirmation de l'exécution du workflow et de la publication de l'image.*

## 6. Déploiement et Monitoring

**Responsable : Membre 5**

Cette partie concerne le déploiement de l'application avec Ansible et la mise en place du monitoring à l'aide de Prometheus et Grafana.

*État : En attente des informations du membre 5.*

## 7. Conclusion

Cette documentation présente les différentes étapes de réalisation du projet DevSecOps appliqué à OWASP Juice Shop. Elle sera complétée au fur et à mesure de l'avancement et de la validation des travaux de chaque membre.