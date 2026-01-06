# Steam Games Analysis

## Description
Ce projet analyse un jeu de données de jeux Steam en utilisant **PySpark** pour le traitement des données et **Seaborn/Matplotlib** pour la visualisation.  NB: L'application **Databricks** demandée dans les instructions ne fonctionnait pas pour moi.
L'objectif est d'explorer la distribution des jeux sur Steam selon plusieurs critères : éditeurs, années de sortie, prix, genres, langues, plateformes et restrictions d'âge.

## Dataset
Le dataset utilisé est au format JSON et contient des informations détaillées sur chaque jeu Steam, incluant :
- `name`, `release_date`, `publisher`, `developer`
- `price`, `initial_price`, `discount`
- `positive` et `negative` reviews
- `owners`, `required_age`, `languages`, `genre`, `platforms`, `tags`, `short_description`

Source : [steam_game_output.json](https://full-stack-bigdata-datasets.s3.amazonaws.com/Big_Data/Project_Steam/steam_game_output.json)

## Prétraitement
- Conversion des colonnes `release_date`, `price`, `initial_price`, `required_age` en types appropriés.
- Création de colonnes supplémentaires :  
  - `released_year`  
  - `is_free`  
  - `price_clean` et `initial_price_clean`  
  - `windows`, `mac`, `linux`  
  - `tags_list`  
  - `age_restriction`

## Analyses principales
- **Éditeurs les plus prolifiques** : Big Fish domine le classement.
- **Évolution du nombre de jeux** : forte croissance depuis 2008, plateau atteint en 2021.
- **Prix des jeux** : la majorité des jeux payants coûtent moins de 10€, 15% des jeux sont gratuits.
- **Discount** : seulement une minorité de jeux bénéficie d'une réduction.
- **Langues supportées** : anglais dominant, suivi de l’allemand, français et russe.
- **Restrictions d’âge** : la majorité des jeux sont accessibles à tous les âges.
- **Genres** : Action, Adventure et Casual dominent le catalogue.
- **Avis** : certains genres comme Photo Editing, Animation et Design ont les meilleurs retours.
- **Plateformes** : 100% des jeux disponibles sur Windows, 23% sur Mac, 15% sur Linux.
- **Genres par plateforme** : les jeux Indie sont proportionnellement plus présents sur Mac et Linux, les jeux Action moins sur Mac.

## Technologies utilisées
- Python 3
- PySpark
- Pandas
- Seaborn
- Matplotlib

## Objectif
Fournir une **analyse exploratoire complète** du catalogue de jeux Steam, permettant d’identifier des tendances sur les prix, genres, plateformes et avis utilisateurs.

