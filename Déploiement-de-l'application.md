# second session update
# Choix du serveur d'hébergement

* **Nom de domaine**: Le nom de domaine a été acheté chez OVHcloud car c'est dernier fournisse un nom facilement et ne sont pas très cher (1,20€ la première année pour l’adresse [ucollect.fun](ucollect.fun)).
* **Serveur Fontend**: Ce dernier ce trouve aussi chez OVHcloud car c'est eux qui propose le meilleur rapport qualité prix (3,63€ pour 1 cœur virtuelle et 2 Go de Ram) et que j'ai déjà un nom de domaine chez ces derniers.
* **Serveur Backend**: Le serveur nodejs est hosté chez DigitalOceon car il propose de vous créer pour 5$ par mois un serveur nodejs déjà configuer (certificat ssl inclus) avec 1 cœur virtuelle et 512 Mo de Ram.
* **Serveur de base de donnée**: Le serveur mariaDB est lui aussi chez DigitalOcean (dans le même datacenter d'Amsterdam) pour que les requêtes SQL puisse être les plus rapide possible. Il se trouve sur un VPS équipé de 1 cœur virtuelle et 1 Go de Ram pour 6$ par mois(j'ai reçu 100$ de crédits DigitalOcean grace au student pack GitHub).



# Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

## Frontend 

Le frontend est déployé à l'aide de [Netlify](https://app.netlify.com)
C'est un service permettant d'héberger de base des sites webs statiques. 
Pour le déploiement, il se fait via le github. Netlify interroge notre github pour avoir accès au code, nous devons indiquer le chemin vers le folder client (ici gestionnaire/client) pour que le site puisse faire le déploiement

Il permet également plusieurs choses : 
* https inclus 
* modification du nom de domaine possible
* Intégration continue (ici parametrés pour qu'un déploiement se fasse à chaque push sur la branche déploiement du github)

## Backend

Le backend est déployé avec l'image docker officiel de node sur les VPS donné a disposition dans le cadre du cours d'adminisatration des réseaux II.

Une sécurisation HTTPS a été implémenté avec un certificat auto signé.

Voici le lien pour ce dernier : https://176.96.231.198:5000/

La configuration du docker file est disponible [ici](https://github.com/HE201559/Gestion-Collection-DevWeb3/blob/deployment/gestionnaire/Dockerfile) .

#Prmemière session
# Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

Le frontend est déployé avec Netlify, un service totalement gratuit qui permet d'héberger le frontend de sites webs. La seule chose payante est le nom de domaine si nous voulons le personnaliser

# Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

## Frontend 

Le frontend est déployé à l'aide de [Netlify](https://app.netlify.com)
C'est un service permettant d'héberger de base des sites webs statiques. 
Pour le déploiement, il se fait via le github. Netlify interroge notre github pour avoir accès au code, nous devons indiquer le chemin vers le folder client (ici gestionnaire/client) pour que le site puisse faire le déploiement

Il permet également plusieurs choses : 
* https inclus 
* modification du nom de domaine possible
* Intégration continue (ici parametrés pour qu'un déploiement se fasse à chaque push sur la branche déploiement du github)

## Backend

Le backend est déployé avec l'image docker officiel de node sur les VPS donné a disposition dans le cadre du cours d'adminisatration des réseaux II.

Une sécurisation HTTPS a été implémenté avec un certificat auto signé.

Voici le lien pour ce dernier : https://176.96.231.198:5000/

La configuration du docker file est disponible [ici](https://github.com/HE201559/Gestion-Collection-DevWeb3/blob/deployment/gestionnaire/Dockerfile) .
