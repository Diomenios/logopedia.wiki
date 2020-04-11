# Table des matières
* [Classes](##/classes)
* [Classe-images](##/classe_images)
* [Difficultes](##/difficultes)
* [Image](##/image)
* [Images](##/images)
* [Image-nom](##/image_nom)
* [Image-path](##/image_path)
* [Longueurs](##/longueurs)
* [Mots](#/mots)
* [Select-classe](##/select_classe)
* [Select-difficulte](##/select_difficulte)
* [Somme-images](##/somme_images)
# Comment utiliser l'API ?

C'est simple, il suffit de taper l'url de l'api du site : **http://51.178.41.115/api**, puis d'ajouter la commande que vous désirez utiliser.

# Liste des commandes disponibles

## /classes

Permet de récupérer la liste de toutes les classes d'images existantes, ainsi que leur id.

#### Paramètres :

Aucuns paramètres n'est demandé

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/classes* renverra l'objet JSON suivant :

[[/images/classes.png|classes]]

## /classe_images

Permet de récupérer la liste complète des GUIDs des images appartenant à une classe à l'aide de l'id de la classe désirée.

#### Paramètres :

* **classe_id** : L'id de la classe pour laquelle on veut récupérer la liste d'images.

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/classe_images?classe_id=1* renverra l'objet JSON suivant :

[[/images/images.png|images]]

## /difficultes

Permet de récupérer la liste de toutes les difficultés d'exercices existantes

#### Paramètres :

Aucuns paramètres n'est demandé

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/difficultes* renverra l'objet JSON suivant : 

[[/images/difficultes.png|difficultes]]

## /image

Permet de récupérer une image, à l'aide de son GUID, le nom qu'il lui a été donné automatiquement lorsqu'elle a été importée sur le site.

#### Paramètres :

* **guid** : Le GUID de l'image, son nom dans le dossier ***public/images***

#### Exemple d'utilisation :

*https://51.178.41.115/api/image?guid=17098ad4-245b-5678-ac53-67c93eb378c3.jpg* renverra l'image se trouvant dans le dossier ***public/images***, à savoir un magnifique chien.

## /images

Permet de récupérer la liste complète des GUIDs des images appartenant à une classe.

#### Paramètres :

* **classe** : Le nom de la classe pour laquelle on veut récupérer la liste d'images

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/images?classe=animaux* renverra l'objet JSON suivant :
 
[[/images/images.png|images]]

## /image_nom

Permet de récupérer une image, à l'aide du nom d'origine de celle-ci.

#### Paramètres :

* **nom** : Le nom d'origine de l'image

#### Exemple d'utilisation :

*https://51.178.41.115/api/image_nom?nom=chat1.jpg* => renvoie dans le navigateur l'image nommée ***chat1.jpg***.

## /image_path

Permet de récupérer le chemin complet d'une image du site, à l'aide de son GUID.

#### Paramètres :

* **guid** : Le GUID de l'image, son nom dans le dossier ***public/images***

#### Exemple d'utilisation :

*https://51.178.41.115/api/image_path?guid=17098ad4-245b-5678-ac53-67c93eb378c3.jpg* renverra : /static/images/17098ad4-245b-5678-ac53-67c93eb378c3.jpg

## /longueurs

Permet de récupérer la liste de toutes les longueurs d'exercice existantes

#### Paramètres :

Aucuns paramètres n'est demandé

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/longueurs* renverra l'objet JSON suivant :

**Insérer une image**

## <u>/mots</u>

Permet de récupérer la liste des mots associés à un tyoe d'image.

#### Paramètres :

* **type** : L'id du type pour lequel on veut récupérer les mots.

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/mots?type=1* renverra l'objet JSON suivant :

[[/images/mots.png|mots]]

## /select_classe

Permet de récupérer le nom d'une classe à l'aide de l'id de celle-ci.

#### Paramètres :

* **classe_id** : L'id de la classe dont on veut retrouver le nom.

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/select_classe?classe_id=1* renverra l'objet JSON suivant :

[[/images/select_classe.png|select_classe]]

## /select_difficulte

Permet de récupérer le nom d'une difficulte, à l'aide du nombre de mots qu'elle impose à l'exercice.

#### Paramètres :

* **nombre_mots** :  Le nombre de mots impliqué par la difficulté.

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/select_difficulte?nombre_mots=5* renverra l'objet JSON suivant :

[[/images/select_difficulte.png|select_difficulte]]

## /somme_images

Permet de récupérer la somme des images disponible pour une classe.

#### Paramètres :

* **classe** : L'id de la classe dont on veut connaître le nombre d'images.  

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/somme_images?classe=1* renverra l'objet JSON suivant :

**Insérer une image**
