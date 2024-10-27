Cette page contient le commentaire du modèle conceptuel de cette étude.

# Person
Tout être humain présent dans les données de cette étude.

## Propriétés
Nom, origin, definition, le genre, éventuellement la date de mort, sources de la notice. 
Il s'agit d'une classe objet (persistent item).

# Occupation
Un métier ou tout autre type d'occupation Il s'agit d'une classe objet (persistent item).

## Propriétés
Nom, définition

# Pursuit
Le fait d'avoir telle occupation ou activité durant telle période. 
Il s'agit d'une classe temporalité (temporal entity).

## Propriétés
Date de début, date de fin, sources

## Relations
Une _Pursuit_ comprend une et une seule personne, une et une seule occupation (ces deux relations sont nécessaires) et éventuellement on peut associer une (et une seule) organisation auprès de laquelle l'activité est exercée.

# Organization
Association, groupement, collectif qui se propose des buts ou objectifs déterminés, peut être à but lucratif ou nom, publique ou privée. 
Il s'agit d'une classe objet (persistent item).

## Propriétés
Nom standard, définition

# Membership
Appartenance d'une personne à une organisation durant une activité ou une période. Il s'agit d'une classe temporalité (temporal entity)

## Propriétés
Date de début, date de fin

# Geographical_place
Portion déterminée de l'espace, peut être un pays, une ville. 
Il s'agit d'une classe objet (persistent item).

## Propriétés
Nom standard, définition, coordonnées géographique






