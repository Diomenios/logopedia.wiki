[[/images/diagramme_er.png|diagramme ER]]
# Tables des Matières
* [Les tables](#Les tables)
* [Descriptif des tables](#Descriptif des tables)
* [Liens entre les tables](#Liens entre les tables)
--------------------------------------------------------
## Les tables
Notre base de base donnée est composé de 10 tables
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
--------------------------------------------------------
## Descriptif des tables
1. **Mots:** La table *Mots* regroupe l'ensemble des items et leur distracteurs.
2. **Classes:** La table *Classes* regroupe les différentes catégories des éléments utilisé pour les tests.
3. **Types:** La table *type* permet de faire le lien entre plusieurs tables afin que les différentes informations de différentes tables correspondent (cfr: [Le premier lien](#Le premier lien))
4. **Images:** La table *Images* contient l'ensemble des liens des différentes images employées lors des tests.
5. **DescriptionActivites:** La table *DescriptionActivites* regroupe toutes les informations concernant les informations sur les différents tests.
6. **Users:** La table *User* contient toutes les informations utiles pour la partie connexion du site.
7. **Difficultes** La table *Difficultes* contient les paramètres qui permet d'associé la difficulté au nombre de mots utilisés pour les tests 
8. **Longueurs** La table *Longueurs* contient les paramètres qui permet d'indiquer le nombre d'images utilisées pour les tests.
9. **Patients:** La table *Patients* regroupe toutes les informations liées aux différents patients.
10. **Resultats:** La table *Resultats* contient toutes les informations concernant une tentative d'un test.
--------------------------------------------------------
## Liens entre les tables

En observant le diagramme ER ont peut distingué deux groupes de lien entre différentes tables
1. Types - Mots - Classes - Images
2. Patients - Resultats -  DescriptionActivites

* Le premier lien
[[/images/diagramme_er_lien1.png|diagramme ER]]

* Le deuxième lien permet d'associer *les résultats* à un patient via le champ *numero_patient*, il existe aussi un lien entre le champ *activite_id* et *id_activites* des tables *resultats* et *DescriptionActivites* qui permet de savoir à quelle activité correspond les résultats 
[[/images/diagramme_er_lien2.png|diagramme ER]]
