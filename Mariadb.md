# introduction
Pour pouvoir utilisé ce projet, il vous faut installer et configurer MariaDB, un système de gestion de base de données édité sous licence GPL.

## Installation

### Etape 1
-mettre à jours les paquets
* sudo apt update

-Commande pour installer MariaDB
* sudo apt install mariadb-server

-Vérifiez le statut de Mariadb et quelle version de MySQL est utilisée
* sudo systemctl status mariadb
* mysql -V

-Sécurisez l'installation de Mariadb (important !)
* sudo mysql_secure_installation
