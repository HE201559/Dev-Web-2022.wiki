# Description, intérêt et objectif

Cette US est une US secondaire de l'US 3. Elle est cependant très importante car celle-ci permettra de nommer une bibliothèque, ce qui permettra de cibler les données à aller chercher dans la DB pour l'affichage des objets de collection. C'est pour cette raison que cette US est une US séparée de la 3.
La fonctionnalité de cette US sera disponible lors de la création d'une bibliothèque. Une champ "Nom de la bibliothèque" sera disponible lors de la création de celle-ci afin de rentrer le nom de la Bibliothèque.
Ce champ "Nom de la bibliothèque" est un champ obligatoire. Car sans nom, une requête vers "NULL" ne mènerait à rien.

# Critères d'acceptation

L'US sera validée lorsque : 

* Un collectionneur pourra mentionner un nom dans le formulaire de création de bibliothèque
* Un message d'erreur apparaitra si le champ "Nom de la bibliothèque" est vide
* La bibliothèque est créée, le nom de l'onglet est le même que les données inscrites dans le champ "Nom de la bibliothèque"

## Validations fonctionnelles spécifiques à la US

Les validations fonctionnelles sont celles de l'US 3, il n'y en a pas spécifiquement pour l'US 5

[https://github.com/HE201559/Gestion-Collection-DevWeb3/wiki/US-3-:-En-tant-que-collectionneur,-je-souhaite-pouvoir-cr%C3%A9er-une-biblioth%C3%A8que-afin-de-g%C3%A9rer-une-collection.-Florian-Degives](US 3)

## Validations génériques

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* Le code de l'US est bien commenté



# Apparence / Layout

L'apparence correspond aux maquettes de l'US 3

![US 3](https://github.com/HE201559/Gestion-Collection-DevWeb3/wiki/US-3-:-En-tant-que-collectionneur,-je-souhaite-pouvoir-cr%C3%A9er-une-biblioth%C3%A8que-afin-de-g%C3%A9rer-une-collection.-Florian-Degives)

## Maquettes

Les maquettes correspondent aux maquettes de l'US 3

![US 3](https://github.com/HE201559/Gestion-Collection-DevWeb3/wiki/US-3-:-En-tant-que-collectionneur,-je-souhaite-pouvoir-cr%C3%A9er-une-biblioth%C3%A8que-afin-de-g%C3%A9rer-une-collection.-Florian-Degives)

# Dépendances techniques

## Prérequis

Pour accéder à cette fonctionnalité, l'utilisateur doit : 

* Pouvoir créer un profil
* Pouvoir se connecter
* Pouvoir créer une/des bibliothèque(s)
* Avoir accès au formulaire de création de bibliothèque

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

Cette US nécessitera seulement la bibliothèque React et celle du CSS utilisé.

## Impact sur la DB

Cette US n'a aucun impact dans la DB. Elle permet simplement d'assurer qu'un collectionneur puisse nommer une bibliothèque lors de sa création afin de pouvoir récupérer et afficher les données de celles-ci. Cette création est liée à l'US 3 et la récupération à l'US

# Découpage en tâches

* Création du champ "Nom de la bibliothèque" dans le formulaire de création
* Test lors de la validation que la bibliothèque porte bien ce nom
* Vérification que l'onglet de navigation porte bien ce nom
* Vérification que la page d'accès vers la bibliothèque contient bien ce nom (url)

+ Estimation du temps de réalisation (Pas encore évalué)
