# Livrable S2 — Jenkins CI
## Abdoul Salam DIALLO

## Contenu du livrable

### Captures d'écran (dossier captures/)
| Fichier | Contenu |
|---------|---------|
| 01-tableau-de-bord-jenkins.png | Tableau de bord Jenkins après connexion |
| 02-configuration-jdk.png | JDK 21 configuré dans Jenkins Tools |
| 03-configuration-maven.png | Maven 3.9.16 configuré dans Jenkins Tools |
| 04-plugins-installes.png | Git plugin + Maven Integration installés |
| 05-configuration-git.png | Chemin Git configuré |
| 07-job-maven-configuration-sauvegardee.png | Job Maven sauvegardé |
| 10-console-build-succes.png | Console — BUILD SUCCESS sans Git |
| 11-console-script-git-local.png | Console de script Groovy |
| 12-job-config-github.png | Job configuré avec GitHub |
| 13-console-build-github.png | Console — commit + BUILD SUCCESS |
| 14-build-echec-console.png | Console — BUILD FAILURE intentionnel |
| 15-build-correction-succes.png | Console — BUILD SUCCESS après correction |
| 16-historique-builds-final.png | Historique final rouge + vert |

### Documents (dossier rapport/)
- difference-declenchement.md
- conclusion.md
- reponses-questions.md

## Chaîne CI réalisée
Commit Git → Push GitHub → Détection Poll SCM → Checkout → Build Maven → Tests → Résultat Jenkins
