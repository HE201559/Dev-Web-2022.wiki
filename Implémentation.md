# Qualité du code

[Explication des conventions de codage, description des outils de "linting" et de tout ce qui a été mis en place pour s'assurer de la qualité du code produit.]

# Bilan global de la réalisation

## Historique des fonctionnalités

[Descriptions des fonctionnalités réalisées aux différentes étapes du projet (ex : MVP, sprint 1, ...), type "release notes"]

## Historique de conception

[Explications de l'évolution éventuelle des choix de conception au cours du projet.  Par ex : Changement d'architecture, modification de certains choix technologiques, refactoring approfondi, ... ]

## Bugs résiduels / dette technique

[Description des éventuels "éléments défecteux" identifiés, à corriger dans des versions ultérieures. Pointez éventuellement vers les "issues" de votre repo si ces dernières sont claires et bien organisées.]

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
http://localhost:5000/ajoutObjetTbBiblio

L'autre vers celle-ci : 
http://localhost:5000/ajoutObjetTbObjets 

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

## Bilan [nom étud. 2]

... 
