# Analyse de la sécurité

## Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
* Le code
* La DB
* les serveurs (Front end, API et DB)

## Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.
### Le code
* Divulgation de mot de passe.
### les serveurs (Front end, API et DB)
* Connection au serveur.
* Spam pour créé un déni de service.
### La DB
* Spam de la DB pour si connecter.   

Classez ces menaces en fonction du risque.]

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
* Mot de passe fort.
* Mise en place de Fail2ban.
[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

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

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]


