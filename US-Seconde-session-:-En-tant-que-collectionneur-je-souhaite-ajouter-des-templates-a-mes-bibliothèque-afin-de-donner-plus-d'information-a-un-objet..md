
# Description, intérêt et objectif

Cette fonctionnalité permet à un utilisateur connecté de créer une ou plusieurs template(s) pour la description des objets qui sont dans une bibliothèque.

L'intérêt est que le collectionneur puisse aménager sa bibliothèque avec une description pertinente au type d'objet qu'il collectionne.

L'objectif est que le site web soient pratique pour tout les collectionneurs quelque soit le type d'objet collectionner.

# Critères d'acceptation


## Validations fonctionnelles spécifiques à la US

* Une template peut être ajoutée à une bibliothèque depuis un formulaire d'ajout de templates.
* Les objets déjà présent dans une bibliothèque peuvent recevoir la nouvelle template avec une donnée de template, le choix en reviens au collectionneur via un popup.
* Le formulaire d'ajout d'objet contient les templates ajoutées à la bibliothèque pour pouvoir ajouter des données de template lors de l'ajout d'un objet.
* Pour les objets qui ont une ou plusieurs template(s) et donnée(s) de template, ces données doivent être visible depuis la page `collection`.  
* Le collectionneur ne peut pas ajouter une template sans nom.

# Apparence / Layout

## Emplacement
L'US est atteint par un collectionneur depuis la page `collection`, sur cette page se trouve le bouton `Ajouter une template` qui permet tout la partie d'ajout d'une template et d'ajout de données de template aux objets déjà ajoutées ainsi que de les afficher.

Juste à coté du bouton `Ajouter une template` se trouve le bouton `Ajouter un objet` qui contient le(s) template(s) dans sont formulaire si la bibliothèque sélectionner en contient.

## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]
*Page template initial*:

![template1S](https://user-images.githubusercontent.com/92374656/185175563-d428d540-52a1-4cc5-8b89-3c0180164e0b.png)

*Page template après envoie (popup)*:

![template2s](https://user-images.githubusercontent.com/92374656/185175811-6af1f0e4-3f6b-4bd9-9116-95c73896044f.png)

*Page template popup si réponse du popup oui*:

![template3s](https://user-images.githubusercontent.com/92374656/185175969-1fbfdb62-b804-4b6b-9fec-07597a100ddb.png)

*page ajoutObjet avec les template dans le formulaire*:


![template4s](https://user-images.githubusercontent.com/92374656/185176177-7b189818-7de6-49fd-928f-383fad0cf2d9.png)




# Dépendances techniques

## Prérequis

L'utilisateur doit avoir un compte (être collectionneur), être connecté et avoir créer une bibliothèque.

## Utilisation de l'API

* /ajoutTemplate
* /ajoutDonneesTemplate
* /findBiblioCollectionPossedee/id_Bibli pour l'id des l'objets à ajouter une donnée de template (page Template)
* /findAllBiblioCollection pour avoir l'id de l'objet à ajouter une donnée de template (page AjoutObjet)

## Librairies

Cette US nécessitera la librairie React et react-bootstrap pour le Frontend et mysql et express pour le Backend.


## Impact sur la DB

* Lecture et écriture sur les tables tb_Template et tb_DonneesTemplate
* Lecture sur les tables tb_Bibliotheque et tb_UsersBiblio
* Plus d'info [ici](https://github.com/HE201559/Gestion-Collection-DevWeb3/wiki/Analyse-technique#structure-pour-template).


# Découpage en tâches

* Créer la page Template.
* Créer les tables dans la DB.
* Créer les requête API pour l'ajout d'une template à une bibliothèque.
* Créer les requête API pour l'ajout d'une donnée de template à un objet.
* Créer les requête API pour l'affichage des données de template à aux objets.
* Ajouter les templates dans le formulaire d'ajout d'objet.

+ Estimation du temps de réalisation: 20 heures