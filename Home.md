Ce programme permet de chercher des duplication dans un programme. Il ne cherche pas les copier/coller mais les structures de code similaire. Il est capable de trouver du code identique même si les nom de variables, méthodes ou classes sont différents. 

Cette version est fonctionnelle mais est pour l'instant très rudimentaire. N'hésitez pas à donner votre feedback. 

Le programme se trouve dans le répertoire ./dist.
 
Exécuter le programme avec la commande:
java -jar ./once-0.0.1-beta.jar %SRC_DIR%

La variable %SRC_DIR% correspond au répertoire contenant les sources à analyser.
Un répertoire result est créé et contient un fichier once.txt contenant le résultat.
Le format de sortie est :

<pre>
Taille:317 Longueur:2 Substitutions:1
  33% 207 lignes(ReportingImpl.java:1406) <-> (ReportingImpl.java:1476) display(1377 <-> 1584)
  32% 207 lignes(ReportingImpl.java:1478) <-> (ReportingImpl.java:1545) display(1377 <-> 1584)
    2 valeurs: else, conn
</pre>

Explication du fichier de sortie
Première ligne:
	* Taille: nombre d'élément unitaire qui sont identiques
	* Longueur: nombre de zone contenant la même structure
	* Substitution: nombre d'éléments qui ont fait l'objet d'une substitution. O correspond à un copié/coller

Liste des zones dupliquées
	* Pourcentage: pourcentage de la méthode qui est dupliqué
	* Nombre de lignes: Le nombre de lignes dupliquées
	* Emplacement de début: Nom du fichier et de la ligne de début
	* Emplacement de fin: Nom du fichier et de la ligne de fin
	* Nom de la méthode avec la ligne de début et de fin
	
Liste des substitutions
	* Nombre de valeurs dfférentes
	* Liste des valeurs qui ont fait l'objet d'une substitution