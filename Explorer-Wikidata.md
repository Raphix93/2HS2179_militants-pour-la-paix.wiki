# Requête Wikidata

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