# Fonctions implémentés
* Base de données intégrée à l'application
* Connexion / inscription / Modification du mot de passe et des informations reliés à un compte sont fonctionnels et en lien avec la base de données
* Ajout des sports revisité (avant il fallait les séparer par une virgule dans un champ de texte. Maintenant on peut les ajouter un par un et les supprimer avec l'icone de la poubelle).
* Lors de la création d'une activité, celle-ci apparaît donc bien sur tous les autres comptes utilisateurs sauf celui de celui qui à poster l'annonce
* Fonctionnalité de swipe fonctionnelle
* Lorsque une activité à été aimée par un utilisateur, celui qui l'a posté reçoit un invitation instantanée pour discuter avec la personne qui a aimée l'activité qu'il peut accepter ou décliner. Pareillement quand une activité a été ignorée elle n'apparaît plus dans le fils des activités de l'utilisateur.
* Les messages entre ces deux personnes fonctionnent bien en temps réel et ils sont donc bien enregistrés dans la base de données
* Notification avec un point rouge pour les nouveaux messages
* Modification du thème de la page principale de l'application en accord avec les couleurs du logo
* Modification du design de la page concernant une conversation (ajout des messages envoyés dans une bulle verte et les messages reçus dans une bulle rouge)
* Ajout également du nom de l'utilisateur concerné dans la conversation (en haut) avec ses informations disponible si on click sur le nom de l'utilisateur (lien souligné avec une couleur qui incite a clicker)
* Lorsque une activité à été aimée par un utilisateur, dans la page des conversations un encadrement sur l'invitation indique qu'il y a eu une nouvelle demande par un encadrement
* Possibilité de se déconnecter


# Fonctions a faire idéalement

* Notifications intégrés sur le telephone pour pouvoir être informé des matchs sportifs et des messages en temps réel
* Ajouts des images : en cours de développement avec quelques bug a corriger.

# Test d'utilisabilité

<img width="708" alt="Capture d’écran 2024-12-08 à 15 45 46" src="https://github.com/user-attachments/assets/61d19541-2233-4c16-b74a-b4396fed2b06">

Grace au test que nous avons réalisé nous avons detecter 6 erreurs dont 1 critique que nous avons corrigé en suivant.
On obtiens une moyenne de 83,5 sur les résultats de nos test. Ce qui est un bon score mais qui aurait pue être plus élever sans les erreurs que les testeurs ont trouvés.

<img width="935" alt="Capture d’écran 2024-12-08 à 15 49 51" src="https://github.com/user-attachments/assets/20347720-6b3d-438d-8d97-6656c2103881">

Question avec le score le plus faible :
* Je voudrais utiliser ce système fréquemment
* Il y a trop d’incohérences dans ce système

Nous pouvons grace a ces résultats dire que les tests ont surement été tester par le mauvais groupe de personne. (Testeurs n'aillant pas d'attrait pour le sport)
Pour la deuxième question le problème venait de manque de d'affordance dans certains écrans.(ce qui a été corrigé)