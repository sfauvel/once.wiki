Ce programme permet de chercher les duplications dans un programme. Il ne cherche pas les copier/coller mais les structures de code similaires. Il est capable de trouver du code identique même si les noms de variables, méthodes ou classes sont différents. 

Cette version est fonctionnelle mais elle est pour l'instant très rudimentaire. N'hésitez pas à donner votre feedback. 

Le programme se trouve dans le répertoire [./dist](https://github.com/sfauvel/once/tree/master/dist)
 
Exécuter le programme avec la commande:
java -jar ./once-0.0.1-beta.jar %SRC_DIR%

La variable %SRC_DIR% correspond au répertoire contenant les sources à analyser.
Un répertoire _result_ est créé et contient un fichier _once.txt_ contenant le résultat. Ce fichier peut être copier/coller dans le Java Stack Trace Console d'Eclipse. Cela permet d'avoir les liens vers les zones de code.

Le format de sortie est :

<pre>
Tokens number:317 Duplications number:2 Substitutions number:1
  33% 207/670 lines fr.sfvl.ReportingImpl.display 1380:5 <-> 1587:12
  32% 207/654 lines fr.sfvl.ReportingImpl.display 2352:7 <-> 2559:4
    2 valeurs: else, conn
</pre>

Explication du fichier de sortie

Première ligne:
<li>Tokens number: nombre d'élément unitaire qui sont identiques</li>
<li>Duplications number: nombre de zone contenant la même structure</li>
<li>Substitutions number: nombre d'éléments qui ont fait l'objet d'une substitution. 0 correspond à un copié/coller</li>

Liste des zones dupliquées
<li>Pourcentage: pourcentage de la méthode qui est dupliqué</li>
<li>Nombre de lignes: Le nombre de lignes dupliquées / Le nombre de lignes total de la méthode</li>
<li>Nom de la méthode: Nom complet de la méthode avec le package et la classe</li>
<li>Position de début: Début de la duplication avec la ligne:la colonne</li>
<li>Position de fin: Fin de la duplication avec la ligne:la colonne</li>
	
Liste des substitutions
<li>Nombre de valeurs dfférentes</li>
<li>Liste des valeurs qui ont fait l'objet d'une substitution</li>