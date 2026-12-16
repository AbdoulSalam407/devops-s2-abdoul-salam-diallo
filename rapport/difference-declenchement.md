# Différence entre déclenchement temporisé et Poll SCM

## Déclenchement temporisé

Le déclenchement temporisé utilise une expression de planification (cron).
Jenkins lance le build à heure fixe, qu'il y ait eu un commit ou non.
Exemple : `H/2 * * * *` déclenche le build toutes les 2 minutes.
C'est utile pour des tâches nocturnes ou des rapports périodiques.
Inconvénient : Jenkins peut lancer un build inutile si aucun code n'a changé.

## Poll SCM

Jenkins vérifie périodiquement si un nouveau commit existe dans le dépôt.
Si la branche configurée a changé depuis le dernier contrôle, Jenkins
déclenche le build. Cette méthode est plus réactive car elle est liée
aux changements réels du code.
Inconvénient : génère du trafic réseau à chaque vérification.

## Webhook (meilleure approche)

Avec un webhook, c'est GitHub ou GitLab qui notifie Jenkins directement
après chaque push. Jenkins réagit immédiatement sans vérification
périodique. C'est l'approche la plus efficace en DevOps moderne.

## Résumé comparatif

| Mode        | Déclenchement       | Avantage                        | Inconvénient                        |
|-------------|--------------------|---------------------------------|-------------------------------------|
| Temporisé   | Heure fixe          | Simple à configurer             | Build inutile si pas de commit      |
| Poll SCM    | Nouveau commit      | Lié aux changements réels       | Trafic réseau périodique            |
| Webhook     | Push immédiat       | Réactif et efficace             | Nécessite configuration externe     |
