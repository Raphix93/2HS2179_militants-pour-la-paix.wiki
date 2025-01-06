Cette page contient le commentaire du modèle conceptuel de cette étude. Les objets de l'étude sont nommés en anglais et seront importés ainsi dans la base de données.

![diagramme](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/diagramme/diagramme.png)

# Person
Tout être humain présent dans les données de cette étude. Il s'agit d'une classe objet (persistent item).

## Propriétés
* Le nom
* L'origin
* La definition
* Le genre
* Eventuellement la date de mort
* Les sources de la notice

## Relations
Chaque personne (_person_) est associée à une seule naissance (_birth_) reliée à une localisation (_geographical_place_). Une personne (_person_) peut également être affiliée à une ou plusieurs organisations (_organzazion_) en tant que membre (_membership_). Une personne (_person_) peut avoir des publications (_publication_) ou des prix, distinctions (_award_) en lien avec ses activités militantes.

# Occupation
Un métier ou tout autre type d'occupation, qu'elle soit associative ou militante. Il s'agit d'une classe objet (persistent item).

## Propriétés

* Le nom
* La définition

## Relations
L'occupation (_occupation_) a une ou plusieurs activités (_pursuit_) la reliant à une personne (_person_). 

# Pursuit
Le fait d'avoir telles occupation ou activité durant telle période. 
Il s'agit d'une classe temporalité (temporal entity).

## Propriétés
* Date de début
* Date de fin
* Sources de l'information

## Relations
Une activité (_pursuit_) comprend une et une seule personne (_person_), une et une seule occupation (_occupation_) (ces deux relations sont nécessaires) et éventuellement on peut associer une (et une seule) organisation (_organization_) auprès de laquelle l'activité est exercée.

# Organization
Association, groupement, collectif qui se propose des buts ou objectifs déterminés, peut être à but lucratif ou nom, publique ou privée. 
Il s'agit d'une classe objet (persistent item).

## Propriétés
* Le nom
* La définition

## Relations
Une organisation (_organization_) doit être localisé avec une localisation géographique (_geographical_place_). Une organisation (_organization_) peut être lié à une ou plusieurs activités (_pursuit_).

# Membership
Appartenance d'une personne à une organisation durant une activité ou une période. Il s'agit d'une classe temporalité (temporal entity)

## Propriétés
* Date de début
* Date de fin

## Relations
Membre (_Membership_) met en relation une personne (_person_) à une organisation (_organization_). 

# Geographical_place
Portion déterminée de l'espace, peut être un pays, une ville. 
Il s'agit d'une classe objet (persistent item).

## Propriétés
* Le nom
* La définition
* La latitude et longitude (coordonnées géographiques)
* Les sources de l'information

## Relations
La localisation géographique (_Geographical_place_) localise une organisation (_organization_) ou localise la naissance (_birth_) d'une personne (_person_). 

# obtainment

## Propriétés
* Date
* Les sources de l'information

## Relations

L'optention _(obtainment)_ récompense une personne _(person)_ par un prix ou une distinction _(award)_. Il s'agit d'une classe temporalité (temporal entity).

# award

## Propriétés
* nom de la distinction
* Les sources de l'information

## Relations

Un _award_ est une distinction ou un prix récompensant une personne _(person)_ lors d'une obtention _(obtainment)_. Il s'agit d'une classe objet (persistent item).