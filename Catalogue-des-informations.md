# Objets (avec leurs propriétés)

La liste d'objets suivante est une réflexion préliminaire et pourra être affinée dans le modèle conceptuel de la base de données du projet de recherche.

## Personne

* nom
* date de naissance
* lieu de naissance
* date de décès
* lieu de décès
* origine
* formation
* occupation

## Lieu
* nom
* type
* coordonnées géographiques

## Occupation
* nom 
* années de début
* années de fin

## Organisation
* nom
* type
* siège

## Publication
* référence bibliographique
* année de publication
* lieu de publication

## Distinction
* titre
* organisation émettrice
* date

# Relations entre objets

* Personne est née dans lieu
* Personne est décédé dans lieu
* Personne est membre d'une organisation
* Personne a une distinction
* Occupation a une organisation
* Organisation a un lieu
* Distinction est émise par une organisation
* Publication a pour auteur personne
* Publication a lieu de publication
