# Requêtes SPARQL

Liste des militants de la paix ([https://en.wikipedia.org/wiki/List_of_peace_activists](https://en.wikipedia.org/wiki/List_of_peace_activists))

## Requête 1 : Liste des activistes pour la paix

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?p ?o1 
WHERE { 
  dbr:List_of_peace_activists ?p ?o1.
  ?o1 a dbo:Person.
```

## Requête 2 : Propriétés sortantes et effectifs

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?p1 (COUNT(*) as ?eff)
WHERE { 
dbr:List_of_peace_activists ?p ?o1.
?o1 a dbo:Person;
    ?p1 ?o2.
  }
GROUP BY ?p1
ORDER BY DESC(?eff)
```
## Requête 3 : Liste des propriétés entrantes

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?p1 (COUNT(*) as ?eff)
WHERE { 
    {
      {dbr:List_of_peace_activists ?p ?o1. }
    }
?o1 a dbo:Person;
dbo:birthDate ?birthDate.
?o2 ?p1 ?o1.
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
FILTER ( (?birthYear >= 1800  )) 
  }
GROUP BY ?p1
ORDER BY DESC(?eff)
```

## Requête 4 : Liste de militant pour la paix de 1800 à nos jours

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?o1  (str(?label) as ?name) ?birthYear
WHERE {
SELECT DISTINCT ?o1 ?birthDate ?birthYear ?label
WHERE { 
    {
      {dbr:List_of_peace_activists ?p ?o1. }
    }
  ?o1 a dbo:Person;
    dbo:birthDate ?birthDate;
    rdfs:label ?label.
  BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
  FILTER ( (?birthYear >= 1800
              )
              && LANG(?label) = 'en') 
        }
}
ORDER BY ?birthYear
```

## Requête 5 : Liste des militants pour la paix avec des propriétés

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) ?birthYear
#(COUNT(*) AS ?effectif) 
WHERE {
SELECT DISTINCT ?o1 ?birthYear ?target (str(?label) as ?name)
WHERE { 
    {
       {dbr:List_of_peace_activists ?p ?o1. }
    }
    ?o1 a dbo:Person;
    dbp:birthDate | dbo:birthDate ?birthDate;
    dbp:occupation | dbo:occupation ?target.
?target rdfs:label ?label.
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER ( (?birthYear >= 1800   )  && LANG(?label) = 'en') # 
        }
ORDER BY ?birthYear
}
```