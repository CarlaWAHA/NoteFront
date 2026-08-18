# Registre des anomalies - Notes

## Statuts

- Ouvert
- En cours
- Resolue
- Cloturee

## Criticites

- Critique: service indisponible ou risque securite majeur
- Majeure: fonctionnalite degradee avec impact utilisateur
- Mineure: impact partiel, contournement possible
- Faible: inconfort ou qualite non bloquante

## Modele de fiche

| Champ | Valeur attendue |
|---|---|
| ID | BUG-OPS-XXX |
| Date detection | YYYY-MM-DD HH:mm |
| Source detection | CI, logs, monitoring, support, utilisateur |
| Systeme impacte | backend, frontend, db, infra, pipeline |
| Criticite | critique/majeure/mineure/faible |
| Description | symptome fonctionnel/technique |
| Etapes de reproduction | scenario court et reproductible |
| Resultat attendu | comportement nominal |
| Resultat observe | comportement reel |
| Cause racine | technique/metier/process |
| Correctif | action precise + fichiers |
| Validation | tests executes + resultat |
| Version cible | version de deploiement |
| Responsable | developpeur/owner |
| Statut | ouvert/en cours/resolue/cloturee |
| Date cloture | YYYY-MM-DD HH:mm |

## Exemple complete

| Champ | Valeur |
|---|---|
| ID | BUG-OPS-007 |
| Date detection | 2026-08-07 14:20 |
| Source detection | GitHub Actions |
| Systeme impacte | pipeline |
| Criticite | majeure |
| Description | echec Sonar + upload SARIF instable |
| Etapes de reproduction | push branche puis execution workflow build-deploy |
| Resultat attendu | quality gates executes et traces securite remontees |
| Resultat observe | Sonar exit code 1, SARIF absent/non autorise |
| Cause racine | sequence Maven incomplete pour JaCoCo + absence de garde upload |
| Correctif | passage a `mvn verify`, gardes conditionnelles upload, upgrade upload-sarif v3 |
| Validation | verification syntaxique + controle de workflow |
| Version cible | 1.0.1-maintenance |
| Responsable | equipe maintenance |
| Statut | resolue |
| Date cloture | 2026-08-07 15:05 |
