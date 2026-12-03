# Membre 2 - Build, tests et qualité

## 1. Environnement
- Node.js : v26.14.0
- npm : 11.21.3
- Docker : 29.9.2
- SonarQube : Community Build (container Docker, port 9000)

## 2. Installation et build
- Installation : `npm install`
- Build : `npm run build:server` (réussi)

## 3. Tests exécutés (côté serveur)
Commande : `npm run test:server`

| Résultat | Valeur |
|---|---|
| Tests total | 443 |
| Passés | 438 |
| Échoués | 0 |
| Ignorés (skipped) | 5 |
| Durée | environ 43 s |

Les 5 tests ignorés : 2 tests b2bOrder (RCE) et 3 tests jwtForgedChallenge (non supportés sous Windows).

Tests API : `npm run test:api` (exécutés).

## 4. Couverture de code
Commande : `npx c8 --reporter=lcov --reporter=text-summary --report-dir=coverage npm run test:server`

| Métrique | Valeur |
|---|---|
| Statements | 75.92 % |
| Branches | 83.8 % |
| Functions | 85.15 % |
| Lines | 75.92 % |

## 5. Analyse SonarQube
Configuration : `sonar-project.properties` (le token est fourni via la variable d'environnement SONAR_TOKEN, jamais dans le dépôt).
Commande : `npx @sonar/scan`

| Indicateur | Valeur |
|---|---|
| Lignes de code | 53k |
| Security | 67 issues (note E) |
| Reliability | 200 issues (note D) |
| Maintainability | 125 issues (note A) |
| Coverage | 23.3 % (sur 22k lignes à couvrir) |
| Duplications | 7.9 % |
| Security Hotspots | 0 (note A) |
| Quality Gate | Passed |

## 6. Interprétation
- Juice Shop est une application volontairement vulnérable (OWASP), les notes Security E et Reliability D sont donc attendues.
- Quality Gate Passed car il évalue uniquement le nouveau code (New Code) lors de la première analyse.
- La couverture Sonar (23.3 %) est plus basse que celle de c8 (75.92 %) car Sonar compte tout le projet, frontend Angular inclus.

## 7. Limites
- Seuls les tests unitaires et API côté serveur ont été exécutés. Les tests frontend (Karma) et end-to-end (Cypress) nécessitent un navigateur et n'ont pas été inclus.
- Les fichiers data/static/codefixes n'ont pas pu être analysés (code volontairement incomplet).
- 1 chemin de fichier (rsn/rsnUtil.ts) non résolu dans le rapport de couverture (backslash Windows).

## 8. Commandes pour Membre 1 (CI)
```
npm ci
npm run build:server
npx c8 --reporter=lcov --report-dir=coverage npm run test:server
```
SonarQube : analyse exécutée en local (Docker), non intégrée à GitHub Actions car le serveur local n'est pas accessible depuis le runner. Résultats documentés dans ce rapport.
Si SonarQube est ajouté à la CI plus tard : définir les secrets SONAR_TOKEN et SONAR_HOST_URL, utiliser SonarCloud ou un serveur accessible publiquement. Node 22 à 26 est supporté.