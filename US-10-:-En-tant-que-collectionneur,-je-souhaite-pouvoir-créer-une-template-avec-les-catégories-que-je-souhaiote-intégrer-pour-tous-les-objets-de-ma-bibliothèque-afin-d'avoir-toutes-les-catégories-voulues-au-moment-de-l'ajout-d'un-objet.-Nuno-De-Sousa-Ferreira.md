[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

[Explication détaillée de la fonctionnalité]

Cette fonctionnalité permet à un utilisateur connecté de créer une template pour la description des objets qui seront dans une bibliothèque.
L'utilisateur pourra ainsi intégrer toutes les catégories descriptives qu'il veut pour cette bibliothèque en particulier et lors de l'ajout d'un objet, aura accès à tous les champs préétablis.
L'ajout de template se fera via un bouton "Template" au sein d'une bibliothèque. 
![Maquette ajout élem](https://www.facebook.com/messenger_media?thread_id=100009775900569&attachment_id=940741143160156&message_id=mid.%24cAABa9Vcqp5mFtgBTbl_hLsKynWw1)
En remplissant la case et en confirmant avec le bouton, on verra que cet élement descriptif apparaît en dessous.
![Maquette ajout ](https://www.facebook.com/messenger_media?thread_id=100009775900569&attachment_id=705951243761183&message_id=mid.%24cAABa9Vcqp5mFtf6bhl_hLlRKMuuJ)
Une case pour décider l'ordre des éléments est à prévoir aussi. 
L’intégration de cette UserStory nécessite l’existence de bibliothèque.


# Critères d'acceptation

* Un bouton fonctionnel "Template" est présent sur la page.

* Lorsque la template est utilisable lors de l'ajout d'objet.

* Une fois un objet ajouté, que les éléments préremplis dans la template s'affichent correctement.

## Validations fonctionnelles spécifiques à la US

* Lorsque l'utilisateur clique sur le bouton "Template", il est renvoyé vers un formulaire lui demandant d'ajouter les éléments descriptifs des objets.


## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 


* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* Le code de l'US est bien commenté
* ... ]


# Apparence / Layout

## Emplacement
Une fois connecté, l'utilisateur aura accès a son espace virtuel où se trouvent ses bibliothèques qui doivent déjà avoir été créer afin d'avoir accès à cette fonctionnalité. 
Le formulaire sera sûrement un pop-up.


# Dépendances techniques

## Prérequis

L'utilisateur doit avoir un compte, être connecté et avoir créer une bibliothèque.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]

# Découpage en tâches

* Ajout d'un bouton dans l'onglet de la bibliothèque lié à la création de Template

* Création du pop-up et du formulaire

* Enregistrement des données dans la DB

* Test en tout genre

+ Estimation du temps de réalisation: 10 à 15 heures