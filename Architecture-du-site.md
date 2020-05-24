## Introduction

Nous avons contruit notre architecture en prenant pour base une architecture classique pour les applications NodeJS.  Vous pourrez retrouver des exemples de cette architecture dans les deux sites ci-dessous.

* [How to Architect a Node.Js Project from Ground Up?](https://blog.soshace.com/how-to-architect-a-node-js-project-from-ground-up/)

* [The perfect architecture flow for your next Node.js project](https://blog.logrocket.com/the-perfect-architecture-flow-for-your-next-node-js-project/)

## Architecture de notre Site-Web

[[images/architecture.png]]

### main_server.js

Ce fichier contient le code source de notre serveur NodeJS.  C'est dedans que l'on pourra retrouver les différents chemins de notre site web.

### API

Ce dossier contient les modules NodeJS en rapport avec notre API Rest.  Actuellement nous n'en avons qu'un seul : database.js.  Dans ce module, on retrouve toutes les requêtes GET et POST pouvant être effectuées sur la base de données.

### database-script

Ce dossier contient les scripts SQL permettant de construire notre base de données.  

* **tables.sql :** contient le code SQL permettant de construire toute nos tables.
* **remplissage_classes.sql :** contient le code SQL permettant de préremplir la table *Classes*.
* **remplissage_description_activites.sql :** contient le code SQL permettant de préremplir la table *DescriptionActivites*.
* **remplissage_difficultes.sql :** contient le code SQL permettant de préremplir la table *Difficultes*.
* **remplissage_longueurs.sql :** contient le code SQL permettant de préremplir la table *Longueurs*.
* **remplissage_mots.sql :** contient le code SQL permettant de préremplir la table *Mots*.  Nécessite que la table Types ait été préremplie au préalable.
* **remplissage_types.sql :** contient le code SQL permettant de préremplir la table *Types*.  Nécessite que la table Classes ait été préremplie au préalable.
* **user_resultat.sql :** contient le code SQL permettant de préremplir les tables *Patients* et *Resultats*.
