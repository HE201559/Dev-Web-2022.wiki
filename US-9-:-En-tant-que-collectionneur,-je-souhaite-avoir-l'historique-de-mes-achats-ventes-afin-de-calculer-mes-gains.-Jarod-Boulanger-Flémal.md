

# Description, intérêt et objectif

L’intégration de cette US permettra au collectionneur d'avoir un historique de leurs achats et vente tout ce-ci dans le but de calculer les gains totaux de la que pourra rapporter la collection.
Pour ce faire l'utilisateur au accès a 5 colonnes : 
* Prix d'achat : ici le collectionneur introduira le prix d'achat de l'objet.
* Date d'achat : ici le collectionneur introduira la date d'achat de l'objet.
* Prix de reventes : ici le collectionneur introduira le prix de revente de l'objet.
* Date de reventes : ici le collectionneur introduira la date de revente de l'objet.
* Gains : champ compléter automatiquement si les deux champs prix d'achat et prix de revente on bien été complété.

En plus de ces colonnes le collectionneur pourra voire ces gains totaux calculer automatiquement en dessous de la colonne gains a la dernière ligne de la bibliothèque.

Aucun de ces champs ne sont obligatoire, l'utilisateur pourra les compléter si il le souhaite. 
 


# Critères d'acceptation


## Validations fonctionnelles spécifiques à la US

* Toutes les colonnes sont bien accessible dans la bibliothèque.
* Les champs compléter sont bien transmis et charger depuis la DB.
* Le gain sera calculer automatiquement. 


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

Normalement aucun.

## Librairies

Cette US nécessitera seulement la bibliothèque React.

## Impact sur la DB

Normalement aucun sauf si l'on se rend compte qu'il serait meilleur de stocker les résultat dans notre db, dans ce cas il utiliserai la db en écriture et lecture. 

# Découpage en tâches

- De trouver et d’utiliser une api qui permettra de connaître le prix de chaque article.
- L’implémentation de ce module dans le module principal du site. Cette api devrait 
rendre un prix sur basse du nom de l’article
- De gérer les erreurs qui dans le cas de l’api est que si elle ne trouve rien ou ne 
fonctionne pas (exemple : time out), « pas de valeur de référence trouver » sera 
affiché.

Tout ceci devrait prendre 15 heures.

