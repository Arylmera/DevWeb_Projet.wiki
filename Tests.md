# Test Unitaires

Différents test unitaires sont mis en place afin de tester différentes fonctions.
Angular a une intégration automatique avec Karma et Jasmine afin de rendre le tout facile et simple a mettre en place.
Chaque component de notre application possède sont propre fichier TypeScript de test qui est exécuté par 

`ng test` 

dans la console de commande d'un projet angular

# Test d'intégration

Les test d'intégration sont réalisé de la même manière que les test unitaire, mais ceux-ci ce trouvent principalement dans les components et les services utilisant l'api ou fessant des requêtes externes.

la même commande `ng test` est utilisé pour le lancement des test. Il est donc conseillé de séparer les Test d'intégration et les Tests Unitaires dans 2 dossier afin de pouvoir les exécuter séparément.

# Test end to end

# Code Coverage

![Code Coverage](https://github.com/Arylmera/DevWeb_Projet/blob/master/Documents/CodeCoverage.png)