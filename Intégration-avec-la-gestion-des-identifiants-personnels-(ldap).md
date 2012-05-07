Chaque utilisateur sur Tiré-à-part possède un compte qui lui permet d'accéder à un espace personnel. Ce compte constituant le seul moyen de différencier les utilisateurs et de pouvoir déterminer la paternité de chaque enregistrement, il est nécessaire de fournir un moyen sûr permettant d'associer ce compte avec les personnes réelles qui se trouvent derrière cette interface. LDAP (Lightweight Directory Access Protocol) permet de répondre à ce besoin car il fournit un moyen d'authentifier une personne à l'aide de l'annuaire auquel il est relié. Il est ainsi possible de

#TODO
* Préciser pourquoi LDAP est nécessaire
* Expliquer le lien entre display name (espace personnel) et identité LDAP
* Expliquer l'authentification avec reverse proxy (schéma) et ses avantages (la brique LDAP peut être substituée facilement)
* Préciser l'intérêt que cela apporte lors de l'utilisation du WS (disponibilité des infos et possiblité de sélection)