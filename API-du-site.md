# Table des matières
* [Introduction](#Introduction)
# Comment utiliser l'API ?

C'est simple, il suffit de taper l'url de l'api du site : **http://51.178.41.115/api**, puis d'ajouter la commande que vous désirez utiliser.

# Liste des commandes disponibles 

### /image_nom

Permet de récupérer une image, à l'aide du nom d'origine de celle-ci.

#### Paramètres :

* **nom** : Le nom d'origine de l'image

#### Exemple d'utilisation :

*https://51.178.41.115/api/image_nom?nom=chat1.jpg* => renvoie dans le navigateur l'image nommée ***chat1.jpg***.

### /image

Permet de récupérer une image, à l'aide de son GUID, le nom qu'il lui a été donné automatiquement lorsqu'elle a été importée sur le site.

#### Paramètres :

* **guid** : Le GUID de l'image, son nom dans le dossier ***public/images***

#### Exemple d'utilisation :

*https://51.178.41.115/api/image?guid=17098ad4-245b-5678-ac53-67c93eb378c3.jpg* renverra l'image se trouvant dans le dossier ***public/images***, à savoir un magnifique chien.

### /image_path

Permet de récupérer le chemin complet d'une image du site, à l'aide de son GUID.

#### Paramètres :

* **guid** : Le GUID de l'image, son nom dans le dossier ***public/images***

#### Exemple d'utilisation :

*https://51.178.41.115/api/image_path?guid=17098ad4-245b-5678-ac53-67c93eb378c3.jpg* renverra : /static/images/17098ad4-245b-5678-ac53-67c93eb378c3.jpg

### /images

Permet de récupérer la liste complète des GUIDs des images appartenant à une classe.

#### Paramètres :

* **classe** : Le nom de la classe pour laquelle on veut récupérer la liste d'images

#### Exemple d'utilisation :

*https://51.178.41.115/api/images?classe=animaux* renverra l'objet JSON suivant 

**Insérer une image**

### /classes

Permet de récupérer la liste de toutes les classes d'images existantes

#### Paramètres :

Aucuns paramètres n'est demandé 

#### Exemple d'utilisation :

*https://51.178.41.115/api/classes* renverra l'objet JSON suivant 

**Insérer une image**

### /difficultes

Permet de récupérer la liste de toutes les difficultés d'exercices existantes

#### Paramètres :

Aucuns paramètres n'est demandé 

#### Exemple d'utilisation :

*https://51.178.41.115/api/difficultes* renverra l'objet JSON suivant 

**Insérer une image**

### /longueurs

Permet de récupérer la liste de toutes les longueurs d'exercice existantes

#### Paramètres :

Aucuns paramètres n'est demandé 

#### Exemple d'utilisation :

*https://51.178.41.115/api/longueurs* renverra l'objet JSON suivant 

**Insérer une image**

