# Rapport final - Diagnostic Airbnb dans le quartier Elysee

**Commanditaire :** Mairie de Paris  
**Projet :** ImmoVision 360  
**Perimetre :** quartier Elysee  
**Source analysee :** table PostgreSQL `elysee_tabular`, 2 625 annonces

## 1. Rappel du probleme

La Mairie cherche a comprendre si l'offre Airbnb du quartier Elysee releve surtout d'usages ponctuels de residents ou d'une logique plus professionnelle : concentration entre quelques hotes, disponibilite importante sur l'annee, image standardisee et discours de type hotelier.

L'analyse ne cherche pas a prouver une causalite. Elle transforme les questions politiques en indicateurs observables dans le Data Warehouse.

## 2. Donnees et chaine de traitement

Les donnees de travail proviennent du Data Warehouse de reference fourni pour la Phase 3. Le script SQL `DataWarehouse/sql/postgres/import_elysee_tabular.sql` cree la table `elysee_tabular` et importe le fichier CSV nettoye.

Le notebook `EDA.ipynb` se connecte a PostgreSQL, charge la table dans un DataFrame Pandas, puis remplace les valeurs manquantes par `-1`. Dans ce rapport, `-1` signifie information non disponible ou non classable ; ce n'est pas une note faible.

Variables principales :

- `calculated_host_listings_count` : nombre d'annonces gerees par le meme hote, proxy de professionnalisation.
- `availability_365` : nombre de jours disponibles dans l'annee, proxy d'usage touristique intensif.
- `host_response_rate_num` et `host_response_time_code` : indicateurs de reactivite.
- `room_type_code` : type de logement.
- `standardization_score` : score d'image, personnel ou industrialise.
- `neighborhood_impact_score` : score de ressenti, voisinage naturel ou hotelise.

## 3. Resultats principaux

### Concentration de l'offre

Le nombre d'annonces par hote est tres asymetrique. La mediane est de 3 annonces, alors que la moyenne atteint 52,17 annonces. Le maximum observe est de 816 annonces. Cette difference entre moyenne et mediane indique que quelques tres gros portefeuilles tirent la distribution vers le haut.

Ce resultat soutient l'idee d'une professionnalisation partielle de l'offre. Il ne suffit pas a identifier juridiquement les hotes ni a prouver une infraction.

### Disponibilite annuelle

La disponibilite moyenne est de 174,68 jours, avec une mediane de 183 jours. La repartition par classes montre :

| Classe de disponibilite | Nombre d'annonces |
| :--- | ---: |
| 0-90 jours | 987 |
| 91-180 jours | 324 |
| 181-270 jours | 414 |
| 271-365 jours | 900 |

Une part importante des annonces est donc disponible une grande partie de l'annee. Cela peut correspondre a un usage proche de la location courte duree intensive, mais la table ne permet pas de verifier l'occupation effective.

### Image standardisee et disponibilite

Le croisement entre `availability_365` et `standardization_score` ne confirme pas clairement l'hypothese initiale. Apres exclusion des 783 annonces non classees en image (`-1`), les logements classes personnels ont une mediane de disponibilite de 188,5 jours, contre 172,5 jours pour les logements industrialises.

Il faut donc eviter de conclure que l'image catalogue implique une disponibilite plus elevee dans cet echantillon. D'autres facteurs peuvent intervenir : type de bien, gestionnaire, saison, standing ou cible touristique.

### Reactivite et professionnalisation

Pour les 1 944 annonces avec delai de reponse connu, la reactivite varie fortement. Le groupe `within a day` a une moyenne tres elevee de `calculated_host_listings_count` (275,98 annonces) et une mediane de 25 annonces. Cela peut signaler des hotes professionnels ou des agences.

Le taux de reponse baisse quand le delai s'allonge : mediane de 100 % pour les reponses dans l'heure ou en quelques heures, 87 % pour une reponse dans la journee, et 0 % pour plusieurs jours ou plus.

Cette association reste descriptive. On observe un comportement de reponse, pas l'organisation concrete de l'hote.

### Ressenti hotelier selon le type de logement

Apres exclusion des `-1`, 1 803 annonces sont retenues. Le score `Hotelise` est majoritaire dans les trois types de logement presents :

| Type de logement | Voisinage naturel | Hotelise |
| :--- | ---: | ---: |
| Private room | 41,26 % | 58,74 % |
| Entire home/apt | 44,57 % | 55,43 % |
| Hotel room | 48,28 % | 51,72 % |

Le ressenti hotelier apparait donc assez frequent, mais les differences entre types de logement restent modestes. Le groupe `Hotel room` est petit, ce qui limite l'interpretation.

## 4. Limites de l'etude

- Les donnees proviennent d'Airbnb et restent declaratives.
- La table ne contient pas de colonne `price`, donc le sujet du prix ne peut pas etre traite avec ce Data Warehouse seul.
- Les scores `standardization_score` et `neighborhood_impact_score` sont des proxies issus du pipeline ; ils ne mesurent pas directement le vecu des habitants.
- Les valeurs `-1` representent des informations absentes ou non classables et doivent etre analysees a part.
- Les graphiques montrent des associations, pas des causalites. Un facteur commun absent, comme la presence d'une agence ou le standing du logement, peut expliquer plusieurs indicateurs a la fois.

## 5. Conclusion

Le diagnostic met en evidence une offre Airbnb tres heterogene dans le quartier Elysee. Une partie des annonces ressemble a une offre ponctuelle, mais plusieurs signaux pointent vers une professionnalisation : gros portefeuilles d'hotes, forte disponibilite annuelle et reactivite structuree.

En revanche, toutes les hypotheses ne sont pas confirmees. Le lien entre image standardisee et disponibilite n'est pas net dans les donnees executees. Le rapport doit donc rester prudent : les donnees permettent d'identifier des signaux de pression touristique, mais pas de conclure seules sur la legalite, le prix ou l'effet direct sur les habitants.
