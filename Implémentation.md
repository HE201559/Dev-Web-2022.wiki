# Qualité du code

Afin que notre code soit qualitatif, nous avons utilisé une fonction de l'éditeur VSCode (nous nous sommes mis d'accord pour utiliser ceci)
Cette fonctionnalité est un linter intégré. C'est à dire qu'en quelques clics, nous avons tous, un "format on save" c'est à dire qu'à chaque sauvegarde de modification d'un fichier, ce fichier est automatiquement indenté correctement.

L'intégration continue de notre site (à chaque push sur la branche déploiement de notre github, le site est automatiquement mis à jour), comprend également un "test de syntaxe" qui nous renvoie les erreurs 

Voici un exemple de ce que le test renvoie

<a href="https://ibb.co/SvGj9y7"><img src="https://i.ibb.co/SvGj9y7/test.png" alt="test" border="0"></a>

# Bilan global de la réalisation

Le bilan global est que les user story principales sont implémentées (Sauf 10 ?).
Le site est totalement fonctionnel et les US manquantes sont des US apportant des fonctionnalités secondaires non principales au fonctionnement du site web

## Historique des fonctionnalités

Nous avons suivi l'ordre des US pour l'intégration des fonctionnalités ( sauf 10 ?à

[Descriptions des fonctionnalités réalisées aux différentes étapes du projet (ex : MVP, sprint 1, ...), type "release notes"]

Le trello détaille les US qui ont été terminées par date de coaching

[Trello](https://trello.com/b/aherZsqA/projetweb-2022)

## Historique de conception

[Explications de l'évolution éventuelle des choix de conception au cours du projet.  Par ex : Changement d'architecture, modification de certains choix technologiques, refactoring approfondi, ... ]

Nous avons tout d'abord modifié l'apparence globale, le choix fait avant la réalisation du projet n'était pas du tout optimal

Nous avons également choisi de ne plus utiliser SASS en tant que technologie css mais d'utiliser Bootstrap. Le fait que nous nous sommes retrouvés à deux au lieu de quatre nous a dirigé vers une technologie que nous connaissions tous les deux dans le but de ne pas "perdre de temps" à apprendre une technologie css

Nous sommes conscient que l'apprentissage du SASS aurait pu nous être bénéfique, mais le manque d'effectif nous a obligé a faire certains choix pour que l'avancement sois à jour avec les coachings

## Bugs résiduels / dette technique

Nous n'avons pas vu ou détéctés de bugs techniques au cours de nos différents tests

Il y a cependant des pistes d'améliorations non négligeables que nous n'avons hélas par eu le temps de mettre en place suite à la division par deux du nombre de participants au projet.

Sécurité : 
* Mise en place d'une authentification à l'aide de token
* Sécurisation de la page administrateur (à faire via la création d'un utilisateur admin)
* Le certificat SSL est autosigné, l'https peut ne pas s'afficher suite à cela (il est bien appliqué au frontend est au backend)

US : 
* Intégrations de l'ajout d'image par objet (pas encore intégrée car le moyen d'envoyer les images vers la DB ne correspondait pas avec un format BLOB)

# Bilan des implémentations individuelles d'US

## Bilan [Florian Degives]

[US 6](https://github.com/HE201559/Gestion-Collection-DevWeb3/wiki/US-6-:-En-tant-que-collectionneur,-je-souhaite-pouvoir-ajouter-des-objets-%C3%A0-ma-biblioth%C3%A8que-afin-de-la-compl%C3%A9ter.-Victor-Cotton) 

### But

Le but de cet US était de pouvoir ajouter des objets dans une bibliothèque.

### Réalisation

Cette US a commencée par la création de tables en DB permettant de stocker les objets.
J'ai ensuite créer une page (ajoutObjet.js) qui contient un formulaire avec les informations à remplir afin d'ajouter un objet.
Les champs de ce formulaire doivent être remplis, du type voulu ( double pour le prix, date pour la date et string pour le reste) afin que la requête soit envoyée, au cas échéant une alerte apparaît à l'écran
Au niveau des restrictions, suite à un manque au niveau de la description textuelle de cette US, j'ai choisi de limiter la taille en fonction des tailles attribuées dans la DB (varchar 100 pour tous les champs, sauf date et prix)
La date est également bloquée à la date du jour et les dates antérieures

Une fois le formulaire rempli, le clic sur le bouton d'envoi déclenche une fonction contenant deux fetch : 

Un vers cette route : 
https://176.96.231.198:5000/ajoutObjetTbBiblio

L'autre vers celle-ci : 
https://176.96.231.198:5000/ajoutObjetTbObjets 

Le premier fetch va envoyer certaines données dans la table tb_Bibliotheque, permettant de créer l'objet.
Cette table établi le lien entre un objet et sa bibliothèque

Le second va envoyer tous les détails (prix, état,...) de l'objet dans la table tb_Objets
Cette table va contenir les informations introduites dans le formulaire par le créateur de l'objet

Cette division permet d'éviter toute redondance. Sans celle-ci, ma table d'objet contiendrait des champs identiques et cela créerait une redondance dans cette même table. Ayant voulu éviter ce problème, j'ai donc divisé cette table en deux distinctes.

Le chemin global des requêtes est celui-ci : 

frontend -> fetch -> route -> controller -> model -> DB

[routes](https://github.com/HE201559/Gestion-Collection-DevWeb3/blob/main/gestionnaire/routes/routes.js)

[controller](https://github.com/HE201559/Gestion-Collection-DevWeb3/blob/main/gestionnaire/controller/bibliotheques.controller.js)

creationObjetTbBiblio / creationObjetTbObjets

[model](https://github.com/HE201559/Gestion-Collection-DevWeb3/blob/main/gestionnaire/model/bibliotheques.model.js)

creationObjetTbBiblio / creationObjetTbObjets également


Les informations du formulaires suivent donc ce chemin précis afin d'être inséré comme données dans nos tables.

En terme de problèmes rencontrés, j'ai eu un soucis au niveau de la récupération des donnes du body de mon fetch. Les donnes étaient envoyées avec les bons éléments (les valeurs des champs des formulaires du frontend), mais récupérées en "undefined".
Le soucis était que les données étaient modifiées sur le chemin, et qu'elle avaient changé de format et n'était pas récupérées en JSON.
Dans les anciennes versions de réact, nous pouvions utiliser un body parser dans app.js. Actuellement, nous devons le créer dans routes.js et l'appliquer sur chaque requete POST comme ceci : 

app.post("/ajoutObjetTbObjets", **jsonParser**, bibliotheques.creationObjetTbObjets);

## Bilan [Jarod]
[US 10](https://github.com/HE201559/Gestion-Collection-DevWeb3/wiki/US-10-:-En-tant-que-collectionneur,-je-souhaite-pouvoir-cr%C3%A9er-une-template-avec-les-cat%C3%A9gories-que-je-souhaite-int%C3%A9grer-un-objet-de-ma-biblioth%C3%A8que-afin-de-pouvoir-ajouter-un-nouveau-champ-unique-a-un-objet.-Nuno-De-Sousa-Ferreira)

### But

Le but de l'us est de permettre aux collectionneurs de créer leurs propre catégorie personnalisée.

### Réalisation

Cette US fait partie de l'interface d'un objet, un bouton permet aux collectionneurs de rajouter un champ personnalisé a un objet. Ce bouton déclenche un pop up qui demande a l'utilisateur le nom du champ personnalisé et et la valeur qu'il veut ajouter, un bouton permet d'envoyer ces donnés au back en via le controller qui l'envoie ensuite à la DB grace au model.

La requête est la suivante : 

https://176.96.231.198:5000/ajoutModele/"idObjetModele"

L'us contient aussi l'affichage des champs personnalisé dans les cartes des objets qui en contiennent grace à la requête suivante : 

https://176.96.231.198:5000/findChampsPersos

Un tri va alors être effectuer pour savoir a quelle carte va quel champ personnalisé. Ces champs seront alors afficher comme si ils étaient des champs obligatoire. 
... 
