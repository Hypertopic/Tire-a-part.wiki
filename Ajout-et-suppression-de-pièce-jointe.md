## Enjeux
L'ajout et suppression de pièce jointe permet aux chercheurs de manipuler (ajouter et supprimer) leurs pièces jointe dans leur article.

## Utilisation

![](https://utt.mybalsamiq.com/mockups/1787411.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)
Lorsque l'on clique sur le bouton (+), cela ouvre la fenêtre de sélection d'un fichier.


![](https://utt.mybalsamiq.com/mockups/1799578.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)
Dans cette fenêtre, on sélectionne la pièce jointe à ajouter puis on clique sur le bouton "Choisir".


![](https://utt.mybalsamiq.com/mockups/1787420.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)
Pour que la pièce jointe soit sauvegardée, il faut cliquer sur le bouton "Déposer".
Si l'on s'est tromper de pièce jointe et que l'on souhaite la changer, il faut cliquer sur le bouton (-).


![](https://utt.mybalsamiq.com/mockups/1787421.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)
Sur cette maquette on peut voir la nouvelle pièce jointe qui vient d'être ajoutée.

## Test de recette
https://github.com/benel/Tire-a-part/pull/147/files

## Notes d'utilisation (en local uniquement)
Après avoir répliqué la BDD en local à l'aide de CouchDB et l'avoir nommé tire-a-part : 
 - Aller sur http://127.0.0.1:5984/_utils/document.html?tire-a-part/_design/_replicator
 - Supprimer le fichier ("Delete Document...").
Sans cette manipulation, la suppression d'un tiré-a-part n'est pas possible (erreur 403).