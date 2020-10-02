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

En tant qu'utilisateur j’aimerais pouvoir :<br>

**US1** - <u>**Créer un compte en utilisant mes informations personnelles.**</u> 

rédigé par : Fantuzzi Sébastien

Description :

    -Un bouton “s’inscrire” est affiché au milieu et, lorsqu’on clique dessus, disparaît et affiche à sa place les zones de textes nécessaires à l’écriture des différentes infos et un bouton “validation”.

    -Les informations nécessaires seront le nom, prénom, âge, N° de téléphone, adresse mail et adresse.

    -Le mot de passe doit avoir minimum 8 caractères dont une majuscule et un chiffre.

    -Il y a une répétition du mot de passe pour la confirmation.

    -Les zones de textes pour le nom, prénom, adresse mail et adresse seront limitées à 50 caractères. Pour l’âge : limitation à 3 chiffres maximum. Pour le N° de téléphone : limitation à 10 chiffres maximum.

    -Toutes les zones de textes sont obligatoires.

    -Les zones de textes qui contiennent les infos sont centrées et alignées l’une à la suite de l’autre (donc une zone de texte par information).

    -Le bouton de validation est aussi centré et situé après les zones de textes.

    -Lorsqu’on clique sur le bouton de validation et que toutes les zones de textes sont remplies et correctes, les zones de textes sont réinitialisées et le contenu est envoyé en base de données. Si une zone de textes est remplie incorrectement, un message adéquat s’affiche en rouge juste au-dessus de la zone de texte concernée.

**US2** - <u>**Avoir accès à une liste de personnes proposant des services quelconques pour pouvoir sélectionner une offre correspondant au profil que je recherche.**</u>

Rédigé par : Degives Florian

Description

    Une interface dans laquelle s’ajoute des offres de services quelconques proposés par des personnes bénévoles fournissant leurs disponibilités sera disponible pour les personnes ayant besoin d’un service. 

    Ces services peuvent être de tout type : besoin de quelqu’un pour aller faire ses courses, pour aller nettoyer son linge aux endroits prévus, aller chercher des médicaments à la pharmacie, etc.

    Ces services sont basés sur le bénévolat, mais ils peuvent être rémunérés si les clients en ressentent le besoin, mais seulement en dehors de la plateforme, aucun échange d’argent ne se fera sur notre application.
    
    Ce service est ici expliqué dans le cas d’une personne en quarantaine, mais peut facilement se reporter dans d’autres situations comme par exemple des personnes âgées ayant des difficultés physique/mentales, ou encore des personnes plus isolées.

Critère de validation :

    Cette user story est considérée comme terminée si l’utilisateur parvient à trouver une offre de service.

**US3** - <u>**Je souhaite pouvoir offrir mes services aux gens dans le besoin afin des les aider à accomplir ce qu'ils ne peuvent pas faire.**</u>

rédigé par : Bouquoyoue Bilel

Description

    Je souhaite pouvoir poster mon offre de service dans un catalogue afin que l’on puisse me contacter.
    Un catalogue qui répertorie de manière à pouvoir choisir, de voir des personnes demandant des services ou offrant de l’aide.



**US4** - <u>**Avoir un salon de discussion afin de pouvoir discuter avec d’autres utilisateurs soit pour demander un service ou rendre un service.**</u>

rédigé par : Tekadam Tresor

Description 

    A travers un button “discussion” ce trouvant sur le profile de la personne à contacter(user story 1 ) l’utilisateur devrait pouvoir accéder à un salon de discussion  permettant d'échanger par message avec celui ci. Il faudrait aussi stocker l’historique des messages soit dans une base de données ou une plateforme en ligne et lors d’une nouvelles discussion les 20 dernier message doivent de la discussion doivent être affiché.
    L’utilisateur devra avoir la possibilité d’envoyer des images dans la discussion.
    L’utilisateur devra pouvoir supprimer un message du salon de discussion mais alors un “message supprimé devra se trouver à la place de ce message”.

Critère de validation :

    Cette user story est considéré comme terminé si :

        - l'utilisateur peut envoyer un message et des images à la personne voulue.
        - L’utilisateur peut supprimer un message du salon de discussion.

**US5** - <u>**Avoir la possibilité de prévenir la personne de ma présence par email et notification**</u>

rédigé par : Perdaens Martin

Description :

    En tant que personnes rendant un service, j’aimerais pouvoir envoyer une notification pour avertir la personne demandant de l’aide afin de signaler ma présence.
    En tant que personne demandant de l’aide, j’aimerai recevoir des notification pour savoir quand la personnes qui me m’aide est présente ou à fini.
    En tant que personnes rendant un service, j’aimerais pouvoir envoyer un email pour avertir la personne demandant de l’aide afin de signaler ma présence.
    En tant que personnes rendant un service, j’aimerais pouvoir envoyer des notifications avec un texte personnaliser.
    En tant que personnes rendant un service, j’aimerais pouvoir sélectionner la personne à qui j’envoie une notification et un email.
    En tant que personnes rendant un service, j’aimerais pouvoir sélectionner la personne à qui j'envoie une notification pour l’avertir de ma présence.

**US6** - <u>**Proposer ou demander de l’aide à des personnes se trouvant dans la même localité que moi.**</u>

rédigé par Patrick Tchoupe.

Description :

    L’utilisateur doit avoir un aperçu des demandes/offres d’aide des personnes se trouvant dans ses alentours. Celles ci seront representées sur une carte.

Critère de validation :

    Cette user story sera considérée comme terminée lorsque l’utilisateur verra les demandes/offres d’aide sur une carte à partir du code postal de sa localité.



**US7** - <u>**Communiquer avec mon correspondant(demandeur de service, offreur de service, famille) soit par appels vidéo ou audio.**</u>

rédigé par : joachim sanglier

Description :

    Si l’appel n'aboutit pas (le correspondant n’est pas en ligne) j’aimerais pouvoir laisser un voicemail et de pouvoir consulter à mon tour les voicemails laisse par d’autres utilisateurs.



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


