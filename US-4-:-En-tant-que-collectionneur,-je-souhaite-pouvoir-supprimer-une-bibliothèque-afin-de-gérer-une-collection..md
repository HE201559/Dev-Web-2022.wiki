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

* L'utilisateur a bien accès au bouton de suppression
* L'utilisateur a bien un pop up de confirmation lors du clic sur le bouton cité précédemment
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
* Le code correspondant à l'US est bien documenté 

# Apparence / Layout

## Emplacement
[Expliquer comment atteindre cette fonctionnalité en termes de navigation, de connexion, ...]

## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques

## Prérequis

[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

+ Estimation du temps de réalisation
