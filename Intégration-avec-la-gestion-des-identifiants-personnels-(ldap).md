Cette page décrit la façon dont le protocole LDAP est utilisé et la façon dont il s'intègre au système d'authentification de Tiré-à-part.

# Authentification
## Reverse Proxy
* Expliquer l'authentification avec reverse proxy (schéma) et ses avantages (la brique LDAP peut être substituée facilement)

## LDAP
Chaque utilisateur sur Tiré-à-part possède un compte qui lui permet d'accéder à un espace personnel. Ce compte constituant le seul moyen de différencier les utilisateurs et de pouvoir déterminer la paternité de chaque enregistrement, il est nécessaire de fournir un moyen sûr permettant d'associer ce compte avec les personnes réelles qui se trouvent derrière cette interface. LDAP (Lightweight Directory Access Protocol) permet de répondre à ce besoin car il fournit un moyen d'authentifier une personne à l'aide de l'annuaire auquel il est relié.

# Lien avec l'espace personnel
## Lien entre l'espace personnel et LDAP
Chaque utilisateur possède un nom qu'il choisit lors de son inscription au service. Ainsi, il est possible que certaines différences apparaissent entre le pseudonyme choisi pour Tiré-à-part et le nom réel de l'utilisateur. Grâce à l'authentification via LDAP, cela n'est pas un problème car les deux identités sont désormais liées.

## Lien avec le Web Service
* Préciser l'intérêt que cela apporte lors de l'utilisation du WS (disponibilité des infos et possiblité de sélection)
