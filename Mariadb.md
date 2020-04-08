# introduction
Pour pouvoir utilisé ce projet, il vous faut installer et configurer MariaDB, un système de gestion de base de données édité sous licence GPL. 

NB: il est important de ne pas oubliez de télécharger le git afin de pouvoir avoir les ressources dans la DB et ainsi terminer la dernière étape

NB: Il vous faut aussi une machine qui tourne sur Linux.

## Installation et Configuration

### Etape 1 (Installation)
-mettre à jours les paquets
* sudo apt update

-Commande pour installer MariaDB
* sudo apt install mariadb-server

-Vérifiez le statut de Mariadb et quelle version de MySQL est utilisée
* sudo systemctl status mariadb
* mysql -V

-Sécurisez l'installation de Mariadb (important !)
* sudo mysql_secure_installation

### Etape 2 (Configuration)
-Se connecter sur Mariadb
* mysql -u root -p

-Nous allons ensuite créer la database "Logopedia" dans Mariadb
* create database logopedia default character set utf8 default collate utf8_bin;

-Création du user Diomenios
* GRANT ALL PRIVILEGES ON logopedia.* to diomenios@'%' IDENTIFIED BY 'louis';

-Création en local du user Diomenios
* GRANT ALL PRIVILEGES ON logopedia.* to diomenios@'localhost' IDENTIFIED BY 'louis';

-Mettre la base de données Logopedia en tant que DB courante
* use logopedia

-Générez les tables via le script sql se trouvant dans le serveur
* source VOTRE_CHEMIN/logopedia/node/database-scripts/tables.sql