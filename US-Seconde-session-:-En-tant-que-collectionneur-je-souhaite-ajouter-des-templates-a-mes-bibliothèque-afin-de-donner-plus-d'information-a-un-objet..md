[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Cette fonctionnalité permet à un utilisateur connecté de créer une ou plusieurs template(s) pour la description des objets qui sont dans une bibliothèque.

L'intérêt est que le collectionneur puisse aménager sa bibliothèque avec une description pertinente au type d'objet qu'il collectionne.

L'objectif est que le site web soient pratique pour tout les collectionneurs quelque soit le type d'objet collectionner.

# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]



## Validations fonctionnelles spécifiques à la US

[Par exemple : 
* Lorsque l'utilisateur non connecté clique sur le bouton "s'enregistrer" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de création de compte/profil.  

* Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire : 
    - Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil
    - Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.  
]

* Une template peut être ajoutée à une bibliothèque depuis un formulaire d'ajout de templates.
* Les objets déjà présent dans une bibliothèque peuvent recevoir la nouvelle template avec une donnée de template.
* Le formulaire d'ajout d'objet contient les templates ajoutées à la bibliothèque pour pouvoir ajouter des données de template lors de l'ajout d'un objet. 
* Le collectionneur ne peut pas ajouter une template sans nom.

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