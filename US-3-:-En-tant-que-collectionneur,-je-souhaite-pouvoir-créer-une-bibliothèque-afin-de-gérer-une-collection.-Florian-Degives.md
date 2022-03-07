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