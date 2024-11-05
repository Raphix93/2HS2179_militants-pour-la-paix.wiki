Cette page contient le commentaire du modèle conceptuel de cette étude.

# Person
Tout être humain présent dans les données de cette étude.

## Propriétés
Nom, origin, definition, le genre, éventuellement la date de mort, sources de la notice. 
Il s'agit d'une classe objet (persistent item).

## Relations
Chaque _Person_ est associé à une seule _birth_ relié à une _geographical_place_. Une _person_ peut également être affilié à une ou plusieurs _organzazion_ en tant que _membership_. Un _person_ peut avoir des _publication_ ou des _award_ en lien avec ses activités militantes.

# Occupation
Un métier ou tout autre type d'occupation, qu'elle soit associative ou militante. Il s'agit d'une classe objet (persistent item).

## Propriétés
Nom, définition

## Relations
L'_occupation_ a une ou plusieurs _pursuit_ la reliant à une _person_. 

# Pursuit
Le fait d'avoir telles occupation ou activité durant telle période. 
Il s'agit d'une classe temporalité (temporal entity).

## Propriétés
Date de début, date de fin, sources

## Relations
Une _Pursuit_ comprend une et une seule _person_, une et une seule _occupation_ (ces deux relations sont nécessaires) et éventuellement on peut associer une (et une seule) _organization_ auprès de laquelle l'activité est exercée.

# Organization
Association, groupement, collectif qui se propose des buts ou objectifs déterminés, peut être à but lucratif ou nom, publique ou privée. 
Il s'agit d'une classe objet (persistent item).

## Propriétés
Nom standard, définition

## Relations
Une _organization_ doit être localisé avec une _geographical_place_. Une _organization_ peut être lié à une ou plusieurs _pursuit_.

# Membership
Appartenance d'une personne à une organisation durant une activité ou une période. Il s'agit d'une classe temporalité (temporal entity)

## Propriétés
Date de début, date de fin

## Relations
_Membership_ met en relation une _person_ à une _organization_. 

# Geographical_place
Portion déterminée de l'espace, peut être un pays, une ville. 
Il s'agit d'une classe objet (persistent item).

## Propriétés
Nom, définition, latitude et longitude (coordonnées géographiques), sources

## Relations
_Geographical_place_ localise une _organization_ ou localise la naissance (_birth_) d'une _person_. 



