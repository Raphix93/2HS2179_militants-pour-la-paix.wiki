# Origine des militants pour la paix

Dans cette page nous explorerons les origines et l'impacte de celle-ci sur les militants de la paix.

Le notebook utilisé pour l'analyse des données est disponible ici : [wdt_bivariee_generations_continents_triplestore.ipynb](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/notebooksJupyter/wdt_bivariee_generations_continents_triplestore.ipynb)


## Impact de l'origine sur le genre des militants pacifiques

Maintenant que nous connaissant la répartition globale des militants pacifiques, nous pouvons nous demander si il y a un impact sociologique par le biais du genre.

Notre analyse montre le résultat suivant : 

![Genre par continents](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/notebooksJupyter/visualisation/genre_continent.png)

## Tests Statistiques 

Chi2 : 39.29 , dof : 6

p-value : 6.278130418295044e-07

phi2 = inertie (variance totale) : 0.024788875458792534

Cramer:  0.20894009668426278

En termes d'interprétation des résultats le Chi2 qui permet de déterminer par la somme des écarts aux carrés, les résultats obtenus par rapport aux résultats attendus si les deux variables soit les genres et les continents étaient statistiquement indépendantes. Avec 39.29 nous avons un écart important. Cela est confirmé par la p-value de 6.27 supérieur au seuil de 5% menant à la conclusion qu'il y a bien un lien entre les variables qui n'est pas dû au hasard, elles sont dépendantes, l'on peut rejeter le test d'indépendance. Le test de Cramer avec 0.208 indique une association modéré de nos variables.

Il est également intéressant de regarder la variance des résultats en détail par continuant que j'ai résumé dans le tableau suivant.

Continent | Genre surreprésenté | Commentaire
-- | -- | --
Europe | Femmes (+2.5) | Tendance significative 
North America | Hommes (+2.3) | Tendance significative
South America | Femmes (+1.8) | Tendance non significative
Oceania | Femmes (+1.3) | Tendance légère
Africa | Femmes (+1.4) | Tendance légère
Asia, Eurasia | Aucun | Répartition équilibrée

