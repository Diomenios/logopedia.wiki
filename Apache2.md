# introduction
Pour pouvoir utilisé ce projet, il vous faut installer et configurer Apache2, un serveur HTTP libre créé et maintenu au sein de la fondation Apache. 

Si jamais vous souhaitez voir la version anglaise (originale) du tuto, cliquez [ici](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-18-04)

NB: Il vous faut avoir installé Mariadb avant d'installer Apache2

NB: Il vous faut aussi une machine qui tourne sur Linux.

## Installation et Configuration

### Etape 1 - Création du certificat SSL

* sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt


### Etape 2 - Configurer Apache pour qu'il utilise SSL

-ensuite, copier/coller la configuration dans le fichier /etc/apache2/conf-available/ssl-params.conf:
* sudo nano /etc/apache2/conf-available/ssl-params.conf
~~~~
SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
SSLHonorCipherOrder On
# Disable preloading HSTS for now.  You can use the commented out header line that includes
# the "preload" directive if you understand the implications.
# Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
Header always set X-Frame-Options DENY
Header always set X-Content-Type-Options nosniff
# Requires Apache >= 2.4
SSLCompression off
SSLUseStapling on
SSLStaplingCache "shmcb:logs/stapling-cache(150000)"
# Requires Apache >= 2.4.11
SSLSessionTickets Off
~~~~
-Puis, copier/coller cette configuration dans /etc/apache2/sites-available/default-ssl.conf:
* sudo nano /etc/apache2/sites-available/default-ssl.conf
	
~~~~
<IfModule mod_ssl.c>
        <VirtualHost _default_:443>
                ServerAdmin your_email@example.com
                ServerName server_domain_or_IP

                DocumentRoot /var/www/html

                ErrorLog ${APACHE_LOG_DIR}/error.log
                CustomLog ${APACHE_LOG_DIR}/access.log combined

                SSLEngine on

                SSLCertificateFile      /etc/ssl/certs/apache-selfsigned.crt
                SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

                <FilesMatch "\.(cgi|shtml|phtml|php)$">
                                SSLOptions +StdEnvVars
                </FilesMatch>
                <Directory /usr/lib/cgi-bin>
                                SSLOptions +StdEnvVars
                </Directory>

        </VirtualHost>
</IfModule>
~~~~
-Passez le fichier hôte HTTP pour le rediriger vers de l'HTTPS
* sudo nano /etc/apache2/sites-available/000-default.conf

~~~~
<VirtualHost *:80>
        . . .

        Redirect "/" "https://your_domain_or_IP/"

        . . .
</VirtualHost>
~~~~
### Etape 3 - Ajustement du pare-feu
-Vérifiez que le pare-feu est actif avec les commandes:

* sudo ufw app list
* sudo ufw status

-Afin de permettre le trafic en HTTPS:

* sudo ufw allow 'Apache Full'
* sudo ufw delete allow 'Apache'

### Etape 4 - Activation des modifications dans Apache
-Activation du module SSL et de mod_headers:
* sudo a2enmod ssl
* sudo a2enmod headers

-Activation de l'hôte virtuel SSL:
* sudo a2ensite default-ssl

-Activation de ssl-params.conf que l'on a modifié plus tôt:
* sudo a2enconf ssl-params

-Vérification que tous les modules ont été activés:
* sudo apache2ctl configtest

Si tout fonctionne, le message suivant s'affichera:
> AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
Syntax OK

-Si le message de fin est 'Syntax OK', vous pouvez redémarrer Apache2:
* sudo systemctl restart apache2

### Passer à une redirection permanente

-Aller dans le fichier de configuration du server:
* sudo nano /etc/apache2/sites-available/000-default.conf

-et modifier ces lignes:
~~~~
<VirtualHost *:80>
        . . .

        Redirect permanent "/" "https://your_domain_or_IP/"

        . . .
</VirtualHost>
~~~~
-Vérifier la configuration pour les erreurs de syntax puis redémarrer Apache2:

* sudo apache2ctl configtest
* sudo systemctl restart apache2
