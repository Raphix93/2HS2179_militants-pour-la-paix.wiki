# Requête Wikidata

## Extraction des personnes

```
SELECT DISTINCT ?activist ?activistLabel ?birthYear WHERE {
  # Récupérer les militants pacifistes
  ?activist wdt:P106 wd:Q16323111;  # Profession : militant pacifiste (Q129341)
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