Cette page contient les requêtes des vues SQL les plus utilisées dans le cadre de cette étude.

# Requête 1 : vue "recompense"

## Description
Création d'une vue SQL regroupant les récompenses _(award)_ reçues par nom _(name)_ de personne _(person)_ 

## Code

`
SELECT
a.definition, a.date, p.name
FROM award a
LEFT JOIN person p ON p.pk_person
ORDER BY p.name
`
