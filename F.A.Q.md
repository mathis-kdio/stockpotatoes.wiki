# Les réponses à vos questions c'est ici !
### Sécurité
À la fin de l’installation, vous devez protéger ou plus simplement **supprimer le dossier install** afin d’éviter un acte malveillant tel la réinstallation du logiciel et par voie de conséquence, le vidage de la base stockpotatoes.  
Enfin, **n'oubliez de changer les mots de passes** de : l'enseignant, l'administrateur et de l'upload sur la page "Gestion des mots de passe" dans l'espace Administrateur ou dans /administrateur/install_param3.php
***
### Comment modifier des exercices réalisés par le passé ?
Il vous faut reprendre les fichiers sources (extension jbc par exemple) dans Hotpotatoes, modifier comme [expliqué ici](https://github.com/mathis-kdio/stockpotatoes/wiki/Configurer-Hotpotatoes).  
Fastidieux, me direz-vous ? Un joli copier coller de l’expression "../../traitement.php" et le tour est joué ;).  
N’est-ce pas l’occasion de vérifier certaines questions ? Enfin vous bénéficierez des améliorations de la version 6.
***
### Comment envoyer un fichier exercice sur le serveur ?
Mes exercices sont maintenant au format page Web. Depuis la page d’accueil de Stockpotatoes, je clique sur "Envoyer un exercice ou un document sur le serveur".  
Je tape le mot de passe que j'ai changé ! J'espère que vous n'avez pas gardé "hotpot" sinon regardez Sécurité ci-dessus.  
Ensuite j'effectue les consignes demandées sur la page.  
Je pense à cocher "Publier en ligne" (pour un usage immédiat) et "Avec enregistrement" de la note si je désire une note de l’élève.
***
### Comment envoyer les images intégrées dans un exercice ?
Vous avez déjà envoyé la page Web (fichier d’extension HTM ou HTML).  
Pour envoyer les fichiers joints (images, vidéos, sons) vous trouverez un lien dans l'espace Upload nommé : "Ajouter des fichiers liés à un exercice Hotpotatoes (images, sons...)".  
Ensuite il ne vous reste plus qu'à suivre les consignes.
***
### Je souhaiterais remplacer les matières par des Capacités.
Il vous suffit de les créer en lieu et place des thèmes d’étude.  
Pour information, la création d’une matière entraîne la création d’un répertoire sur le disque dans lequel seront rangés les exercices. Les niveaux sont un simple filtre sur une matière.
***
### Comment faire pour abandonner un exercice en cours
Si l’élève va jusqu’au bout après avoir répondu correctement à ses questions, il retourne sur la page accueil_eleve.php.  
Si l’élève désire abandonner en cours de route, il doit utiliser le bouton "Abandonner - Choisir un autre exercice" que vous aurez configuré lors de la création de l'exercice.
Tout cela est expliqué [sur cette page !](https://github.com/mathis-kdio/stockpotatoes/wiki/Configurer-Hotpotatoes)
***
### Les questions de l’exercice Hotpotatoes ne s’affichent pas. Seules les consignes s’affichent.
Vous avez probablement repris un ancien exercice dans la dernière version Hotpotatoes 6. Un ancien QCM fait avec la version 5 ET POSSEDANT un texte d’accompagnement (consigne), pose problème.  
Vous devez reprendre ces vieux QCM existant, avec votre Hotpotatoes version 5.  
NB : Dans le cas de la création d’un nouvel exercice, vous pouvez prendre la version 5 ou la 6. Attention cependant, un navigateur trop ancien peut poser problème à l’affichage d’un exercice construit avec les subtilités du langage HTML de la version 6 de Hotpotatoes.
***
### À quoi sert l’invite JavaScript au lancement de l’exercice Hotpotatoes ou l’élève doit taper son nom ?
À rien ! Je vous explique d'ailleurs comment l'enlever [en cliquant ici](https://github.com/mathis-kdio/stockpotatoes/wiki/Configurer-Hotpotatoes#enlever-la-demande-de-pseudo-au-d%C3%A9but-de-lexercice)  
En effet, l'élèves c'est déjà identifié en début de session. Il peut taper ici n’importe quoi, (mais il doit obligatoirement taper quelque chose) puis cliquer sur OK. Étrange me direz-vous ? Cette fenêtre est propre au fonctionnement de Hotpotatoes. Vous avez donc le choix entre l'enlever ou la garder.
***
### Comment fonctionne l’envoi de fichier dans Stockpotatoes ?
Dès que vous envoyez un exercice ou document, les opérations suivantes sont réalisées :
1. Analyse du nombre de documents déjà envoyés (Valeur max de ID_quiz dans la table stock_quiz) soit par exemple 18.
2. Création d’un dossier Q19 … (18 + 1) dans le dossier de la Matière sélectionnée.
3. Envoi du fichier dans Q19.
4. Écriture des infos relatives à ce fichier dans l’enregistrement 19 de la table stock_quiz.
***
## Si vous avez des questions n'hésitez pas
Vous pouvez le faire [ici sur GitHub](https://github.com/mathis-kdio/stockpotatoes/issues) ou sur [stockpotatoes.ovh](https://stockpotatoes.ovh/contact.php)