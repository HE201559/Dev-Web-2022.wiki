[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

[Explication détaillée de la fonctionnalité]

Le but de cette fonctionnalité est de permettre à un utilisateur, une fois connecté, de créer une bibliothèque. Une bibliothèque correspond à une collection. Un utilisateur peut évidemment créer plusieurs bibliothèques si celui-ci souhaite gérer plusieurs collections. Lors de la création, cette bibliothèque pourra être nommée afin qu'un utilisateur puisse s'y retrouver plus facilement si celui-ci a plusieurs collections.

Pour plus d'explications, j'intègre ci-dessous une maquette représentant cette fonctionnalité.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/7Q8YGQq/maquette.png" alt="maquette" border="0"></a>

Pour expliquer ce schéma, B1 et B2 représentent des bibliothèques déjà créées, ces noms seront remplacés par les noms choisi par l'utilisateur au moment de la création de la bibliothèque. Le petit " + " à coté est le bouton sur lequel l'utilisateur devra cliquer afin d'ajouter une bibliothèque. Cette page sera visible sur la page d'accueil post connexion. Sans cette connexion, l'utilisateur n'a aucun accès à ses bibliothèques car chacune d'elles sont liées au profil de l'utilisateur

Une fois cliqué, voici à quoi ressemblera le formulaire d'ajout de bibliothèque 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/rHcCBQh/maquetteform.png" alt="maquetteform" border="0"></a>

L'utilisateur pourra donc remplir ce formulaire afin d'intégrer les informations nécessaires à la création d'une bibliothèque. Une fois terminé, il pourra appuyer sur le bouton "Créer" afin de créer cette bibliothèque. 


# Critères d'acceptation

Cette US sera fonctionnelle et validée, si et seulement si : 

* L'onglet " + " qui correspond au bouton d'ajout de bibliothèque est visible et fonctionnel
* L'utilisateur a accès au formulaire pour insérer les informations lors du clic sur le " + " cité dans le critère précédent
* L'utilisateur a la possibilité de cliquer sur le bouton de création de bibliothèque une fois les informations remplies
* La nouvelle bibliothèque est bien crée au clic sur le bouton de création
* La nouvelle bibliothèque est visible à l'emplacement " B1 " (B1 est un exemple) comme sur la première maquette
* " B1 " correspond bien au nom de la bibliothèque que l'utilisateur aura choisi dans le formulaire de création
* L'utilisateur a bien accès à sa bibliothèque au moment du clic sur "B1"


[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US
 
* Lorsque l'utilisateur clique sur le bouton " + ", il est redirigé vers un formulaire demandant des informations afin de créer la bibliothèque
* Lorsque l'utilisateur clique sur le bouton " Créer ", une requête SQL va créer une entrée dans la table correspondante avec les informations remplies par l'utilisateur
* Lorsque l'utilisateur clique sur le bouton " Créer ", il est redirigé vers la page où se trouve les onglets de ses bibliothèques (avec la nouvelle en plus). Cette page correspond à la première maquette
* Lorsque l'utilisateur revient sur cette page, le nom de la bibliothèque doit correspondre à celui entré dans le formulaire
* Lorsque l'utilisateur clique sur l'onglet correspondant à la nouvelle bibliothèque, il doit arriver sur la page de celle-ci


## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* Le code de l'US est bien commenté
* ... ]


# Apparence / Layout

Nous n'avons pour l'instant, pas encore choisi de charte graphique.
Basiquement, les pages ou components relatifs à l'US devront ressembler aux maquettes ci-dessus

## Emplacement

Sachant que les bibliothèques ne seront accessibles seulement aux utilisateurs connectés, la connexion et un prérequis obligatoire.
Une fois connecté, l'utilisateur verra l'équivalent de la première maquette sur la page d'accueil post connexion. Le formulaire sera un pop up lui demandant les informations requises présentes sur le formulaire de la deuxième maquette.
Les onglets et nouvelles bibliothèques apparaitrons également sur la page d'accueil post connexion

## Maquettes

Les maquettes se trouvent au dessus de la page, dans la partie "Explication détaillée de la fonctionnalité"

# Dépendances techniques

## Prérequis

La création de profil et la connexion est obligatoire avant de pouvoir intégrer cette US car les bibliothèques sont liées à un profil particulier. La création de la page d'accueil sera aussi obligatoire car c'est à cet endroit que se regrouperont les onglets de bibliothèques

## Utilisation de l'API

Les endpoints ne sont pas encore définis. Il faudra néanmoins un endpoint POST afin d'envoyer les informations du formulaire dans la DB, ainsi qu'un GET afin de récupérer les bibliothèques d'un collectionneur pour l'affichage des onglets

## Librairies

Cette US nécessitera seulement la bibliothèque React, celle du CSS utilisé, ainsi que la librairie react-popup pour la création du pop up formulaire  


## Impact sur la DB

Cette US utilisera la DB en écriture. Les informations que le collectionneur intègrera dans le formulaire iront s'intégrer dans une table liée au profil du collectionneur regroupant les bibliothèques liées à ce profil

# Découpage en tâches

* Modification de la page Home afin d'y ajouter les onglets des bibliothèques déjà crées ainsi que le " + " lié à la création d'une nouvelle bibliothèque
* Création du pop up contenant le formulaire d'informations nécessaires pour la création de la bibliothèque
* Enregistrement de ces données dans le state
* Création du model / controller de création
* Création du fetch correspondant à l'envoi des données réceptionnées dans le state dans la DB à l'endroit voulu
* Test de l'envoi des données vers la DB
* Création du fetch correspondant à la récupération des données de la table des bibliothèques liée à un profil afin d'afficher les onglets de 
bibliothèques
* Test de l'affichage de l'onglet de la nouvelle bibliothèque crée
* Test de l'accès via l'onglet de la nouvelle bibliothèque crée à cette bibliothèque


+ Estimation du temps de réalisation (Pas encore évalué)