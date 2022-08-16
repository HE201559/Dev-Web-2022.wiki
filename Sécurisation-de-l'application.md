# Analyse de la sécurité
# Mise à jour seconde session
**Voici les point qui ont changé par apport à la première session**:
1. Le Frontend est équipé d'un certificat SSL créé avec ZeroSSL et lier avec le domaine ucollect.fun .
2. Le Backend est équipé d'un certificat SSL créé automatiquement par DigitalOcean.
2. Il est uniquement possible de se connecter en root a la DB via un tunnel SSH et ça clé RSA associée(comme pour la première session tout les VPS exige leurs clé RSA associé pour s'y connecter).
3. Les information utilisateur stocker localement sont à présent crypter.


## Biens à protéger

* Le code
* La DB
* les serveurs (Front end, API et DB)

## Risques

### Le code
* Divulgation de mot de passe.
### les serveurs (Front end, API et DB)
* Connection au serveur.
* Spam pour créé un déni de service.
* Echange des données du front end et de l'API en HTTP.
### La DB
* Spam de la DB pour si connecter.   
### Infection du serveur
* Ajout de fichiers contaminés directement sur le serveur



## Contre-mesures
### Divulgation de mot de passe dans le code
*  Mot de passe remplacer par des asterisks. 
### Connection au serveur
* Changement du port SSH du serveur.
* Connexion en SSH uniquement avec la clé public.
* Mise en place d'un par-feu.
* Mise en place de Fail2ban.
### Spam pour créé un déni de service
* Mise en place de Fail2ban.
### Spam de la DB pour si connecter
* Désactivation de l'utilisateur root et création d'un utilisateur remote qui n'a que les droits necessaire pour le bon fonctionnement de l'API.
* Mot de passe fort.
* Mise en place de Fail2ban.
### Echange des données du front end et de l'API en HTTP
* Le front end est hébergé chez Netify qui fournit une connexion sécurisé HTTPS.
* L'API est en HTTPS mais avec un certificat auto signé par mes soins.
### Infection du serveur
* Mise en place de clamav
 


## Suivi de la sécurisation

Nous utilisons Docker ce qui permet d'isoler chaque service, nous nous connectons donc sur ces containers pour y voir les logs.   

# Validation de la sécurité

Pour la validation de la sécurité nous effectuons un scan avec l'outils Clamav qui est un logiciel anti-virus open source financé par Cisco.
Il nous permet de scanner le VPS pour vérifier qu'aucun fichier malveillant y est présent. Pour tester Clamav nous avons créé un fichier "clamav.txt" et y avons écrit "X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*", ce fichier fut directement supprimer. 

# Cadre légal

## Contraintes légales

En tant que cadre d'apprentissage et non commercial, le GDPR ne s'applique pas à notre application.

Cependant, nous savons que si c'était un cadre purement commercial, nous aurions ces règles à suivre : 

* Expliquer à l'utilisateur comment nous récoltons ses données, les utilisons, les partageons et les sécurisons

* Un utilisateur peut accepter ou non les termes de services

* Un utilisateur peut consulter les termes de services

* Un utilisateur doit savoir pourquoi nous récoltons ses données et à quelle durée

* Un utilisateur doit être mis au courant si nous partageons ses données avec d'autres entreprises à but commercial

* Un utilisateur a 8 droits : 

   1. Le droit d'être informé
   2. Le droit d'accès
   3. Le droit de rectification
   4. Le droit de suppression
   5. Le droit de restriction
   6. Le droit de "data portability"
   7. Le droit d'opposition
   8. Les droits liés à la prise de décision automatisée et au profilage
 

## Mise en oeuvre de ces contraintes

Dans le cadre d'un projet étudiant et non commercial, nous ne sommes pas en obligation de nous soumettre au règlement du GDPR

## Sources

https://www.privacypolicies.com/blog/gdpr-eight-user-rights/#:~:text=Explanation%20of%20rights%20to%20rectification,contractual%20requirement%20and%20any%20consequences

https://ec.europa.eu/info/law/law-topic/data-protection/reform/rules-business-and-organisations/application-regulation/who-does-data-protection-law-apply_en

# Bilan

La sécurisation est suffisante pour bloquer la majorité (ou du moins les détecter) des attaques possibles. Il faut cependant évidemment se mettre à jour avec les failles possibles
La mise à jour automatique de clamav permet de bloquer les virus au fûr et à mesure que les failles sont détectées


