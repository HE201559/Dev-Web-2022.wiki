# Seconde session
## Base de données
### Voici sont schéma:


![DiagramDB](https://user-images.githubusercontent.com/92374656/185138506-a20d6e06-188f-4052-af5a-d779cf96f415.png)


## Structure pour Template:

### Table tb_Template:
* La clé primaire est id_Template qui permet de donné un identifiant unique, auto incrémenter.
* La clé étrangère id_Bibli est liée à la clé primaire de tb_UsersBiblio.biblioId et est configurée en cascade.
* nom_Template contient le nom de la Template.  

### Table tb_DonneesTemplate:
* La clé étrangère est idObjet est liée à la clé primaire de tb_Bibliotheque.idObjet et est configurée en cascade.
* La clé étrangère id_Template est liée à la clé primaire de tb_Template.id_Template et est configurée en cascade.
* donneesTemplate contient la donnée de liée à la bibliothèque et à l'objet. 

# Première session
# Architecture 


<a href="https://imgbb.com/"><img src="https://i.ibb.co/Yp0df0N/archio.png" alt="archio" border="0"></a>


Le dossier gestionnaire est le dossier général qui va contenir l'entièreté du projet.
Le sous dossier client, est le dossier qui va contenir tout l'aspect frontend du site, il contient un dossier src, qui va contenir tous les components qui seront créer durant le projet.

La partie backend, server.js, se trouve directement à la racine du dossier gestionnaire. 

Les dossiers node module contiennent les modules installés pour le bon fonctionnement de l'application.

Une fois le backend et le frontend fonctionnels, ceux-ci communiqueront via des requêtes (fetch GET/POST/UPDATE), qui permettront de mettre à jour les informations demandées/nécessaires pour la demande du client.

Ces communications se feront à l'aide de model/controller/routes, les models contiendront la/les requêtes sql permettant de déterminer l'action à exécuter et le controller assurera son bon fonctionnement.  Les routes permettront d'indiquer au fetch dans le frontend le chemin qu'il doit emprunter afin de se retrouver dans l'exécution de l'action que l'on lui demande en backend (lié aux model/controller/routes, la route est spécifiée dans le fetch).

Exemple : Un client souhaite ajouter une carte Pokémon à sa collection, il clique sur le bouton "Ajouter un objet", il rempli le formulaire avec les données qu'il souhaite (nom, date, image,...). Au moment de la validation, une requête est ici envoyée vers le serveur, à l'aide d'un fetch POST (un model/controller/route est crée pour l'exécution de cette requête), ce qui va permettre d'envoyer les données dans la database.
Une fois les données envoyées, un update du frontend sera fait automatiquement et la nouvelle carte pourra apparaître.

# Backend

**[Technologie choisie]**

Nous avons choisi d'utiliser Node JS, car celui-ci va nous permettre de gérer le grand nombre de requêtes et donc améliorer les performances du site. Il va également être utile grâce à l'intégration simple d'une API Rest à notre code. L'utilisation d'un framework en JS permettra également d'avoir des "switchs" plus simple entre la syntaxe frontend et backend

1. Justification du choix 


### Node JS 

#### Avantages : 

* Utilise Javascript ( lien avec React JS )
* Documentation large
* Facilement utilisable avec API Rest
* Peut gérer un grand nombre de connections simultanées (Asynchrone)

#### Inconvénients : 

* Peut ne pas fonctionner si consommation CPU trop élevée
* Utilise trop de ressource si application web avec grosse database relationnelle


### Flask

#### Avantages : 

* Testing intégré au framework
* Léger

#### Inconvénients : 

* Sécurité (modules) développé par d'autres développeurs (pas des développeurs flasks)
* Temps de requête plus long si le nombre est élevé


### Symfony

#### Avantages : 

