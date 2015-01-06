# ChatSystem
## Sommaire
1. [[Convention project|Convention-project]]
2. [[Requirements specifications|Requirements-Specification]]
3. [[Software design document|Software-Design-Document]]

## Outils et library utilisées
### Gestionnaire de dépendance - Maven
Nous avons utilisé maven qui est un gestionnaire de dépendance. A l'aide d'une description dans le fichier pom.xml, maven va télécharger et inclure au projet les dépendances manquantes.

### Log4j
Log4j est une library permettant de logger efficacement le projet. On peut utiliser plusieurs niveaux de log suivant sa nature : Debug, Error, Fatal ... Il peut enregistrer les logs dans un fichier ou l'afficher sur la sortie standard. Très utile en debug lors du développement mais également en production si une erreur survient.

### Test unitaire - jUnit
jUnit est un outil de test unitaire permettant de tester tout les cas possibles pour une fonction donnée. Par exemple dans le cas du parser, on a écrit des tests unitaires pour la fonction de parsage d'un message en JSON afin de s'assurer qu'il correspond bien aux spécification défini en groupe.