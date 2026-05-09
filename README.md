# ImmoVision 360 - Diagnostic Airbnb quartier Elysee

Ce depot documente le fil rouge ImmoVision 360 : Data Lake, ETL, Data Warehouse PostgreSQL, puis analyse exploratoire pour produire un diagnostic lisible par la Mairie de Paris.

## Livrables principaux

- [EDA_FEUILLE_DE_ROUTE.md](EDA_FEUILLE_DE_ROUTE.md) : Bloc A, cadrage metier, variables proxy et graphiques prevus.
- [EDA.ipynb](EDA.ipynb) : Blocs B et C, connexion PostgreSQL, description univariee et croisements argumentes.
- [rapport_final_Mairie.md](rapport_final_Mairie.md) : version Markdown du rapport de synthese.
- [rapport_final_Mairie.pdf](rapport_final_Mairie.pdf) : rapport PDF pour la Mairie.

## Structure du projet

```text
.
├── data/
│   ├── raw/                       # Donnees brutes locales, non versionnees
│   └── processed/                 # Donnees intermediaires locales, non versionnees
├── DataWarehouse/
│   ├── postgres/elysee_tabular.csv
│   └── sql/postgres/
│       ├── CMD.txt
│       └── import_elysee_tabular.sql
├── scripts/
│   ├── 01_ingestion_images.py
│   ├── 02_ingestion_texts.py
│   ├── 03_sanity_check.py
│   ├── 04_extract.py
│   ├── 05_transform.py
│   └── 06_load.py
├── EDA.ipynb
├── EDA_FEUILLE_DE_ROUTE.md
├── rapport_final_Mairie.md
├── rapport_final_Mairie.pdf
├── README_DATALAKE.md
├── README_EXTRACT.md
├── README_TRANSFORM.md
├── README_DATAPROFILING.md
├── README_LOAD.md
├── .env.example
├── .gitignore
└── README.md
```

## Pre-requis

- Python 3.10+
- PostgreSQL installe et demarre
- `psql` accessible dans le terminal ou executable via son chemin complet
- Bibliotheques Python : `pandas`, `matplotlib`, `seaborn`, `sqlalchemy`, `psycopg2`, `python-dotenv`

## Configuration locale

Creer un fichier `.env` a partir de `.env.example` :

```env
DB_USER=postgres
DB_PASSWORD=change_me
DB_HOST=localhost
DB_PORT=5432
DB_NAME=immovision
```

Le fichier `.env` contient des secrets locaux et ne doit pas etre pousse sur GitHub.

## Import du Data Warehouse

Creer la base une seule fois si elle n'existe pas :

```sql
CREATE DATABASE immovision;
```

Depuis `DataWarehouse/`, lancer l'import :

```powershell
cd sql/postgres
psql -U postgres -d immovision -f import_elysee_tabular.sql
```

Verification :

```powershell
psql -U postgres -d immovision -c "SELECT COUNT(*) FROM elysee_tabular;"
```

Resultat attendu : `2625` lignes.

## Parcours EDA

Le notebook [EDA.ipynb](EDA.ipynb) charge `elysee_tabular`, remplace les valeurs manquantes par `-1`, decrit chaque variable utile puis execute les croisements de la feuille de route.

Les conclusions principales sont reprises dans [rapport_final_Mairie.pdf](rapport_final_Mairie.pdf), avec les limites : donnees declaratives Airbnb, scores proxy, valeurs `-1`, absence de prix et absence de preuve causale.

## GitHub

Le depot doit contenir le code, les README, le notebook EDA, la feuille de route et le rapport PDF. Les donnees lourdes du Data Lake local et le fichier `.env` sont exclus par `.gitignore`.
