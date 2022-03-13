[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Le but est que l'utilisateur enregistré puisse se connecter a son propre compte en y introduisant ces informations personnel . L'utilisateur enregistré pourra donc avoir accès a sa propre bibliothèque, pour y ajouter des objets comme en supprimer. 


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* Lorsque l'utilisateur non connecté clique sur le bouton "s'enregistrer" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de création de compte/profil.  

* Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire : 
    - Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil
    - Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.  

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
Il y aura un button connexion, dans l'onglet connexion l'utilisateur sera alors invité a s'enregistrer.

## Maquettes

![image](https://user-images.githubusercontent.com/92374656/158061097-2efe8ceb-ad5f-45ed-a165-b9280260698e.png)
![image](https://user-images.githubusercontent.com/92374656/158061376-5489f2ae-9f4d-43fb-a2d6-95e719fae03a.png)


# Dépendances techniques

## Prérequis

Une page HTML de base et un accès a la DB.

## Utilisation de l'API

Les endpoints ne sont pas encore définis. Il faudra néanmoins un endpoint POST afin d'envoyer les informations du formulaire dans la DB, ainsi qu'un GET afin de récupérer les bibliothèques d'un collectionneur pour l'affichage des onglets.

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La DB sera suscitée en lecture et écriture dans une table sécuriser pour la connexion.

# Découpage en tâches

- Mettre en place la DB
- Créer une page inscription
- Gérer la sécurité
 

Tout ceci devrait prendre 20 heures.
