# README_LOAD.md - Chargement PostgreSQL

Ce document decrit le chargement dans PostgreSQL utilise pour le Data Warehouse du projet ImmoVision 360.

## Destination

- Moteur : PostgreSQL
- Base Phase 3 : `immovision`
- Table de reference EDA : `elysee_tabular`
- Nombre de lignes verifie : `2625`

## Import du Data Warehouse de reference

Depuis le dossier `DataWarehouse/`, executer :

```powershell
cd sql/postgres
psql -U postgres -d immovision -f import_elysee_tabular.sql
```

Le script :

- supprime l'ancienne table `elysee_tabular` si elle existe ;
- recree la table avec les types SQL attendus ;
- importe `DataWarehouse/postgres/elysee_tabular.csv`.

Verification :

```powershell
psql -U postgres -d immovision -c "SELECT COUNT(*) FROM elysee_tabular;"
```

Resultat attendu :

```text
2625
```

## Securite

Les identifiants locaux sont lus depuis `.env` pour les scripts Python et le notebook. Ce fichier ne doit pas etre pousse sur GitHub. Utiliser `.env.example` comme modele sans secret.
