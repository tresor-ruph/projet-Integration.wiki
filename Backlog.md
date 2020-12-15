### <u>Différentes user stories détaillées</u>


### US1- En tant qu'utilisateur, je veux pouvoir m'inscrire sur la plateforme grâce à mes informations. Voici les détails de ce que je veux :


_**Rédigée par Fantuzzi Sébastien**_<br>
<details>
<summary>Détails</summary>
<br>
    -Un bouton “Inscrivez-vous” est affiché au milieu et, lorsqu’on clique dessus, disparaît et affiche à sa place les zones de textes nécessaires à l’écriture des différentes infos et un bouton “s'inscrire”.<br>
    -Les informations nécessaires seront le nom, prénom, date de naissance, adresse mail et adresse.<br>
    -Le mot de passe doit avoir minimum 8 caractères dont au moins une minuscule, une majuscule et un chiffre.<br>
    -Il y a une barre qui indique la force du mot de passe.<br>
    -En dessous de la barre, il y a un label qui indique, sous forme de mots, la force du mot de passe. Voici les labels ordonnés du "moins sécurisé" au 
     "plus sécurisé" : "Trop court", "Il faut au moins 1 chiffre, 1 lettre majuscule et 1 lettre minuscule !", "Il faut au moins 1 lettre minuscule, 1 
     lettre majuscule et 1 chiffre !", "Mot de passe valide".<br>
    -Il y a une répétition du mot de passe pour la confirmation.<br>
    -Il y a un switch qui permet de dévoiler/recacher le mot de passe (ainsi que celui répété).<br>
    -Les zones de textes pour le nom, prénom, adresse mail et adresse seront limitées à 50 caractères.<br>
    -L'email doit contenir '@' et '.' et doit contenir au moins 8 caractères.<br>
    -La date de naissance doit s'écrire sous le format "jj/mm/aaaa" (exemple: 20/02/2000).<br>
    -La date obtenue sera modifiée avant d'être envoyée dans le fetch de type POST qui crée l'utilisateur dans la table 'utilisateurs'; la modification est la suivante : remplacer tous les '/' par ',' (afin de correspondre à la syntaxe imposée par la querry dans MySQL)<br>
    -Toutes les zones de textes sont obligatoires.<br>
    -Les zones de textes qui contiennent les infos sont centrées et alignées l’une à la suite de l’autre (donc une zone de texte par information).<br>
    -Le bouton de validation est aussi centré et situé après les zones de textes.<br>
    -Lorsqu’on clique sur le bouton de validation et que toutes les zones de textes sont remplies et correctes et que le fetch s'est correctement effectué, on est redirigé vers une page nous informant de la réussite de l'inscription(= utilisateur présent dans la base de donnée) et indiquant qu'il faut confirmer l'inscription via l'email reçu(=>US 26). La page contient aussi un bouton "se connecter" qui redirige vers la page d'accueil contenant un bouton "Connectez-vous"(=>US 2). Si une zone de texte est remplie incorrectement ou que le fetch échoue, un message adéquat s’affiche sous forme d'alerte et l'utilisateur n'est pas redirigé.<br>
    -Route de l'API : 'http://localhost:3000/auth/' méthode : POST -->Création de l'utilisateur dans la table 'utilisateurs'<br>

