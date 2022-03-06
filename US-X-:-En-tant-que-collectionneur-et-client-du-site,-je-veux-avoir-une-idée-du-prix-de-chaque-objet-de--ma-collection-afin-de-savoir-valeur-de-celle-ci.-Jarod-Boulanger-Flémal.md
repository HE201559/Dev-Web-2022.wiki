[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

L’intégration de cette US permettra au client de se rendre compte de la valeur de chaque 
objet de sa collection et de se faire une idée de sa valeur globale.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

L’US sera validée lorsqu’un client pourra voir automatiquement le prix de ces articles après 
les avoir ajoutés dans une bibliothèque.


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
Cette fonctionnalité sera visible sur le site depuis la bibliothèque du client dans la colonne 
« prix article en € » présente sur la ligne ou est indiquée l’article.

## Maquettes

![image](https://user-images.githubusercontent.com/92374656/156928988-dbbcadfc-bf50-4eb3-8148-ce08de140cf4.png)

# Dépendances techniques

## Prérequis

L'interface de la partie collection du site et la base de donnée devront être réalisées au préalable. 

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]

# Découpage en tâches

- De trouver et d’utiliser une api qui permettra de connaître le prix de chaque article.
- D’implémentation de ce module dans le module principal du site. Cette api devrait 
rendre un prix sur basse du nom de l’article
- De gérer les erreurs qui dans le cas de l’api est que si elle ne trouve rien ou ne 
fonctionne pas (exemple : time out), « pas de valeur de référence trouver » sera 
affiché.

Tout ceci devrait prendre 15 heures.

