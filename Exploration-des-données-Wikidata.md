# Requête Wikidata

## Exploration des propriétés existantes

Le catalogue des informations présents sur Wikidata est disponible ici : [wdt_persons_properties_20250617.csv](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/sparqlbooks/data/wdt_persons_properties_20250617.csv)

## Extraction des personnes

```
SELECT DISTINCT ?activist ?activistLabel ?birthYear WHERE {
  # Récupérer les militants pacifistes
  ?activist wdt:P106 wd:Q16323111;  # Profession : militant pacifiste
            wdt:P569 ?birthDate.  # Date de naissance

  # Extraire l'année de naissance
  BIND(YEAR(?birthDate) AS ?birthYear)

  # Filtrer les années de naissance (à partir de 1800)
  FILTER(?birthYear >= 1800)

  # Récupérer les labels en anglais
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
ORDER BY ?birthYear

```
## Extraction des nationalités

```

SELECT DISTINCT ?subject_uri ?birthYear ?countryLabel ?nationalityLabel WHERE {
  # Récupérer les militants pacifistes
  ?subject_uri wdt:P106 wd:Q16323111;  # Profession : militant pacifiste 
               wdt:P569 ?birthDate.   # Date de naissance

  # Extraire l'année de naissance
  BIND(YEAR(?birthDate) AS ?birthYear)

  # Filtrer les années de naissance (à partir de 1800)
  FILTER(?birthYear >= 1800)

  # Récupérer le lieu de naissance (pays)
  OPTIONAL {
    ?subject_uri wdt:P19 ?birthPlace.  # Lieu de naissance
    ?birthPlace wdt:P31 wd:Q6256.  
    BIND(?birthPlace AS ?country)
  }

  # Récupérer la nationalité
  OPTIONAL {
    ?subject_uri wdt:P27 ?nationality.  # Nationalité
  }

  # Ajout des labels en anglais
  SERVICE wikibase:label { 
    bd:serviceParam wikibase:language "en". 
  }
}
ORDER BY ?birthYear
```
## Extraction des occupations
```
SELECT DISTINCT ?subject_uri ?property_uri ?object_uri ?label WHERE {
  # Récupérer les militants pacifistes (Q16323111 = militant pacifiste)
  ?subject_uri wdt:P106 wd:Q16323111;  # Profession : militant pacifiste
               wdt:P569 ?birthDate.    # Date de naissance

  # Extraire l'année de naissance
  BIND(YEAR(?birthDate) AS ?birthYear)
  
  # Filtrer les années de naissance (à partir de 1800)
  FILTER(?birthYear >= 1800)

  # Récupérer les professions des militants pacifistes
  ?subject_uri wdt:P106 ?object_uri.  # Occupation
  ?object_uri rdfs:label ?label.
  
  # Filtrer les labels en anglais
  FILTER(LANG(?label) = "en")

  # Définir l'URI de la propriété occupation
  BIND(wdt:P106 AS ?property_uri)
}
ORDER BY ?birthYear
```