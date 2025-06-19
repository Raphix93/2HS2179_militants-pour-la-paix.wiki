# Création de la base de données Allegrograph




# Extraction des données et import dans la base Allegrograph

Ne sont détaillé ici que les requêtes INSERT pour le peuplement de la base de données, pour plus de détail voir les SPARQLBOOK.

## Population

SPARQLBOOK : [wikidata_import_population.sparqlbook](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/sparqlbooks/wikidata_import_population.sparqlbook)

```
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX bd: <http://www.bigdata.com/rdf#>
PREFIX franzOption_defaultDatasetBehavior: <franz:rdf>

INSERT {

        ### Mon GRAPH
        GRAPH <https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/wikidata/graph/imported-data.md>
        {?item  rdfs:label ?itemLabel.
           ?item wdt:P21 ?gender.
           ?item wdt:P569 ?year. 
           ?item rdf:type wd:Q5.}
}
        
        WHERE {

        ## note the service address            
        SERVICE <https://query.wikidata.org/sparql>
            {
            {?item wdt:P106 wd:Q16323111} # militants pacifiques
            
          
            ?item wdt:P31 wd:Q5;  # Any instance of a human.
                wdt:P569 ?birthDate;
                wdt:P21 ?gender.
        BIND(xsd:integer(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2")) AS ?year)
        FILTER(?year > 1800  && ?year < 2000) 

        ## Add this clause in order to fill the variable      
        BIND ( ?itemLabel as ?itemLabel)
        SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }   
        }
        }
```
