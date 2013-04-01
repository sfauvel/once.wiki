Ce programme permet de chercher les duplications dans un programme. Il ne cherche pas les copier/coller mais les structures de code similaires. Il est capable de trouver du code identique même si les noms de variables, méthodes ou classes sont différents. 

Cette version est fonctionnelle mais elle est pour l'instant très rudimentaire. N'hésitez pas à donner votre feedback. 

Le programme se trouve dans le répertoire [./dist](https://github.com/sfauvel/once/tree/master/dist)
 
Exécuter le programme avec la commande:
java -jar ./once-0.0.1-beta.jar %SRC_DIR%

La variable %SRC_DIR% correspond au répertoire contenant les sources à analyser.
Un répertoire _result_ est créé et contient un fichier _once.txt_ contenant le résultat. Ce fichier peut être copier/coller dans le Java Stack Trace Console d'Eclipse. Cela permet d'avoir les liens vers les zones de code.

Le format de sortie est :

<pre>
Taille:317 Longueur:2 Substitutions:1
  33% 207 lignes(ReportingImpl.java:1406) <-> (ReportingImpl.java:1476) display(1377 <-> 1584)
  32% 207 lignes(ReportingImpl.java:1478) <-> (ReportingImpl.java:1545) display(1377 <-> 1584)
    2 valeurs: else, conn
</pre>

Explication du fichier de sortie

Première ligne:
<li>Taille: nombre d'élément unitaire qui sont identiques</li>
<li>Longueur: nombre de zone contenant la même structure</li>
<li>Substitution: nombre d'éléments qui ont fait l'objet d'une substitution. 0 correspond à un copié/coller</li>

Liste des zones dupliquées
<li>Pourcentage: pourcentage de la méthode qui est dupliqué</li>
<li>Nombre de lignes: Le nombre de lignes dupliquées</li>
<li>Emplacement de début: Nom du fichier et de la ligne de début</li>
<li>Emplacement de fin: Nom du fichier et de la ligne de fin</li>
<li>Nom de la méthode avec la ligne de début et de fin</li>
	
Liste des substitutions
<li>Nombre de valeurs dfférentes</li>
<li>Liste des valeurs qui ont fait l'objet d'une substitution</li>