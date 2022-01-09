Le workflow de ce projet est fortement inspiré de [Git-flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

## Branche main
Cette branche contient les versions principales du projet. 
Les commits sur cette branche seront nommé avec le numéro de version, par exemple: `v0.0.0`

## Branche develop
Cet branche est celle de développement, qui contient tous les commits des fonctionnalités développées.

## Feature branches
Chaque fonctionnalité est développée sur sa propre branche nommée selon le modèle: `fb-nom`

<br/>
<img src="https://github.com/RebeccaTevaearai/AMT/blob/develop/images/Feature-branches.svg" height="300" />

## Worflows (GH actions) <br/>
- **Intégration continue** <br/>
Les tests d'intégration continue sont lancés lors des *push* et *pull request* sur les branches *main* et *develop*. <br/>
Fichier: CI-maven.yml <br/>

- **Scan du code** <br/>
Un scan du code pour découvrir d'éventuelles vulnérabilités est lancé sur la branche *develop* toutes les nuits à 2h. <br/>
Les problèmes trouvés sont listés sous l'onglet *Security* du repo. <br/>
Fichier: codeql-analysis.yml <br/>

- **Déploiement**<br/>
Deux actions de déploiement manuelle vers AWS sont disponibles, une pour la branche *main* et une pour la branche *develop*.<br/>
Elles se lancent depuis l'onglet *Actions* du repo, et pour l'action sur la branche *main* il faut faire attention à bien choisir la branche voulue.</br>
Il y a deux actions, car le nom de l'application n'est pas le même sur ces deux branches.<br/>
L'action *"Manual deploy to AWS"* est celle pour la branche *develop*, et *"Manual deploy main branch to AWS"* celle pour la branche *main*<br/>
Fichiers: AWS-manual-deploy.yml et AWS-manual-deploy-main.yml<br/><br/>

Sur la branche *main* le déploiement est lancé lors du *merge* suivant une *pull request*. <br/>
Les actions suivantes sont effectuées: <br/>
  - Le numéro de version de l'app est incrémenté selon le label ajouté à la PR (`patch` `minor` `major`), puis il est ajouté au footer de l'app. <br/>
  - L'app est renommée en *pecheur*. </br>
  - Une release est publiée sur le repo. </br>
  - L'app est déployée sur AWS. </br></br>

Fichier: release.yml







