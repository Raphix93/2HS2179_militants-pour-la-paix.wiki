# Origine des militants pour la paix

Dans cette page nous explorerons les origines et l'impacte de celle-ci sur les militants de la paix.

Le notebook utilisé pour l'analyse des données est disponible ici : [wdt_bivariee_generations_continents_triplestore.ipynb](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/notebooksJupyter/wdt_bivariee_generations_continents_triplestore.ipynb)

## Top 10 des origines des militants pacifistes

Afin de mieux connaitre la répartition des militants pacifistes à travers le monde, j'ai compté leur pays et effectué une distribution générale de celle-ci entre 1800 et 2000. Pour plus de lisibilité, la distribution suivante est un top 10. 

![distribution de la population top 10 par pays](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/notebooksJupyter/visualisation/distribution_pays.png)

Cette distribution du top 10 des pays les plus représentés dans ma population contient environ 50% de mon effectif total, elle est donc relativement représentante d'une tendance générale. L'on peut constater que le militantisme pacifique sous toutes ses formes touche dans mes données majoritairement une population occidentale, avec une surreprésentation des États-Unis. Cela peut s'expliquer par un biais des données provenant de Wikidata, mais également une implication des États-Unis dans beaucoup de conflits à travers le monde, des mouvements militants intérieurs très fort notamment pour la cause afro-américaine et son rôle précurseur en tant que première puissance mondiale dans l'émergence de mouvement contestataire et militant.

## Impact de l'origine sur le genre des militants pacifiques

Maintenant que nous connaissant la répartition globale des militants pacifiques dans le monde, nous pouvons nous demander s’il y a un impact sociologique par le biais du genre entre ces origines.

Notre analyse montre le résultat suivant : 

![Genre par continents](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/notebooksJupyter/visualisation/genre_continent.png)

## Tests statistiques 

Statistique | Valeur
-- | --
chi-2 (χ²) | 39.29
Degrés de liberté (dof) | 6
p-value | 6.278130418295044e-07
phi-2 (φ²) (inertie totale) | 0.024788875458792534
V de Cramer | 0.20894009668426278

En termes d'interprétation des résultats, le Chi2 qui permet de déterminer par la somme des écarts aux carrés, les résultats obtenus par rapport aux résultats attendus si les deux variables, soit les genres et les continents étaient statistiquement indépendantes. Avec 39.29 nous avons un écart important. Cela est confirmé par la p-value de 6.27 supérieur au seuil de 5% menant à la conclusion qu'il y a bien un lien entre les variables qui n'est pas dû au hasard, elles sont dépendantes, l'on peut rejeter le test d'indépendance. Le test de Cramer avec 0.208 indique une association modérée de nos variables.

Il est également intéressant de regarder la variance des résultats en détail par continuant que j'ai résumé dans le tableau suivant.

Continent | Genre surreprésenté | Commentaire
-- | -- | --
Europe | Femmes (+2.5) | Tendance significative 
North America | Hommes (+2.3) | Tendance significative
South America | Femmes (+1.8) | Tendance non significative
Oceania | Femmes (+1.3) | Tendance légère
Africa | Femmes (+1.4) | Tendance légère
Asia, Eurasia | Aucun | Répartition équilibrée

## Conclusion

Pour répondre à notre question de recherche "Quelles sont les origines des militants pour la paix ?", nous pouvons constater dans les données recueillies, des origines très occidentale, principalement nord-américaine avec comme pays principal les États-Unis. L'analyse de l'impact de cette Origine sur la population de militants pour le pays montre notamment sociologiquement un biais dans la distribution des genres. Avec une surreprésentation des hommes en Amérique du Nord et une surreprésentation des femmes en Europe. Cela peut s'expliquer par des biais culturels, mais également par les causes militantes propres dans ces pays, par exemple le féminisme en Europe post "mai 68" ou encore le mouvement anti-ségrégation "Mouvement américain des droits civiques" aux États-Unis constituée majoritairement d'hommes dans le contexte politique de l'époque. Cela montre un impact de l'origine comme caractéristique et fondement de la lutte militante dans cette population par rapport à son environnement.

