La gestion des groupes est disponible à partir du menu du personnel : ![Menu BDD](http://puu.sh/gGD6d/6c63dae0ba.png)

***

La fenêtre de gestion se compose de plusieurs champs:  

![Gestion BDD](http://puu.sh/gO6tZ/192e2ca24d.png)  

1. L'adresse IP de la base de donnée.
2. Le port de la base de donnée.
3. Le nom de la base de donnée.
4. Le nom de la table à utiliser
5. Le nom d'utilisateur pour se connecter à la base de donnée. Celui-ci doit avoir le pouvoir exécuter les commandes suivantes:
    * CREATE : Pour créer la table si celle-ci n'existe pas
    * SELECT : Pour récupérer les étudiants
    * SET : Pour ajouter de nouveaux étudiants dans la base de donnée
    * DROP : Lors d'une éventuelle exécution d'un fichier SQL
6. Le mot de passe de connexion pour l'utilisateur.