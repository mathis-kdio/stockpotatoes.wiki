# Les réponses à vos questions c'est ici !
### Sécurité
À la fin de l’installation, vous pouvez protéger - ou supprimer - le dossier install afin d’éviter un acte malveillant tel la réinstallation du logiciel et par voie de conséquence, le vidage de la base stockpotatoes. Enfin, n’oublions pas que ce fichier documentation contient les mots de passe par défaut.
***
### Comment modifier des exercices réalisés par le passé ?
Il vous faut reprendre les fichiers sources (extension jbc par exemple) dans Hotpotatoes, modifier les écrans ci-dessus et recréer la page Web. Fastidieux, me direz-vous ? Un joli copier coller de l’expression "../../traitement.php" et le tour est joué ;). N’est-ce pas l’occasion de vérifier certaines questions ? Enfin vous bénéficierez des améliorations de la version 6.
***
### Comment envoyer un fichier exercice sur le serveur ?
Mes exercices sont maintenant au format page Web. Depuis la page d’accueil de Stockpotatoes, je clique sur Envoyer un exercice ou un document sur le serveur. Je tape le mot de passe hotpot puis effectue les consignes demandées sur la page. Je pense à cocher Publier en ligne (pour un usage immédiat) et Avec enregistrement de la note si je désire une note de l’élève.
***
### Comment envoyer les images intégrées dans un exercice ?
Vous avez déjà envoyé la page Web (fichier d’extension HTM ou HTML). Pour envoyer les fichiers joints (images, vidéos, sons, vous trouverez un lien en haut et à droite de la page Mettre un exercice en ligne intitulé Ajouter des fichiers (images, son, vidéo liés à un exercice). Suivez les consignes.
***
### Je souhaiterais remplacer les matières par des Capacités.
Il vous suffit de les créer en lieu et place des thèmes d’étude.
Pour information, la création d’une matière entraîne la création d’un répertoire sur le disque dans lequel seront rangés les exercices. Les niveaux sont un simple filtre sur une matière.
***
### Comment faire pour abandonner un exercice en cours
***
### Les questions de l’exercice Hotpotatoes ne s’affichent pas. Seules les consignes s’affichent.
Vous avez probablement repris un ancien exercice dans la dernière version Hotpotatoes 6. Un ancien qcm fait avec la version 5 ET POSSEDANT un texte d’accompagnement (consigne), pose problème. Vous devez reprendre ces vieux Qcm existant, avec votre Hotpotatoes version 5NB : Dans le cas de la création d’un nouvel exercice, vous pouvez prendre la version 5 ou la 6. Attention cependant, un navigateur trop ancien peut poser problème à l’affichage d’un exercice construit avec les subtilités du langage HTML de la version 6 de Hotpotatoes.NB : Vous pouvez faire cohabiter les 2 versions sur son ordinateur.
***
### À quoi sert l’invite JavaScript au lancement de l’exercice hotpotatoes ou l’élève doit taper son nom ?
À rien ! De toute façon il a déjà identifié en début de session. Il peut taper ici n’importe quoi, (mais il doit obligatoirement taper quelque chose) puis cliquer sur OK. Étrange me direz-vous ? Cette fenêtre est propre au fonctionnement de Hotpotatoes. J’aurais pu l’éliminer, mais cela aurait nécessité trop de compétences informatiques pour les enseignants débutants. Alors, laissons cette petite fenêtre.
***
### Comment fonctionne l’envoi de fichier dans Stockpotatoes ?
Dès que vous envoyez un exercice ou document, les opérations suivantes sont réalisées :
1.  Analyse du nombre de documents déjà envoyés (Valeur max de ID_quiz dans la table stock_quiz) soit par exemple 18.
2.  Création d’un dossier Q19 … (18 + 1) dans le dossier Matière sélectionnée.
3. Envoi du fichier dans Q19.
4. Écriture des infos relatives à ce fichier dans l’enregistrement 19 de la table stock_quiz.
***
## Si vous avez des questions n'hésitez pas
Vous pouvez le faire [ici sur GitHub](https://github.com/mathis-kdio/stockpotatoes/issues) ou sur [stockpotatoes.ovh](https://stockpotatoes.ovh/contact.php)