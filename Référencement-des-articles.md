La page 18,19,20,21 pourrait peut-être vous intéresser...
http://memsic.ccsd.cnrs.fr/docs/00/52/39/25/PDF/GIUSTI.pdf

## Enjeux
Actuellement, pour accéder aux publications, un établissement doit payer un éditeur afin d'avoir accès à son contenu. De même pour que ses chercheurs puissent publier leurs documents, ils devront payer à nouveau. Les prix étant élevés, cela peut se révéler compliqué, surtout pour les petites structures qui ont des fonds limités et qui voient une grande partie de leur budget passer dans l'achat de droits, malgré les efforts des éditeurs. On trouve donc de l'intérêt dans les archives ouvertes. Celles-ci sont gratuites, ouvertes à tous et il est possible d'y déposer ses documents.

De plus, publier dans les archives ouvertes est un bon moyen pour l'université d’accroître la visibilité de ses scientifiques afin de pouvoir favoriser les partenariats entre chercheurs et entreprises et attirer de nombreux financements, qu'ils soient publics ou privés.

L'enjeu de cette fonctionnalité est donc important : elle permettra à notre logiciel de se comporter comme un réservoir d'informations où des outils de veille ou de recherche scientifique tels que Expernova ou d'autres, pourront puiser leurs informations (publications, profils des chercheurs...) à partir de notre base de données. De cette manière, elle contribuera aussi à faire connaître de manière efficace le travail des chercheurs.

## Besoins pour l'application "Tiré-à-part"
La solution "tiré-à-part" étant déjà une archive ouverte des publications des chercheurs de l'UTT, nous aurions besoin d'être référencé dans :

1. des archives ouvertes
2. des annuaires d'archives ouvertes

### HAL : l'archive ouverte du CNRS
L'archive ouverte pluridisciplinaire HAL, est destinée au dépôt et à la diffusion d'articles scientifiques de niveau recherche, publiés ou non, et de thèses, émanant des établissements d'enseignement et de recherche français ou étrangers, des laboratoires publics ou privés.

HAL utilise le protocole OAI-PMH, qui présente de nombreux avantages. En effet, il permet de collecter des métadonnées contenues dans des entrepôts sur tout l’espace Internet et surtout de centraliser les métadonnées référençant diverses ressources en les laissant à leur emplacement initial. De plus, il ne nécessite pas de modifications profondes de la structure des données ni de celle de la base de données.

Un dépôt dans Hal est composé de plusieurs éléments distincts :

1. Le texte intégral, avec parfois des documents annexes (présentation powerpoint...)
2. Les métadonnées :
 * Scientifiques, qui décrivent le contenu du texte intégral (titre, auteurs, résumé, discipline, mots clé, classification PACS ou autre ; on peut considérer que le commentaire optionnel est aussi une métadonnée de ce type)
 * Relatives à la publication du document, s’il est publié (nom du journal, DOI, type de publication, etc..)
 * Administatives (établissements, contrats, etc..)

#### Dépôt dans HAL(Pour les articles publiés)
##### Documents
Vous devez déposer des fichiers contenant le texte intégral de l'article. Le dépôt de fichiers source (Tex/Latex, rtf, etc) est encouragé, mais le simple dépôt d’un fichier de visualisation (pdf, html...) est possible.
###### Document récents
* Donne lieu aux alertes automatiques et, pour les disciplines contenues dans ArXiv, à un transfert automatique vers cette base (sauf si le déposant demande explicitement le contraire).
* La mise en ligne du texte intégral peut être retardée avec un délai réglable. En cas de nécessité, ce texte intégral peut être rendu invisible en consultation.

###### Documents anciens
* Une date de rédaction (date de référence) doit être fournie.
* Tous les auteurs doivent être mentionnés, au moins l’un d’entre eux avec une affiliation (laboratoire).
* Ne donne lieu ni aux alertes automatiques ni à transfert vers ArXiv.

##### Notices (références) de publication
Il est nécessaire de connaître les références de publication du document. Tous les auteurs doivent être mentionnés, mais la donnée de l’affiliation (laboratoire) n’est obligatoire que pour l’un d’entre eux au moins.

![Notice view](https://utt.mybalsamiq.com/projects/tirpart/Page+-+View+a+Notice.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)

Les types de références bibliographiques sont ceux que distingue le CNRS dans les rapports de recherche et le ministère pour les rapports quadriennaux des laboratoires :
* publications dans les revues à comité de lecture
* conférences invitées dans les congrès
* proceedings à comité de lecture
* publication dans les revues sans comité
* communication à des congrès, symposium
* séminaire, workshop
* chapitre dans les ouvrages
* livres et ouvrages
* brevets
* thèses, HDR
* autres


### Google Scholar
Google Scholar fonctionne suivant le schéma de métadonnées Dublin Core. Le respect de ce schéma a une influence directe sur la future indexation de votre article au sein de Google Scholar, c'est pourquoi il est primordial d'offrir au service Google Scholar le formatage qu'il demande.

Pour plus d'informations sur la description de Dublin Core, vous pouvez vous rendre sur [cette page wiki](http://fr.wikipedia.org/wiki/Dublin_Core).

#### Mise en oeuvre
La mise en œuvre est représentée par la comparaison des données entrées par l'utilisateur contre le code source. Les données sont bien places dans les champs "content" de metaname concerné. La représentation est ci-dessous :

![Capture d'ecran fenetre](http://i.imgur.com/Vhmua.jpg)
![Capture de code source](http://i.imgur.com/6Ppqa.jpg)






### OpenDoar
_"The OpenDOAR service provides a quality-assured listing of open access repositories around the world. OpenDOAR staff harvest and assign metadata to allow categorization and analysis to assist the wider use and exploitation of repositories. Each of the repositories has been visited by OpenDOAR staff to ensure a high degree of quality and consistency in the information provided: OpenDOAR is maintained by SHERPA Services, based at the Centre for Research Communications at the University of Nottingham."_

Référencé par Couperin (Consortium Universitaires des publications numériques), le répertoire OpenDoar met à jour une liste d'archives ouvertes en France et dans le monde.

SCREENSHOT_1

OpenDoar propose aussi une fonctionnalité permettant d'ajouter son archive dans ce répertoire.

SCREENSHOT_2

### DRIVER

Considéré comme la plus grande initiative de ce genre , DRIVER est un effort  dont la vision et l'objectif principal est de créer un ensemble cohérent, robuste et flexible, paneuropéen d'infrastructures des dépôts numériques.Le projet Driver, Digital Repository Infrastructure Vision for European Research , a réunit sept universités, la fondation Surf (Pays-Bas), le Consiglio nazionale delle ricerche (Italie) et le CNRS (France) pour construire une infrastructure d’entrepôts ouverts d’articles et résultats de la recherche, ainsi que pour proposer une interface de consultation de ce réseau, offrant des services et des fonctionnalités  sophistiqués pour les chercheurs, les administrateurs et le public en général.

Driver offre la possibilité d'ajouter un entrepôt.

<center>![Driver screenshot](https://utt.mybalsamiq.com/projects/tirpart/archive+ouvert.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)</center>

Après un teste de conformité et la validation de l'inscription par l'administrateur, Tiré-a-part pourra être ajouté en tant qu'entrepôt dans driver.Driver utilise également le protocole OAI-PMH.