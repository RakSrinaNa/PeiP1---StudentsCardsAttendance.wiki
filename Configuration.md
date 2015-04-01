La configuration du programme se fait intégralement à l'intérieur de celui-ci. Pour se faire il est nécessaire d'appuyer sur `Ctrl+Alt+P` ou cliquer sur la flèche dans le coin supérieur gauche de la fenêtre principale. A ce moment là, l'interface se transforme pour ressembler à celle ci-dessous:

![Fenêtre du staff](http://puu.sh/gXOPO/4bd355cd15.png)

La configuration est assez clair en elle-même:

1. L'option de réglage des groupe permet d'ouvrir une nouvelle fenêtre permettant de gérer ceux-ci (étudiants composant le groupe ainsi que les périodes de validation). Cette partie est détaillé sur la [page de configuration des groupes](https://github.com/MrCraftCod/RFID/wiki/Configuration-des-groupes).
2. La seconde option permet de configurer la base de donnée qui sera utilisée par le programme. Cette partie est détaillé sur [la page de configuration de la base de donnée](https://github.com/MrCraftCod/RFID/wiki/Configuration-de-la-base-de-donn%C3%A9e).
3. La troisième option permet de sélectionner le lecteur qui sera utilisé pour détecter les cartes étudiantes.
4. L'option suivante permet d'ajouter les nouvelles cartes détectées dans la base de donnée. Ainsi si une carte inconnue est présentée devant le lecteur, le nom du propriétaire sera demandé. Il est alors possible par la suite d'intégrer cet étudiant dans un des différents groupes.  
![Nouvelle carte ajout](http://puu.sh/g6BB3/0a48afe0dc.png)  
5. L'option d'enregistrement permet de garder une trace de toutes les validation des cartes dans un fichier CSV. Celui-ci se trouve dans le répertoire `RFID/Log/checked_<année>.csv`. Celui-ci peut être ouvert par un logiciel tel qu'Excel. Chaque ligne représente une validation. la première colone donne l'`heure de validation`, la seconde le `nom du propriétaire de la carte` et la dernière le `numéro de carte`.  
![Log file](http://puu.sh/g6BZt/b32a8a503a.png)
6. La dernière option permet de lancer la programme avec un autre mode de fonctionnement. Tout les étudiants présents dans la base de donnée formeront un unique groupe qui devra valider durant une période indéterminée. Celle-ci est activée/désactivé via un bouton rajouté dans l'interface.

***

_A noter qu'un dossier "RFID" sera crée dans le même répertorie que l'exécutable de l'application. Celui-ci contient la configuration du programme ainsi que différents fichiers créés par le programme comme le log des différentes validations ainsi que les absents._