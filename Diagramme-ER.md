[[/images/diagramme_er.png|diagramme ER]]

# Tables des Matières

* [Tables](#Tables)
* [Descriptif des tables](#Descriptif)
* [Liens entre les tables](#Liens)
--------------------------------------------------------
## Tables

Notre base de base donnée est composée de 10 tables
* Mots
* Classes
* Types
* Images
* DescriptionActivites
* Users
* Difficultes
* Longueurs
* Patients
* Resultats
* News
--------------------------------------------------------
## Descriptif

### Mots:
La table *Mots* regroupe l'ensemble des items et leur distracteurs.
### Classes:
La table *Classes* regroupe les différentes catégories des éléments utilisés pour les tests.
### Types: 
La table *type* permet de faire le lien entre plusieurs tables afin que les différentes informations de différentes tables correspondent.  (cfr: [Liens entre les tables](#Liens))
### Images:
La table *Images* contient l'ensemble des liens des différentes images employées lors des tests.
### DescriptionActivites:
La table *DescriptionActivites* regroupe toutes les informations concernant les informations sur les différentes activtés.
### Users:
La table *User* contient toutes les informations utiles pour la partie connexion du site.
### Difficultes: 
La table *Difficultes* contient les paramètres qui permet d'associer la difficulté au nombre de mots utilisés pour les tests 
### Longueurs:
La table *Longueurs* contient les paramètres qui permet d'indiquer le nombre d'images utilisées pour les tests.
### Patients:
La table *Patients* regroupe toutes les informations liées aux différents patients.
### Resultats:
La table *Resultats* contient toutes les informations concernant une tentative d'un test.
### News:
La table *News* contient toutes les informations concernant les modifications et la version du site .
##
--------------------------------------------------------
## Liens

En observant le diagramme ER ont peut distinguer deux groupes de lien entre différentes tables
1. Types - Mots - Classes - Images
2. Patients - Resultats -  DescriptionActivites

* Le premier lien
Le lien commun entre ces différentes tables et la tables *types* puisqu'elle permet d'associer plusieurs tables entre elles grâce aux champs *classe_id* et *type_id*.
Cela permet que les images soient associées avec la bonne série de mots 
[[/images/diagramme_er_lien1.png|diagramme ER]]

* Le deuxième lien permet d'associer *les résultats* à un patient via le champ *numero_patient*, il existe aussi un lien entre le champ *activite_id* et *id_activites* des tables *resultats* et *DescriptionActivites* qui permet de savoir à quelle activité correspond les résultats 
[[/images/diagramme_er_lien2.png|diagramme ER]]
