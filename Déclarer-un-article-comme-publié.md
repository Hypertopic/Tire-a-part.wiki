Connectez-vous a votre espace personnel.

Vous accédez a la liste de tous vos articles (publiés et non publiés). Vous pouvez choisir d'afficher uniquement les articles non publiés en cliquant sur "Non publiés" dans le champ "Mes articles" situé en haut à gauche de la page.

![Listes des Articles menu déroulant Publiés ou Non Publiés ouvert](https://utt.mybalsamiq.com/projects/tirpart/espace+personnel.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)

Cliquez sur l'article que vous désirez publier pour accédez a la page de notice de l'article, puis cliquez sur Modifier pour ajouter les informations relatives à sa publication.

## Renseigner les informations
Pour les informations sur les champs Auteurs, Titre, Résumé et sur la gestion des pièces jointes, reportez-vous au paragraphe [[Déposer un article pour le partager]] du manuel.

![Notice de l'article à modifier](https://utt.mybalsamiq.com/projects/tirpart/Notice+%C3%A0+publier.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)

### In
Entrez le nom de revue ou autre source dans lequel se trouve l'article. 

Exemple: `France Sciences 55(4), 674-692`

### Éditeur

Entrer le nom du ou des éditeur(s) de la source où a été publié l'article. Exemple: `Gallimard`.
Le contrat signé par chercheur est différent pour chaque éditeur. Par exemple:
* [Springer autorise à avoir une copie](http://www.springer.com/?SGWID=3-102-45-69724-0), à condition qu'elle soit sur site personnel ou institutionnel, que la référence soit complète et qu'on l'accompagne d'un lien vers leur site, 
* [Certaines revues de Springer] (http://www.springeropen.com/authors/license) sont en open-access,
* [l'ACM  permet de définir une page] (http://www.acm.org/publications/acm-author-izer-service) à partir de laquelle le téléchargement de l'article est gratuit.

### Année
Entrer dans ce champs l'année de publication (à quatre chiffres). Exemple `1999`

### URL chez l'éditeur
L'adresse web utilisée pour accéder à la publication sur le site internet de l'éditeur. Exemple: `http://www.editeur.com/publication.htm`

### Catégorie
Vous devez sélectionner les catégories auxquelles appartient l'article. Pour cela, choisissez une catégorie parmi les choix proposés dans la liste déroulante des catégories. Si vous le désirez, vous pouvez ajouter une nouvelle catégorie en cliquant sur le bouton d'ajout, situé à la droite de la liste, et matérialisé par un bouton '+', et répéter la procédure initiale de choix de catégorie.

![Aide à la sélection de catégories](https://utt.mybalsamiq.com/projects/tirpart/Notice+maquette+v3.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)

Sélectionnez la catégorie la plus pertinente parmi les choix proposés, telles, par exemple:
#### Articles
Si l'article a été publié dans une revue :

Articles dans des revues répertoriées dans les bases de données internationales

Articles dans des revues non répertoriées dans les bases de données internationales

Articles dans des revues sans comité de lecture 

#### Brevets
Si le Brevet été déposé :

Brevets

#### Communications
Conférences données à l'invitation du comité d'organisation dans un congrès national ou international

Communications avec actes dans un congrès international

Communications avec actes dans un congrès

Communications orales sans actes dans un congrès

Communications par affiche dans un congrès

#### Ouvrages
Ouvrages scientifiques (ou chapitres de ces ouvrages)

Ouvrages de vulgarisation (ou chapitres de ces ouvrages)

Directions d'ouvrages ou de revues

Autres productions (Si aucun autre choix ne convient)

### Indicateur d'affiliation

Entrer les différents indicateurs d’affiliation pour permettre la recherche d’article. Les indicateurs doivent être séparés par une **virgule suivie d'un espace**. L’auto complétion de la fiche aide à suggérer des indicateurs correspondant à ce que l’utilisateur entre. Chaque fois un indicateur d’affiliation est choisi, il est temporairement affiché en bas du champ. A la fin de choix des indicateurs, la recherche s’est fait prenant en compte tous les indicateurs étant entrés. Exemple `Hetic`, `Hetanche`

![Aide au choix de mots-clés](https://utt.mybalsamiq.com/projects/tirpart/Notice+maquette+v2.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)


### Indexé par
Indiquer les bases de données internationales dans lesquelles est publié l'article sélectionné, telles :
- AERES (Agence d’évaluation de la recherche et de l’enseignement supérieur) [Plus d'informations](http://www.aeres-evaluation.fr/)
- ISI (Institute for Scientific Information) [Plus d'informations](http://ip-science.thomsonreuters.com/)
- ACM (Association for Computing Machinery) [Plus d'informations](http://www.acm.org/)
- DBLP (DataBase and Logic Programming bibliography site) [Plus d'informations](http://www.dblp.org/search/)
- INIST (Institut de l’Information Scientifique et Technique du CNRS) [Plus d'informations](http://www.inist.fr/)

## Référencement dans Google Scholar (Respect du standard Dublin Core)
Le Dublin Core est un schéma de métadonnées respecté entre autre par Google Scholar pour référencer ses articles. Le respect de ce schéma a une influence directe sur la future indexation de votre article au sein de Google Scholar, c'est pourquoi il est primordial d'offrir au service Google Scholar le formatage qu'il demande.

Pour plus d'informations sur la description de Dublin Core, vous pouvez vous rendre sur [cette page wiki](http://fr.wikipedia.org/wiki/Dublin_Core).
### Mise en oeuvre

La mise en œuvre est représentée par la comparaison des données entrées par l'utilisateur contre le code source. Les données sont bien places dans les champs "content" de metaname concerné. La représentation est ci-dessous :

![Capture d'ecran fenetre + code source](http://i.imgur.com/uQ3rN.jpg)