* Développé par SensioLabs (Développeurs avec 13 ans d'expérience)
* Peut être customisé selon les besoins (Full stack / brick by brick / micro framework)
* Librairies simples à utiliser
* Riche en fonctionnalités


#### Inconvénients : 

* Communauté petite
* Peu de solutions aux problèmes 
* Problèmes de performances selon les versions

Sources : 
* https://www.toptal.com/nodejs/why-the-hell-would-i-use-node-js#:~:text=PROXY-,Node.,data%20from%20multiple%20source%20points.
* https://www.monterail.com/blog/flask-vs-django#:~:text=Why%20is%20Flask%20good%3F,features%20you%20don't%20use.
* https://www.techcronus.com/blog/reasons-to-use-symfony-framework-with-features-advantages/#:~:text=Symfony%20is%20supported%20by%20SensioLabs,well%20tested%20with%20regular%20updates.
* https://www.trustradius.com/products/symfony/reviews?qs=pros-and-cons


2. Organisation du code

Les fichiers relatifs au backend se trouvent à la racine même du dossier global du projet. 
Elle contient : 

* Un fichier server.js
* Un dossier routes qui va contenir un dossier routes.js qui contiendra les routes permettant l'ajout/suppression/modification des infos dans la DB (exemple de route permettant la création d'une bibliothèque : app.post("/creationbibliotheque", bibliotheque.create);
* Un dossier controller qui va contenir les controllers 
* Un dossier model qui va contenir les models

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

Pour l'instant ce n'est qu'une requête HTTP permettant de créer un serveur qui écoute sur le port 5000


# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

Nous devons encore discuter de ce que nous allons utiliser. 
Une possibilité est Swagger, un de ses grands avantages est qu'il génère automatiquement la documentation de l'API, ce qui soulage le travail des développeurs.
En outil de test, nous utiliserons Postman

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : [Technologie choisie]

Nous avons choisi d'utiliser MySQL, car premièrement nous avons besoin du coté relationnel pour notre projet. Ensuite, cette base de donnée est actuellement la plus rapide et évolutive. La documentation fournie sur le site officiel est également très large et sa communauté nous permet de résoudre les problèmes éventuelles rapidement.

1. Justification du choix 

### MySQL : 

MySQL est de nos jours, le système de gestion de base de donnée la plus utilisée, juste derrière Oracle 11G

#### Avantages : 

* Très simple à déployer et utiliser
* Peut être configurée avec la majorité des langages
* Sécurité élevée suite aux "couches de données sécurisées" et à l'encryption des mots de passes utilisateurs
* La plus rapide et évolutive des base de données actuelles

#### Inconvénients : 

* Ne supporte pas les bases de données de type réseaux sociaux (Trop relationnel)
* Limité dans les fonctionnalités (voir les jointures)
* Possédé par Oracle

### MongoDB : 

MongoDB est une base de donnée qui stocke les données dans des documents de type JSON. N'utilisant pas de coté relationnel, chaque table est contenue dans un document n'ayant aucun lien avec un autre. 

#### Avantages : 

* Supporte un très grand nombre de données
* Stocke les données dans des documents => récupération simple et rapide
* Equipe de support de bonne qualité
* Fréquence de déploiement de nouvelles fonctionnalité élevée

#### Inconvénients : 

* N'utilise pas le coté relationnel (n'est pas un désavantage en lui même, mais dans notre cas, oui)
* Beaucoup plus lent si on veut essayer d'utiliser des aspects du coté relationnel


### Oracle 11G : 

Oracle 11G est la base de donnée fournie par Oracle, elle est actuellement la plus utilisée à des fins commerciales professionnelles 

#### Avantages : 

* Beaucoup de fonctionnalités
* Permet de créer une base de donnée sur mesure en fonction des besoins

#### Inconvénients : 

* Ne supporte pas les bases de données de type réseaux sociaux (Trop relationnel)
* Redevance pour l'utilisation du programme
* Demande un apprentissage concret pour l'utiliser d'une manière correcte

Sources : 

* https://www.integrate.io/blog/which-database/
* https://analyticsinsights.io/mongodb-avantages-inconvenients/
* https://www.saloninnovationsinc.com/N86xXG1g/
* http://www.ordinateur.cc/Logiciel/Logiciel-de-base-de-donn%C3%A9es/112879.html#:~:text=Un%20des%20avantages%20potentiels%20de,s'adapter%20%C3%A0%20vos%20besoins.
* https://askcodez.com/les-inconvenients-de-mysql-par-rapport-a-dautres-bases-de-donnees.html


2. Diagrammes

<a href="https://ibb.co/Jq0mXRP"><img src="https://i.ibb.co/Jq0mXRP/diagramme.png" alt="diagramme" border="0"></a>

Ce diagramme contient quatres tables

* tb_Users : Contient les informations à propos des utilisateurs (Dont les Id Autoincrémentés) Contient une PK (Id)

* tb_UsersBiblio : Contient les ID des Utilisateurs et ceux des bibliothèques (Id Autoincrémenté), permet de faire le lien entre un utilisateur et ses bibliothèques

Un utilisateur peut avoir plusieurs bibliothèques mais une bibliothèque ne peut appartenir qu'à un seul utilisateur

Contient une Fk_User_UserBiblio faisant référence à la colonne id de la table tb_Users 
Contient une PK biblioId

* tb_Bibliotheque : liste des bibliothèques avec les objets listés avec leurs ID (Autoincrémentés)

Une bibliothèque peut contenir plusieurs objets mais un objet ne peut être que dans une seule bibliothèque

Contient une FK fk_UserBibli_Bibli faisant référence à la collone biblioId de la table tb_Users_Biblio

* tb_Objets : Table contenant les informations remplies par le collectionneur à propos de ses objets. Tous les critères de description y sont retrouvés (prix, age, date,...) mais peuvent être null en fonction de si l'utilisateur souhaite utiliser ce critère de description ou non.

Contient une FK fk_Biblio_Objet faisant référence à la colone idObjet de la table tb_Bibliothèque


# Frontend 

**[Technologie(s) choisie(s)]**

Nous avons choisi d'utiliser React

