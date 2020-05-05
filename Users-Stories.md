# 1. Points d'intérêts - Page Web Dynanimque
Page web contenant les informations d'un point d'intérêt
# 2. Points d'intérêts - Liste de Points d'intérêt
Afficher une liste des points d'intérêts pour que les utilisateurs puissent choisir les points qu'ils veulent voir
# 3. Carte - Affichage d'une map
En tant qu'utilisateur
Je veux voir une map
afin de savoir où je vais

Description 
-----------
Pouvoir afficher une carte centrée sur l'utilisateur.
On doit pouvoir afficher tout les points disponibles avec une brève description ainsi qu'un bouton qui lance un itinéraire vers celui-ci.
La carte doit pouvoir être utilisée seul en sélectionnant simplement les points 1 par 1 ou avec une présélection de points afin de permettre de faire une route.

Interactions
-----------
en cas de click sur un point, un popup apparait.
ce popup comprends une brève description du point par l'appel GET
http://localhost:3000/api/Points?idPoint='idDuPoint' :
- Nom latin
- Nom Français si existant 
- Description
- Bouton Info -> ouvre la page info du point
- Bouton Route -> lance le trajet de la localisation vers le point

Besoin
--------
- Map dynamique
- Géolocalisation
- affichage de points
- gestion de trajet

Prérequis
--------
- Points dans la base de donnée
- Trajets dans la base de donnée
- Page de sélection des points pour trajet
# 4.
# 5.
# 6.
# 7.
# 8.
# 9.
# 10.
# 11.
# 12.
# 13.
# 14.
# 15.
# 16.
# 17.
# 18.