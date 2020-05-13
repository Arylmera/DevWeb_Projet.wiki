# Installation

## Déploiement du site web chez FireBase

Le déploiement chez FireBase depuis un projet Angular est automatique, il suffit d'ajouter le module FireBase au projet
* `npm install -g firebase-tools`

Se connecter à son compte FireBase
* `firebase login`

Initialiser le projet
* `firebase init`

et enfin build et deploy le projet
* `ng build`
* `ng deploy`

## Déploiement de l'API et de la base de données
L'API et la base de données sont déployés sur des VPS.

L'API possède son propre repository : [Lien GitHub](https://github.com/louisBrochet/devWebRestAPI)
