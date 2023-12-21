1.  ## Technologies utilisée
* **NextJS** : Nous avons  choisi le Framework NextJS car c'est la technologie que Baptiste connaissait le mieux et aussi parce que NextJS est le Framework le plus utilisé en développement web.
* **React** : React étant ajouté automatiquement avec Next, nous l'avons utilisé pour le Front.
* **Prisma** : Nous l'avons utilisé pour la gestion de la base de donnée car Prisma gères automatiquement les liaisons entre les tables.
* **Next-Auth** : Nous l'avons utilisé pour la connexion au site avec GitHub.
2. ## Structure du projet
* **Les pages de front**
  * **index.jsx** : Cette page contient la page de connexion si on n'est pas connecté, ou alors le tableau de bord avec la création de groupe, la liste des rappels qui arrivent a échéance dans 5 jours, et la liste des groupes auxquels on appartient.
  * **group/[id].jsx** : Cette page affiche les information du groupe avec le nom, la description, les membres, les rappels et 2 formulaire pour ajouter des rappels ou des membres.
  * **remind/[id].jsx** : Cette page affiche les informations d'un rappel. On peut ainsi le modifié ou le supprimer.
* **Le Back-end**
  * **add_group.js** : 
  * **add_user.js** : 
  * **add_remind.js** : 
  * **delete_remind.js** : 
  * **update_remind.js** : 
3. ## Détails mise en œuvre