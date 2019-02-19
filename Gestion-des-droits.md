# Gestion des droits

Les droits sont définis secteur par secteur. Un secteur correspond, dans le logiciel, à une application (menu Administration > Acl - droits).

## Liste des droits

USACT s'appuie sur les droits suivants :

| Droit | Description |
| ------ | ------ |
| admin | Gestion des habilitations et définition des droits |
| consult | Consultation des informations, sans possibilité de les modifier |
| gestion | Saisie - modification des informations, hors tables de paramètres ou de référence |
| param | Modification des tables de paramètres ou de référence |

Ces droits doivent être définis impérativement pour tous les secteurs, en respectant les libellés et la casse : ce sont eux qui sont utilisés pour attribuer les droits d'accès aux modules de l'application.

## Groupes de logins

Les logins de connexion sont affectés à des groupes. Ce sont aux groupes que sont affectés les droits d'accès. Les groupes sont définis de manière unique, quels que soient les secteurs : hormis pour le login d'administration, ils doivent être préfixés du code du secteur, par exemple *arc* pour le bassin d'Arcachon.

Les groupes sont organisés selon l'arborescence suivante :

* admin
*  arcConsult
* arcGestion
* arcParam

Ainsi, un administrateur n'a pas, par défaut, accès aux données de l'application. Un login présent dans le groupe gestion dispose des droits de modification et de consultation, mais pas de modification des paramètres.

## Que faire après avoir rajouté un nouveau secteur ?

Il faut :
* définir les groupes correspondant au secteur
* définir le nom de l'application (le nom du secteur)
* créer les 4 droits pour l'application concernée et indiquer quels groupes disposent du droit.