## Enjeux

En ayant cette possibilité d'exportation, on permettra la ré-utilisabilité des travaux de recherche par d'autres outils ou logiciels. Ainsi, on augmentera la capacité des chercheurs à recenser leur travail.

## Utilisation

Depuis la page affichant une notice, il est possible de l'exporter au format ![BibTeX](http://upload.wikimedia.org/wikipedia/en/math/3/e/1/3e17fc2dfa41bf5be2b8a86a4e0bd0f7.png).

Ce format est compatible avec plusieurs éditeurs de notices tels que EndNote.
Afin de préserver la mise en forme, vous devez respecter les standards énoncés ci-dessous.

## Exemple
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

## Champs
* _address_ : L'adresse de l'éditeur
* _abstract_ : Résumé de l'article
* _annote_ : Une annotation
* _author_ : Nom(s) puis prénom(s) des auteurs séparés par and. Exemple_ : author = {DO, John and DUPOND, Marc}
* _booktitle_ : Le titre du livre
* _chapter_ : Le numéro de chapitre
* _crossref_ : La clé d'une référence croisée
* _edition_ : L'édition du livre
* _editor_ : Le nom de l'éditeur
* _eprint_ : La spécification d'un publication électronique.
* _howpublished_ : Comment il a été publié, si ce n'est pas avec une méthode standard
* _institution_ : L'institution qui été impliqué dans la publication (pas forcément l'éditeur)
* _journal_ : Le journal ou le magazine dans lequel le travail a été publié
* _key_ : Un champ caché utilisé pour spécifier ou remplacer l'ordre alphabétique des entrées (quand "author et "editor" ne sont pas présents).
* _month_ : Le mois de la création ou de la publication
* _note_ : Informations diverses.
* _number_ : Le numéro du journal ou du magazine.
* _organization_ : Le sponsor d'une conférence
* _pages_ : Les numéros de pages, séparés par des virgules ou sous forme d'intervals.
* _publisher_ : Le nom de la maison d'édition
* _school_ : L'école dans laquelle la thèse a été écrite
* _series_ : La série de livres dans laquelle la livre a été publié
* _title_ : Le titre du document
* _type_ : Le type
* _url_ : L'adresse URL
* _volume_ : Le volume, dans le cas où il y a plusieurs volumes
* _year_ : L'année de publication (ou de création s'il n'a pas été publié)


## Types d'entrées
* _article_ : Un article, provenant d'un journal ou d'un magazine
* _book_ : Un livre
* _booklet_ : Un document imprimé, mais sans maison d'édition ou d'institution sponsor.
* _conference_ : Identique à inproceedings ; inclus pour la compatibilité avec Scribe.
* _inbook_ : Une partie d'un livre, souvent sans nom. Peut être un chapitre et/ou un ensemble de pages.
* _incollection_ : Une partie d'un livre qui possède son propre titre
* _inproceedings_ : Un article d'une conférence
* _manual_ : Documentation technique.
* _mastersthesis_ : Une thèse de master.
* _misc_ : Pour les documents qui ne correspondent à aucune des catégories ci-dessus.
* _phdthesis_ : Une thèse de doctorat.
* _proceedings_ : Les débats d'une conférence.
* _techreport_ : Un rapport technique, publié par une école ou un autre institution, numéroté par série.
* _unpublished_ : Un document qui possède un auteur et un titre, mais qui n'a pas été formellement publié.