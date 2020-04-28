## Comment configurer Hotpotatoes pour vos prochains exercices ?

### Enlever les boutons
Dans chaque module de hotpotatoes, cliquer sur Option, Configurer l'aspect de la page Web.

Cliquer sur l'onglet bouton (écran ci-dessous) et décochez les éventuels boutons de navigation. Mais laissez coché "Inclure un bouton Index ou Sommaire".  
Remplissez le libellé avec "Abandon - Autre exercice" et mettre "../../../accueil_eleve.php" pour le chemin.  
Voir l'image ci-dessous :  
![HotPotatoes_buttons](https://stockpotatoes.ovh/include/images/doc/HotPotatoes_buttons.png)

### Récupérer les résultats de vos élèves
Cliquer ensuite sur l'onglet "Courriel" ou "CGI"

Cocher "Envoyer les résultats" puis dans le premier champ Adresse du Script, taper :

**../../traitement.php**

Respecter rigoureusement la syntaxe (minuscules, points, sans espaces). Les étourdis auront bien remarqué le double ../../ devant traitement.php. On remonte de deux étages dans l'arborescence !

![HotPotatoes_CGI](https://stockpotatoes.ovh/include/images/doc/HotPotatoes_cgi.png)

Cliquer enfin sur "Enregistrer" puis OK

Rappel : cette opération est à faire une seule fois pour chaque module de votre Hotpotatoes sur lequel vous composez vos exercices.

### Enlever la demande de pseudo au début de l'exercice
**LA PARTIE LA PLUS COMPLIQUEE**  
En effet, avec l'activation de "Envoyer les résultats" active aussi la demande d'un pseudo au début des exercices. Mais stockpotatoes n'a pas besoin de ce pseudo pour fonctionner car l'élève c'est identifié avant.  
Voici la marche à suivre pour désactiver la demande :  
ATTENTION nous allons modifier un fichier source pensez à vous en souvenir !

Rendez-vous dans le dossier source de HotPotatoes. Par exemple : C:\Program Files (x86)\HotPotatoes7\source  
Puis ouvrez le fichier : "hp7sendresults.js_" avec NotePad++ par exemple  
Il faut ensuite commenter ce qu'il y a à l'intérieur de la fonction GetUserName(). Voir l'image ci-dessous

![HotPotatoes_popup](https://stockpotatoes.ovh/include/images/doc/HotPotatoes_popup.png)

Vous pouvez aussi commenter dans chaque exercice la ligne qui appelle la fonction GetUserName().
