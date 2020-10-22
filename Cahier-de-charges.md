## Projet : Help Recover (Plateforme d’entraide pour personnes dans le besoin)

### <u>Membres du groupe</u> 
* **_Tresor Tekadam_**
* **_Joachim Sanglier_**
* **_Patrick Tchoupe_**
* **_Martin Perdaens_**
* **_Bilel Bouquoyoue_**
* **_Sébastien Fantuzzi_**
* **_Florian Degives_**

### <u>Description générale du projet</u>

### <u>Objectifs du projet</u>

L'objectif de ce projet est de créer une plateforme permettant d'aider des personnes ayant besoin d'un service mais ne pouvant pas le réaliser pour des raisons quelconque ( personnes confinées, mobilité réduite …).

Une plateforme permettant de mettre ceux-ci en contact avec d'autres personnes prête à leur apporter leur aide. L'aide apportée par les utilisateurs de la plateforme n'est pas rémunéré, mais si la personne qui a besoin d'une aide souhaite rémunérer la personne qui lui a rendu service, les modalités de rémunération se feront entre tiers et les transactions se feront hors de l'application.

Il s'agira donc d'une plateforme intégrant les éléments suivants (liste non exhaustive ) :
     
* Application mobile
* Base de données
* Service de VOIP et service mail
* Service de géolocalisation.

### <u>Fonctionnalités de la plateforme</u>


### US1-En tant qu'utilisateur je veux pouvoir m'inscrire sur la plateforme grâce à mes informations. Voici les détails de ce que je veux :


_**Rédigée par Fantuzzi Sébastien**_<br>
    -Un bouton “s’inscrire” est affiché au milieu et, lorsqu’on clique dessus, disparaît et affiche à sa place les zones de textes nécessaires à l’écriture des différentes infos et un bouton “validation”.
    -Les informations nécessaires seront le nom, prénom, âge, N° de téléphone, adresse mail et adresse.
    -Le mot de passe doit avoir minimum 8 caractères dont une majuscule et un chiffre.
    -Il y a une répétition du mot de passe pour la confirmation.
    -Les zones de textes pour le nom, prénom, adresse mail et adresse seront limitées à 50 caractères. Pour l’âge : limitation à 3 chiffres maximum. Pour le N° de téléphone : limitation à 10 chiffres maximum.
    -Toutes les zones de textes sont obligatoires.
    -Les zones de textes qui contiennent les infos sont centrées et alignées l’une à la suite de l’autre (donc une zone de texte par information).<br>
    -Le bouton de validation est aussi centré et situé après les zones de textes.
    -Lorsqu’on clique sur le bouton de validation et que toutes les zones de textes sont remplies et correctes, les zones de textes sont réinitialisées et le contenu est envoyé en base de données. Si une zone de textes est remplie incorrectement, un message adéquat s’affiche en rouge juste au-dessus de la zone de texte concernée.

### US2-Me connecter à la plateforme grâce à mes identifiants afin de profiter des fonctionnalités de celle-ci.

_**rédigé par Joachim, Sébastien et Martin**_

>Description :<br>
    Je veux une page avec une zone "mail" et une zone "mot de passe". Et donc, en inscrivant mon adresse mail et mon mot de passe, je veux pouvoir me connecter à mon compte.

>Critère de validation:<br>
    Cette user story est terminer lorsque:<br> 
    -L'utilisateur peut s'inscrire et que ces informations soient enregistrer dans la base de données.<br>
    - L'utilisateur peut se connecter en rentrant ces informations de login et accéder à l'espace demande.<br>


### US3- En tant qu'utilisateur confiné, Je souhaite pouvoir saisir une demande de service sur la plateforme afin de bénéficier d'une éventuelle aide et respecter mon confinement.

_**rédigé par Degives Florian**_

>Description :<br>
Une interface dans laquelle s’ajoute des offres de services quelconques proposés par des personnes bénévoles fournissant leurs disponibilités sera disponible pour les personnes ayant besoin d’un service.<br>
Ces services peuvent être de tout type : besoin de quelqu’un pour aller faire ses courses, pour aller nettoyer son linge aux endroits prévus, aller chercher des médicaments à la pharmacie, etc...<br>
Ces services sont basés sur le bénévolat, mais ils peuvent être rémunérés si les clients en ressentent le besoin, mais seulement en dehors de la plateforme, aucun échange d’argent ne se fera sur notre application.<br>
Ce service est ici expliqué dans le cas d’une personne en quarantaine, mais peut facilement se reporter dans d’autres situations comme par exemple des personnes âgées ayant des difficultés physique/mentales, ou encore des personnes plus isolées.

>Critère de validation:<br>
    Cette user story est considérée comme terminée si l’utilisateur parvient à faire une demande de service.

### US4-Avoir accès aux demandes d'aide des autres afin de voir si je peux les réaliser

_**rédigé par Bouquoyoue Bilel**_

>Description :<br>
    En tant qu'utilisateur, je souhaite pouvoir consulter toutes les demandes de services disponibles autour de moi afin d'aider ces personnes. Je veux pouvoir trier ces demandes en fonction de leur type (Faire les courses, emmener une personne quelque part, etc...). Je dois pouvoir décider d'afficher les demandes de services en fonction de leur géolocalisation ( exemple : afficher seulement les demandes à 5km de moi). Le catalogue doit afficher une liste avec le type de la demande, l'identité du demandeur et un bouton lien vers son profil.

>Critère de validation:<br>
    Cette user story est considéré comme terminé si :<br>
       - L'utilisateur peut utiliser un catalogue regroupant les demandes
       - L'utilisateur peut trier les demandes selon leur type
       - L'utilisateur peut trier les demandes selon leur géolocalisation
       - L'utilisateur peut se redirigé vers le profil d'un demandeur

