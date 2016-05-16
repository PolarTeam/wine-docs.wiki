# Prototype 
Définition des objectifs (à minima) du prototype

### API Server
* API Nodejs, persistance avec Mongodb
* 3 types d'objets : wine, cellar, event
* API Rest classique
* Pas d'auth

### Webapp
Webapp simplifiée afin d'afficher le contenu d'une cave a vin (cellar)
Développement en utilisant un boilerplate React/Redux/Webpack
* Page Cellar : affiche la liste des vins présents dans la cave
* Page Wines : affiche la liste des references des vins (présents ou pas dans la cave)
* Page Events : Historique des évènements d'I/O de vin dans la cave
* Pas d'action prévu sur les objets ?

### Vision
Application python utilisant opencv, picamera & Tensorflow
* Mode caméra, permettant la capture 
