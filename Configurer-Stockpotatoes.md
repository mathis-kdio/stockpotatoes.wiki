# Configuration de Stockpotatoes nécessaire

Avant que vos élèves ne puissent vraiment utiliser Stockpotatoes il va encore falloir un peu travailler un peu !

## Ajout d'un niveau
C'est la première étape ! Il faut créer un niveau par exemple : CM2, 6ème, 1ère.  
Pour cela rendez-vous dans l'Espace Administrateur puis sur la page "Gestion des matières et des niveaux".  
![Page gestion des niveaux Stockpotatoes](https://stockpotatoes.ovh/include/images/doc/gestion%20niveau.png)  
Il ne vous reste plus qu'à créer un nouveau niveau dans la case correspondante et cliquer sur le bouton associé.  
À partir du moment où vous aurez au moins 2 niveaux vous pourrez modifier leur ordre.  
***
## Ajout d'une matière
C'est la deuxième étape et elle se situe sur la même page que pour l'ajout d'un niveau !  
En plus des niveaux il va vous falloir créer une matière par exemple : anglais, français, histoire-géographie.  
En effet, la matière étant un moyen de classer les exercices dans la base de donnée, l'ajout d'une matière va aussi entrainer la création d'un dossier dans le dossier "Exercices" où seront stocké les exercices associés à cette matière. Voir l'image ci-dessous  
![arbo](https://stockpotatoes.ovh/include/images/doc/arbo.gif)

Pour cela rendez-vous dans l'Espace Administrateur puis sur la page "Gestion des matières et des niveaux".  
![Page gestion des niveaux Stockpotatoes](https://stockpotatoes.ovh/include/images/doc/gestion%20niveau.png)  
Il ne vous reste plus qu'à créer une nouvelle matière dans la case correspondante et cliquer sur le bouton associé.  
À partir du moment où vous aurez au moins 2 matières vous pourrez modifier leur ordre.  
***
## Ajout d'un thème d'étude
C'est la troisième étape, on avance ! Il faut créer un thème par exemple : Leçon 1, Le théorème de Pythagore, etc.  
Pour cela rendez-vous dans l'Espace Enseignant puis sur la page "Gestion des thèmes d'étude dans une matière". 
Vous devez ensuite choisir une matière et un niveau que vous avez créé précédemment.   
![Page gestion des thèmes Stockpotatoes](https://stockpotatoes.ovh/include/images/doc/gestion_themes.png)  
Il ne vous reste plus qu'à insérer un nouveau thème d'étude à droite.
Une fois que vous avez fait cela, n'oubliez pas de modifier la date d'apparition et de disparation (ceci est un ajout de Stockpotatoes 3, n'hésitez pas à me faire un retour).    
À partir du moment où vous aurez au moins 2 thèmes vous pourrez modifier leur ordre.  
***
## Ajout d'une catégorie
Cette étape est une nouveauté de Stockpotatoes 3 ! La catégorie est en quelque sorte une sous catégorie d'un thème d'étude.  
Par exemple votre matière est le français et vous avez un thème nommé Leçon 1. Grâce aux catégories vous pourrez filtrer vos exercices avec les catégories vocabulaires, grammaire que vous aurez décidé d'ajouter 
Pour cela rendez-vous dans l'Espace Enseignant puis sur la page "Gestion des catégories d'étude dans une matière".  
![Page gestion des catégories Stockpotatoes](https://stockpotatoes.ovh/include/images/doc/gestion_categories.png)  
À partir du moment où vous aurez au moins 2 niveaux vous pourrez modifier leur ordre.  
***
## Ajout d'une classe
C'est l'étape la plus longue car il va vous falloir ajouter vos élèves ! Il existe plusieurs façons d'ajouter des élèves sur Stockpotatoes.
### Pour les débutants :
Rendez-vous dans l'Espace Administrateur puis sur la page "Gestion des élèves".  
![Page gestion des élèves Stockpotatoes](https://stockpotatoes.ovh/include/images/doc/gestion_eleves.png)  
À partir du moment où vous aurez au moins 2 niveaux vous pourrez modifier leur ordre.  
### Pour les débrouillards :
Vous pouvez ajouter quelques élèves comme expliqué au-dessus.  
Puis rendez-vous dans votre espace phpmyadmin et exportez-la au format sql table stock_eleve.  
Vous n'avez plus qu'à la remplir avec vos autres élèves. À vous de voir si cette méthode est plus rapide pour vous.
### Autre :  
Si vous rencontrez un problème n'hésitez pas à me contacter. Si vous avez une autre méthode n'hésitez pas non plus à la partager.  
Je suis conscient que l'ajout d'élève est long (heureusement ce n'est qu'une fois par an). Je compte développer une nouvelle méthode.  
Il existe une autre méthode avec des fichiers txt mais elle ne marche plus avec Stockpotatoes 3
***
## Ajout d'un exercice
C'est la dernière étape ! L'ajout d'exercices HotPotatoes.
Pour cela rendez-vous dans l'Espace Upload puis sur la page "Envoyer un exercice Hotpotatoes".  
Vous devez ensuite choisir une matière et un niveau que vous avez créé précédemment.  
![Page envoyer un exercice Hotpotatoes Stockpotatoes](https://stockpotatoes.ovh/include/images/doc/ajout_exo_hotpotatoes.png)  
Il ne vous reste plus qu'à remplir les différentes cases et de valider à la fin.

Une fois cela fait, pour ajouter un fichier à cet exercice rendez-vous sur la page "Ajouter des fichiers liés à un exercice Hotpotatoes (images, sons...)".  
Vous devez ensuite choisir une matière et un niveau que vous avez créé précédemment.  
Ensuite sélectionnez un thème d'étude sur la gauche et sélectionnez l'exercice en question.  
Et voilà vous n'avez plus qu'à ajouter vos images, sons, vidéos. Ils seront ajoutés et vous pourrez les retrouver dans le dossier associé à l'exercice sur votre serveur.

Vous pouvez donc ne pas utiliser cette page pour les fichiers joints et directement les mettre dans le dossier de votre exercice si vous avez une grande quantité de fichiers joints à mettre.
***
### Suggestion
Cette page est l'une des plus importantes de ce wiki. Si vous avez une suggestion n'hésitez pas!!
