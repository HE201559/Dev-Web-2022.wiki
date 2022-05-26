# Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

### Tests d'intégration :  

Pour les tests d'intégration, nous avons utilisé Postman afin de créer un scénario partant de la création de compte d'un utilisateur.

J'ai utilisé Postman car c'est un outil avec lequel l'on peut créer sans trop de difficultés des scénarios. Une fois appuyé sur "RUN", les tests s'exécutent automatiquement et il est possible d'avoir des réponses détaillées des requêtes faites vers l'API.

Postman permet également de générer des tests et ensuite de les exporter au format JSON afin de les ajouter dans le code de l'application

Une démonstration de ces tests a été montrée est expliquée lors d'un coaching avec Monsieur Van Dormael

## Tests unitaires : Bilan

[A indiquer : 
- le nombre de test, 
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
]

## Tests d'intégration [Florian Degives] : Bilan 

Ce scénario contient 4 parties : 

* La création d'un utilisateur test
* La simulation de connexion de cet utilisateur
* La suppression de son compte
* Un test vérifiant que le compte n'existe plus

La totalité de ce scénario contient 11 test, permettant de vérifier la vitesse de réponse, le code de réponse (200), les valeurs renvoyées, le type retourné

Voici un screenshot des tests réalisés 

<a href="https://ibb.co/4gFzp6G"><img src="https://i.ibb.co/4gFzp6G/testinteg.png" alt="testinteg" border="0"></a>

Voici le lien vers la page de test : 

[Tests d'intégration](https://github.com/HE201559/Gestion-Collection-DevWeb3/blob/main/gestionnaire/tests%20int%C3%A9gration/Tests%20integration.postman_collection.json)

## Tests end-to-end : Bilan 

[Idem] 

## Bilan général des tests

[Analyse de la qualité de la validation du projet]

# Tests individuels

## Florian Degives

[Bilan personnel de la réalisation des tests de l'US implémentée. ]

J'ai réalisé les test d'intégration, ceux-ci couvraient 4 US différentes, les détails de ces tests sont ceux expliqués au dessus

[Tests d'intégration](https://github.com/HE201559/Gestion-Collection-DevWeb3/blob/main/gestionnaire/tests%20int%C3%A9gration/Tests%20integration.postman_collection.json)

