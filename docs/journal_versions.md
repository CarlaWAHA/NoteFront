# Journal des versions - Notes

## Format

Chaque entree documente:
- version
- date
- contexte
- correctifs
- impacts
- validations
- rollback

---

## Version 1.0.1-maintenance
Date: 2026-08-07
Type: Corrective/operationnelle

Contexte:
- stabilisation CI/CD et supervision pour maintien en condition operationnelle

Correctifs:
- CI: generation JaCoCo garantie avant Sonar (`mvn verify`)
- CI: analyse Sonar conditionnee a la presence de `SONAR_TOKEN`
- CI: migration `github/codeql-action/upload-sarif` v2 -> v3
- CI: upload SARIF conditionne (fichier present + permissions)
- CI: Node runtime front mis a jour sur 22
- CI: upload couverture front tolerant aux absences de fichiers
- Backend: correction cle Prometheus dans `application.properties`
- Docker Compose: healthcheck backend sur `/actuator/health`
- Docker Compose: suppression couplage demarrage backend/prometheus

Impact metier:
- aucun changement fonctionnel sur parcours admin/etudiant

Impact operationnel:
- reduction des faux echecs pipeline
- meilleure lisibilite des alertes
- supervision backend plus fiable

Validations:
- validation syntaxique YAML/properties/compose
- verification de coherence des chemins artifacts

Rollback:
- revert des commits de maintenance
- reexecution pipeline

---

## Version 1.0.0
Date: 2026-07-20
Type: Initiale

Contenu principal:
- backend Spring Boot notes
- frontend Angular notes
- auth admin/etudiant
- CRUD entites et attribution des notes
- monitoring de base Prometheus/Grafana/Jaeger

