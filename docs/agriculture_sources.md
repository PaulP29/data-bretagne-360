\# Sources – Bloc Agriculture (Bretagne)



\## Objectif

Ce document recense l’ensemble des sources de données utilisées pour le bloc Agriculture

du projet Data Bretagne 360.



Les données agricoles seront croisées avec le socle territorial INSEE

(communes, départements, population).



---



\## Source principale – Agreste (Ministère de l’Agriculture)



\### Recensement Agricole

\- Producteur : Agreste / Ministère de l’Agriculture

\- Périmètre : France entière

\- Granularité : commune / département (selon tables)

\- Périodicité : pluriannuelle



Lien officiel :

https://agreste.agriculture.gouv.fr/agreste-web/



---



\## Jeux de données ciblés (à confirmer)



\- Nombre d’exploitations agricoles

\- Surface Agricole Utile (SAU)

\- Répartition des cultures

\- Cheptel (bovin, porcin, volailles)

\- Orientation technico-économique des exploitations



---



\## Clés de jointure prévues



\- Code commune INSEE (`CODGEO`)

\- Code département (`DEP`)



Jointure prévue avec :

\- `data/processed/bretagne\_socle\_communes\_2023.csv`



---



\## Remarques méthodologiques



\- Les données brutes seront stockées dans `data/raw/agriculture`

\- Les données nettoyées et agrégées seront stockées dans `data/processed/agriculture`

\- Aucune modification directe des fichiers raw



