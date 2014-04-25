## Enjeux

En ayant cette possibilité d'exportation, on permettra la ré-utilisabilité des travaux de recherche par d'autres outils ou logiciels. Ainsi, on augmentera la capacité des chercheurs à recenser leur travail.

## Utilisation

Depuis la page affichant une notice, il est possible de l'exporter au format ![BibTeX](http://upload.wikimedia.org/wikipedia/en/math/3/e/1/3e17fc2dfa41bf5be2b8a86a4e0bd0f7.png).

![export au format bibtex](https://cloud.githubusercontent.com/assets/2843216/2799603/a7f7ea7a-cc62-11e3-8968-68a45f21d18d.jpeg)

Il est possible d'exporter une sélection d'articles au format BibTeX. Une fois que l'utilisateur a filtré sa recherche grâce aux menus déroulants situés en haut de l'écran, il peut sélectionner tout ou partie des articles affichés. C'est cette sélection d'articles qui sera exportée en cliquant sur le bouton "Exporter la sélection au format BibTeX".

Cet export peut être utilisé dans des gestionnaires de publications BibTeX tels que JabRef (Windows/Mac) ou BibDesk (Mac).

## Exemple de fichier obtenu
```tex
@book{lessismore,
    title = "Less is More",
    author = "C. Andrews and W. Urbanska",
    publisher = "New Society Publishers",
    year = "2009"
}
```

Cet exemple indique :
* qu'il s'agit d'un livre (`@book`),
* que sa référence dans la source est lessismore,
* que son titre est Less is More,
* que ses auteurs sont C. Andrews and W. Urbanska,
* qu'il a été édité chez New Society Publishers en 2009.

## Solutions
Après avoir analysé les publications existantes dans Tire-à-part, trois types d'entrées de format BibTex seront appliquées selon l'existence des données. Les champs seront alimentés de la manière suivante:

### Types d'entrées
* _inproceedings_ : Un article d'une conférence<br/>
Si le champ IN de la publication est renseigné, même si l'éditeur n'existe pas, le type "inproceedings" sera utilisé:<br/>
Author, Title, Booktitle, Year sont les champs requis; Publisher est optionnel.
![exporté comme Inproceedings](https://utt.mybalsamiq.com/projects/tirpart/Bibtex+-+inproceedings.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)
* _book_ : Un livre<br/>
Si l'éditeur de la publication existe, mais  le booktitle(IN) n'existe pas, le type "book" sera utilisé:<br/>
Author, Title, Publisher, Year sont les champs requis; Les autres champs optionnels n'auront pas de valeurs.
![exporté comme book](https://utt.mybalsamiq.com/projects/tirpart/Bibtex+-+book.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)
* _misc_ : Pour les documents qui ne correspondent à aucune des catégories ci-dessus.<br/>
Si il n'existe ni le booktitle(IN), ni le publisher(Editeur), le type "misc" sera utilisé:<br/>
Que les champs author, title et year sont obligatoires
![exporté comme misc](https://utt.mybalsamiq.com/projects/tirpart/Bibtex+-+misc.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)

### Champs
* _abstract_ : Résumé de l'article
* _author_ : Nom(s) puis prénom(s) des auteurs séparés par and. Exemple_ : author = {DO, John and DUPOND, Marc}
* _booktitle_ : Le titre du livre
* _publisher_ : Le nom de la maison d'édition
* _title_ : Le titre du document
* _type_ : Le type
* _year_ : L'année de publication (ou de création s'il n'a pas été publié)