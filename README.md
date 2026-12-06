# TP1 - Schémas et Staging avec l'API Vélib' Métropole

## Architecture
- `staging` : stockage brut des réponses JSON de l'API (`velib_raw`)
- `integration` : données nettoyées et typées
- `mart` : tables métier pour l'analyse

## Exécution dans SQL Developer
1. Exécuter `sql/000_create_schemas.sql` avec la connexion `oracle-free-admin` (`system` sur `FREEPDB1`).
2. Exécuter `sql/001_init_staging.sql` avec la connexion `oracle-free-staging` (`staging` sur `FREEPDB1`).

## Vérification
- `oracle-free-staging` (`SELECT count(*) FROM velib_raw;`) : accès autorisé.
- `oracle-free-admin` (`SELECT count(*) FROM staging.velib_raw;`) : accès autorisé.
- `oracle-free-integration` (`SELECT count(*) FROM staging.velib_raw;`) : erreur `ORA-00942` (isolation vérifiée).