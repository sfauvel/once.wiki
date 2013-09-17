Ce programme permet de chercher les duplications dans un programme. Il ne cherche pas les copier/coller mais les structures de code similaires. Il est capable de trouver du code identique même si les noms de variables, méthodes ou classes sont différents. 

Cette version est fonctionnelle mais elle est pour l'instant très rudimentaire. N'hésitez pas à donner votre feedback. 

## Démarrage rapide
* Télécharger le fichier [once-core-0.0.2-20130917.195157-1-jar-with-dependencies.jar](http://repository-sfauvel.forge.cloudbees.com/snapshot/fr/sf/once/once-core/0.0.2-SNAPSHOT/once-core-0.0.2-20130917.195157-1-jar-with-dependencies.jar).
* Dézipper le fichier à la racine du répertoire de sources à analyser
* Exécuter le programme avec la commande:
java -jar once-core-0.0.2-20130917.195157-1-jar-with-dependencies.jar
* Le fichier de sortie est result/once.txt

## Pour aller plus loin
On peut passer en paramètre le répertoire des sources à analyser:
java -jar once-0.0.1.jar /usr/sfvl/prog/src/main/java

## Fichier résultat
Un répertoire _result_ est créé ainsi qu'un fichier _once.txt_ qui contient le résultat. 

Le format de sortie est le suivant:

<pre>
Tokens number:317 Duplications number:2 Substitutions number:1
  33% 207/670 lines fr.sfvl.ReportingImpl.display 1380:5 <-> 1587:12
  32% 207/654 lines fr.sfvl.ReportingImpl.display 2352:7 <-> 2559:4
    2 values: else, conn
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
<li>Liste des valeurs qui ont été substituées pour obtenir la redondance</li>