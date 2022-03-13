[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Une simple page de connexion avec une case "Nom d'utilisateur/E-mail" et une case "Mot de passe" qui permet a l'utilisateur enregistrer d'avoir accès a son compte.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* Lorsque l'utilisateur déjà inscrit click sur le bouton "connexion", il aura alors accès a son compte (bibliothèque de collection)
* La connexion doit être sécurisé
* Un captcha doit être implémenté pour éviter le spam
 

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
Il y aura un button connexion, dans l'onglet connexion l'utilisateur sera alors invité a se connecter.

## Maquettes

![image](https://user-images.githubusercontent.com/92374656/158061097-2efe8ceb-ad5f-45ed-a165-b9280260698e.png)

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
* Mettre en place la DB
* Créer la page de connexion
* Gérer la sécurité (mot de passe crypter, captcha)


+ Tout ceci devrait prendre 10 heures.
