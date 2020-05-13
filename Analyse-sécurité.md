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
### Serveur Web 
Le code font-end est hébergé sur Firebase (Services Google). Il ne devrait pas avoir de problème de sécurité mais nous n'avons aucun contrôle dessus.
### Serveur API et base de données
Les deux services back-end sont hébergés sur des vps du cours d'Admin. Les vulnérabilités (ports, accès, etc.) sont donc nombreuses étant donné que nous apprenons la sécurité.
### SGBD 
Pour le SGBD nous utilisons MySQL. À ce stade du projet la sécurité du SGBD est plus que minimale. Utilisation du user root, mot de passe faible. Nous n'avons pas encore vu comment sécuriser les communications.
## Données
### Code front-end
Les principales vulnérabilités sont la gestion de la sécurité des comptes et les attaques par injection de code.
### Code API
La sécurité des interactions avec l'API n'est pas gérée (gestion des accès à l'API). Cela rend d'autant plus les informations de la base de données vulnérables.
### Base de données
Les données sont des informations publiques, il n'y a pas forcément de sécurité à avoir pour protéger l'accès aux informations. Néanmoins, les interactions de modification des données et de leur structure ne sont pas sécurisées à cause du manque de sécurité sur les services qui l'appellent. 
# Risques associés
## Infrastructures
Étant donné les vulnérabilités de sécurité d'accès aux serveurs vps, on risque un piratage des serveurs et/ou des services hébergés. Cela entraîne une menace de la disponibilité des serveurs répercutant directement la qualité de service de notre site Web et de ses fonctionnalités.
Pour le serveur Web, on pourrait avoir des problèmes inattendues.
## Données
Les vulnérabilités de programmation dans les différents services menacent l'intégrité des données et de la structure de la base de données.
# Classement des menaces
1. Sécurité de l'API.
2. Sécurité des vps.
3. Sécurité de la base de données.
4. Sécurité des programmes.
5. Hébergement du serveur Web.
# Contre-mesures
## Communications sécurisées
Les Certificats SSL sont déjà "installés" sur le serveur de l'API ainsi que sur les serveurs Web.
## Cross-Origin Resource Sharing (CORS)
Le partage des ressources entre origines multiples consiste à ajouter des en-têtes aux requêtes HTTP afin de permettre à un utilisateur d'accéder à des ressources d'un serveur par un autre serveur. Ou encore d'injecter du code HTML dans un site Web et avoir un impact autant sur la page Web, que sur sa base de données ou l'hébergeur.

L'API CORS est implémenté dans tout moteur de recherche majeur et possède notamment deux en-têtes principales :
1. `Access-Control-Allow-Origin` : celui-ci permet d’indiquer au navigateur les domaines autorisés à recevoir une réponse du serveur.
2. `Access-Control-Allow-Credentials` : cet en-tête indique si les cookies doivent être transmis ou non dans la réponse.

## Sécurité de la base de données
Mettre en place une meilleure gestion des users -> ne plus utiliser le root, créer des users avec plus ou moins de privilèges.

# Mise en oeuvre des contres-mesures

## Cross-Origin Resource Sharing (CORS)
Mise en place du CORS automatique au même titre que les autres sécurisées web par le hosting Firebase. 

# Documentations des risques

## Cross-Origin Resource Sharing (CORS)

* [CORS](https://developer.mozilla.org/fr/docs/Web/HTTP/CORS)
* [Standart CORS](https://fetch.spec.whatwg.org/#http-cors-protocol)
* [Sécurisation des communications HTML5](https://www.intrinsec.com/html-5-cross-origin-resource-sharing-securiser-communications-interdomaines/)

# Maintenance
