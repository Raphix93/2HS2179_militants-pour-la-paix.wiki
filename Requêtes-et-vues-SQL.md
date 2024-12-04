Cette page contient les requêtes des vues SQL les plus utilisées dans le cadre de cette étude.

# Requête 1 : "effacer les tables"

## Description
Le script fourni dans les consignes ne fonctionnait pas pour moi, j'ai procédé table par table pour remettre mes tables à zero.
Ce script réinitialise la base de données en supprimant toutes les données des tables, en réinitialisant les compteurs d'auto-incrémentation, et en optimisant la base. Il désactive temporairement les clés étrangères pour éviter les conflits lors des suppressions, puis les réactive après les modifications. Enfin, la commande VACUUM exécutée ensuite libère l'espace inutilisé.

```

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

VACUUM;
```

# Requête 2 : Importer les personnes

## Chercher les doublons
Ce script vérifie l'absence de doublons dans _person_uri_ et compte le nombre total d'enregistrements dans la table _dbp_liste_personnes_.
```
-- si le résultat est vide (pas de lignes) il n'y a pas de doublons
SELECT person_uri
FROM dbp_liste_personnes lp 
GROUP BY person_uri
HAVING COUNT(*) > 1 ;

-- compter les personnes à importer
SELECT COUNT(*)
FROM dbp_liste_personnes lp;
```
## Insérer les personnes 
Ce script insère dans la table _person _les données issues de _dbp_liste_personnes_, avec une métadonnée indiquant leur provenance et la date d'importation.
```
INSERT INTO person (birth_year, dbpedia_uri, import_metadata)
SELECT birthYear, subject_uri, "Importé le 01 décembre 2024 depuis le résultat d'une requête SPARQL sur DBPedia (voir: https://github.com/Raphix93/2HS2179_militants-pour-la-paix/wiki/Explorer-DBpedia) "
FROM dbp_liste_personnes lp ;    
```
## Ajouter les noms
Ce script met à jour la colonne _name _de la table _person _en extrayant et en nettoyant le nom depuis l'URL _dbpedia_uri_.
```
UPDATE person
SET name = TRIM(REPLACE(SUBSTR(dbpedia_uri, LENGTH('http://dbpedia.org/resource/') + 1), '_', ' '))
WHERE dbpedia_uri LIKE 'http://dbpedia.org/resource/%';
```

## Création des lignes dans la table référence contenant l'URI
```
INSERT INTO reference (fk_person , exact_reference , fk_document , fk_reference_type)
SELECT pk_person, dbpedia_uri, 1, 1
FROM person p ;
```

# Requête 3 : vue "distinction"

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
