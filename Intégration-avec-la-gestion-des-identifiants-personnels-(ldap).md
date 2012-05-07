Cette page décrit la façon dont le protocole LDAP est utilisé et la façon dont il s'intègre au système d'authentification de Tiré-à-part

# Authentification
## Reverse Proxy
* Expliquer l'authentification avec reverse proxy (schéma) et ses avantages (la brique LDAP peut être substituée facilement)

## LDAP
Chaque utilisateur sur Tiré-à-part possède un compte qui lui permet d'accéder à un espace personnel. Ce compte constituant le seul moyen de différencier les utilisateurs et de pouvoir déterminer la paternité de chaque enregistrement, il est nécessaire de fournir un moyen sûr permettant d'associer ce compte avec les personnes réelles qui se trouvent derrière cette interface. LDAP (Lightweight Directory Access Protocol) permet de répondre à ce besoin car il fournit un moyen d'authentifier une personne à l'aide de l'annuaire auquel il est relié. Il est ainsi possible de
* Préciser pourquoi LDAP est nécessaire

# Lien avec l'espace personnel
## Lien entre l'espace personnel et LDAP
* Expliquer le lien entre display name (espace personnel) et identité LDAP

## Lien avec le Web Service
* Préciser l'intérêt que cela apporte lors de l'utilisation du WS (disponibilité des infos et possiblité de sélection)
