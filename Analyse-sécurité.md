# Biens à protéger
## Infrastructures
* Serveur Web (Firebase)
* Serveur API et BDD (VPS)
* SGBD (MySQL)
## Données
* Code Front-End (Angular)
* Code API (Node.js)
* Base de données
# Vulnérabilités
## Infrastructures
### Serveur web 
Le code font-end est hébergé sur Firebase (Services Google). Il ne devrait pas avoir de problème de sécurité.
### Serveur API et base de données
Les deux services back-end sont hébergés sur des vps du cours d'Admin. Les vulnérabilités (ports, accès, etc.) sont donc nombreuses étant donné que nous apprenons la sécurité.
### SGBD 
Pour le SGBD nous utilisons MySQL. À ce stade du projet la sécurité du SGBD est plus que minimale. Utilisation du user root, mot de passe faible. Nous n'avons pas encore vu comment sécuriser les communications.
## Données
### Code front-end
Les principales vulnérabilités sont la gestion de la sécurité des comptes et les attaques par injection de code.
### Code API
La sécurité des interactions avec l'api n'est pas géré (gestions des accès à l'API). Cela rend d'autant plus vulnérable les données de la base de données.
### Base de données
Les données sont des informations publiques, il n'y a pas forcément de sécurité à avoir pour protéger ces informations. Néanmoins, les intéractions de modification de la structure et des données ne sont pas sécurisées à cause du manque de sécurité sur les services qui l'appellent. 
# Risques associés
# In

## Corss-origin Resource Sharing (CORS)
Le partage des ressources entre origines multiples consiste a ajouter des en-têtes aux requêtes HTTP afin de permettre à un utilisateur d'accéder à des ressources d'un serveur par un autre serveur. Ou encore d'injecter du code HTML dans un site web et avoir un impact autant sur la page web, que sur ca base de donnée ou l'hébergeur.

# Classement des menaces

# Contre-Mesures

## Corss-origin Resource Sharing (CORS)
L'API CORS est implémenté dans tout majeur moteur de recherche et possède notamment 2 en-tête principale :
1. `Access-Control-Allow-Origin` : celui-ci permet d’indiquer au navigateur les domaines autorisés à recevoir une réponse du serveur.
2. `Access-Control-Allow-Credentials` : cet en-tête indique si les cookies doivent être transmis ou non dans la réponse.

# Mise en oeuvres des Contres-Mesures

## Corss-origin Resource Sharing (CORS)


# Documentations des risques

## Corss-origin Resource Sharing (CORS)

* [CORS](https://developer.mozilla.org/fr/docs/Web/HTTP/CORS)
* [Standart CORS](https://fetch.spec.whatwg.org/#http-cors-protocol)
* [Sécurisation des communications HTML5](https://www.intrinsec.com/html-5-cross-origin-resource-sharing-securiser-communications-interdomaines/)

# Maintenance
