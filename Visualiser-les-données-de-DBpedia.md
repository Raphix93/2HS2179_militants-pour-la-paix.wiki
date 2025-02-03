# Analyse des données importées depuis DBpedia

> [!Note]
> Tous le code utilisé pour l'analyse et la visualisation de données a été effectué sur `Visual Studio Code` en installant les librairies `python` avec la console de commande ou `shell` et en utilisant la commande `python -m pip install [nom de la librairie]`. Je n'ai pas utilisé l'environnement `python` proposé par l'EPFL dans le cadre de ce cours afin d'être méthodologiquement indépendant sur le long terme.

## Naissances

L'analyse des données est issue de l'extraction des données de DBpedia avec la requête suivante : 
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT (?o1 AS ?subject_uri) ?birthYear ?label
WHERE {
  dbr:List_of_peace_activists ?p ?o1.
  ?o1 a dbo:Person;
      dbo:birthDate ?birthDate;
      rdfs:label ?langLabel.
  BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
  BIND(STR(?langLabel) AS ?label)
  FILTER (?birthYear >= 1800 && LANG(?langLabel) = 'en')
}
ORDER BY ?birthYear
```
Nous avons un effectif (le 08.12.2024) de 369 personnes à étudier. Une première question intéressante pourrait être l'analyse de la distribution des dates de naissance. Un script `python` sera utilisé pour l'analyse et la visualisation de la distribution. 

Le `Jupyter notebook` est disponible : [dbp_annees_de_naissance.ipynb](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/data_analyse/dbp_annees_de_naissance.ipynb)

La visualisation des données suivante est issue de l'analyse des données de ma base de données sur les militants de la paix entre 1800 et 2000. 

![Distribution des militants pour la paix par années de naissance entre 1800 et 2000](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/data_analyse/pictures/birth_years_plt_20241216.png)

L'on peut constater une nette augmentation de ce militantisme pacifique de la part de personnes nées aux alentours des périodes de conflits en occident notamment la guerre franco-allemande de 1870 et les Guerres mondiales.

***

## Nationalité

L'analyse des occupations qui suit est effectuée à partir des données de la requête suivante :
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) ?birthYear ?country ?nationality
WHERE {
SELECT DISTINCT ?o1 ?birthYear ?country ?nationality
WHERE { 
        dbr:List_of_peace_activists ?p ?o1.
    ?o1 a dbo:Person;
    dbp:birthDate | dbo:birthDate ?birthDate.
OPTIONAL {
?o1 dbo:birthPlace ?birthPlace.
?birthPlace a dbo:Country.
}
BIND(STRAFTER(STR(?birthPlace), 'http://dbpedia.org/resource/') as ?country)
OPTIONAL {
?o1 dbo:nationality|dbp:nationality ?mixedNationality.
}
BIND(IF(
    STRSTARTS(STR(?mixedNationality), 'http://dbpedia.org/resource/'), 
    STRAFTER(STR(?mixedNationality), 'http://dbpedia.org/resource/'), 
    STR(?mixedNationality)
) as ?nationality)
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER ( (?birthYear >= 1800   )) 
        }
ORDER BY ?birthYear
}
```
> [!IMPORTANT]
> Les données sur les nationalités sont partielles. Une phase de curation de données est encore nécessaire.

Le `Jupyter notebook` est disponible : [dbp_countries_births.ipynb](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/data_analyse/dbp_countries_births.ipynb)

La visualisation suivante montre la distribution des principales nationalités chez les militants pacifiques présents dans mon étude.

![Visualisation des nationalités](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/data_analyse/pictures/natio_code_birth_year_20241209.png)

La visualisation suivante montre la variation de la présence de militant pour la paix à travers le temps.

![Visualisation des nationalités](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/data_analyse/pictures/natio_code_birth_period_20241216.png)

Les précédentes visualisations tendent à montrer une hausse du militantisme pacifique chez des sujets ayant connu des périodes de conflit, par exemple : guerre mondiale, guerre de Sécession aux États-Unis, guerre franco-allemande de 1870. Cependant, il s'agit juste d'une hypothèse à développer. L'état préliminaire de cette étude ne permet pas d'établir de conclusion.

***

## Occupation

L'analyse des occupations qui suit est effectuée à partir des données de la requête suivante : 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (dbo:occupation as ?property_uri) (?target AS ?object_uri)  (?name as ?label)
#(COUNT(*) AS ?effectif) 
WHERE {
SELECT DISTINCT ?o1 ?target (str(?label) as ?name)
WHERE { 
    dbr:List_of_peace_activists ?p ?o1.
    ?o1 a dbo:Person;
    dbp:birthDate | dbo:birthDate ?birthDate;
    dbp:occupation | dbo:occupation ?target.
?target rdfs:label ?label.
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER ( (?birthYear >= 1800   )  && LANG(?label) = 'en') 
        }
ORDER BY ?birthYear
}
```
> [!IMPORTANT]
> Les données sur les occupations sont partielles. Une phase de curation de données est encore nécessaire.

Le `Jupyter notebook` est disponible : [dbp_occupation.ipynb](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/data_analyse/dbp_occupation.ipynb)

Le graphique suivant montre les activités des militants pour la paix.

![Visualisation des occupations](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/data_analyse/pictures/occupation.png)

Une visualisation alternative en nuage de mots plus digeste visuellement est également possible en `python` grâce à la librairie `wordcloud`: 

![wordcloud](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/data_analyse/pictures/wordcloud_occupation_20250202.png)

L'on peut observer évidemment des activités de militantisme qui ressort clairement, mais également des occupations professionnelles proches de l'expression des idées telles que journaliste, auteur, philosophe ou encore politicien, soit des activités liées aux sciences humaines ou politiques.

