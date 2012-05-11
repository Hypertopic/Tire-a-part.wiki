Cette page décrit la façon dont le protocole LDAP est utilisé et la façon dont il s'intègre au système d'authentification de Tiré-à-part.

# Modélisation de l'authentification et Reverse Proxy
Tiré-à-part utilise un système d'authentification via "Reverse Proxy". Contrairement à une authentification traditionnelle via serveur mandataire, l'utilisation du reverse proxy permet de placer un intermédiaire entre le début du processus d'identification et l'identification de l'utilisateur.

Le schéma suivant décrit la séquence caractérisant l'authentification dans notre système. Il est intéressant de noter que la "brique" LDAP peut être substituée à un autre système d'authentification. C'est là l'intérêt du reverse proxy.

<img src='https://github.com/benel/Tire-a-part/wiki/images/gestion-idendification-personel.jpg' alt='schema' height=400 />

# Pourquoi LDAP ?
Chaque utilisateur sur Tiré-à-part possède un compte qui lui permet d'accéder à un espace personnel. Ce compte constituant le seul moyen de différencier les utilisateurs et de pouvoir déterminer la paternité de chaque enregistrement, il est nécessaire de fournir un moyen sûr permettant d'associer ce compte avec les personnes réelles qui se trouvent derrière cette interface. LDAP (Lightweight Directory Access Protocol) permet de répondre à ce besoin car il fournit un moyen d'authentifier une personne à l'aide de l'annuaire auquel il est relié.

# Lien entre l'espace personnel et LDAP
Chaque utilisateur possède un nom qu'il choisit lors de son inscription au service. Ainsi, il est possible que certaines différences apparaissent entre le pseudonyme choisi pour Tiré-à-part et le nom réel de l'utilisateur. Grâce à l'authentification via LDAP, cela n'est pas un problème car les deux identités sont désormais liées.
![Espace personnel.](https://utt.mybalsamiq.com/projects/tirpart/espace+personnel.png?key=a07716511d1750119ecb2465bfb782b7d06c28ab)

# Lien avec le Web Service
L'avantage de ce type d'authentification réside également dans le fait que les informations disponible dans l'annuaire via LDAP seront également accessible lors de l'utilisation du Web Service. Il sera ainsi possible de connaître l'auteur d'un article, que l'on souhaite obtenir son pseudonyme dans le système Tiré-à-part ou bien accéder à son identité véritable.

***

# TODO LIST de cette page
* Revoir la terminologie employée pour décrire le web service