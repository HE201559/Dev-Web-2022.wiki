[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Dans le cas ou des collectionneurs s’inscrivent avec des pseudo inappropriés (Langages offensent, racisme et usurpation d’identité) il faudrait que les administrateurs puissent bannir ces personnes du site WEB.
Cette page sera accessible depuis un menu réservé au administrateur.

# Critères d'acceptation



## Validations fonctionnelles spécifiques à la US

* Tout les collectionneurs sont affichés avec toutes les informations de celui-ci.
* Seule les administrateurs ont accès a cette page.
* Un bouton bannir est présent et permet de facilement bannir le collectionneur.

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
Cette fonctionnalité est accessible depuis le menu spécial réservé au administrateurs.
## Maquettes
![screely-1650036085894](https://user-images.githubusercontent.com/92374656/163588955-06fda869-ff3c-41e5-bd0b-43605a667163.png)


# Dépendances techniques

## Prérequis

* DB avec champ admin.
* Page de connexion.
* Interfaces principale du site WEB.
## Utilisation de l'API

Méthode get pour récupérer les informations des utilisateurs et méthode post pour marqué les collectionneurs comme banni. 
## Librairies

Cette US nécessitera la librairie React.

## Impact sur la DB

La db sera utilisée en lecture et écriture dans la table "tb_Users".


# Découpage en tâches

* Création de la page spécifique au administrateurs.
* Affichage des informations des collectionneurs.
* Ajout du button "bannir" 

Tout ceci devrait prendre 10 heures.


