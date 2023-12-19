Avec l'objectif de pouvoir faire des logs de manière plus détailler dans python, nous pouvons utiliser le package _logging_

Ce package va nous permettre de dans un premier temps personaliser ses logs avec par exemple l'emplacement du fichier où l'on écrit les logs, sous quel format on les écrit,.. . Pour initialiser cela on va utilsier la commmande `loggin.basicConfig()` avec de nombreux paramètre. Dans mon projet, j'ai utiliser la commande comme ceci : `logging.basicConfig(filename=r'logs\db_logs.log', level=logging.INFO, format='%(asctime)s %(levelname)s : %(message)s', datefmt='%m/%d/%Y %I:%M:%S %p')` et voici l'explication de parametre que j'aiutiliser :

- _filename=r'logs\db_logs.log'_ : Ce paramètre spécifie le chemin du fichier dans lequel les journaux seront enregistrés. Dans mon cas, les journaux sont stockés dans le dossier "logs" sous le nom de fichier "db_logs.log".
- _level=logging.INFO_ : Ce paramètre définit le niveau de gravité des messages qui seront enregistrés dans les journaux. Ici, j'ai choisi le niveau INFO, ce qui signifie que seuls les messages ayant un niveau d'INFO ou supérieur seront consignés.
- _format='%(asctime)s %(levelname)s : %(message)s'_ : Ce paramètre détermine le format dans lequel les logs seront enregistrés. Dans mon cas, j'ai choisi d'inclure le timestamp (asctime), le niveau de gravité du message (levelname), et le message lui-même.
- _datefmt='%m/%d/%Y %I:%M:%S %p'_ : Ce paramètre spécifie le format de la date et de l'heure qui seront inclus dans les logs.

Comme vous avez pu le lire avec le paramètre _level=logging.INFO_ nos logs peuvent avoir plusieurs niveau de gravité/informations. Nous en avons 5 : debug, info, warning, error et critical. Chaque niveau va avoir son type d'information (trouver sur ce [site](https://docs.python.org/fr/3/howto/logging.html)): 

- _DEBUG_ : Information détaillée, intéressante seulement lorsqu'on diagnostique un problème.
- _INFO_ : Confirmation que tout fonctionne comme prévu.
- _WARNING_ : L'indication que quelque chose d'inattendu a eu lieu, ou de la possibilité d'un problème dans un futur proche (par exemple « espace disque faible »). Le logiciel fonctionne encore normalement.
- _ERROR_ : Du fait d'un problème plus sérieux, le logiciel n'a pas été capable de réaliser une tâche.
- _CRITICAL_ :  Une erreur sérieuse, indiquant que le programme lui-même pourrait être incapable de continuer à fonctionner.
 
Ces diffèrent niveaux de logs vont permettre au moment du chois de niveau que l'on veut avec la commande _level=logging.INFO_ d'uniquement écrire les logs avec un niveau supérieur à celui qu'on à mis en paramètre.

Dans mon programme j'ai installer des logs à ma Class 'ToDoListDB' , j'ai utiliser beaucoup de logs d'infos dans mon programme pour signifier qu'une action avait été bien effectuer dans ma base de données, les logs d'erreur sont utiliser lorsqu'une action dans ma base de donnée à générer une erreur et les logs de critical sont exécuter si la base de donné n'a pas pu correctement se vider/créer.

Vous pouvez retrouver ces modifications dans le commit [72d62211e7cf74a2ec49e2d8086533494b1a4c7d](https://github.com/gaggaetan/to-do-list/commit/72d62211e7cf74a2ec49e2d8086533494b1a4c7d)

Et voila le lien de la vidéo qui montre l'implémentation de logs : [ici](https://ephec.sharepoint.com/:v:/r/sites/enregistrement796/Documents%20partages/General/Recordings/R%C3%A9union%20dans%20%C2%AB%C2%A0General%C2%A0%C2%BB-20231219_174046-Enregistrement%20de%20la%20r%C3%A9union.mp4?csf=1&web=1&e=WRD1Ia&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)