Critère de validation : <br>
-Une alerte s'affiche lorsque l'utilisateur essaye de créer un compte avec un champ rempli incorrectement<br>
-L'utilisateur arrive à créer un compte et celui-ci est présent en DB.<br>
-L'utilisateur est redirigé vers la page informant de la réussite de l'inscription après qu'il ait cliqué sur le bouton "s'inscrire".<br> <br>
Indication de la présence d'une erreur sous forme d'alerte : <br>
![Capture d'écrans_20201112-095821](https://user-images.githubusercontent.com/56149268/98918505-fb6c3380-24cd-11eb-8342-6c00ae2e0b5b.png)<br>
Force du mot de passe et mot de passe caché : <br>
![passmeter rouge-mdp cache](https://user-images.githubusercontent.com/56149268/98920264-31121c00-24d0-11eb-80e5-6135ae2de1d2.jpg)<br>
Force du mot de passe et mot de passe visible : <br>
![passmeter vert-mdp visible](https://user-images.githubusercontent.com/56149268/98920268-32dbdf80-24d0-11eb-9770-86285d82198b.jpg)<br>
Page d'inscription réussie : <br>
![succes](https://user-images.githubusercontent.com/56149268/100998453-d5313500-355b-11eb-80c5-656e62cfd0d0.jpg)<br>
</details>

***


### US2- En tant que utilisateur, j'aimerais pouvoir me connecter à la plateforme grâce à mes identifiants afin de profiter des fonctionnalités de celle-ci.


***

### US3- En tant que utilisateur, j'aimerais je souhaite pouvoir saisir une demande de service sur la plateforme afin de bénéficier d'une éventuelle aide et respecter mon confinement.

_**rédigé par Degives Florian**_

<details>
<summary>Détails</summary>
<br>
>Description :<br>
Une interface dans laquelle s’ajoute des offres de services quelconques proposés par des personnes bénévoles fournissant leurs disponibilités sera disponible pour les personnes ayant besoin d’un service.<br>
Ces services peuvent être de tout type : besoin de quelqu’un pour aller faire ses courses, pour aller nettoyer son linge aux endroits prévus, aller chercher des médicaments à la pharmacie, etc...<br>
Ces services sont basés sur le bénévolat, mais ils peuvent être rémunérés si les clients en ressentent le besoin, mais seulement en dehors de la plateforme, aucun échange d’argent ne se fera sur notre application.<br>
Ce service est ici expliqué dans le cas d’une personne en quarantaine, mais peut facilement se reporter dans d’autres situations comme par exemple des personnes âgées ayant des difficultés physique/mentales, ou encore des personnes plus isolées.

>Critère de validation:<br>
    Cette user story est considérée comme terminée si l’utilisateur parvient à faire une demande de service.
</details>

***

### US4- En tant que utilisateur, j'aimerais avoir accès aux demandes d'aide des autres afin de voir si je peux les réaliser

_**rédigé par Bouquoyoue Bilel**_

<details>
<summary>Détails</summary>
<br>
>Description :<br>
    En tant qu'utilisateur, je souhaite pouvoir consulter toutes les demandes de services disponibles afin d'aider ces personnes. Je veux pouvoir trier ces demandes en fonction de leur type (Faire les courses, emmener une personne quelque part, etc...). Le catalogue doit afficher une liste avec le type de la demande, l'identité du demandeur (on pourra cliquer sur la photo de la personne afin d'être redirigé vers son profil)(voir US 6). Toute ces informations sont stockées dans la table Demande de la base de données. Un bouton 'Mes demandes' est disponible afin d'être redirigé vers une page permettant de gérer ses propres demandes (voir US 24). Un message d'erreur doit être affiché si la base de données ne renvoi rien ('Service error').<br>

Les routes pour demandes (API): <br>
Toutes : http://localhost:3000/demande/all<br>
Filtrer par code postal : http://localhost:3000/demandeCode/'LeCodePostal'/<br>
Filtrer par catégorie de demande : http://localhost:3000/demandeCat/'LaCatégorie'/<br>
Filtrer par catégorie et code postal : http://localhost:3000/demande/'LaCatégorie'/'LeCodePostal'<br>

>Critère de validation:<br>
    Cette user story est considéré comme terminé si :<br>
       - L'utilisateur peut utiliser un catalogue regroupant les demandes <br>
       - L'utilisateur peut filtrer les demandes selon leur type <br>
       - L'utilisateur peut filtrer les demandes selon le code postal du demandeur <br>
       - L'utilisateur peut se redirigé vers le profil d'un demandeur <br>
       - Un message d'erreur apparait lors d'un problème avec la base de données.<br>
Filtre:<br>
![unknown](https://user-images.githubusercontent.com/56070747/98916001-ef32a700-24ca-11eb-888e-f2d21b469256.png)<br>
Demande :<br>
![unknown (1)](https://user-images.githubusercontent.com/56070747/98916340-58b2b580-24cb-11eb-9fcd-038d02d1b2a6.png)<br>
</details>

***

### US5- En tant qu'utilisateur, j'aimerais Discuter soit avec un autre utilisateur lorsque je vois sa demande afin de s'accorder sur les modalités du service dont il a besoin ou avec des amis/familles afin de rester en contact avec ceux-ci.

**rédigé par Tekadam Tresor**

<details>
<summary>Détails</summary>
<br>
>**_Description :<br><br>_**
    - L'utilisateur peut accéder au salon de discussion de 2 manières. Soit depuis un Button "chat" se trouvant sur l'annonce de la personne a contacter (user story 1) ou en cliquant sur l'icône  de messagerie se trouvant sur le contact du concerné depuis le répertoire(user story 8).<br>
    - Dans le salon de discussion l'utilisateur doit pouvoir saisir son message depuis une zone de texte et chaque message  à une taille max de 200 caractères<br>
    - Les messages envoyés doivent se trouver sur le côté droit de l'écran avec un fond bleu et ceux reçus du côté gauche<br>
    - Le message du correspondant doit être accompagné pas sa photo de profil
    - l'utilisateur pourra à chaque fois consulter les 20 derniers messages de la discussion ainsi que les dates et heures auxquelles ces messages ont été envoyé.<br>
    - Nous utiliserons [firebase](https://firebase.google.com/) comme serveur pour le salon de discussion et donc firestore nous servira de Base de données pour les messages. Mysql nous sera aussi utile pour stocker des informations complémentaires. Firebase  s'intègre facilement avec des applications mobiles surtout avec react native comme c'est dans notre cas.<br>
    - Lorsque l'utilisateur A souhaite discuter avec l'utilisateur B, l'utilisateur A vas vérifier si un Channel de communication existe déjà entre les 2 utilisateurs. Ceci est fait grâce a une requête qui va juste récupérer l'id du channel depuis la bdd mysql. si le résultat de la requête est vide(le channel n'existe pas) alors l'utilisateur A crée un id et le met dans la bdd. Cette id sera utilise par l'utilisateur B pour savoir sur quelle channel il dois discuter.<br>
    -sur base de l'id récupérer depuis la bdd un document est créer dans la bdd firestore et c'est dans celle ci que sera stocké tous les messages.<br>
    -A ce stade, la structure de notre base de donne devrais ressembler a ca.<br>
![Capture d’écran (113)](https://user-images.githubusercontent.com/52448401/100280372-60149d00-2f68-11eb-8f74-626a99a150fe.png)
    -la méthode onSnapshot() fournis par l'api de firebase nous permettra d'écouter  la base de données et mettre à jour les informations à chaque modification. Ainsi ceci nous permettra de recevoir les messages sans avoir à rafraichir la page a chaque fois <br>
    - Pour l'UI nous allons utiliser la librairie [react gifted chat](https://github.com/FaridSafi/react-native-gifted-chat) de react native. Gifted chat fournis une interface agréable avec la possibilité customiser celle ci.<br> 
    - un booléen sera utilisé pour afficher la page d'erreur. celle-ci devra être a _true_(par défaut _false_) si il Ya une erreur du serveur et le rendus sera modifie en fonction de celle si).<br>
**Api routes**<br>
_ajouter un Channel a la BDD:_ [http://localhost:3000/chat/addroom](http://localhost:3000/chat/addroom)<br>
_recuperer l'id du channe:_ [http://localhost:3000/chat//chat/:senderId/:recieverId/:verif](http://localhost:3000/chat//chat/:senderId/:recieverId/:verif)<br>

   

![Capture d’écran (97)](https://user-images.githubusercontent.com/52448401/97508150-32473300-197f-11eb-8756-4febcbbeecd3.jpg)


>_**En cas d'erreur :<br>**_
L'utilisateur reçoit juste une erreur "service non disponible" en rouge pour spécifier une erreur de connexion au serveur.<br>
![Capture d’écran (97)](https://user-images.githubusercontent.com/52448401/97507876-7554d680-197e-11eb-9074-74c9655dc3ee.jpg)


>_**Critère de validation:<br>**_
Cette user story est considéré comme terminé si :<br>
    - L'utilisateur peut envoyer un message à la personne voulue.<br>
    - L'utilisateur peux voir les dates et heures auxquelles les messages ont été envoyés<br>
    - L'utilisateur peut voir les 20 derniers messages de la discussion<br>
    -L'utilisateur reçois le message "service non disponible" écris en rouge en cas d'erreur de connexion<br>
    - Le design du chat est similaire a celle de l'image en dessus<br>
</details>

***

### US6- En tant qu'utilisateur, j'aimerais avoir accès à mes informations afin de les modifier ou simplement  les consulter

_**rédigé par Patrick Tchoupe**_

<details>
<summary>Détails</summary>
<br>

><u>Description</u> :<br><br>
    - L'utilisateur accède à ses informations personnelles en cliquant sur le bouton Profil.<br>
    - L'utilisateur consulte ses informations.<br>
    ![Capture d’écran (97)](https://firebasestorage.googleapis.com/v0/b/helper1348.appspot.com/o/p1.PNG?alt=media&token=7dac7854-e761-4238-8ff5-2f27eb420fed)<br>
    - L'utilisateur pourra modifier ses informations en cliquant sur le bouton Modifier.<br>
    - L'image de profil de l'utilisateur est stockée sur firebase et le lien de téléchargement de cette image est stockée dans notre base de données.<br>
    - L'utilisateur pourra enregistrer les modifications faites en cliquant sur le bouton Enregistrer.<br>
    - L'utilisateur pourra annuler les modifications faites en cliquant sur le bouton Annuler.<br>
    ![Capture d’écran (97)](https://firebasestorage.googleapis.com/v0/b/helper1348.appspot.com/o/save.PNG?alt=media&token=7988949a-5008-42ba-a35e-fa9b3dc4c3df)

><u>Technical Task pour cette user story</u>: <br><br>
-La requête API /users/:id  : récupération des informations personnelles de l'utilisateur ayant l'identifiant {id} utilisateur <br>
-la requête API /updateData : modifie les informations personnelles d'un utilisateur(Nom, prénom, adresse, code postal).<br>
-Le stockage de l'image de profil sur firebase et la récupération du lien de téléchargement de celle-ci pour la stocker dans notre base de données.<br>
-Avoir une photo de profil par défaut en cas d'absence de photo.<br>
-Pouvoir supprimer sa photo de profil.<br>

><u>Gestion des cas d'erreurs</u>: <br><br>
:warning: L'utilisateur aura un message d'erreur si un des champs du formulaire n'est pas rempli à la modification de ses informations.<br>
:warning: Avoir un spinner sur la page en attendant le chargement des informations de l'utilisateur.<br>
:warning: L'utilisateur aura un message d'erreur s'il n'est pas connecté à internet.<br>


><u>Critère de validation</u>:<br><br>
    Cette user story sera considérée comme terminée lorsque:<br>
    ✅ L'utilisateur aura accès à ses données depuis l'onglet Profil.<br>
    ✅ L'utilisateur pourra modifier ses informations.<br>
    ✅ L'utilisateur pourra enregistrer les modifications ou les annuler.<br>

</details>

***

### US7- En tant que utilisateur, j'aimerais pouvoir réinitialiser mon mot de passe en cas de perte du précédent. 

_**rédigé par Degives Florian**_

<details>
<summary>Détails</summary>
<br>

>Description :<br>
    En tant qu'utilisateur, je souhaite pouvoir réinitialiser mon mot de passe car j'ai oublié celui-ci et je souhaite avoir de nouveau accès à mon compte Help-Recover.

- Un utilisateur ayant oublié son mot de passe doit avoir accès à une page permettant de réinitialiser son mot de passe.
    - L'utilisateur devra tout d'abord entrer son adresse e-mail afin d'identifier le compte dont le mot de passe doit être réinitialisé, si celle-ci 
      n'est pas assignée à un compte utilisateur, l'utilisateur n'a pas accès à la deuxième partie 
      de la réinitialisation .
    - L'utilisateur devra ensuite rentrer sa réponse à sa question secrète (préalablement entrée dans le formulaire 
      d'inscription, voir US1*), si celle-ci ne correspond pas, le mot de passe ne sera pas réinitialisé.
    - L'utilisateur devra entrer son nouveau mot de passe et le confirmer, celui-ci devra respecter les critères du Sign In (une majuscule, une 
      minuscule, un chiffre et au minimum huit caractères).
    - L'utilisateur pourra réinitialiser son mot de passe si la réponse secrète concorde avec celle rentrée lors de l'inscription, que le mot de passe 
      entré et celui de vérification sont similaires et que le nouveau mot de passe respecte les conditions ci-dessus.
    - L'utilisateur aura une alerte de confirmation si la modification a bien été faite.
    - Le mot de passe sera chiffré et ensuite modifié dans la base de données.

>Critère de validation:<br>

Cette user story sera considérée comme terminée lorsque:<br>
     - Lorsqu'un utilisateur pourra réinitialiser son mot de passe. <br>
     - Lorsqu'un utilisateur recevra un message d'erreur si son adresse e-mail est inconnue.<br>
     - Lorsqu'un utilisateur recevra un message d'erreur si sa réponse secrète est incorrecte.<br>
     - Lorsqu'un utilisateur recevra un message d'erreur si son nouveau mot de passe ne respecte pas les critères de validation.<br>
     - Lorsqu'un utilisateur recevra un message d'erreur si le mot de passe et sa confirmation ne correspondent pas.<br>
     - Lorsqu'un utilisateur recevra un message d'erreur si le mot de passe et sa confirmation ne correspondent pas.<br>

Les routes pour reinitmdp (API):
     - Récupération des données de tous les utilisateurs : http://localhost:3000/reinitmdpAll/  <br>
     - Récupérer les informations d'un utilisateur : http://localhost:3000/reinitmdpR/'LeMail'/  <br>
     - Réinitialiser le mot de passe de l'utilisateur ciblé auparavant : "http://localhost:3000/reinitmdpU/"  <br>

Lien avec d'autres user stories : <br>
     - US1 : Les données "Reponse secrète","QuestionValue" ainsi que l'adresse mail sont envoyés dans une table Repsec via le formulaire de sign-in.<br>
     - US2 : L'utilisateur ayant oublié son mot de passe doit passer par le formulaire de login pour cliquer sur "mot de passe oublié".
</details>

***

### US8- En tant que utilisateur, j'aimerais pouvoir recevoir des notifications de l'application afin de rester au courant des activités de celle ci

_**rédigé par Perdaens Martin**_

<details>
<summary>Détails</summary>
<br>

>Description :<br>
    -En tant que personnes rendant un service, j’aimerais envoyer une notification pour avertir la personne demandant de l’aide qu'il a reçu un message de moi.<br>
    -En tant que personne demandant de l’aide, j’aimerai recevoir des notification pour savoir quand la personnes qui m’aide m'a envoyé des messages.<br>
    -En tant qu'utilisateur utilisant l'application, j'aimerai savoir qui m'envoie un message, le contenu du message et quand il a été envoyé.<br><br>

>Les routes pour notification (API):<br>
    - Envoyer le token notification : http://localhost:3000/auth/<br>
    - Récupérer le token notification en fonction de l'id : http://localhost:3000/recupToken/<br>

>Critère de validation:<br>
    -Cette user story est valider si les utilisateurs peuvent recevoir des notifiactions quand ils recoivent une message d'une conversation avec les 
    informations cité plus haut .

>Lien avec d'autres user stories : <br>
     - US1 : Pouvoir stocké le token expo push notification lors de l'inscription dans la table utilisateur.<br>
     - US5 : Pouvoir récupérer le message qu'il envoie dans le tchat et l'envoyé à la personne cibler via la notification
</details>

***

### US9- En tant que utilisateur, j'aimerais noter des utilisateurs

_**rédigé par joachim sanglier**_

<details>
<summary>Détails</summary>
<br>

En tant qu'utilisateur, je souhaite pouvoir noter les utilisateurs ayant répondu à ma demande de service ainsi que de laisser un commentaire afin d'orienter les autres utilisateurs.
>Description :<br>
-La notation se fera uniquement après la clôture de la demande,<br> 
-L'utilisateur peut décider de ne pas noter l'utilisateurs lui ayant rendu le service,<br>

![nottt](https://user-images.githubusercontent.com/56150685/100992317-5389d900-3554-11eb-8cb2-2faca8bdff81.PNG)
<br>
-La notation se fera via un système d'étoiles (de 1 - médiocre à 5  - très bien),<br>

![notation](https://user-images.githubusercontent.com/56150685/100992507-89c75880-3554-11eb-9985-2b264a15bc6c.PNG)
<br>
-l'utilisateur n'aura pas la possibilité de noter des utilisateurs qui n'ont pas répondu à sa demande de services,<br>
-l'utilisateur pourra laisser un commentaire mais celui-ci est optionnel,<br>
</details>

***

### US10- En tant que utilisateur, j'aimerais pouvoir discuter par appel vidéo avec un autre utilisateur.<br>
### US11- En tant que utilisateur, j'aimerais avoir un historique de mes demandes.<br>
### US12- En tant que utilisateur, j'aimerais avoir un répertoire pour contacter facilement mes proches
### US13- En tant que utilisateur, j'aimerais ajouter un contact dans le répertoire
### US14- En tant que utilisateur, j'aimerais supprimer un contact du répertoire
### US15- En tant que utilisateur, j'aimerais avoir un historique de demandes
### US16- En tant que utilisateur, j'aimerais créer des groupes de discussion
### US17- En tant que utilisateur, j'aimerais supprimer un groupe
### US18- En tant que utilisateur, j'aimerais ajouter un membre au groupe
### US19- En tant que utilisateur, j'aimerais quitter le groupe
### US20- En tant que utilisateur, j'aimerais retirer un membre du groupe
### US21- En tant que utilisateur, j'aimerais gérer mes demandes
### US22- En tant que utilisateur, j'aimerais pouvoir consulter le profil de l'utilisateur qui fait une demande
### US23- En tant que utilisateur, j'aimerais recevoir un email de confirmation pour valider l'inscription
### US24- En tant que utilisateur, j'aimerais l'utilisateur doit pouvoir supprimer son compte
### US25- En tant que utilisateur, j'aimerais consulter les membres du groupe
### US26- En tant que utilisateur, j'aimerais pouvoir signaler un utilisateur
### US27- En tant que administrateur de l'application, j'aimerais pouvoir traiter les signalements faits par les utilisateurs.


### <u>Contraintes du projet</u>

* Contrainte en terme de délai

    A partir de la livraison du cahier de charges, nous disposons de 90 jours pour déployer la plateforme. Ce délai est plutôt limité compte tenu du fait que nous avons d’autres projets en cours.

* Contrainte technique

    Technologies à utiliser : Nous travaillerons avec React js en front-end et Node js en back-end et pour la Base de données nous utiliserons MySQL.

    L'application sera exclusivement déployée sur Android.
 
### <u>Planning</u>

Le projet sera ensuite découpé en 3 phases :

* Phase de prototypage (10 jours environ) : Construction des maquettes, validation des choix d'architectures et de technologies.
* Phase de développement du pilote (65 jours environ) : Développement de l'ensemble des fonctionnalités, intégration des maquettes. . 
* Phase de test entiers (5 jours) :Test unitaires
* Phase de déploiement (10 jours environ) : Mise en production de l'application.