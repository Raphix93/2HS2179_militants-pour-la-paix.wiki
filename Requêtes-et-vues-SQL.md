Cette page contient les requêtes des vues SQL les plus utilisées dans le cadre de cette étude.

# Requête 1 : vue "effacer les tables"

## Description
Le script fourni dans les consignes ne fonctionnait pas pour moi, j'ai procédé table par table pour remettre mes tables à zero.

```
BEGIN TRANSACTION;

PRAGMA foreign_keys = OFF;

-- Suppression des données dans chaque table
DELETE FROM occupation;
DELETE FROM geographical_place;
DELETE FROM pursuit;
DELETE FROM birth;
DELETE FROM organization;
DELETE FROM membership;
DELETE FROM publication;
DELETE FROM obtainment;
DELETE FROM award;
DELETE FROM person;

-- Réinitialisation des auto-incrémentations
DELETE FROM sqlite_sequence WHERE name = 'occupation';
DELETE FROM sqlite_sequence WHERE name = 'geographical_place';
DELETE FROM sqlite_sequence WHERE name = 'pursuit';
DELETE FROM sqlite_sequence WHERE name = 'birth';
DELETE FROM sqlite_sequence WHERE name = 'organization';
DELETE FROM sqlite_sequence WHERE name = 'membership';
DELETE FROM sqlite_sequence WHERE name = 'publication';
DELETE FROM sqlite_sequence WHERE name = 'obtainment';
DELETE FROM sqlite_sequence WHERE name = 'award';
DELETE FROM sqlite_sequence WHERE name = 'person';

PRAGMA foreign_keys = ON;

COMMIT;

VACUUM;
```


# Requête 2 : vue "distinction"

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
