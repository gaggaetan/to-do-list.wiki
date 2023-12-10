## L'objectif du projet
L'objectif du projet est de créer un programme permettant de partager une liste de tâches entre un grand nombre de clients. Pour cela, une base de données SQL sera utilisée pour stocker les tâches à accomplir. Cette base de données écoutera un port pour détecter si un client effectue une requête.

Il peut y avoir un nombre indéfini de clients communiquant avec la base de données. Tout ceux si pourront effectuer des requêtes pour ajouter tâche, supprimer une tâche et la clôture de la base de données. De plus, la base de données devra informer tous les clients dès qu'elle recevra une requête d'un client, afin qu'ils soient informés des changements éventuels dans les tâches.

## lien vers la vidéo
Voici le lien vers la vidéo : [ici](https://ephec.sharepoint.com/:v:/r/sites/enregistrement796/Documents%20partages/General/Recordings/R%C3%A9union%20dans%20%C2%AB%C2%A0General%C2%A0%C2%BB-20231210_031817-Enregistrement%20de%20la%20r%C3%A9union.mp4?csf=1&web=1&e=Ue9bXP&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

## Les AA avec une petite explication
Pour ce projet j'ai voulu apprendre le python avancé en passant par 8 AA, les voici avec une petite explication de leur implémentation.

- __INEG-1 (socket) :__ Avec l'objectif de faire un programme avec plusieurs clients, des sockets seront utiliser pour faire la communication entre les clients et la base de données.
- __INEG-2 (DB) :__ Avec l'objectif de garder un nombre non défini de taches, une base de donnée en sqlite sera utilisé dans le programme relier à des socket pour parler aux clients.
- __INTEG-3 (Model-View-Présentateur) :__ Voir sur ce wiki : [ici](https://github.com/gaggaetan/to-do-list/wiki/Model%E2%80%90View%E2%80%90Pr%C3%A9sentateur)
- __INTEG-4 (programmation concurrente) :__ La programmation concurrente, m'a été très utilise dans mon projet car elle m'a permis de faire en sorte que toutes les requêtes par socket soit faite par un thread différent ce qui donc ne ralentis pas le programme principal (Cela pouvait causer de problèmes à la DB avec les multiples clients). J'ai aussi utiliser la programmation concurrente pour les clients, car ils doivent pouvoir interagir avec la ligne de commande pour par exemple créer des taches et aussi écouter un port où la DB pourrait les notifier qu'elle à été modifier.

- __PY2-5 (expression régulières) :__ Pour cela je vais utiliser regex qui va vérifier si le nom et prénom du client à bien un espace entre les deux, ce qui confirme la présence du nom et prénom, et que celui ci n'a pas de caractère spéciaux dedans (éviter que les clients écrive n'importe quoi). J'utilise aussi regex pour vérifier à un moment si ce que l'utilisateur met est bel et bien un nombre. Et dernièrement je l'utilise pour vérifier que le client n'entre pas de ' dans ses commandes, ce qui pourrait être mal interpréter par la DB.
- __PY2-6 (fonctionnalité avancé) :__ Comme fonctionnalité avancé, j'ai décider d'utiliser le fichier "requirement.txt" pour y faciliter l'installation automatique des librairies. (on peut le mettre à jour dans _Tool/sinc python requirement_). Il y n'y a pas beaucoup de lignes car la plupart des librairies que j'ai utiliser sont déjà dans python par défaut.

- __PROJECT-4 (utilisation d'un repository) :__ j'ai utiliser un repository GitHub pour y stocker mon code combiner à GitHub Destop pour y pusher mon code.

- __DEVOPS-4 (CI-CD) :__ Pour valider cette compétence, j'ai décider d'automatiser la vérification du linter quand on push notre code dans GitHub. ¨Pour cela on doit créer un fichier .github/workflows/CI-CD.yml dans le projet et y mettre ce que l'on veut automatiser. Une fois cela fait, on peut aller voir dans GitHub/Action et voir la si notre code à bel et bien passer les test de vérification (du linter dans mon càs) à chaque fois que l'on push notre code dedans (j'ai bien galérer à mettre mon code au norme pylint, j'ai eu besoin de 9 commits 😅 car il est très exigent. Après réflexion ces commits aurait du être dans un branche que je merge à la main une fois le tout correct )

