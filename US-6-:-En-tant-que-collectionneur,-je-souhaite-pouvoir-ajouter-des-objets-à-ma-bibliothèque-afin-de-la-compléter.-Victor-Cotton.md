[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

En tant qu’utilisateur connecté à la plateforme, je souhaite pouvoir ajouter un objet dans une bibliothèque afin de remplir d’éléments ma collection. 

L’intégration de cette UserStory nécessite l’existence de bibliothèque sur la plateforme (US3). Elle complétera donc celle-ci en rendant fonctionnel le référencement d’objets.


L’ajout d’objet se fera via plusieurs champs :
Nom objet - Description - Date d’achat - Prix - Photo
A noter que l’affichage du prix sera dynamique et s’imbrique avec la US3.

L’action d’ajout se fera via un bouton « + » au sein d’une bibliothèque. Au clic, le tableau permettant l’ajout d’un objet apparaît alors. 

Les objets et données relatives à ceux-ci seront stockés en base de données. Des échanges et mise en place de route avec l’API sont donc à prévoir.



# Critères d'acceptation

* Lorsque je clique sur le bouton “+”, le tableau d’ajout apparaît en haut de page
* Lorsque j’ai fini de compléter les différents champs, je peux cliquer sur le bouton “ajout”
* Lorsque je clique sur le bouton “ajout”, les données sont envoyées sur la base de données 


## Validations fonctionnelles spécifiques à la US

[Par exemple : 
* Lorsque l'utilisateur non connecté clique sur le bouton "s'enregistrer" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de création de compte/profil.  

* Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire : 
    - Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil
    - Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.  
]

## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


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