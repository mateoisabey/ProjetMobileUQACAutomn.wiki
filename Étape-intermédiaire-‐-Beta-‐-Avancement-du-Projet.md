## Avancement du projet

Toutes les données sont désormais reliés avec la base de données. On retrouve donc les données de connexion / inscription et modification du mot de passe relatifs aux utilisateurs, ainsi que les messages des conversations entre eux. Le projet a également bien avancer sur la partie de gestion des différentes annonces et la partie messagerie.

## Modifications apportées

* Base de données intégrée à l'application
* Connexion / inscription / Modification du mot de passe et des informations reliés à un compte sont fonctionnels et en lien avec la base de données
* Lors de la création d'une activité, celle-ci apparaît donc bien sur tous les autres comptes utilisateurs sauf celui de celui qui à poster l'annonce
* Lorsque une activité à été aimée par un utilisateur, celui qui l'a posté reçoit un invitation instantanée pour discuter avec la personne qui a aimée l'activité qu'il peut accepter ou décliner. Pareillement quand une activité a été ignorée elle n'apparaît plus dans le fils des activités de l'utilisateur.
* Les messages entre ces deux personnes fonctionnent bien en temps réel et ils sont donc bien enregistrés dans la base de données
* Modification du thème de la page principale de l'application en accord avec les couleurs du logo
* Modification du design de la page concernant une conversation (ajout des messages envoyés dans une bulle verte et les messages reçus dans une bulle rouge)
* Ajout également du nom de l'utilisateur concerné dans la conversation (en haut)
* Lorsque une activité à été aimée par un utilisateur, dans la page des conversations un encadrement sur l'invitation indique qu'il y a eu une nouvelle demande par un encadrement
* Ajout de la déconnexion



## Problèmes rencontrés

* Difficulté a ajouter le listener pour que les invitations (lorsqu'une activité à été aimée par un utilisateurs) et les différents messages entre les utilisateurs soient instantané
* Mise en place des éléments en lien avec la BDD (Messagerie, Creation ou Connexion de compte ...)

## Tâches à réaliser

* Peaufiner le visuel des interfaces de la page : Message et Ajout
* Système de notifications
* Modification de la selection des sports via une liste déroulante
* Ajout des images pour les activité visibles dans le fil
* Ajout des cookies pour rester connecté même quand on ferme l'application
* Regler le splashScreen
* Informations du profil de la personne sur la conv
* retour en arrière dans l'ajout d’activité
* ajouter le scroll des conversations
* Accepter ou refuser sur le détail
* Pseudo a la place de nom 
* Ajouter les notifs / encadrements 
* Enlever la barre de navigation a la deconnexion
* Nom des conversations (ajouter l'activité)



## Instructions pour tester l’application

1. Clonez le dépôt GitHub
2. Ouvrez l’application sur Android Studio
3. Créer un compte ou se connecter
4. Accepter ou décliner les activités proposées
5. Naviguez entre les différentes pages (profil, messagerie) 
6. Dans la messagerie : voir mes conversations / Accepter ou decliner les offres pour faire du sport
7. Ajouter une activité en y renseignant les différentes informations
8. Voir les informations de mon profil / modifier ces informations


5 Questions : 

1. Que pensez-vous de l’interface utilisateur ? Est-elle intuitive et facile à utiliser ?
2. Y a-t-il une fonctionnalité que vous aimeriez voir ajoutée ou améliorée ?
3. Est-ce que les informations affichées (sports pratiqués, niveau, disponibilité) sont suffisantes pour choisir un partenaire de sport ?
4. Est-ce que les fonctionnalités de messagerie et de planification de sessions sportives sont pratiques à utiliser ?
5. Rencontrez-vous des bugs ou des problèmes techniques ? Si oui, lesquels ?