1. Justification du choix du framework JS

Nous avons choisi d'utiliser React car les components et le state seront des fonctionnalités utiles pour notre application. Une raison supplémentaire et le simple fait qu'il soit le framework le plus utilisé actuellement. Ce qui indirectement, amène une source de documentation et de résolution de problèmes très vaste. React est également utile car celui-ci se combine bien avec un framework css tel que boostrap ou sass.

### React : 

C'est une librairie JS créée par Facebook. Il est le framework actuellement le plus téléchargé et le plus utilisé pour la conception de larges sites web. 

#### Avantages : 

* Facilement adaptable au style responsive (approche native)
* Assez simple d'apprentissage et prise en main rapide
* Peut modifier des données sans devoir refresh la page à l'aide du state
* Utilise des components réutilisables

#### Inconvénients : 

* Demande un bon niveau en Javascript
* Simple à apprendre et prendre en main, mais long à maitriser totalement
* Demande une compréhension du modèle MVC 

### AngularJS : 

C'est le framework frontend de Google basé sur TypeScript utilisé autant pour des sites web que pour des applications mobiles.

#### Avantages : 

* Le framework utilise une synchronisation constante model/view, ce qui permet d'observer immédiatement les changements visuels
* Utilise des components réutilisables
* Grande communauté d'utilisateurs, ce qui permet de régler les problèmes plus rapidement


#### Inconvénients : 

* Difficile à apprendre et prendre en main suite à sa large variété de fonctionnalités
* Complexe et demande beaucoup de temps à maitriser
* Peut faire "lag" les très grosses applications


### VueJS : 

C'est un framework qui combine les meilleurs fonctionnalités d'autres frameworks pour être complet et simple d'utilisation. Il est utilisé autant pour faire des grandes et petites applications web.

#### Avantages : 

* Simple d'apprentissage
* Documentation détaillée
* Utilisable autant pour des petites et grosses applications web
* Syntaxe simple et logique en terme compréhension


#### Inconvénients : 

* Ne fournit pas autant de fonctionnalités que React ou Angular
* Communauté faible, moins simple de trouver une solutions à un problème
* Beaucoup de documentation en chinois


Sources : 

* https://angularjs.org/
* https://ibracilinks.com/blog/quest-ce-que-reactjs-et-pourquoi-devrions-nous-utiliser-reactjs#:~:text=React%20permet%20aux%20d%C3%A9veloppeurs%20de,la%20vue%20du%20mod%C3%A8le%20MVC.
* https://www.monocubed.com/blog/best-front-end-frameworks/#:~:text=The%20most%20popular%20front%2Dend,js%2C%20Backbone.
* https://technostacks.com/blog/best-frontend-frameworks/


2. Justification du choix pour la mise en oeuvre du CSS (Framework?)  

### Sass (scss)  

Concernant le framework CSS, nous avons opté pour la solution suivante : Sass.  
Sass est un préprocesseur CSS qui étend les caractéristiques standard de CSS en introduisant les avantages d'un langage de programmation de base.  
Il permet entre autre d'utiliser des variables, des opérations mathématiques, des mixins, des boucles, des fonctions, des imports et d'autres fonctionnalités intéressantes qui rendent l'écriture CSS beaucoup plus puissante.  
De plus, il peut s'implétenter selon un "design pattern 7 in 1". Divisé en 7 dossiers et un fichier général, il offre une clarté dans le code et fait partie des bonnes pratiques d'utilisations. Pour plus d'informations selon cette implémentation, se référer [7-1 Sass architecture](https://www.learnhowtoprogram.com/user-interfaces/building-layouts-preprocessors/7-1-sass-architecture) 


[RECTIFICATION]

De base, nous voulions utiliser SASS, sauf que nous nous sommes retrouvés à deux au lieu de 4, et la personne connaissant SASS et sensée nous introduire à ce framework a décidé d'arrêter le projet.
React permettant d'intégrér code et CSS dans la même page en utilisant le framework Bootstrap, nous avons décidé de nous rediriger vers cette technologie 


3. Organisation du code

<a href="https://ibb.co/r2D2WYC"><img src="https://i.ibb.co/r2D2WYC/architechture.jpg" alt="architechture" border="0"></a><br>

L'entièreté du frontend du site se trouve dans le dossier client. Dans ce dossier, se trouve le dossier src, qui va contenir des sous dossiers (par exemple img, components). Ces sous dossiers seront les filaments, les pages de notre site, qui une fois mis ensemble, formeront notre site web.
Il contient également le fichier app.js qui permet le lancement de l'application web

4. Apparence

Ayant mis en place l'intégration continue au niveau frontend, l'avancement de l'apparence de l'application peut se faire directement en cliquant sur ce lien

[Site web](https://gestionnaire-collection.netlify.app/)

5.  Fonctionnement

Le fonctionnement de la fonctionnalité d'ajout d'un objet a été expliqué par Florian Degives lors d'un coaching avec Mr Van Dormael