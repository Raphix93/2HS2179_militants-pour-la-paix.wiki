Cette page contient les requêtes des vues SQL les plus utilisées dans le cadre de cette étude.

# Requête 1 : vue "recompense"


`-- Création d'une vue sql regroupant les récompenses reçu par nom de personne --`
`SELECT `
`a.definition, a.date, p.name`
`FROM award a`
`LEFT JOIN person p ON p.pk_person`
`ORDER BY p.name`