### US5- En tant qu'utilisateur j'aimerais Discuter soit avec un autre utilisateur lorsque je vois sa demande afin de s'accorder sur les modalités du service dont il a besoin ou avec des amis/familles afin de rester en contact avec ceux-ci.

**rédigé par Tekadam Tresor**
>**_Description :<br><br>_**
    - L'utilisateur peut accéder au salon de discussion de 2 manières. Soit depuis un Button "discussion" se trouvant sur le profil de la personne a contacter (user story 1) ou en cliquant sur le contact depuis le répertoire(user story 8).<br>
    - Dans le salon de discussion l'utilisateur doit pouvoir saisir son message depuis une zone de texte et chaque message a une taille max de 100 caractères<br>
    - Les messages envoyés doivent se trouver sur le coté droit de l'écran avec un fond bleu et ceux reçus du cote gauche avec un fond rouge<br>
    - l'utilisateur pourra a chaque fois consulter les 20 derniers messages de la discussion ainsi que les dates auxquelles ces messages ont été envoyé.<br>
    - L’utilisateur devra pouvoir supprimer un message du salon de discussion mais alors un "message supprimé" devra se trouver à la place de ce message.<br>
    - A travers une icônessituée a la fin de la zone texte, l'utilisateur aura la possibilité d'envoyer des images dans le salon de discussion(une sélection d'image a la fois)<br>
    - deux icônes se situant a l'entête de l'écran vont permettre aux utilisateurs de communiquer par appel audio(user story 12) et vidéo((user story 13).<br><br>
![Capture d’écran (83)](https://user-images.githubusercontent.com/52448401/96773853-71a4db00-13e5-11eb-9676-404b0695033e.jpg)

>_**Critère de validation:<br>**_
Cette user story est considéré comme terminé si :<br>
    - L'utilisateur peut envoyer un message et des images à la personne voulue.<br>
    - L’utilisateur peut supprimer un message du salon de discussion.<br>
    - L'utilisateur peut voir les 20 derniers messages de la discussion


### US6-Avoir accès à mes informations afin de les modifier ou simplement consulter

_**rédigé par Patrick Tchoupe**_

>Description :<br>
    Dans une page Mon Profil, l'utilisateur pourra consulter ses informations et cliquer sur un Bouton <Modifier> afin de pouvoir modifier celles-ci. Il pourra aussi changer sa photo de profil.
    L'utilisateur pourra notamment annuler ou enregistrer les modifications apportées à ses informations.

>Critère de validation:<br>
    Cette user story sera considérée comme terminée lorsque:<br>
    - L'utilisateur aura accès à ses données depuis l'onglet Profil.<br>
    -L'utilisateur pourra modifier ses informations.<br>
    -L'utilisateur pourra enregistrer les modifications ou les annuler.

### US7-Recevoir des notifications de l'application afin de rester au courant des activités de celle ci

_**rédigé par Perdaens Martin**_


>Description :<br>
    En tant que personnes rendant un service, j’aimerais pouvoir envoyer une notification pour avertir la personne demandant de l’aide afin de signaler ma présence.<br>
    En tant que personne demandant de l’aide, j’aimerai recevoir des notification pour savoir quand la personnes qui me m’aide est présente ou à fini.<br>
    En tant que personnes rendant un service, j’aimerais pouvoir envoyer un email pour avertir la personne demandant de l’aide afin de signaler ma présence.<br>
    En tant que personnes rendant un service, j’aimerais pouvoir envoyer des notifications avec un texte personnaliser.<br>
    En tant que personnes rendant un service, j’aimerais pouvoir sélectionner la personne à qui j’envoie une notification et un email.<br>
    En tant que personnes rendant un service, j’aimerais pouvoir sélectionner la personne à qui j'envoie une notification pour l’avertir de ma présence.


>Critère de validation:<br>
    Cette user story est valider si les utilisateurs peuvent recevoir des notifiactions quand leurs demandes sont finie ou prise par un autre utilisateur.<br> 

US8-Discuter par appel audio  

rédigé par joachim sanglier

>Description :<br>
     Si l’appel n'aboutit pas (le correspondant n’est pas en ligne) j’aimerais pouvoir laisser un Voice mail et de pouvoir consulter à mon tour les Voice mails laisse par d’autres utilisateurs.

>Critère de validation:<br>
    {mettre les critères de validation pour ta US ici}

US9-Discuter par appel vidéo.<br>
US10- Avoir un historique de mes demandes.<br>
US11-Supprimer une demande de service saisie.




### <u>Contraintes du projet</u>

* Contrainte en terme de délai

    A partir de la livraison du cahier de charges, nous disposons de 90 jours pour déployer la plateforme. Ce délai est plutôt limité compte tenu du fait que nous avons d’autres projets en cours.

* Contrainte technique

    Technologies à utiliser : Nous travaillerons avec React js en front-end et Node js en back-end et pour la Base de données nous utiliserons MySQL.

    Le site doit être compatible avec l'ensemble des navigateurs standards : Google Chrome, Androïde, Mozilla Firefox, Internet Explorer, Safari & Opera.
 
### <u>Planning</u>

Le projet sera ensuite découpé en 3 phases :

* Phase de prototypage (14 jours environ) : Construction des maquettes, validation des choix d'architectures et de technologies.
* Phase de développement du pilote (50 jours environ) : Développement de l'ensemble des fonctionnalités, intégration des maquettes. . Phase de test(3 jours) :Test unitaires
* Phase de déploiement (20 jours environ) : Hébergement du site et mise en production.


