# MVC

## Model
C'est ici que sont fait les requêtes SQL. Elle cherche les données demandée et les retournent au controller.
Tous les model ce trouve dans le package "Model".

### Data (ORM)
Sont les classes de données. Leurs champs sont identiques aux champs des tables de la DB.
Toutes les Data ce trouve dans le package "Data".

## View
Les views gèrent tous ce qui est en liens avec l'affichage.
Ce sont le fichier jsp dans le dossier src/main/webapp. 

## Controller
Fait le liens entre le model et la view. Les controllers étendent HttpServlet.
Tous les controller ce trouve dans le package "ControllerServlet"
