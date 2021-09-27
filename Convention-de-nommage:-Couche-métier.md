# Couche métier

## Définition
Un modèle métier est un patron de conception utilisé pour respecter les règles de traitement propres à un métier. 
Ce modèle définit des tâches (méthodes), où chaque tâche est spécifique, précise et répond à la solution d'une demande métier (besoin).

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
