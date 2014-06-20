## Enjeux
Le tableau de bord permet non seulement aux chefs d'équipes de connaître le travail des chercheurs à un moment donné, en comparant la production avec les périodes précédents, il leur permet également d'analyser le développement de leur équipe et trouver des problèmes potentiels (exemple: peu de saisies). Le fait que les données de ce tableau soient au format csv permet de retraiter les données de différentes façon (directement dans Excel, le repasser en xml ou json etc.)

Le tableau de bord permettra notamment d'aider les chefs d'équipes à remplir le rapport d'activité annuel de leur équipe.

## Exporter le rapport d'activité d'une équipe / d'un auteur sur une période donnée
Chaque utilisateur peut exporter le rapport d'activité d'une équipe ou d'un auteur. Pour cela il lui suffit de : 

1 . Choisir l'équipe/l'auteur, 

2 . Choisir la date à partir de laquelle il souhaite que le rapport commence. (RQ: Le rapport couvre une période allant de cette date à la date de l'exportation)

![choix auteur et date](https://utt.mybalsamiq.com/mockups/1984922.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)

3 . Cliquer sur le bouton "Compter" situé au bas de la page dans le menu 

![Bouton d'export](https://utt.mybalsamiq.com/mockups/234397.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)

Il obtiendra alors un fichier au format **.csv** intitulé *Export_Tire-a-part_XXXX_since_YYYY-.csv* où XXXX est égal au nom de l'équipe/auteur et YYYY à l'année à partir de laquelle le rapport est établi.

RQ: Le .csv à l'avantage d'être traitable par différents logiciels ou langages de développement.

Dans ce fichier .csv on retrouve les années en ordonnées et le type de publication en abscisse.

![Bouton d'export](https://utt.mybalsamiq.com/mockups/1787323.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)

## Modéliser les données exportées sous forme de graphique

L'utilisateur pourra modéliser les données exportées sous forme de graphique avec différents outils. La méthode la plus simple est d'utiliser l'outil "graphiques" d'Excel. Pour cela il lui suffira de faire une simple manipulation comme le montre la copie d'écran ci dessous

![Bouton d'export](https://utt.mybalsamiq.com/mockups/1832690.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)
