# Couche métier

## Définition
- Un modèle métier est un patron de conception utilisé pour respecter les règles de traitement propres à un métier. 
Ce modèle définit des tâches, où chaque tâche est précise et répond à la solution d'une demande métier (besoin).

- La classe métier regroupe donc des traitements qui lui sont spécifiques et qui répondent à ses besoins (méthodes).
Un objet métier (Business Object) est une instance d'une classe métier.  

## Nommage
Inspiré du framework Adventy : 
- Les classes métiers suffixées par BO.
- Les méthodes d'action suffixées par Action.

Exemple:
- la classe métier UserManagerBo (consiste à gérer les utilisateurs de l'application). 
- Ses méthodes: 
  - addUserAction (créer un nouvel utilisateur)
  - updateUserAction (modifie les données d'un utilisateur)
   - deleteUserAction (supprime un utilisateur)
   - getUserAction (retourne les données d'un utilisateur)
   - getUsersAction (retourne la liste des utilisateurs)

## Javadoc
Les `@throws` ne sont pas ajouté a la documentation <br/>
http://www.javapractices.com/topic/TopicAction.do?Id=171