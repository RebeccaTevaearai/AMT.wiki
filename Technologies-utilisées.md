## Language de programmation

Jakarta

1. Libre et open source

## IDE

Intellij

## Serveur

Tomcat 9.0 <br/>
Après avoir essayé de faire fonctionner le Hello-world proposé par Intellij avec GlassFish, et avoir eu des error 404 sur les servlets, nous avons décidé de passer à Tomcat qui lui fonctionne.<br/>
- Version 9 et pas 10 pour éviter d’éventuels bugs sur la dernière version.
<br/>
GlassFish 6.2 (Abondonné)<br/>
1. Recommandé par Eclipse et Oracle<br/>
2. Nom de poissons<br/>
3. Open source<br/>
4. Supporte plus d'API que Tomcat<br/>

https://docs.oracle.com/cd/E26576_01/doc.312/e24937/basic-features.htm#GSQSG00010

## Base de données

MariaDB

## Système d'exploitation

Debian 11
1. La documentation montre que Tomcat fonctionne bien sur Debian.
2. Dernière version de Debian pour être à jour

## Github actions
Les actions ci-après on été utilisées dans les différents workflows:

### actions/checkout@v2
Permet au workflow d'accéder au repo.

### actions/setup-java@v2
Setup la version de java voulue, ici java 11

### K-Phoen/semver-release-action@master
Gère automatiquement la numérotation de version grâce aux labels: `major`, `minor`, et `patch`. <br/>
Nous utilisons l'option `release_strategy: none` pour ne pas créer de release, car cela sera fait plus tard.

### marvinpinto/action-automatic-releases@latest
Facilite la création de release sur github. <br/>
Nous utilisons comme tag le numéro de version créé par l'action semver.

### JamesIves/github-pages-deploy-action@v4.2.2
Facilite le déploiement sur les pages github.io.