Premièrement il est nécessaire que vous ayez configuré au moins un groupe (Ref. [Configuration des groupes](https://github.com/MrCraftCod/RFID/wiki/Configuration-des-groupes)).

***

Le principe n'est pas compliqué. Dès qu'un groupe (c'est à dire tous les élèves le composant) doit valider, la liste des étudiants s'affiche dans la fenêtre principale (on peut noter que la période de validation s'affiche dans la bannière supérieure).  
![Tableau](http://puu.sh/g6D79/c29dca0862.png)  

Il suffit alors qu'un élève présente sa carte devant le lecteur et celui-ci sera alors comptabilisé comme présent (son nom s'affiche alors en vert).   
![Tableau validé](http://puu.sh/g6DaQ/684b1d4ec9.png)

## Absences

A la fin de la période de validation, tout les élèves absents(nom en orange) sont relevés et inscrit dans un fichier portant leur nom pour le mois en cours. Le fichier est de la forme `RFID/Absents/absent_<nom>_<année>_<mois>.csv`.

Le fichier créé est un fichier CSV pouvant être ouvert par un logiciel tel qu'Excel. Le tableau se forme d'une première colonne donnant `le jour de l'absence`, puis `la période` et pour finir `le nom de la personne`:  
![Fichier](http://puu.sh/g6DiQ/43809ffd98.png)