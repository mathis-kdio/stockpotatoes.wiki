# Bienvenue sur le wiki de Stockpotatoes 3 !

# ANCIENNE DOCUMENTATION
[Documentation de Stockpotatoes](https://stockpotatoes.ovh/Documentation.pdf)

[Documentation d'installation](https://stockpotatoes.ovh/illustration.pdf)

## Introduction
### Stockpotatoes en quelques mots....
L'enseignant prépare son exercice Hotpotatoes et le publie lui-même sur le serveur sans connaissances informatiques particulières. L'élève ouvre la page d'accueil du serveur, s'identifie, choisit son exercice, le réalise... 
L'enseignant visualise les notes obtenues par les élèves aux exercices qu'il a publié.


## CARACTÉRISTIQUES
Que se passe-t-il quand pas moins de 400 exercices Hotpotatoes doivent être-mis à disposition des élèves en intranet ou sur internet ? Ben, l'administrateur (bénévole ;))-Ah ! c'est vous ? ) s'enfuit en courant ! Donc essayons de faire en sorte que chaque enseignant soit responsable de la mise en ligne ! Et si en prime, le score de chaque élève peut être enregistré, c'est déjà le bonheur....
### 5 niveaux d'utilisation :
1. Administrateur 
2. Enseignant
3. Élevé en mode évaluation avec score 
4. Élevé ou enseignant en mode visiteur 
5. Envoi d'exercices sur le serveur 

### Élevé en mode évaluation avec score
* L'élève s'identifie en sélectionnant sa classe, son nom et tape son mot de passe
* Il choisit un niveau (ex Primaire, Collège, Lycée ...) Et une matière (Anglais) et un thème d'étude (Verbes irréguliers) 
* Il sélectionne alors un des exercices proposé à la publication, et autorisé à évaluation par l'enseignant, puis le réalise ... 
* Son score est enregistré ainsi que date et heure du test.

### Élevé ou enseignant en mode visiteur 
* Mode entrainement - même fonctionnalités que ci-dessus sans enregistrement du score 
* Si vous êtes hébergé sur le Net, votre collègue d'un autre établissement peut venir travailler sur vos exercices avec ses élèves via ce mode pour peu que vous lui communiquiez l'adresse de votre site. 

### Enseignant 
* L'enseignant prépare ses exercices-Il s'identifie via un mot de passe. 
* Il "monte" ses fichiers sur le serveur et complète la fiche renseignement de l'exercice 
* Il peut le laisser en attente et ainsi différer sa publication ou autoriser sa publication (par défaut) 
* Il peut le paramétrer dans le mode évaluation (enregistrement du score) ou mode visiteur (entrainement) 
* Il peut gérer ultérieurement ces paramètres °L'enseignant liste les dernières activités des élèves 
* Il visualise les scores réalisés pour un exercice dans une classe donnée et imprime (notes sur 20) 
* Il peut exporter ces résultats au format Excel 
* Il gère éventuellement la remise à blanc des notes °Il gère ajout, modification et suppression des exercices. 
* Il gère pour sa matière les thèmes d'étude (En anglais > Verbe irréguliers -For Since Ago etc..). La création des matières relève de l'administrateur. 
* L'enseignant n'est pas identifié de façon nominative, volontairement ! Cela entraine concertation entre enseignants d'une même matière sur la gestion des exercices proposés aux élèves. On mutualise entre collègues ! 
Un nom d'auteur figure cependant sur la fiche d'identification de l'exercice 
Une des applications les plus intéressantes est l'élaboration des exercices par les élèves. Nous avons tous été confronté dans la panique de fin de cours au problème du ramassage de ces travaux d'élèves et de leur mise en ligne. Sous autorisation, les élèves peuvent ici monter les exercices qu'ils ont réalisés sur le serveur.

### Administrateur 
* Ces scripts sont écrits en PHP et nécessitent une version PHP 4.3 minimum -Installation d'EasyPHP 1.7 préalables... 
* Les données sont enregistrées dans une base de donnée MySql. 
* L'administrateur crée et gère les matières et les niveaux (ex Primaire, Collège, Lycée ...) 
* Il insère en début d'année les noms, prénoms, classe des élèves depuis un fichier 'txt' et gère les modifications 
* Contrainte : Dans le fichier de configuration de Hotpotatoes, indiquer en lieu et place de l'adresse courrier l'expression "../../traitement.php". 
* Les exercices proposés sont rangés séparément dans des dossiers "matière" avec leurs pièces jointes respectives sur le disque dur serveur. 
* La gestion peut évidemment être contrôlée avec PhpMyAdamin