# Description, intérêt et objectif

Le but de cette fonctionnalité est de permettre à un utilisateur, une fois connecté, de créer une bibliothèque. Une bibliothèque correspond à une collection. Un utilisateur peut évidemment créer plusieurs bibliothèques si celui-ci souhaite gérer plusieurs collections. Lors de la création, cette bibliothèque pourra être nommée afin qu'un utilisateur puisse s'y retrouver plus facilement si celui-ci a plusieurs collections.

Pour plus d'explications, j'intègre ci-dessous une maquette représentant cette fonctionnalité.

<a href="https://ibb.co/sj1XXXc"><img src="https://i.ibb.co/sj1XXXc/Maquette2.png" alt="Maquette2" border="0"></a>

Pour expliquer ce schéma, ceci est la page listant l'entièreté des bibliothèques d'un utilisateur. Il n'y a pour l'instant pas de limite d'affichage du nombre de bibliothèques.
Il y a donc, le nom, la date de création ainsi qu'un bouton suppression permettant de supprimer la bibliothèque.
Pour arriver sur cette page, il faut cliquer sur le bouton "Mes collections" dans la barre de navigation. Une fois cliqué, vous arrivez sur cette page.

Pour ajouter une bibliothèque, il suffit de remplir le formulaire affiché ci-dessous avec le nom de la bibliothèque à créer.
Le champ ne peut évidemment pas être vide. Une fois rempli, il faut cliquer sur le bouton "ajouter une bibliothèque". Lorsque vous avez cliqué dessus. Vous restez sur la même page et la nouvelle bibliothèque apparaitra à la suite des autres. En terme de tri, elles sont triées par date d'ajout (du plus ancien au plus récent)

<a href="https://ibb.co/GTydVms"><img src="https://i.ibb.co/GTydVms/Maquette1.png" alt="Maquette1" border="0"></a>

L'utilisateur pourra donc remplir ce formulaire afin d'intégrer le nom nécessaire à la création d'une bibliothèque et par la suite cliquer sur le bouton de création expliqué au dessus


# Critères d'acceptation

Cette US sera fonctionnelle et validée, si et seulement si : 

* Le bouton "ajouter une bibliothèque" qui correspond au bouton d'ajout de bibliothèque est visible et fonctionnel
* Le collectionneur peut insérer un nom pour sa bibliothèque dans le champ prévu pour cette fonctionnalité
* Le collectionneur a la possibilité de cliquer sur le bouton de création de bibliothèque une fois le nom rempli
* La nouvelle bibliothèque est bien crée au clic sur le bouton de création
* La nouvelle bibliothèque est visible à la suite des autres (donc elle est la dernière) tout en bas de la page
* Le nom inséré dans le formulaire correspond bien au nom de la bibliothèque que l'utilisateur aura choisi dans le formulaire de création
* Le collectionneur a bien accès à sa bibliothèque au moment du clic sur le nom de sa bibliothèque


## Validations fonctionnelles spécifiques à la US
 
* Le collectionneur a bien accès à ses bibliothèques en cliquant sur "mes collections" dans la barre des tâches
* Lorsque le collectionneur clique sur le bouton " Ajouter une bibliothèque ", une requête SQL va créer une entrée dans la table correspondante avec les informations remplies par l'utilisateur
* Lorsque le collectionneur clique sur le bouton " Ajouter une bibliothèque ", il est reste sur la page où sont listées les bibliothèques(avec la nouvelle en plus). Cette page correspond à la première maquette
* Lorsque le collectionneur revient sur cette page, le nom de la bibliothèque doit correspondre à celui entré dans le formulaire
* Lorsque le collectionneur clique sur le nom correspondant à la nouvelle bibliothèque, il doit arriver sur la page de celle-ci


## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* Le code de l'US est bien commenté


# Apparence / Layout

Nous n'avons pour l'instant, pas encore choisi de charte graphique.
Basiquement, les pages ou components relatifs à l'US devront ressembler aux maquettes ci-dessus

## Emplacement

Sachant que les bibliothèques ne seront accessibles seulement aux utilisateurs connectés, la connexion et un prérequis obligatoire.
Une fois connecté, l'utilisateur est renvoyé sur la page d'accueil. Pour accéder à ses bibliothèques, l'utilisateur connecté doit cliquer sur l'onglet "Mes collections" dans la barre des tâches

## Maquettes

Les maquettes se trouvent au dessus de la page, dans la partie "Explication détaillée de la fonctionnalité"

# Dépendances techniques

## Prérequis

La création de profil et la connexion est obligatoire avant de pouvoir intégrer cette US car les bibliothèques sont liées à un profil particulier. La création de la page d'accueil sera aussi obligatoire car c'est à cet endroit que se regrouperont les onglets de bibliothèques

## Utilisation de l'API

Voir sur Swagger

## Librairies

Cette US nécessitera seulement la bibliothèque React et celle de Bootstrap.


## Impact sur la DB

Cette US utilisera la DB en écriture. Les informations que le collectionneur intègrera dans le formulaire iront s'intégrer dans une table liée au profil du collectionneur regroupant les bibliothèques liées à ce profil

# Découpage en tâches

* Ajout de l'onglet "Mes collections" dans la barre de navigation lorsque l'utilisateur est connecté
* Création formulaire d'informations nécessaires pour la création de la bibliothèque
* Enregistrement de ces données dans le state
* Création du model / controller de création
* Création du fetch correspondant à l'envoi des données réceptionnées dans le state dans la DB à l'endroit voulu
* Test de l'envoi des données vers la DB
* Création du fetch correspondant à la récupération des données de la table des bibliothèques liée à un profil afin d'afficher les onglets de 
bibliothèques
* Test de l'affichage de la nouvelle bibliothèque crée
* Test de l'accès en cliquant sur le nom de la bibliothèque crée


Temps estimé : 2h/3h

Temps réel : >3h car problème de format à l'envoi des données (body du fetch undefined)