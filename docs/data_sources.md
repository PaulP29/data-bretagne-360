\# Sources de données — Data Bretagne 360



\## 1) INSEE — Populations communales (France)



\- \*\*Organisme\*\* : INSEE

\- \*\*Jeu de données\*\* : Populations légales (population municipale) par commune

\- \*\*Page source\*\* : https://www.insee.fr/fr/statistiques/2521169

\- \*\*Fichier brut\*\* : insee\_population\_communes\_france\_2023.csv

\- \*\*Emplacement\*\* : data/raw/insee/population/

\- \*\*Période\*\* : 2023 (selon fichier téléchargé)

\- \*\*Granularité\*\* : Commune (niveau le plus fin)

\- \*\*Couverture\*\* : France entière (filtrage Bretagne prévu en processed)

\- \*\*Format\*\* : CSV

\- \*\*Statut\*\* : Donnée brute stockée telle quelle (aucune modification)



\### Objectif métier

Disposer d’une base démographique fiable pour :

\- comparer les communes et EPCI en Bretagne

\- croiser ensuite avec emploi, agriculture, pêche, tourisme

\- alimenter tableaux de bord (Power BI) et analyses SQL/Python



\### Règles de traitement

\- `data/raw` : stockage brut, aucun nettoyage

\- `data/processed` : filtrage Bretagne + typage + contrôles qualité



