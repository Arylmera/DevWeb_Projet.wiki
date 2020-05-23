# Architecture de la solution
![architecture solution](https://github.com/Arylmera/DevWeb_Projet/blob/master/Documents/Architecture.png)
# Architecture de la base de données
![architecture bdd](https://github.com/Arylmera/DevWeb_Projet/blob/master/devWebRestAPI/db/diagramme%20base%20de%20donn%C3%A9es.png)
# Fonctionnement
## Base de données
Un utilisateur à été créé dans la base de données. Il possède tous les droits uniquement sur cette base de données.

Script SQL pour créer l'utilisateur : 
create user api identified by 'monMotDePasse';
grant all privileges on devWeb_Project_Bdd to api;
## API
Vous pouvez retrouver la documentation de l'API ici : [SwaggerHub](https://app.swaggerhub.com/apis-docs/louisBrochet5/devWebRestApi/1.0.0)
