[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif
Le but de cette fonctionnalité est de permettre à un collectionneur, une fois connecté, de voir les différentes objets qu'il a ajouter dans ça bibliothèque. Cette option sera accessible depuis le menu principal dans l'onglet "Mes bibliothèques".



# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Lorsque le collectionneur  pourra voir ces bibliothèques en cliquant sur l'une des option du menu principale.
    - Si une personne non connectée click sur cette option du menu, il sera redirigé vers la page de connexion du site. 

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
Cette US sera accessible depuis le menu principal sous le nom de Bibliothèques.
## Maquettes
![screely-1650028144582](https://user-images.githubusercontent.com/92374656/163574544-a3fb7d03-78eb-414b-ac2d-09d6c8478adb.png)

# Dépendances techniques

## Prérequis

L'interface de la partie collection du site et le menu principal du site devront être réalisées au préalable.


## Utilisation de l'API

Cette US n'utilise pas l'API.
## Librairies

Cette US nécessitera la librairie React.

## Impact sur la DB

Aucun, simple lien dans la page.
# Découpage en tâches

* Ajout de l'onglet "Mes bibliothèques" dans le menu principale qui renvoie vers la page de bibliothèque.

Tout ceci devrait prendre 2 heures.



