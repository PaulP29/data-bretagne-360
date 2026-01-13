 Data Bretagne 360  
Bloc 1 — Agriculture (Recensement Agricole & INSEE)

Objectif du projet

Data Bretagne 360 est un projet d’analyse territoriale visant à proposer une lecture globale et croisée de la Bretagne à partir de données publiques (agriculture, population, emploi, activités économiques, etc.).

Ce premier bloc a pour objectif de caractériser la structure agricole des communes bretonnes, puis de mettre ces données en perspective avec la population communale afin de mieux comprendre le poids et la diversité de l’agriculture sur le territoire.

Ce bloc constitue le socle agricole du projet avant d’être croisé avec d’autres thématiques dans les blocs suivants.



  Sources de données

  Données agricoles
- Source : Agreste – Recensement Agricole 2010  
- Échelle : communale  
- Indicateurs retenus :
  - Nombre d’exploitations agricoles
  - Surface Agricole Utilisée (SAU, en hectares)

Le recensement agricole 2010 a été retenu car il fournit une photographie exhaustive et homogène du tissu agricole français à une échelle fine.

---

 Données démographiques
- Source : INSEE – Base comparateur des communes (population 2023)  
- Échelle : communale  
- Indicateur principal :
  - Population communale (`P22_POP`)

Ces données permettent de recontextualiser l’agriculture par rapport à la population locale.

---

 Méthodologie

Les principales étapes suivies dans ce bloc sont les suivantes :

1. Chargement et exploration des données Agreste (format long, volumétrie importante)
2. Filtrage géographique sur la Bretagne (départements 22, 29, 35, 56)
3. Sélection d’indicateurs agricoles simples et robustes
4. Agrégation des données au niveau communal  
   → *1 ligne = 1 commune*
5. Jointure avec les données INSEE via le code commune (`CODGEO`)
6. Construction d’indicateurs croisés agriculture / population
7. Contrôles de cohérence et gestion des valeurs manquantes

Les choix méthodologiques ont été faits de manière volontairement prudente et transparente :
- aucune imputation arbitraire,
- aucune suppression automatique de communes,
- documentation des limites liées aux différences de millésime.



 Indicateurs construits

Trois indicateurs principaux ont été retenus pour l’analyse.

 1️ SAU moyenne par exploitation
- Calcul : SAU totale / nombre d’exploitations  
- Permet d’évaluer la taille moyenne des exploitations agricoles par commune.

Résultats globaux :
- Médiane autour de 45–50 hectares
- Forte hétérogénéité entre communes
- Résultats cohérents avec le modèle agricole breton (polyculture-élevage)

---

 2️ Densité agricole  
Nombre d’exploitations pour 1 000 habitants

- Indicateur permettant de comparer des communes de tailles très différentes
- Met en évidence le poids relatif de l’agriculture dans la vie locale

Lecture :
- Les communes rurales présentent une densité agricole élevée
- Les communes urbaines ou périurbaines en présentent très peu
- Relation logique et attendue

---

 3️ Surface agricole par habitant
- Calcul : SAU totale / population
- Indicateur de pression agricole territoriale

Résultats :
- Plus la population augmente, plus la SAU par habitant diminue
- Les communes faiblement peuplées concentrent la majorité des surfaces agricoles
- Indicateur pertinent pour l’aménagement du territoire

---

 Qualité des données et limites

- Environ 95 % des communes agricoles ont pu être jointes avec les données INSEE
- Les ~5 % restantes correspondent principalement à :
  - des fusions de communes,
  - des évolutions administratives entre 2010 et 2023

Ces communes ont été conservées dans le jeu de données, avec des valeurs manquantes côté INSEE, afin de ne pas biaiser les données agricoles.

Un indicateur de qualité de jointure est présent pour identifier ces cas.

---

 Enseignements principaux

- L’agriculture reste structurante dans de nombreuses communes bretonnes
- Le tissu agricole est très hétérogène, même à l’échelle régionale
- Le croisement agriculture / population apporte une lecture plus riche que des données agricoles seules
- Les résultats obtenus sont cohérents, crédibles et exploitables

---

 Conclusion du Bloc 1

Ce premier bloc fournit un socle agricole solide, proprement construit, documenté et prêt à être exploité dans la suite du projet.

Il démontre :
- la capacité à manipuler des données publiques complexes,
- une approche méthodique et prudente,
- une lecture métier claire des résultats.

Le dataset final est prêt pour :
- des visualisations Power BI,
- des comparaisons inter-thématiques,
- ou des analyses plus avancées.


---

Ce projet est réalisé dans une démarche d’apprentissage orientée Data Analyst, avec un accent mis sur la clarté du raisonnement, la reproductibilité et la lecture métier des résultats.
