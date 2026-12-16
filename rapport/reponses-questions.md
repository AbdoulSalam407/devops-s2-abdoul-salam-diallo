# Réponses aux questions de validation

## Q1 — Quel est le rôle de JENKINS_HOME ?

JENKINS_HOME est le répertoire où Jenkins stocke toutes ses données :
configuration, jobs, plugins, historique des builds, credentials et
artefacts. Si ce dossier est supprimé, toute la configuration Jenkins
est perdue. Il est important de le sauvegarder régulièrement.
Dans notre cas : C:\integ_continue\jenkins\jenkins-home

## Q2 — Pourquoi faut-il vérifier la compatibilité entre Jenkins et Java ?

Chaque version de Jenkins nécessite une version minimale de Java pour
fonctionner. Par exemple, Jenkins 2.580 nécessite Java 21. Utiliser
une version incompatible empêche Jenkins de démarrer ou provoque des
erreurs imprévisibles lors de l'exécution des builds. La matrice de
compatibilité officielle doit toujours être consultée avant l'installation.

## Q3 — Différence entre la version Java qui exécute Jenkins et celle utilisée pour compiler un projet ?

La version Java qui exécute Jenkins (le contrôleur) est celle utilisée
pour faire tourner le processus Jenkins lui-même. La version Java
déclarée dans les outils (JAVA_HOME dans Tools) est celle utilisée
par Maven pour compiler le projet. Ces deux versions peuvent être
différentes selon les besoins du projet. Par exemple, Jenkins peut
tourner sur Java 21 pendant que le projet cible Java 8.

## Q4 — Pourquoi les credentials ne doivent-ils pas être écrits directement dans le job ou dans le code source ?

Les credentials écrits en clair dans un job ou dans le code source
sont visibles par tous les utilisateurs ayant accès au dépôt ou à
Jenkins. Ils peuvent être exposés dans les logs, dans l'historique Git
ou lors d'une fuite de données. Il faut les stocker dans le magasin
Credentials de Jenkins avec les options Masked (masqué dans les logs)
et Protected (réservé aux branches protégées).

## Q5 — Quel est le rôle du plugin Maven Integration ?

Le plugin Maven Integration permet à Jenkins de comprendre et d'exécuter
les projets Maven nativement. Il lit le fichier pom.xml, exécute les
phases du cycle de vie Maven (compile, test, package, install), récupère
les résultats des tests et archive les artefacts produits. Sans ce plugin,
Jenkins ne peut pas gérer un projet Maven de façon avancée et ne peut
pas afficher les rapports de tests dans l'interface.

## Q6 — Quelle information permet de relier un build Jenkins à une version précise du dépôt Git ?

L'identifiant du commit (SHA) affiché dans la console du build permet
de relier chaque build à une version précise du code. On peut voir
dans la sortie console la ligne "Checking out commit abc1234..." qui
identifie exactement quelle version du code a été construite. Cela
garantit la traçabilité complète entre un build et le code source.

## Q7 — Différence entre un build planifié et un build déclenché après la détection d'un commit ?

Un build planifié (déclenchement temporisé) s'exécute à heure fixe
selon une expression cron, indépendamment des modifications du code.
Un build déclenché par détection de commit (Poll SCM ou webhook) ne
s'exécute que lorsqu'un nouveau commit est détecté dans le dépôt.
Le second est plus efficace car il évite les builds inutiles et fournit
un feedback immédiatement après chaque modification du code.

## Q8 — Quelles informations faut-il consulter en priorité lorsqu'un build échoue ?

En priorité, il faut consulter :
1. La sortie console du build pour identifier le message d'erreur exact
2. La phase Maven qui a échoué (compile, test, package)
3. Les logs des tests pour voir quel test a échoué et pourquoi
4. Les modifications récentes du code (git log) pour identifier
   le commit responsable de l'échec
5. Les artefacts et rapports de tests archivés dans Jenkins
