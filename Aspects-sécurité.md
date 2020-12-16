## Biens à protéger

* Le serveur
* L'application
* Les données des utilisateurs

## Vulnérabilités

* Cross Site Scripting (XSS)
* Authentification et gestion de session
* Injection SQL
* DDoS
* Ménace de l'intégrité, disponibilité des données sur le serveur

## Contre-mesures implémentées

1. Sécurité de l’infrastructure

    * Communication en HTTPS entre le serveur et le client
    * Mise en place des services nécessaires au sein du serveur

2. Sécurité de l'application

* Cross Site Scripting (XSS) :

    Le Framework que nous utilisons pour notre projet (React Native ) s’occupe déjà d'échapper tout code JSX qui n’est pas explicitement écrit dans le code de notre application.

* Authentification des utilisateurs :
    
    Enfin de garantir la complexité du mot de passe des utilisateurs, un système de vérification a été mis sur pied lors de la création des comptes. Celui-ci a pour rôle de vérifier que le mot de passe de l'utilisateur soit assez complexe pour rendre difficile toute tentative de piratage par bruteforce

    Au niveau du stockage des mots de passe, nous avons utilisé bcrypt qui permet de produire un hash code a partir du mot de passe et c'est celui ci qui est stocker dans notre Base de données.

    Un système d'identification par numéro de téléphone a été mis en place pour garantir la traçabilité des utilisateurs le cas échéant.

* Injection SQL :

    Utilisation des requêtes SQL paramétrées (requêtes à trous envoyées au serveur SQL, serveur à qui l'on envoie par la suite les paramètres qui boucheront les trous), ainsi c'est le SGBD qui se charge d'échapper les caractères de trop selon le type des paramètres.

* Sécurité des données :
    
    Comme sécurité au niveau de la Base de données, nous avons créé un utilisateur à privilèges réduits (Select,Insert,Update). La base de données est stockée sur un serveur en ligne de la plateforme [Heroku](https://devcenter.heroku.com/articles/cleardb) et une grande partie de la sécurité est assuré par ce service.