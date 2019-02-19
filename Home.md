Présentation

L'application USACT permet d'alimenter une base de données décrivant les conflits d'usage dans un secteur géographique particulier. Elle a été créée pour gérer les conflits d'usage du bassin d'Arcachon, mais a été prévue pour pouvoir gérer d'autres secteurs géographiques.

# Architecture technique

L'application a été développée en PHP, à partir du framework _prototypephp_ (https://github.com/equinton/prototypephp).
Elle fonctionne avec une base de données PostgreSQL.

Elle peut gérer, avec le même code, différents secteurs géographiques. Pour cela, des adresses web différentes sont créées (une pour chaque secteur), et un simple fichier de paramètres permet de préciser le schéma de la base de données à utiliser. Les données sont stockées dans des schémas différents.

# Sécurité de l'application

Le code de l'application a été analysé avec le logiciel ZAP Proxy le 27 août 2015, qui n'a pas détecté d'anomalie.

[[Organisation de la base de données]]

[[Configuration de l'espace web de production]]

[[Gestion des droits]]

[[Déployer l'application pour un autre secteur géographique]]


