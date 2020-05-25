# Table des matières
* [activites-list](#activites_list)
* [addOrConfirmUser](#addOrConfirmUser)
* [add-Resultats](#add_Resultats)
* [categorie-random-images](#categorie_random_images)
* [Classes](#classes)
* [Classe-images](#classe_images)
* [Difficultes](#difficultes)
* [first-root-user](#first_root_user)
* [Image](#image)
* [Images](#images)
* [Image-nom](#image_nom)
* [Image-path](#image_path)
* [Longueurs](#longueurs)
* [Mots](#mots)
* [patients](#patients)
* [resultats](#resultats)
* [Select-classe](#select_classe)
* [Select-difficulte](#select_difficulte)
* [Somme-images](#somme_images)
* [admin/add_Classes](#adminadd_Classes)
* [admin/add_DescriptionActivites](#adminadd_DescriptionActivites)
* [admin/add_Difficultes](#adminadd_Difficultes)
* [admin/add_Longueurs](#adminadd_Longueurs)
* [admin/add_Mots](#adminadd_Mots)
* [admin/add_Types](#adminadd_Types)
* [admin/add_Users](#adminadd_Users)
* [admin/delete_Classes](#admindelete_Classes)
* [admin/delete_DescriptionActivites](#admindelete_DescriptionActivites)
* [admin/delete_Difficultes](#admindelete_Difficultes)
* [admin/delete_Longueurs](#admindelete_Longueurs)
* [admin/delete_Mots](#admindelete_Mots)
* [admin/delete_Types](#admindelete_Types)
* [admin/delete_Users](#admindelete_Users)
* [admin/tables-name](#admintables_name)
* [admin/table_columns_x](#admintable_columns_x)
* [admin/table_x](#admintable_x)
* [admin/update_Classes](#adminupdate_Classes)
* [admin/update_DescriptionActivites](#adminupdate_DescriptionActivites)
* [admin/update_Difficultes](#adminupdate_Difficultes)
* [admin/update_Longueurs](#adminupdate_Longueurs)
* [admin/update_Mots](#adminupdate_Mots)
* [admin/update_Types](#adminupdate_Types)
* [admin/update_Users](#adminupdate_Users)

# Comment utiliser l'API ?

C'est simple, il suffit de taper l'url de l'api du site : **https://51.178.41.115/api**, puis d'ajouter la commande que vous désirez utiliser.

# Liste des commandes disponibles

## /activites_list

Permet de recuperer la liste des descriptions d'activité

#### Paramètres :

Aucuns paramètres n'est demandé

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/activites_list* renverra l'objet JSON suivant :

**Insérer une image**


## /addOrConfirmUser

Permet d'ajouter ou confirmer un utilisateur

#### Paramètres :

* **patient_name** : nom du patient

* **patient_prenom** : prenom du patient

* **patient_email** : mail du patient

* **patient_age** : age du patient

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/addOrConfirmUser?nom=<patient_name>&prenom=<patient_prenom>&email=<patient_email>&age=<patient_age>* renverra l'objet JSON suivant :

**Insérer une image**


## /add_Resultats

Permet de ajouter de resultat dans la Database

#### Paramètres :

* **patient_number** : numero du patient

* **resultat** :

* **number_of_sequence** : nombre d'image

* **resultat** : résultat

* **image_feedback** : feedback

* **date** : date de l'enregistrement du résultat

* **activity_id** : numero id de l'activité

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/add_Resultats?numero_patient=<patient_number>&resultat_image=<resultat>&nombre_image=<number_of_sequence>&feedback=<image_feedback>&date_activite=<date>&id_activites=<activity_id>* renverra l'objet JSON suivant :

**Insérer une image**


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


## /first_root_user

Permet de se connecter à la DB

#### Paramètres :

* **pass_key** : clef de chiffrement

* **username** : nom d'utilisateur

* **mot_de_passe** : mot de passe de l'utilisateur

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/first_root_user?validate=<pass_key>&user=<username>&password=<mot_de_passe>* renverra l'objet JSON suivant :

**Insérer une image**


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


## /mots

Permet de récupérer la liste des mots associés à un tyoe d'image.

#### Paramètres :

* **type** : L'id du type pour lequel on veut récupérer les mots.

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/mots?type=1* renverra l'objet JSON suivant :

[[/images/mots.png|mots]]


## /patients

Permet de recuperer les patients

#### Paramètres :

Aucuns paramètres n'est demandé  

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/patients'* renverra l'objet JSON suivant :

**Insérer une image**


## /resultats

Permet d'inserer une image dans la DB

#### Paramètres :

Aucuns paramètres n'est demandé

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/resultats* renverra l'objet JSON suivant :

**Insérer une image**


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


## /activites/categorie_random_images

Permet de recuperer un nombre defini d'images de classe (categorie) random

#### Paramètres :

* **nombre** : un nombre defini d'images de classe (categorie) random

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/activites/categorie_random_images* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/add_Classes

Permet de ajouter d'une classe

#### Paramètres :

* **classe_nom** : nom de la classe ajouté

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

#### Exemple d'utilisation :

La requête *https://51.178.41.115* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/add_DescriptionActivites

Permet de ajouter d'une description d'activite

#### Paramètres :

* **description** : description de l'activité

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/add_DescriptionActivites?admin_user=<username>&admin_password=<user_password>&activite_url=<activity_url>&activite_nom=<activity_name&description=<activity_description>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/add_Difficultes

Permet de ajouter d'une difficulté

#### Paramètres :

* **nombre_mots** : nombre de mots pour une activité

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/add_Difficultes?user=<username>&password=<user_password>&nom=<difficulty_name>&nombre_mots=<number_of_words>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/add_Longueurs

Permet de ajouter d'une longueur d'activite

#### Paramètres :

* **nombre_images** : nombre d'image pour une activité

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/add_Longueurs?admin_user=<username>&admin_password=<user_password>&nom=<length_name>&nombre_images=<number_of_pictures>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/add_Mots

Permet de ajouter d'un mot

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **mot** : mot

* **distracteur** : 1(oui) ou 0(non)

* **type_id** : type de mot

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/add_Mots?admin_user=<username>&admin_password=<user_password>&mot=<word>&distracteur=<1(false)_or_0(true)>&type_id=<type_id>* renverra l'objet JSON suivant :

**Insérer une image**

## /admin/add_Types

Permet de ajouter d'un type

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin  

* **type_nom** : nom du type

* **classe_id** : numero id du type

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/add_Types?admin_user=<username>&admin_password=<user_password>&type_nom=<type_name>&classe_id=<classe_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/add_Users

Permet de ajouter d'un user (admin ou non)

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin  

* **user_name** : nom d'utilisateur

* **password** : mot de passe d'utilisateur   

* **root** : root(admin) ou pas

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/add_Users?admin_user=<username>&admin_password=<user_password>&user_name<new_user_name>&password=<new_user_password>&root=<1(root)_or_0(casual)>* renverra l'objet JSON suivant :

**Insérer une image**

## /admin/delete_Classes

Permet suppresion d'une classe

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **classe_id** : nom du type

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/delete_Classes?admin_user=<username>&admin_password=<user_password>&classe_id=<elem_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/delete_DescriptionActivites

Permet suppresion de la description d'une activite

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **activite_id** : numero id de la description de l'activité

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/delete_DescriptionActivites?admin_user=<username>&admin_password=<user_password>&activite_id=<activity_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/delete_Difficultes

Permet suppresion d'une difficulte

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **nom** : nom de la difficulté

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/delete_Difficultes?admin_user=<username>&admin_password=<user_password>&nom=<difficulty_name>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/delete_Longueurs

Permet suppresion d'une longueur d'activite

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **nom** : nom de la longueur

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/delete_Longueurs?admin_user=<username>&admin_password=<user_password>&nom=<length_name>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/delete_Mots

Permet suppresion d'un mot

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **mot_id** : numero id du nom

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/delete_Mots?admin_user=<username>&admin_password=<user_password>&mot_id=<mot_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/delete_Types

Permet suppresion d'un type

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **type_id** : numero id du type

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/delete_Types?admin_user=<username>&admin_password=<user_password>&type_id=<type_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/delete_Users

Permet suppresion d'un utilisateur

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **user_id** : numero id de l'utilisateur

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/update_Users?admin_user=<username>&admin_password=<user_password>&user_id=<user_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/tables_name

Permet de recuperer les noms des tables

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/tables_name?admin_user=<username>&admin_password=<user_password>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/table_columns_x

Permet de recuperer les donnees d'une colonne dans un table

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin  

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/table_column_x?admin_user=<username>&admin_password=<user_password>&table=<table_name>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/table_x

Permet de recuperer les donnees d'une table

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/table_x?admin_user=<username>&admin_password=<user_password>&table=<table_name>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/update_Classes

Permet de mise a jour d'une classe

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin  

* **classe_nom** : nom de la classe

* **classe_id** : numero id de la classe

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/update_Classes?admin_user=<username>&admin_password=<user_password>&classe_nom=<class_name>&classe_id=<class_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/update_DescriptionActivites

Permet mise à jour d'une description d'activité

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin   

* **activite_url** : URL de l'activité

* **activite_nom** : nom de l'activité

* **description** : description de l'activité

* **activite_id** : numero id de l'activité

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/update_DescriptionActivites?admin_user=<username>&admin_password=<user_password>&activite_url=<activity_url>&activite_nom=<activity_name>&description=<activity_description>&activite_id=<activity_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/update_Difficultes

Permet mise a jour de la difficulte

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **nom** : nom de la difficulté

* **nombre_mots** : nombre de mot à changer

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/update_Difficultes?admin_user=<username>&admin_password=<user_password>&nom=<difficulty_name>&nombre_mots=<number_of_words>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/update_Longueurs

Permet mise a jour de la longueur des activites

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **nom** : nom de la longueur

* **nombre_images** : nombre d'images pour la longueur de l'activité

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/update_Longueurs?admin_user=<username>&admin_password=<user_password>&nom=<length_name>&nombre_images=<number_of_pictures>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/update_Mots

Permet mise a jour d'un mot

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **mot** : nom d'utilisateur de l'admin

* **distracteur** : 1(oui) ou 0(non)

* **type_id** : numero id du type

* **mot_id** : numero id du mot

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/update_Mots?admin_user=<username>&admin_password=<user_password>&mot=<word>&distracteur=<1(false)_or_0(true)>&type_id=<type_id>&mot_id=<mot_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/add_Patients

Permet de recuperer

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **nom** : nom du patient

* **prenom** : prenom du patient

* **email** : mail de l'email

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/add_Patients?admin_user=<username>&admin_password=<user_password>&nom=<patient_name>&prenom=<patient_prenom>&email=<patient_email>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/update_Types

Permet mise a jour d'un type

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **type_nom** : nom du type

* **classe_id** : numero id de la classe

* **type_id** : numero id du type

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/update_Types?admin_user=<username>&admin_password=<user_password>&type_nom=<type_name>&classe_id=<classe_id>&type_id=<type_id>* renverra l'objet JSON suivant :

**Insérer une image**


## /admin/update_Users

Permet mise a jour des donnees d'un utilisateur

#### Paramètres :

* **admin_user** : nom d'utilisateur de l'admin

* **admin_password** : mot de passe d'utilisateur de l'admin

* **user_name** : nom du type

* **password** : numero id de la classe

* **root** : 1(oui) ou 0(non)

* **user_id** : numero id de l'utilisateur

#### Exemple d'utilisation :

La requête *https://51.178.41.115/api/admin/update_Users?admin_user=<username>&admin_password=<user_password>&user_name=<new_user_name>&password=<new_user_password>&root=<1(root)_or_0(casual)>&user_id=<user_id>* renverra l'objet JSON suivant :

**Insérer une image**
