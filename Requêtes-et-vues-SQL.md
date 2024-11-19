Cette page contient les requêtes des vues SQL les plus utilisées dans le cadre de cette étude.

# Requête 1 : vue "distinction"

## Description
Création d'une vue SQL regroupant les distinction _(award)_ reçues par nom _(name)_ de personne _(person)_ 

## Code

`
SELECT p.name,
       p.gender,
       a.definition,
       a.date
  FROM person p
       LEFT JOIN
       award a ON a.fk_person = p.pk_person
 ORDER BY p.name
`
