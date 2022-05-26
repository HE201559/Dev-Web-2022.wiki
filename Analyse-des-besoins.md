# Description générale du projet

1. Contexte

Dans le cadre du projet de Développement Web III, nous avons proposé à un client si cela l'intéresserait que nous lui créons un site web permettant la gestion de sa collection de cartes Pokémons. Ce site aurait pour but de pouvoir gérer une quelconque collection ( ici de Pokémons car c'est la collection du client ). Ce site permettrait autant de gérer une collection, que permettre le calcul de gain/perte lors de l'achat revente de tout objet.

Ce site permettrait donc à un utilisateur de créer une ou plusieurs collections (le nom de cette collection choisi par l'utilisateur permet d'identifier cette collection)

Dans chaque collection, l'utilisateur pourra y ajouter un ou plusieurs objets, détaillés ou non

2. Présentation du client et de son domaine d'activité

Ce client est un étudiant d'une vingtaine d'années ayant un kot à LLN. Ses études se déroulent en comptabilité.

3. Description du besoin

Il est assez simple de gérer une collection lorsque celle-ci se compose de quelques objets, mais lorsqu'il y en a des centaines, c'est beaucoup plus compliqué. Notre client a besoin, d'une application web lui permettant d'optimiser sa gestion de collection, autant pour la partie stockage à grande échelle, que pour la partie achat/revente.

4. Objectif / valeur ajoutée du projet pour le client

Son besoin était que celui-ci essaye d'améliorer sa collection, mais il fait de l'achat revente de cartes Pokémons. Ce qui implique qu'il faut compter son nombre d'exemplaire afin de ne pas revendre une carte unique, cela implique également de pouvoir compter ses gains / pertes. 

5. Contraintes

L'utilisation du site doit être simple, intuitif. On doit également pouvoir s'y retrouver facilement si un client a un grand nombre de collections ou objets dans une collection. Graphiquement parlant, le site n'a pas de contraintes.

# Contacts avec le client

1. Organisation des interactions

Nous sommes dans la possibilité d'avoir, avec le client, un rendu mensuel si nous le désirons

2. Compte-rendu des contacts avec le client

Pour l'instant, nous n'en avons eu que un seul, lors de la proposition de projet à celui-ci, afin de lui expliquer en quoi cela consiste.

3. Compte-rendu des contacts avec le client


| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|  7 février   | Généralités du projet | Acceptation client |
|  4 mai       | Avancement du projet  |   Voir ci-dessous  |
| 20 mai       | Présentation projet   |   Voir ci-dessous  |

Compte rendu du 7 février : 

Proposition du projet au client. Etant un collectionneur de cartes Pokémon dirigée vers l'achat revente, le client trouve que le site a un potentiel.


Compte rendu du 4 mai : 

Globalement positif, les fonctionnalités sont ok pour lui, son but étant de gérer une collection Pokémon avec une optique d'achat revente. Le calcul des bénéfices par carte et global permet une bonne vision des bénéfices / pertes

Mieux si possibilité d'intégrer une image pour les objets (prévu mais pas encore fonctionnel)

Visuel des formulaires à revoir 

Compte rendu du 20 mail : 

Le client est content du rendu de l'application, le visuel lui convient beaucoup mieux et il apprécie globalement l'entièreté du site
Il explique aussi que l'utilisation est assez simple et intuitive
Il apprécie également le calcul des bénéfices (ou pertes) par rapport à sa collection car de base il le fait sur papier (quand il n'oublie pas de noter)

Le seul petit bémol est que dans cette version de l'application, il n'est pas encore possible d'ajouter des images (je lui ai montré ce que ça pouvait donner et il apprécie mettre une image sur une carte ou un objet)

Mis à part cela, le client est content du rendu global du gestionnaire de collection et m'a dit qu'il pourrait totalement l'utiliser


# [Backlog](https://github.com/HE201559/Gestion-Collection-DevWeb3/wiki/Backlog)

# Conception de l'UI

1. Présentation des principes de conception UI/UX 

Le fait de gérer une collection de fait en général dans une ambiance calme, relaxante.
Le but de ce site est donc de fournir une utilisation simple (axée utilisateur), tout en fournissant une ambiance calme
La navigation est simple et intuitive (commentaire du client), et "il ne faut pas passer par 40 étapes pour pouvoir commencer à gérer ses collections"
L'utilisateur a le choix sur beaucoup de choses.

Un piste d'amélioration que nous n'avons hélas pas eu le temps de mettre en place est la modification des données ( par exemple changer le nom de sa bibliothèque )

En terme de tests d'utilisation, un test a été fait par Mr Van Dormael ainsi que notre client

2. Design 

Nous n'avions que très peu de restrictions au niveau du design, la seule chose demandée était une ambiance "calme" 
Nous avons donc pris en compte cette remarque afin de conceptualiser le site comme demandé 

## Structure du site  
La seule contrainte graphique est que l'ergonomie du site doit pousser celui-ci à être simple d'utilisation. Au niveau des couleurs, le site doit être un site vivant, mais professionnel, Une remarque importante est que celui-ci reste dans une ambiance "zen".

En terme de CSS, nous utilisons Bootstrap et n'avons donc pas de feuilles de styles externes mis à part celle de App.js pour que l'affichage s'adapte à la taille des écrans


