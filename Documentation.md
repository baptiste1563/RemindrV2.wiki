1.  ## Technologies utilisée
* **NextJS** : Nous avons choisi le Framework NextJS car c'est la technologie que Baptiste connaissait le mieux et aussi parce que NextJS est une technologie montante
* **React** : Nous avons utilisé React pour le Front. Nous l'avons choisi car elle est ajoutée automatiquement avec NextJS et c'est le Framework de front le plus utilisé.
* **Prisma** : Nous l'avons utilisé pour la gestion de la base de donnée car Prisma gères automatiquement les liaisons entre les tables. De plus, nous l'avons choisi car c'est un ORM qui fonction très bien avec la solution Next-Auth.
* **Next-Auth** : Nous l'avons utilisé pour la connexion au site avec GitHub. Nous l'avons choisi car c'était une solution facile à mettre en place.
2. ## Structure du projet
* ### **Le Front**
  * **index.jsx** : Cette page contient la page de connexion si on n'est pas connecté, ou alors le tableau de bord avec la création de groupe, la liste des rappels qui arrivent a échéance dans 5 jours, et la liste des groupes auxquels on appartient.
  * **group/[id].jsx** : Cette page affiche les information du groupe avec le nom, la description, les membres, les rappels et 2 formulaire pour ajouter des rappels ou des membres.
  * **remind/[id].jsx** : Cette page affiche les informations d'un rappel. On peut ainsi le modifié ou le supprimer.
* ### **Le Back**
  * **add_group.js** : Cette page est appelé quand on rempli le formulaire dans le tableau de bord pour la création d'un groupe. Elle va ajouter un groupe à la base de donnée seulement si il n'existe pas de groupe ayant le même nom. Puis on va ajouter l'utilisateur connecté au groupe.
  * **add_user.js** : Cette page est appelé quand on rempli le formulaire dans la page d'un groupe pour l'ajout d'un utilisateur. Elle va donc ajouter l'utilisateur dont le mail est écrit dans le formulaire et vérifier s'il existe bien dans la base de donnée.
  * **add_remind.js** : Cette page est appelé quand on rempli le formulaire dans la page d'un groupe pour la création d'un rappel. Elle va ajouter un rappel dans la base de donnée.
  * **delete_remind.js** : Cette page est appelé quand on clique sur le bouton "supprimer" dans la page d'un rappel. Elle va supprimer le rappel sur lequel on est actuellement de la base de donnée.
  * **update_remind.js** : Cette page est appelé quand on rempli le formulaire dans la page d'un rappel pour la modification du rappel. Elle va modifier le rappel sur lequel on est actuellement de la base de donnée.
3. ## Détails mise en œuvre
