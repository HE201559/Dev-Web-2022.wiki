

# Description, intérêt et objectif

[Explication détaillée de la fonctionnalité]

Cette fonctionnalité permet à un utilisateur connecté de créer une template pour la description d'un objets qui est dans une bibliothèque.
L'utilisateur pourra ainsi intégrer toutes les catégories descriptives qu'il veut pour un objet en particulier.
L'ajout de template se fera via un bouton "Template" au sein d'un objet. 

![Maquette ajout ](https://i.postimg.cc/hGC1F7mL/275592586-940741149826822-9033719064455444996-n.png)

En remplissant la case et en confirmant avec le bouton, on verra que cet élément descriptif apparaît en dessous.

![Maquette ajout élem](https://i.postimg.cc/Y2T8qgs8/275641931-705951247094516-7943209353256200807-n.png)
 
L’intégration de cette UserStory nécessite l’existence de bibliothèque.


# Critères d'acceptation



## Validations fonctionnelles spécifiques à la US

* Un bouton fonctionnel "Template" est présent sur la page de l'objet.

* Lorsque la template est utilisable lors de l'ajout d'objet.

* Une fois la template d'un objet ajouté les éléments de la template s'affichent correctement.

* Lorsque l'utilisateur clique sur le bouton "Template", il est renvoyé vers un formulaire lui demandant d'ajouter les éléments descriptifs de l'objet.


## Validations génériques


* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* Le code de l'US est bien commenté



# Apparence / Layout

## Emplacement
Une fois connecté, l'utilisateur aura accès a son espace virtuel où se trouvent ses bibliothèques qui doivent déjà avoir été créer afin d'avoir accès à cette fonctionnalité. 
Le formulaire sera sûrement un pop-up.


# Dépendances techniques

## Prérequis

L'utilisateur doit avoir un compte, être connecté et avoir créer une bibliothèque.

## Utilisation de l'API

L'API sera sollicité pour l’utilisation de la DB.
* /ajoutModele/:idObjet
* /findChampsPersos

## Librairies

Cette US nécessitera la librairie React.

## Impact sur la DB

La db sera utilisée en lecture et écriture dans la table "tb_Modeles" créé pour l'US.


# Découpage en tâches

* Ajout d'un bouton dans la carte de l'objet pour la création de Template

* Création du pop-up et du formulaire

* Enregistrement des données dans la DB

* Tout s'affiche correctement

+ Estimation du temps de réalisation: 10 à 15 heures