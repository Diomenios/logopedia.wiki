# Organisation du projet :

## Trello

Site permettant d'organiser des projets à l'aide de cartes et de tableaux. Le fonctionnement est équivalent à celui d'un tableau de liège sur lequel on collerait des post-it.  

Nous utilisons Trello : 

* Lors de nos réunions : nous crééons ensemble les cartes, représentant chacune une partie du travail à faire, dans le tableau **organisation générale**.  Sur ces cartes, nous écrivons les points essentiels du travail.  Ensuite, nous nous répartissons les cartes.  Nous classons aussi les cartes dans différentes listes, permettant de savoir à quel niveau de développement se situe la carte.  A la fin de la réunion, nous archivons les cartes ayant été réalisées.

* En dehors des réunions : les cartes se trouvant sur Trello servent de références.  Dans le tableau **Ressources** nous mettons les liens vers les sites utiles, des tutoriels, ...

## Discord

Application permettant de s'échanger des messages et de passer des appels.  

Nous avons utilisés Discord pour organiser des réunions, nous échanger des informations utiles et pour nous entre-aider.

# Ecriture des rapports

## Overleaf

Site permettant d'écrire des rapports en Latex à plusieurs.  Latex permet d'avoir accès à un grand nombre de fonctionnalités différentes, pour écrire des rapports, grâce à de nombreux plugins.

Nous l'utilisons pour faire plusieurs choses :  

* Ecrire nos rapports.
* Faire les différents Mook-up demandés pour le rapport client.
* Faire des schémas.

# Développement du code

## Git

Logiciel de contrôle de version. Permet de tenir à jour un historique des différentes modifications effectuées sur le programme, et de partager/fusionner les modifications avec d'autres personnes.

## pm2
 Daemon manager de processus.  Permet d'aider à la gestion d'application, et assure que l'application restera fonctionnelle 24 heure sur 24.

Nous l'avons utilisé sur notre VPS. pm2 est vraiment pratique car en cas de crash de l'application, il la relancera automatiquement. De plus, il permet aussi d'updater automatiquement le serveur lorsque son code source change.

# Testing

## Mocha.js + Chai.js

MochaJS est un framework de testing pour Nodejs. ChaiJS est une librairie permettant de faire des tests de différentes natures sur du code Javascript. 

Nous utilisons cette combinaison pour faire des tests unitaires permettant de vérifier les différentes fonctions composant notre serveur

## RESTer

Plugin Firefox permettant de tester les différentes requêtes d'une API REST.  

