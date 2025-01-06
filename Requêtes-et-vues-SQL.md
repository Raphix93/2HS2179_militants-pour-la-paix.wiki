Cette page contient les requêtes des vues SQL les plus utilisées dans le cadre de cette étude.

# Requête 1 : vue "distinction"

## Description
Création d'une vue SQL regroupant les distinction _(award)_ reçues _(obtainment)_ pour chaque personne _(person)_ ordonné dans l'ordre chronologique de l'obtention de la distinction.

## Code

```
SELECT p.name,
       p.gender,
       a.definition,
       o.date,
       o.sources
FROM
    obtainment o
JOIN
    person p ON o.fk_person = p.pk_person
JOIN
    award a ON o.fk_award = a.pk_award
ORDER BY o.date
```
# Requête 2 : vue "pursuit"

## Description
Création d'une vue SQL regroupant les personnes (_person_) et leurs occupations (_occupation_)

## Code
```
SELECT p.pk_person,
       p.label,
       o.pk_occupation,
       o.label
  FROM person p
       JOIN
       pursuit pu ON p.pk_person = pu.fk_person
       JOIN
       occupation o ON o.pk_occupation = pu.fk_occupation
```