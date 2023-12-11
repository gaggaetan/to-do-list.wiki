## Qu'est ce que le modelé Model-View-Présentateur ?
Le Model-View-Présentateur est une manière architecturale de représenter un programme. Ce modèle est souvent utiliser lorsque nous devons gérer plusieurs clients car cela les obligent de passer par le "présentateur", ce qui va faciliter la programmation en cas de modifications dans le code.

Plus concrètement, nous avons 3 catégories dans notre programme : 
- Le modèle : Le modèle contient toutes les informations (ex : DB) et les parties logique de l'application. Celui ci est unique dans l'application. Celui ci ne contient aucune logique lié à l'interface utilisateur. Quand le modèle veut communiquer avec la vue, il doit passer par le présentateur.
- La vue : La vue va gérer tout ce qui est lier à l'affichage des informations, il devra aussi s'occuper des interactions avec l'utilisateur. Quand la vue veut communiquer avec le modèle, il doit passer par le présentateur. il peut bien sur y avoir plusieurs vue (donc utilisateurs).
- Le présentateur : Celui ci va agir comme intermédiaire entre le modèle et la vue. il va plus concrètement traiter les demandes de la vue et les transférer au modèle si besoin (et vice -versa).

## Dans mon projet
Comme vous avez pu le savoir, mon projet va utiliser plusieurs utilisateur et une base de donné, ce qui en fait le modèle : Model-View-Présentateur parfait pour illustrer les interactions entre le(e) client(s) et la base de données.

Avant que vous voyez mon schémas, je tenais juste à préciser que mon projet ne respecte pas dans le MVP à 100%, car il y a un lien direct entre le modèle et la vue. Ce lien permet au modèle de préciser que sa base de données à été modifier. Je pourrais modifier le code et le faire passer par le présentateur mais, cela serait juste moins efficaces avec juste 2 fois plus de requêtes et un thread qui écoute sans cesse un port dans le présentateur pour intercepter les requêtes du modèle avant de renvoyer la même requête (socket) à la vue.

## Mon shémas de Model-View-Présentateur:
![image](https://github.com/gaggaetan/to-do-list/assets/104975033/f405c634-2ce6-4bef-a5b8-83bd42ca8a33)


