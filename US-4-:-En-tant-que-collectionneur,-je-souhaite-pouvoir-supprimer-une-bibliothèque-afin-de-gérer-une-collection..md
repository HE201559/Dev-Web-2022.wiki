# Description, intérêt et objectif

L'US 4 : "En tant que collectionneur, je souhaite pouvoir supprimer une bibliothèque afin de gérer une collection.", a pour but de supprimer une bibliothèque existante si le collectionneur décide pour x raison qu'il ne veut plus gérer cette collection
La suppression de la bibliothèque sera accessible via un bouton "supprimer cette bibliothèque" placée dans la page accédée via l'onglet de la bibliothèque. Une fois le bouton cliqué, une confirmation sera demandée par mesure de sécurité afin d'éviter toute mauvaise manipulation

La suppression de la collection implique : 

* La suppression de la bibliothèque
* La suppression de toutes les données internes à cette bibliothèque
* La suppression de l'onglet permettant d'accéder à la bibliothèque

La création par la suite d'une bibliothèque nommée de la même manière ne reformera pas la collection précédemment supprimée

# Critères d'acceptation

Cette US sera validée si : 

* Le collectionneur a bien une visibilité sur le bouton de suppression
* Le collectionneur peut cliquer sur le bouton de suppression 
* Le collectionneur a bien un pop up de confirmation lors du clic sur le bouton cité précédemment
* Une fois la bibliothèque supprimée, l'onglet de la bibliothèque disparait de l'écran d'accueil regroupant les onglets de bibliothèques

## Validations fonctionnelles spécifiques à la US

* Lorsque le collectionneur clique sur le bouton de suppression de bibliothèque, un pop up apparait afin de demander une confirmation de suppression 
* Une fois le bouton de confirmation pressé, les données de la bibliothèque sont bien supprimées

## Validations génériques


* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* Le code correspondant de l'US est bien documenté 

# Apparence / Layout

## Emplacement

Une fois l'utilisateur connecté, il sera redirigé sur la page contenant les onglets de ses bibliothèques (Home). Pour accéder à la fonctionnalité de suppression, il faudra qu'il sélectionne une bibliothèque en cliquant dessus comme s'il voulait accéder à sa collection. Une fois sur cette page,  il y aura un bouton en haut à droite permettant de supprimer la bibliothèque.
Une fois la bibliothèque supprimée, il sera redirigé vers la page Home car la page de sa bibliothèque n'existera plus

## Maquettes

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Rhr9Nkk/maquettesupp.png" alt="maquettesupp" border="0"></a><br /><a target='_blank' href='https://usefulwebtool.com/fr/clavier-mathematique'>symbole appartient</a><br />

# Dépendances techniques

## Prérequis

Pour accéder à cette fonctionnalité, l'utilisateur doit : 

* Pouvoir créer un profil
* Pouvoir se connecter
* Pouvoir créer une/des bibliothèque(s)
* Pouvoir naviguer vers sa/ses bibliothèque(s)

## Utilisation de l'API

Cette fonctionnalité n'utilisera l'API seulement pour delete les données d'une bibliothèque. Il n'y aura qu'une requête POST avec un delete à l'intérieur

## Librairies

Il n'y a pas de librairies spécifiques pour l'intégration de cette fonctionnalité

## Impact sur la DB

La DB sera utilisé en écriture afin de supprimer les données d'une bibliothèque.

# Découpage en tâches

* Créer le bouton de suppression 
* Créer le pop up de confirmation de suppression
* Enrégister le nom de la bibliothèque dans le state
* Création model / controller de suppression
* Création du fetch permettant la suppression des données
* Test de suppression (data)
* Test de l'affichage (suppression de l'onglet)

+ Estimation du temps de réalisation (Pas encore estimé)
