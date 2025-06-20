# Naissance

Dans cette page nous explorerons les naissances et l'impacte de celle-ci sur les militants de la paix.

Le notebook utilisé pour l'analyse des données est disponible ici : [wdt_bivariee_generations_continents_triplestore.ipynb](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/notebooksJupyter/wdt_bivariee_generations_continents_triplestore.ipynb)

Afin d'observer les naissances des militants de la paix, il est intéressant d'en faire une distribution par continent et par génération de 25 ans afin d'en observer les premières tendances.

![naissances par continent](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/notebooksJupyter/visualisation/naissances_continent.png)

Nous pouvons observer dans la population une importante partie des militants pacifistes de ma population sont née entre 1925-1949, il pourrait majoritairement dans les pays occidentaux ayant connue à cette période 2 guerres mondiales. Nous pouvons aussi noter l'apparition de militants pacifistes à partir du début du 20e siècles et une croissance de ces populations en Asie et Afrique, même si l'occident reste majoritaire. Nous pouvons déterminer plus précisément la variation de cette population dans le graphique suivant.

![Analyse bivariée par continent et tout les 25ans](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/notebooksJupyter/visualisation/bivarie_continent_25ans.png)

## Tests statistiques

Statistique | Valeur
-- | --
chi-2 (χ²) | 42.24
Degrés de liberté (dof) | 20
p-value | 0.0025710022423837578
phi-2 (φ²) (inertie totale) | 0.027483872659955874
V de Cramer | 0.10125752073033593

L'on constate grâce à la p-value, qu'il y a bien un lien significatif entre ma distribution et les continents, soit qu'il y a bien une différence statistique significative, les variables sont donc dépendante. Le test de cramer montre cependant une faible ampleur de cette variation, il s'agit donc d'un lien existant, mais modeste. Une interprétation qualitative reste donc très intéressante pour interpréter au cas par cas les variations de ma population entre les continents est tiré quelques conclusions de cette analyse de données.

## Conclusion

Dans ces analyses bivariées, nous pouvons observer l'apparition nette de militants pacifiques en Afrique dans la génération 1950-1974. Vraisemblablement dû à des mouvements panafricanismes dans l'ensemble du continent. Mais également à cette même époque l'apartheid, entre 1948 et 1994 en Afrique du Sud et dans l'actuelle Namibie qui correspond aux naissances de cette génération militante africaine. Plus globalement l'on observe une nette augmentation des militants pacifistes dans la génération 1925-1949 qui a donc connu la guerre ou l'après-guerre mondiale, particulièrement en occident.